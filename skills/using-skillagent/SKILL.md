---
name: using-skillagent
description: >-
  Bootstrap router that maps incoming tasks and slash commands (/spec, /plan, /build,
  /test, /review, /ship) to the right SkillAgent skill and enforces shared workspace
  policies. Use at the start of any non-trivial session or when routing between skills.
license: MIT
---

# Using SkillAgent

## Overview
Provides the single entry-point router for the SkillAgent ecosystem so agents activate the right specialist skill instead of guessing workflows from memory.

## When to Use
- **Use when:** Starting a new project, triaging a multi-step task, or invoking `/spec`, `/plan`, `/build`, `/test`, `/review`, or `/ship`.
- **NOT for:** Trivial 1-line typo fixes or pure factual Q&A that need no workflow.

## Core Process
1. **Classify Intent & Route:** Map the request to one primary skill (see table below and `references/eval-cases.md`).
2. **Load Before Acting:** Read the matched `SKILL.md` and only 1-level-deep linked `references/` / `checklists/`.
3. **Apply Shared Policies:** Follow `references/shared/git-policy.md` for commits and `phase-state-governor` for gated phases.

| Command / Intent | Primary Skill |
| :--- | :--- |
| `/spec` / idea to PRD | `brainstorming` -> `product-requirements-analyst` |
| `/plan` / architecture | `system-architect-finops`, `database-schema-architect`, `backend-contract-engineer` |
| `/build` / implementation | `test-driven-development`, `rust-systems-architect`, `ui-ux-design-engineer` |
| `/test` / QA & security | `qa-test-automation-governor`, `appsec-security-auditor`, `agentic-security-hardening` |
| `/review` / PR or diff | `pr-code-review-governor`, `code-simplification` / `yagni-minimalist-architect` |
| `/ship` / release | `docker-devops-release-architect`, `shipping-and-launch`, `git-workflow-and-versioning` |

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "I already know how to do this; skip reading `SKILL.md`." | Agent memory drifts from repo invariants; read the matched `SKILL.md` first. |
| "Load 5 skills at once just in case." | Stacking competing skills bloats context; load 1 primary skill per phase. |

## Red Flags

- Starting implementation without checking if a matching skill exists.
- Loading unrelated skills simultaneously into context.

## Verification

- [ ] Correct primary skill identified and its `SKILL.md` read before editing files.
- [ ] Eval scenarios in `references/eval-cases.md` pass.
