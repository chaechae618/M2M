M2M (Mentor to Mentee)
======================

M2M turns a vague career worry into a question that can actually be answered, decides whether existing mentor knowledge is enough to answer it, and connects the user to a fitting AI mentor persona when it is not. Answers are stored, with consent, as reusable knowledge for the next user. It runs as a full web service: a Next.js front end, a FastAPI back end, and a four-agent pipeline in `M2M-mentoring-agent/`.

The routing agent, which decides between "answer now" and "this needs a mentor", reaches **92.5 % accuracy on a held-out set of 80 questions with zero wrong direct answers**, up from 60.0 % for the first version. The project won the **Excellence Award at the 2026 AI Value Creation Club Demo Day**.

| | |
| --- | --- |
| Context | Prometheus AI club, team of five, March to August 2026 |
| My role | Agent architecture (question refinement, mentor persona agent), prompt and persona design, front-end pages and their back-end wiring |
| Stack | Python, OpenAI GPT-4o and GPT-4.1-mini, text-embedding-3-small, FastAPI, SQLAlchemy, Next.js 16, TypeScript, Tailwind CSS |
| Result | End-to-end web service, Demo Day Excellence Award |

Why this project
----------------

Hiring in Korea has moved from large open recruitment to rolling, role-based hiring. Applicants are now expected to know what a specific job involves and how to prepare for it, and that knowledge mostly lives with people already in the job. Whether a student can reach those people depends on their personal network. A 2021 JobKorea survey found that 46.9 % of university students had not decided on a career path, and a lack of job information was one of the main reasons.

Mentoring platforms exist, but they fail in two places. Students arrive with questions like "I don't know if this job suits me", which no mentor can answer well. And every question goes to a mentor, so mentors spend time on things a good article could answer, while the same questions come back every year.

Our first idea was a chatbot that answers career questions directly. It produced fluent, generic advice, because the input itself was too vague to answer. That changed the problem statement. The hard part is not **generating a good answer**. It is **turning a vague worry into an answerable question and deciding what kind of help it needs**.

Design decisions
----------------

| Decision | Alternative we rejected | Why |
| --- | --- | --- |
| Four judgment agents (refine, verify and route, match, assetize) | One LLM call that answers everything | In 50 real mentoring Q&As, a single question often mixed information seeking, a personal judgment and a request for document feedback. One call cannot decide separately whether the question is clear, whether stored answers suffice, which mentor fits and whether the answer can be reused |
| Agents pass structured JSON to each other | Free-text hand-off | Agent 2 reads Agent 1's `search_strategy_hint` and Agent 3 reads `current_bottleneck` directly in code. Every intermediate result is stored, so an error can be traced to one stage |
| The LLM scores meaning; code computes thresholds and branches | Let the LLM pick the route | Thresholds can then be tuned and tested offline with a grid search. A prompt cannot |
| Three outcomes: direct answer, partial answer plus mentor suggestion, mentor | Always answer | A wrong direct answer to a personal career question is the costly error. The router is judged first on never producing one |
| Hard cases handled by rules in code | Leave them to the prompt | Document feedback requests go straight to a mentor, trend questions raise the recency weight, and personal data is replaced by a scrubbed `safe_context`. These must never depend on the model's mood |
| Mentor personas answer in their own voice | One generic assistant voice | The same question deserves different answers from a career switcher and a ten-year veteran. Personas make that difference visible and let the user choose |
| Answers become assets after two-sided consent | Discard 1:1 answers | Every stored answer lets Agent 2 answer the next similar question directly, so mentors increasingly see only questions that need personal context |

The step-by-step record of what was tried and what failed is in [docs/JOURNEY.md](docs/JOURNEY.md).

How it works
------------

```mermaid
flowchart TD
    A[User describes a worry] --> B[Agent 1: multi-turn profiling and question refinement]
    B --> C{Agent 2: can stored answers or general knowledge answer it?}
    C -->|Yes| D[Direct AI answer]
    C -->|Partly| E[Partial answer plus mentor suggestion]
    C -->|No| F[Agent 3: recommend top 3 mentor personas]
    E --> F
    F --> G[User picks a mentor]
    G --> H[Persona answer from that mentor's experience]
    H --> I[Agent 4: consent and quality check, store as asset]
    I -.reused by.-> C
```

1. **Agent 1, question refinement.** A multi-turn conversation collects five things: current situation, target job, experience, constraints and what the user wants to know. It moves on only when a weighted sufficiency score reaches 0.75, so a vague "what I want to know" blocks refinement even when every other field is filled. The output is not one sentence: it splits compound questions, labels the bottleneck with one of nine labels derived from 50 real Q&As, raises risk flags and writes search and matching hints. A second prompt checks the refinement against 13 criteria before it is accepted.
2. **Agent 2, retrieve, verify and route.** It picks a `search_first` or `mentor_first` strategy, retrieves the top five stored answers by embedding, and scores each on relevance, evidence sufficiency, recency, situation fit and privacy safety. Code combines the scores and routes. A separate gate lets the agent answer general career questions from general knowledge when nothing similar is stored, but only for safe, non-personal questions.
3. **Agent 3, mentor matching.** It combines three embedding channels (profile, career transitions, past answers), adds bonuses for matching domain, bottleneck and transition experience, relaxes its threshold and retries when fewer than three good candidates appear, and asks the LLM to pick the final three with a reason for each.
4. **Agent 4, assetization.** After both sides consent, it judges personal context, information density, recency and confidentiality in four independent calls, records a structured reason when it rejects, and stores accepted answers with an embedding and tags.

Agent details, prompts and data are documented in [M2M-mentoring-agent/README.md](M2M-mentoring-agent/README.md).

Installation and usage
----------------------

Requirements: Node.js 20+, npm, Conda, Python 3.11. An OpenAI API key is needed only for the live agents.

**Back end**

    conda create -n m2m-be python=3.11 -y
    conda run -n m2m-be pip install -r BE/requirements.txt
    cp BE/.env.example BE/.env        # set OPENAI_API_KEY and JWT_SECRET_KEY

With the default `MENTORING_AGENT_MODE=auto`, the service falls back to a free demo agent when no API key is set, so the whole consultation flow can be tried without cost. Use `live` to require the real agents or `demo` to always use demo data.

**Front end**

    cd FE
    npm install
    cp .env.example .env.local        # BACKEND_URL defaults to http://127.0.0.1:8000

**Run** in two terminals:

    cd BE && conda run --no-capture-output -n m2m-be python -m uvicorn app.main:app --reload
    cd FE && npm run dev

The web service is at http://localhost:3000, the API docs at http://localhost:8000/docs.

**Agents only**

    cd M2M-mentoring-agent
    pip install -r requirements.txt
    python main.py                    # full flow in the terminal
    python eval/eval_runner.py        # Agent 1 against the 12 gold cases

**Checks**

    cd BE && conda run -n m2m-be pytest -q && conda run -n m2m-be ruff check app tests
    cd FE && npm run lint && npm run build

Evaluation
----------

Each agent makes a different kind of decision, so each was evaluated against its own failure mode rather than with one end-to-end score.

### Agent 1: does refinement preserve what the user meant?

Twelve hard cases (compound questions, job switches, trend questions, document feedback requests, "can I make it" questions) were picked from 50 real Q&As and annotated by hand. `eval/eval_runner.py` compares the agent's structured output with the gold annotation.

| Field | Weight | Score | Scoring |
| --- | --- | --- | --- |
| `privacy_safe` | 5 % | **1.00** | PII pattern match |
| `hard_case_flags` | 20 % | **0.92** | Flag agreement |
| `routing` | 15 % | 0.64 | Exact match |
| `refined_question` | 5 % | 0.58 | GPT-4o-mini judge |
| `current_bottleneck` | 20 % | 0.42 | Exact match |
| `question_units` | 25 % | 0.29 | Keyword overlap |
| `taxonomy_tags` | 10 % | 0.26 | Tag recall |
| **Weighted total** | | **0.54** | |

Safety-critical outputs (privacy, risk flags) are reliable. Splitting compound questions and choosing between similar bottleneck labels are not. That result changed the architecture: Agents 2 and 3 re-judge the question themselves instead of trusting Agent 1's labels as ground truth.

### Agent 2: does it answer only when it is safe to?

The primary metric is **wrong direct answers**, which must stay at zero. Within that constraint, the goal is to answer as many answerable questions directly as possible, because sending everything to a mentor is safe but useless.

On 185 real Q&A cases from the mentoring platform:

| Version | Accuracy | Wrong direct answers | Routed to a mentor |
| --- | --- | --- | --- |
| First verifier | 24.9 % | 0 | 140 of 185 (gold: 11) |
| Strategy-aware verify prompt | Stopped | 1 | Reverted |
| General-direct LLM gate (production) | 44.3 % | 0 | 109 of 185 |

Threshold tuning then moved to a labelled set built from the same platform, split into 320 validation and 80 held-out questions, half answerable directly and half needing a mentor. Thresholds were chosen by grid search on validation only.

| Version | Validation (320) | Held-out (80) | Held-out direct recall | Held-out wrong direct |
| --- | --- | --- | --- | --- |
| Old baseline, no general-direct gate | 65.0 % | 60.0 % | 20 % | 0 |
| General-direct gate, default thresholds | 89.1 % | 90.0 % | 80 % | 0 |
| **Grid-searched thresholds (shipped)** | **93.1 %** | **92.5 %** | **85 %** | **0** |

Mentor-needed recall stayed at 100 % on the held-out set: no question that needed a person was answered by the AI. The remaining errors are all in the safe direction (over-routing), mostly questions answerable from the stored asset database (recall 70 %) rather than from general knowledge (100 %). Reports are in `M2M-mentoring-agent/eval/`.

### Agents 3 and 4

Matching and assetization quality depend on how many real mentors and answers the database holds. With 50 personas and 50 seeded answers, a quantitative score would mostly measure database coverage, not the agent. These agents were validated on design rules and case walkthroughs, and quantitative evaluation is planned once real usage data exists.

### Limitations

- The 320 and 80 question sets are built from one mentoring platform's Q&As plus generated general questions, and the general-direct questions are the easy half.
- Mentors are AI personas built from real answer patterns, not live mentors.
- Agent 1's weakest field, compound-question splitting (0.29), still affects retrieval for multi-part questions.

What came next
--------------

**Product.** The agent pipeline, first a terminal prototype, became a web service: FastAPI wraps the agents behind an adapter, and Next.js provides sign-up, profile and résumé upload, a Q&A board and the consultation chat with mentor selection. It was presented at the Demo Day and won the Excellence Award.

**Roadmap.**

1. Replace the general-direct heuristic candidates with a small trained classifier, using the 320 labelled questions as training data.
2. Improve compound-question splitting in Agent 1, the lowest-scoring field, and measure its effect on Agent 2 retrieval.
3. Once real mentors answer, evaluate Agent 3 by whether users accept the recommended mentor and whether Agent 4's stored answers raise Agent 2's direct-answer rate over time.
4. Extend the user base beyond students to career switchers and people returning to work, where the information gap is wider.

Repository layout
-----------------

| Path | Contents |
| --- | --- |
| `M2M-mentoring-agent/agents/` | The four agents plus the mentor persona agent |
| `M2M-mentoring-agent/eval/` | Gold sets, evaluation scripts, grid search, calibration and method comparison reports |
| `M2M-mentoring-agent/data/` | Persona generation, real-case seeding, the 50-case analysis guidelines |
| `BE/` | FastAPI back end: auth, sessions, uploads, agent adapter |
| `FE/` | Next.js front end |
| `docs/` | API specification, ERD, [JOURNEY.md](docs/JOURNEY.md) |
| `overview.md` | Original proposal (English) |

What I learned
--------------

In an LLM service, the quality of the answer depends less on the model than on what happens before it: how the user's problem is structured, and which decision is made by the model and which by code. Measuring the router by "wrong direct answers first" also taught me that a safe system and a useful system are different targets, and that the second one only improves once the first is pinned down as a constraint.
