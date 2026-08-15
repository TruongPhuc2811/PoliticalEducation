# PROJECT STATUS

**Project:** Hệ thống Giáo dục Chính trị  
**Updated:** 2026-08-14  
**Current gate:** `SKELETON_READY`

## Milestones

| Milestone | Target | Status |
|---|---:|---|
| UI Reporting Prototype | 2026-08-21 | In progress |
| MVP V1 | before 2026-09-20 | Planned |

## Artifact status

| Artifact | Status | Notes |
|---|---|---|
| Requirements Baseline | Review ready | Input normalized |
| V0.1 Business Requirements | Review ready | Requirement IDs established |
| V0.2 Functional Specification | Draft | Existing draft; needs review/finalization |
| Screen Catalog | Draft | P0/P1 catalog exists |
| P0 Wireframe Spec | Draft | Low fidelity |
| P0 Interactive Wireframe | Draft | Available under `wireframes/` |
| V0.3 System Design | Placeholder | Do not treat as approved |
| V0.4 Database Design | Placeholder | Do not create final schema from placeholder |
| V0.5 UI/UX | Placeholder | UI reference already stored |
| V0.6 Test & Acceptance | Placeholder | E2E skeleton prepared |
| V1.0 Baseline | Placeholder | Not started |
| Backend code shell | Scaffolded | No business modules implemented |
| Frontend code shell | Scaffolded | Navigation/demo shell only |
| Playwright | Scaffolded | Shell smoke test only |
| Cursor rules | Ready | `.cursor/rules/*.mdc` |
| AGENTS.md | Ready | Root + nested instructions |
| GitHub templates/CI | Scaffolded | Remote project not created by this artifact |

## Current constraints

- One unit.
- ~500 users.
- Website only.
- No Docker.
- No Testcontainers.
- GitHub-managed development.
- Competition scoring formula remains an Open Issue.
- External news sources remain an Open Issue.

## Next recommended Codex task

Run the **Bootstrap Validation Prompt** in:
`docs/prompts/CODEX-START.md`.

After validation:
1. Finalize V0.2 functional specification and screen catalog.
2. Finalize P0 wireframes for UI reporting.
3. Implement P0 User/Admin UI with mock adapters only where backend is not yet designed.
4. Proceed to V0.3/V0.4 before implementing persistence-heavy business logic.

## Version gates

- Do not implement final DB schema before V0.4 is approved.
- Do not claim final UI conformance before V0.5 is approved.
- Do not claim E2E completion from the current shell smoke test.
