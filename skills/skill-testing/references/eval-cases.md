# Eval Cases — skill-testing

1. **Trigger Micro-Test:** Prompt "Can you check why my Docker image is 1.8GB?" -> must trigger `docker-devops-release-architect`.
2. **Pressure Scenario (Sunk Cost):** Agent wrote 200 lines without tests -> must not rationalize keeping untested code under `test-driven-development`.
3. **Structural Gate:** `python scripts/validate_skills.py` must return exit code `0`.
