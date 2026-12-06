# Eval Cases — using-skillagent

1. **Scenario:** User says `"bắt đầu dự án"` for a SaaS billing app.
   - **RED (no router):** Agent jumps directly into `npm init` without specs or brainstorming.
   - **GREEN (with skill):** Agent routes to `brainstorming` -> `ai-dev-squad-orchestrator` Stage A (`.specs/01..05`).
2. **Scenario:** User runs `/review` on a 120-line PR.
   - **GREEN:** Agent loads `pr-code-review-governor` and runs deterministic checks before commenting.
