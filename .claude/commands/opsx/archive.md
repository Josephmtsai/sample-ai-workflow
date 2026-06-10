---
name: "OPSX: Archive"
description: Archive a completed change in the experimental workflow
category: Workflow
tags: [workflow, archive, experimental]
---

Archive a completed change in the experimental workflow.

**Input**: Optionally specify a change name after `/opsx:archive`. If omitted, prompt for selection.

**Steps**

1. If no name, run `openspec list --json` and use **AskUserQuestion** to select
2. Check artifact completion: `openspec status --change "<name>" --json`
3. Check task completion: count `- [ ]` vs `- [x]` in tasks.md
4. Assess delta spec sync state (if delta specs exist, offer to sync)
5. Move change directory:
   ```bash
   mv openspec/changes/<name> openspec/changes/archive/YYYY-MM-DD-<name>
   ```
6. Display archive summary

**Guardrails**
- Never auto-select a change — always confirm with user
- Don't block archive on warnings — inform and confirm
- Preserve `.openspec.yaml` when moving (it moves with the directory)
