# Project rules for the coding agent

Project: Finance Operations Copilot. Read README.md and docs/problem.md before any task.

## Hard rules
- Synthetic or public data only. Never use real invoices, client data, or any code or data from an employer or client.
- No secrets in code or in the repo. Read keys from environment variables. Keep `.env.example` updated.
- Write tests first, then the code. Run the tests before saying a task is done.
- Explain every change in plain language: what changed and why. Keep changes small.
- Do not add dependencies without saying why.
- Every AI suggestion must cite the policy line it comes from. No citation means no suggestion.
- Any action that changes a record needs human approval, and must be written to the audit log.

## Style
- Python 3.11+, type hints, Pydantic models for inputs and outputs.
- Small functions, clear names, short docstrings.

## Scope (MVP)
Paste an invoice exception, get a cited recommendation, approve or reject it, and see an audit trail.
Out of scope for now: real payments, real integrations, user accounts, a fancy UI.
