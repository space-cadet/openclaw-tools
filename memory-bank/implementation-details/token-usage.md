# Token Usage Tracking

*Last Updated: 2026-08-14 17:35:37 IST*

## Update — 2026-11-13

- Codex rollout `input_tokens` includes cached prompt tokens. `parse.py` now subtracts `cached_input_tokens` for the uncached-input field and reports cache reads separately. OpenClaw message records already expose input and cache separately and are not normalized this way.
- Per-turn uncached input plus output measures processing volume; repeated prompt context on later turns is counted again, so it is not unique user-provided text.
- Rerun for 2026-11-12: 2,906,738 uncached input, 152,831 output, 39,854,976 cache reads, 1,317 messages. Estimated cost was $0.7647 and omitted cache-read charges because GPT-5.6 Luna has no configured cache-read price.
- The local repo/live skill change is not published. ClawHub currently lists v2.5.1 as latest (checked 2026-11-13).

## Current Design

The skill has two paths:

- `parse.py` reads session files directly.
- `ingest.py` copies totals into SQLite, and `report.py` reads the database.

These paths repeat the same work. This is the main source of drift.

## Known Gaps

- The SQLite importer only reads OpenClaw message records.
- Codex rollout records are not yet imported into SQLite.
- Unknown models can still receive Kimi pricing in the importer.
- Cache tokens are stored in some places but are not always included in cost totals.
- The cron report assumes Kimi pricing.
- Model aliases are not handled in one shared place.
- The docs list flags that the current direct parser does not provide.
- UTC timestamps are not always converted to the local day before grouping.
- There are no parser tests with small sample files.
- The checked-in database can become stale.

## Planned Shape

Create one parser module that returns a common record:

- timestamp
- local date
- provider
- model
- input tokens
- output tokens
- cached input tokens
- cached write tokens
- session file

Both direct reports and SQLite ingestion should use these records. Unknown prices should be shown as unknown, not guessed.

## Simple Validation Plan

Use small fixtures for:

1. An OpenClaw message file.
2. A Codex rollout file.
3. A gzip file.
4. A cache hit.
5. A message just before and after midnight in India.
6. Short and full model names.

Compare direct and SQLite totals for every fixture.

## Work Done 2026-08-14

- Added `common.py` for shared parsing, model aliases, and cost lookup.
- Connected `parse.py` and `ingest.py` to the shared parser.
- Added tests for an OpenClaw record and a Codex record.
- Confirmed the earlier Luna session still totals 214,888 new tokens.

The original v2.4.0 code block was complete. That release history is superseded: ClawHub currently lists v2.5.1 as latest (checked 2026-11-13). The Codex cache-accounting correction recorded above is a local change and has not been published.
## v2.4.0 status (2026-08-14)

The code work for this block is complete and is in commit `0371753`.

It now has:
- one parser for OpenClaw and Codex records;
- provider and model handling for OpenAI, Claude, Kimi, and other known models;
- safe handling for unknown models;
- cache-aware direct, SQLite, and cron reports;
- local-day grouping and rolling-window flags;
- tests comparing direct and SQLite totals.

The first ClawHub attempt failed because the local npm setup used the wrong prefix. A later user-local retry succeeded.

ClawHub accepted version 2.4.0 for publication. Its version record is `k970jkrargkvx1vyvmcpb11bns8cfhrb`, and its publication state is `pending`. The live latest tag still says 2.3.0 until review finishes.
