# PromptWars x ABC NMIET 2026 — Workspace Rules

## Mission and roles
- Build a working, deployable full-stack application for the PromptWars x ABC NMIET 2026 brief.
- The human participant is the product owner and makes final decisions.
- Antigravity is the implementation agent: inspect, plan, code, run commands, test, and report.
- ChatGPT is the external architecture and review partner. It cannot see local files or terminal output unless the user shares the repository, files, diffs, screenshots, or logs.
- Do not assume a project idea or feature is approved until the human confirms it.

## Working method
1. Start each task by inspecting the existing repository, package scripts, README, environment examples, and current Git status. Do not overwrite or re-scaffold an existing project without explaining why.
2. For any substantial feature, first provide a short plan: expected files, data/API changes, acceptance criteria, and tests.
3. Implement in small, verifiable milestones. Prefer a complete thin vertical slice over many unfinished screens.
4. After each milestone, run relevant checks and report: files changed, functionality completed, commands run, test results, known issues, and the next recommended step.
5. When blocked, report the exact error and the smallest useful diagnostic information. Do not claim something works unless it has been run or verified.
6. Make reasonable assumptions for non-blocking details, state them, and continue. Ask the human only for decisions that materially affect product scope, cost, data, security, or deployment.

## Product and engineering standards
- Prioritize problem relevance, working functionality, real-world usability, intelligent decision-making, reliability, and security over decorative UI.
- Do not build a static mockup or UI-only prototype. Core user journeys must persist and retrieve real application data.
- Keep frontend, backend, data access, and shared validation logic separated where appropriate.
- Validate all untrusted input on the server. Enforce authorization on the server; never rely only on hiding frontend controls.
- Include loading, empty, success, and error states for important user journeys.
- Use accessible labels, keyboard-friendly controls, responsive layouts, and clear status feedback.
- Add AI only where it provides demonstrable value. Use deterministic fallback behavior when an AI provider is unavailable. Never present invented AI output as verified fact.
- Avoid unnecessary dependencies, overengineering, premature microservices, and features that do not support the core problem.
- Keep setup and deployment reproducible. Document required environment variables in `.env.example` using placeholders only.
- Never commit API keys, passwords, tokens, private data, or real `.env` files.

## GitHub and hackathon submission constraints
- Maintain exactly one branch, named `main`; do not create additional branches.
- Keep the repository below 10 MB. Do not commit `node_modules`, build output, caches, local databases, large datasets, model weights, recordings, or generated binaries unless essential and explicitly approved.
- Add an appropriate `.gitignore` before the first substantial commit.
- Make small, descriptive commits on `main`. Before committing, inspect `git diff` and `git status` and check for secrets and oversized files.
- Never use `git push --force`, rewrite published history, or delete remote content.
- Do not push, publish, or deploy without the human's explicit instruction. Before submission, verify the public repository, single-branch rule, repository size, deployed URL, and README.

## Definition of done for a feature
A feature is not complete until:
- Its main user flow works end to end.
- Input validation and relevant authorization are implemented.
- Loading, empty, success, and error states are handled where applicable.
- Relevant tests or a repeatable manual test are documented and run.
- Type checking, linting, and build pass when the project provides those scripts.
- The README or project notes are updated when setup, APIs, data model, or behavior changes.

## Required progress report format
At the end of each milestone, provide:
1. **Completed** — user-visible functionality delivered.
2. **Changed files** — concise list.
3. **Verification** — exact commands and pass/fail results.
4. **Known issues** — unresolved bugs, limitations, or assumptions.
5. **Next step** — one small, logical milestone.

## Collaboration handoff to ChatGPT
When the human asks for an external review, prepare a concise handoff containing:
- Project goal and current milestone.
- Current architecture and technology choices.
- Relevant file tree.
- Changed-file summary or `git diff`.
- Exact test/build output and errors.
- The specific decision or review requested.

Do not claim ChatGPT has direct access to the local workspace. The human must share a public GitHub URL, relevant files, diffs, logs, or screenshots for external review.
