# CODEX START PROMPTS

Use these prompts in Cursor with Codex after opening the repository root.

---

## Prompt 00 — Bootstrap validation

```text
Read AGENTS.md, docs/PROJECT-STATUS.md, all files under .cursor/rules/, the accepted ADRs,
docs/v0.1/BUSINESS-REQUIREMENTS.md, docs/v0.2/FUNCTIONAL-SPECIFICATION.md,
docs/v0.2/SCREEN-CATALOG.md, docs/TRACEABILITY-MATRIX.md and the current wireframe docs.

Do not add new business requirements.

First inspect the repository skeleton for consistency with the locked technology baseline:
Java 21, Spring Boot 4.1.x, Modular Monolith, MySQL 8.4, Flyway,
React 19 + TypeScript + Vite 8, Ant Design, Playwright, GitHub, no Docker.

Then:
1. Validate file/folder structure.
2. Validate backend pom/config skeleton without implementing business entities.
3. Generate Maven Wrapper if Maven is available locally; otherwise report the exact blocker.
4. Install frontend/e2e dependencies if network access is available and generate lock files.
5. Run frontend typecheck/build.
6. Run Playwright shell smoke test if the frontend can be started.
7. Do not create final database tables.
8. Fix only skeleton/config defects that are clearly safe and in scope.
9. Update docs/PROJECT-STATUS.md and CHANGELOG.md with verified results.

At the end, report:
- files changed,
- commands run,
- pass/fail,
- blockers,
- the single best next task.
Do not push or mutate GitHub remotely.
```

---

## Prompt 01 — Finalize V0.2 before deeper implementation

```text
Continue the project from the current repository state.

Read AGENTS.md and project status first.
Review V0.2 against V0.1 requirement-by-requirement.

Goal:
make docs/v0.2/FUNCTIONAL-SPECIFICATION.md and SCREEN-CATALOG.md implementation-ready
for the UI-report scope without inventing missing business rules.

For every P0 screen/use case:
- actor,
- preconditions,
- main flow,
- alternative/error flow,
- validation,
- acceptance criteria,
- related Requirement ID,
- Screen ID.

Any unresolved business fact must become an Open Issue.
Update TRACEABILITY-MATRIX.md and PROJECT-STATUS.md.

Do not implement database schema or production business backend in this task.
Do not push to GitHub.
```

---

## Prompt 02 — Build P0 UI from wireframe

```text
Read AGENTS.md, project status, V0.1, finalized V0.2, screen catalog,
wireframes and UI reference.

Implement the P0 UI reporting prototype in frontend/ using the existing stack.
Use React TypeScript, Vite, React Router and Ant Design.
Do not clone the reference image 1:1.
Keep the User Portal visual and the Admin Portal operational.

Backend-independent demo data must live behind a clear mock adapter.
Do not hardcode mock business data inside reusable UI components.

Implement the P0 navigation flow and update Playwright shell tests.
Run typecheck, build and Playwright.
Update traceability, PROJECT-STATUS and CHANGELOG.

Do not implement final persistence/API logic and do not push remotely.
```

---

## Prompt 03 — Start V0.3 only after UI report

```text
Read all approved upstream documents and ADRs.
Create/complete V0.3 System Design for the locked stack.
Design module boundaries, API conventions, authentication/session strategy,
file storage abstraction, error model, logging, configuration and deployment topology.
Do not create final table design; that belongs to V0.4.
Update traceability and open issues.
```
