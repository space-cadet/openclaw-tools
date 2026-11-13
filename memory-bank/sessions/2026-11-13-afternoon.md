# Session 2026-11-13 - Afternoon
*Created: 2026-11-13 16:39 IST*
*Last Updated: 2026-11-13 16:55 IST*

## Focus Task
T10: Token-usage consistency across providers
**Status**: 🔄 IN PROGRESS

## Active Tasks
### T10: Token-usage consistency across providers
**Status**: 🔄 IN PROGRESS
**Progress**:
1. ✅ Corrected Codex cached-input normalization in the parser and synced the live skill copy.
2. ✅ Reran the Nov 12 report and checked ClawHub publication metadata.
3. ✅ Recorded the fix and report in T10 memory-bank docs.

## Context and Working State
Codex rollout `input_tokens` includes cached prompt tokens. The parser now subtracts `cached_input_tokens` and reports cache reads separately; OpenClaw session usage fields remain unchanged. Nov 12 totals: 2,906,738 uncached input, 152,831 output, 39,854,976 cache reads, 1,317 messages. Cost estimate is incomplete because no GPT-5.6 Luna cache-read rate is configured.

ClawHub CLI authenticated as the project owner. Registry shows token-usage v2.5.1 latest, with 1,648 downloads, 2 installs, 0 stars, and 16 versions. This local correction is not published.

## Critical Files
- `skills/token-usage/scripts/parse.py`: Codex token normalization and report accounting.
- `skills/token-usage/SKILL.md`: Metric interpretation.
- `memory-bank/tasks/T10.md`: Task progress.

## Session Notes
- Per-turn totals are processing volume, not unique user text; repeated prompt context is counted again across turns.
- No new top-level task was needed; T10 remains open.
