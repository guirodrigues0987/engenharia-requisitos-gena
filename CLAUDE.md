# Requirements Engineering with GenAI (Eventus)

Coursework: requirements analysis and specification of an event management system. Documentation only, no code.

## Where things are
- `analysis/`: functional and non-functional requirements, business rules, gaps.
- `specification/`: user stories, use cases, acceptance criteria, glossary.

## Rules for this repo
- Never fill a gap with a plausible answer. Keep `[OPEN POINT]` and `[TO VALIDATE]` until a stakeholder decides.
- Keep traceability: every story and use case points to its source requirement or rule.
- Use the terms in `specification/glossary.md`.
- When an ID or rule changes, update every file that references it. There are no automated checks.

## Working rules
- Everything in the repository is in English: code, comments, docs, commits and PRs. Talk to the owner in informal Brazilian Portuguese.
- Do only what was asked. Suggest extras instead of adding them.
- Run the checks above before saying something is done, and report what you did not test.
- Work on a short branch and ask for approval before committing or pushing.
- Never commit secrets or personal data.
- At the end of a session, update `docs/STATUS.md`: what changed, what failed and the next step. Keep it short and remove what is no longer true.

@docs/STATUS.md
