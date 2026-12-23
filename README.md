# Insurance Claims Triage Agent

**Checks the policy, scores fraud risk and drafts a recommendation. No claim is paid until a named human approves it.**

[![CI](https://github.com/fauzan111/Insurance-Claims-Triage-Risk-Scoring-Agent/actions/workflows/ci.yml/badge.svg)](https://github.com/fauzan111/Insurance-Claims-Triage-Risk-Scoring-Agent/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

![A high-risk claim is scored, explained in the audit trail and rejected by a human. A low-risk claim then waits for approval](demo.gif)

*A €19,000 claim scores 0.98 for fraud risk. The audit trail shows what drove the score and who decided each step, and a reviewer rejects it. A €4,000 claim scores 0.16 and still waits for a human. Recorded in offline mode, with no API key.*

| Check | Result |
|---|---|
| Ways to pay a claim without a human approval | **None**, covered by 6 dedicated tests |
| Unit tests | **25 passing**, no external services needed |
| API keys needed to try it | **None** |

## Who decides what

The LLM only writes the explanation. It never sets the fraud score, the amount or the outcome.

| Step | Decided by |
|---|---|
| Is the claim covered? | Code (policy rules) |
| How risky is it? | Trained scikit-learn model |
| How much would be paid? | Code |
| How is the recommendation worded? | LLM, or a template when offline |
| Is it paid? | **A human** |

## Key features

- **A human gate in the code.** One private function settles claims, and it refuses to run without a recorded approval for that exact claim.
- **Explained fraud scores.** Each score comes with up to three factors that pushed it up, such as missing documents or several prior claims.
- **Full audit trail.** Every step is logged with its reasoning and marked as decided by code, model, LLM or human.
- **Tenant isolation.** Each insurer sees only its own policies and claims.

## How it works

```mermaid
flowchart LR
    C[Claim] --> P[Policy check<br/>code]
    P --> F[Fraud score<br/>trained model]
    F --> R[Recommendation<br/>code + LLM wording]
    R --> H{Human review}
    H -->|approve| S[Settled]
    H -->|reject| X[Rejected]
    P & F & R & H -.-> A[(Audit log)]
```

## Tech stack

**Agent:** LangGraph, Anthropic or OpenAI · **ML:** scikit-learn, NumPy · **API:** FastAPI, Pydantic · **Data:** PostgreSQL or SQLite, SQLAlchemy · **Ops:** Docker Compose, GitHub Actions, structlog

## Setup

You need Python 3.12.

```bash
git clone https://github.com/fauzan111/Insurance-Claims-Triage-Risk-Scoring-Agent.git
cd Insurance-Claims-Triage-Risk-Scoring-Agent
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
make run
```

Open http://localhost:8000, click **Start**, create the demo policy, pick **High-risk claim** and submit it. The API docs are at `/docs`.

**With Postgres** (also the easiest route on Windows):

```bash
docker compose up --build
```

**LLM-written explanations:** set `ANTHROPIC_API_KEY`. All settings are in [`.env.example`](.env.example).

**Check the results yourself:**

```bash
make test   # 25 unit tests
make demo   # two claims, one approval and the audit trail, with the server running
```

<details>
<summary><b>API reference</b></summary>

| Method | Path | Purpose |
|---|---|---|
| POST | `/tenants/signup` | Create a tenant and get a development token |
| POST | `/policies` | Create a policy |
| POST | `/claims` | Submit a claim; it is triaged and queued for review |
| GET | `/reviews/queue` | Claims waiting for a human decision |
| POST | `/claims/{id}/review` | Approve or reject; the only way to settle a claim |
| GET | `/claims/{id}/audit` | The full reasoning chain for a claim |
| GET | `/health` | Health check |

</details>

## Designed with the EU AI Act in mind

The Act's high-risk list names risk assessment and pricing for life and health insurance. Motor claims like the ones in this demo may fall outside it, but I built to that standard anyway:

- **Human oversight (Art. 14):** the approval gate, with the reviewer's name kept
- **Record-keeping (Art. 12):** a log entry for every step
- **Transparency (Art. 13):** the factors behind each fraud score

This is an engineering exercise, not legal advice or a conformity assessment.

## Limits

- The fraud model is a logistic regression trained on **synthetic** claims. It shows the design works, not how accurate it would be on real fraud.
- The app only adds to the audit log, but the database doesn't yet block edits to it.
- Signup is open and returns a development token. It needs real authentication before production.

## Roadmap

- [x] Policy rules, fraud model, human gate, audit trail, web console
- [ ] Evaluate the fraud model on a public claims dataset
- [ ] Make the audit log tamper-evident at database level
- [ ] Show settled and rejected claims in the console
- [ ] Add real reviewer accounts and roles

## License

[MIT](LICENSE)
