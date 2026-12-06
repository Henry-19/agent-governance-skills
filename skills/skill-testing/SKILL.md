---
name: skill-testing
description: >-
  Runs RED-GREEN-REFACTOR pressure scenarios, trigger micro-tests, and deterministic
  structural validation for Agent Skills. Use when authoring, upgrading, or auditing
  any SKILL.md package.
license: MIT
---

# Skill Testing

## Overview
Applies Test-Driven Development to skill authoring: no skill is considered valid until a baseline (RED) failure is observed and the updated skill turns the scenario GREEN.

## When to Use
- **Use when:** Creating a new skill, modifying an existing `SKILL.md`, or auditing skill trigger accuracy.
- **NOT for:** Application unit/E2E testing (use `test-driven-development` or `qa-test-automation-governor`).

## Core Process
1. **Run Structural Linter:** Execute `python scripts/validate_skills.py` to verify frontmatter keys, `name == folder`, `description <= 1024`, `"Use when"`, zero hardcoded paths, and linked references.
2. **RED Baseline:** Run `>= 3` pressure scenarios (time pressure, sunk-cost, authority, or missing-info) WITHOUT the skill (see `references/eval-cases.md`). Record verbatim failures and excuses.
3. **GREEN Verification:** Author or patch `SKILL.md` to counter the exact observed rationalizations, then re-run the scenarios and confirm compliance.
4. **REFACTOR:** If any new excuse emerges, add it to `## Common Rationalizations` and re-test.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "The markdown looks clear; skip the RED scenario." | Without a failing baseline, you have zero proof the skill changes agent behavior. |
| "One happy-path test is enough." | Skills fail under pressure (time, sunk-cost, authority); test adversarial pressure. |

## Red Flags

- Shipping a `SKILL.md` edit without running `validate_skills.py` and at least one RED/GREEN check.
- Missing `eval-cases.md` or baseline failure notes.

## Verification

- [ ] `python scripts/validate_skills.py` exits `0` with zero failures.
- [ ] `>= 3` eval scenarios documented in `references/eval-cases.md` with RED and GREEN outcomes.
