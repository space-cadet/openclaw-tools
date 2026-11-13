---
kind: edit_chunk
id: t10-20261113-codex-cache-accounting
created_at: 2026-11-13 16:55:16 IST
task_ids: [T10]
source_branch: main
source_commit: 76d2a28b3dec0abe8b3b2b2033f6736e8872e966
---

#### 16:55:16 IST - T10: Record Codex cached-input accounting fix
- Modified `skills/token-usage/scripts/parse.py` - Subtract cached prompt tokens from Codex input totals and keep cache reads separate; preserve OpenClaw field semantics.
- Modified `skills/token-usage/SKILL.md` - Clarify per-turn processing-volume meaning and Codex/OpenClaw cache-field differences.
- Modified `memory-bank/tasks/T10.md` - Record parser correction, rerun totals, and current publication status.
- Modified `memory-bank/implementation-details/token-usage.md` - Document normalized fields, rerun totals, cost limitation, and ClawHub status.
- Modified `memory-bank/tasks.md` - Update last-updated timestamp.
- Modified `memory-bank/activeContext.md` - Set T10 cache accounting as current focus.
- Modified `memory-bank/progress.md` - Record T10 correction and rerun.
- Modified `memory-bank/session_cache.md` - Record current session and T10 work.
- Created `memory-bank/sessions/2026-11-13-afternoon.md` - Record task results and registry status.
