Engineering journey
===================

This file records how M2M got its shape: the assumptions we started with, what the data said, and how each result changed the next step. The README describes the finished system.

| Stage | Question | Outcome | Next decision |
| --- | --- | --- | --- |
| 1 | Can an LLM simply answer career questions? | Fluent but generic answers | Redefine the problem as structuring the question |
| 2 | What do real mentoring questions look like? | 50 real Q&As mix several needs in one question | Split the work into judgment agents |
| 3 | Is Agent 1's structure reliable? | 0.54 overall; safety fields reliable, decomposition weak | Downstream agents re-judge instead of trusting labels |
| 4 | Does the router answer when it can? | 24.9 %; 140 of 185 questions sent to mentors | Find out why it is so cautious |
| 5 | Can a smarter verify prompt fix it? | One wrong direct answer, worse recall | Revert, never trade safety for recall |
| 6 | Can retrieval thresholds be calibrated statistically? | Conformal calibration works only on answerable questions | Treat "general knowledge" questions separately |
| 7 | Can general questions be answered safely without stored answers? | LLM gate: 44.3 % with zero wrong answers | Ship the gate |
| 8 | Which thresholds generalise? | Grid search on 320, held-out 92.5 %, zero wrong | Ship tuned thresholds |
| 9 | Can people use it? | Web service, Demo Day Excellence Award | Collect real usage for Agents 3 and 4 |


1. A chatbot was the obvious first idea
---------------------------------------

The first design sent the user's text straight to an LLM. On inputs such as "I'm not sure this job suits me" or "how do I connect my current experience", the answers were polite, long and interchangeable. The model was not the problem. The input contained no job, no situation and no concrete question, so any answer had to be generic.

We rewrote the goal: before answering, find out what the person actually needs to know and whether a machine should answer it at all.


2. Reading 50 real questions before designing anything
-----------------------------------------------------

We collected 50 question and answer pairs from a real mentoring platform and labelled each by domain, question type, where the person was stuck, and what kind of answer they expected. Three patterns drove the design.

1. **Compound questions.** One message often held an information request, a personal judgment ("can I make it with my background?") and a request to review a résumé.
2. **Different needs need different handling.** Information requests can be answered from stored knowledge. Personal judgments need someone with matching experience. Document review always needs a person.
3. **Bottlenecks repeat.** Nine kinds of "stuck" covered almost every case, from not knowing what a job involves to not knowing how to transfer existing skills.

These became Agent 1's nine bottleneck labels, its hard-case rules, and the 50 seed answers in the asset database. They are also the reason the system has four agents: each pattern needs a separate decision.


3. Agent 1 is good at safety and weak at decomposition
-----------------------------------------------------

We annotated 12 of the hardest cases by hand and scored Agent 1 field by field. Privacy scrubbing scored 1.00 and risk flags 0.92. Splitting compound questions scored 0.29 and choosing the exact bottleneck label 0.42, mostly confusing neighbouring labels.

We did not try to push those scores up with more prompt text first. The more useful conclusion was architectural: if Agent 1's labels are only roughly right, nothing downstream should treat them as facts. Agent 2 and Agent 3 therefore use Agent 1's output as hints and make their own judgment on the refined question.


4. The router was safe and useless
----------------------------------

The first full run of Agent 2 on 185 real questions looked fine on the metric we cared about most: zero wrong direct answers. It looked terrible on everything else: 24.9 % accuracy, with 140 questions sent to mentors when only 11 truly needed one. Most fallbacks were labelled "no usable answers" or "no similar answers". With only 50 seed answers, retrieval rarely found anything close enough, and every miss became a mentor request.

A system that sends every question to a mentor recreates exactly the mentor overload we set out to fix.


5. A smarter prompt made it worse
---------------------------------

The first fix was a strategy-aware verification prompt that judged answers differently for `search_first` and `mentor_first` questions. On a 42-case partial run it produced one wrong direct answer and lower partial-answer recall. We stopped the run and reverted the production prompt.

That set a rule for the rest of the project: a change that creates even one wrong direct answer is rejected, however much it helps elsewhere. Recall is improved only inside the safety constraint.


6. Calibrating retrieval statistically
--------------------------------------

Next we tried to set retrieval thresholds with conformal calibration, following CONFLARE (conformal LLM retrieval). The method assumes that the answer exists in the corpus, so we calibrated only on real questions whose answers were in the asset database. It gave principled thresholds for those questions, but it could not help the large group of general questions that no stored answer covered. Those questions needed a different path, not a different threshold.


7. A separate gate for general questions
----------------------------------------

Many questions ("what does a data analyst do day to day?") need no personal context and no stored mentor answer. We added a general-direct gate: for safe `search_first` questions with no risk flags and no document review, an LLM judges whether the question can be answered from general career knowledge without a personal judgment. It is applied only when retrieval found nothing similar or only a weak candidate.

In simulation the gate allowed 32 of 33 candidates and kept wrong direct answers at zero. Implemented in production, accuracy on the 185 real questions rose from 24.9 % to 44.3 %, still with zero wrong direct answers.


8. Tuning on one set, judging on another
----------------------------------------

Real platform questions are mostly "partial answer" cases, which made it hard to tune the direct-versus-mentor boundary. We built a balanced labelled set, half answerable directly and half needing a mentor, and split it into 320 validation and 80 held-out questions. LLM decisions and retrieval results were cached so a grid search over similarity, direct-answer and gate-confidence thresholds cost no extra API calls.

| Version | Validation (320) | Held-out (80) |
| --- | --- | --- |
| Old baseline | 65.0 % | 60.0 % |
| Gate with default thresholds | 89.1 % | 90.0 % |
| Grid-searched thresholds | 93.1 % | 92.5 % |

The best validation configuration produced one wrong direct answer on validation and none on the held-out set, so we also ran the comparison with an extra guard before setting the shipped defaults. The held-out score staying close to the validation score was the evidence that the thresholds were not overfitted.


9. From terminal prototype to web service
-----------------------------------------

The agents first ran as a terminal menu (`main.py`). To make them usable we kept a strict boundary: all prompts and scoring stay in `M2M-mentoring-agent/`, and the FastAPI back end only calls them through an adapter. The Next.js front end added sign-up, profile and résumé upload, the Q&A board and the consultation chat in which the user picks a mentor persona. A demo agent mode lets the whole flow run without an API key, which made front-end work and the Demo Day booth independent of API cost and network.

The service won the Excellence Award at the 2026 AI Value Creation Club Demo Day. The open work is the part that needs real users: evaluating mentor matching and showing that stored answers raise the direct-answer rate over time.
