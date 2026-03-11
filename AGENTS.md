# AGENTS.md — Hospital Admission Records Analysis AI Agent Governance

> This file defines the rules, constraints, and boundaries for AI agents (Claude, Copilot, Cursor, etc.)
> working in this repository. Any agent reading this file must follow the rules below before taking action.
>
> Last updated: 2026-03-11

---

## Testing Requirements

All changes must pass `python test_environment.py` before committing.
Any code added to `src/` must have a corresponding test in `tests/`
that passes with `pytest tests/ -v`.
Running `./setup.sh` must exit with code 0 and print "Setup complete."

---

## Secrets Policy

Do not include API keys, database passwords, file paths containing
personal data, or raw data content in any prompt. Never commit
`.env`, `*.key`, or any file containing credentials.
Never include patient data or hospital records in any prompt or commit.

---

## Scope Boundaries

Agents may read any file in this repository.
Agents may modify files in `src/` and `notebooks/`.
Do not modify `requirements.txt` without human review.
Do not modify `setup.sh` without running and testing the result locally.
Do not touch `.gitignore` without confirming the change does not
accidentally exclude source files.
Do not modify `AGENTS.md` or `CHANGELOG.md` without explicit human instruction.

---

## Reproducibility Standard

All AI-assisted changes require local-first execution: the change
must run locally and produce the expected output before it is
committed or pushed. "The AI generated it" is not a substitute
for running it. All changes must be tested with `./setup.sh` before committing.
