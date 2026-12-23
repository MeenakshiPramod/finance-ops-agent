# Finance Operations Copilot

An AI assistant that helps accounts-payable analysts resolve invoice exceptions. It finds the relevant finance policy, proposes a cited action, and waits for a human to approve it. Every step is logged in an audit trail.

**Status:** in progress (started December 2026). Uses synthetic data only.

## Goal (one line)
Cut the time an analyst spends on each invoice exception, with every suggestion tied to a policy line and approved by a person.

## Planned stack
Python, FastAPI, Pydantic, PostgreSQL with pgvector, LangGraph, Docker, GitHub Actions, Azure, Langfuse, DeepEval or RAGAS.

## Repo layout
- `app/` application code
- `tests/` tests (written first)
- `docs/` problem statement, architecture, decisions

## Roadmap
- [ ] Week 1: repo, problem and MVP, synthetic data, FastAPI, pgvector, basic RAG with citations
- [ ] Week 2: LangGraph flow with a human approval step
- [ ] Week 3: 40 labelled test cases, evaluation, tracing
- [ ] Week 4: Docker, CI, deploy
- [ ] Week 5: README polish, architecture diagram, demo video

## Data and security
All data is synthetic or public. No client data and no code from any employer. Secrets live in a local `.env` file that is never committed.
"# finance-ops-copilot" 
