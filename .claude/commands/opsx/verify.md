---
name: "OPSX: Verify"
description: Verify implementation against specs and AC - produce PASS/FAIL verdict
category: Workflow
tags: [workflow, verify, qa]
---

Verify implementation against OpenSpec specs and Acceptance Criteria, then produce a structured PASS/FAIL report.

**Input**: Change name after `/opsx:verify` (e.g., `/opsx:verify add-restart-tool`).
If omitted, run `openspec list --json` and prompt for selection.

**Steps**

1. Select the change, announce: "Verifying change: <name>"
2. Check status: `openspec status --change "<name>" --json`
3. Read ALL of: `tasks.md` (AC items), delta specs, main specs
4. Verify each AC — read implementation files, record PASS/FAIL/PARTIAL with file:line evidence
5. Run tests: `uv run pytest tests/ -v --cov=src --cov-report=term-missing`
6. Produce verification report with AC checklist, spec compliance, test results
7. Report verdict: PASS → suggest `/opsx:archive`; FAIL → list blocking issues

**Guardrails**
- Only READ files — never modify `src/` or business logic
- FAIL must include specific file path + line number evidence
- Do not auto-archive — only report verdict
