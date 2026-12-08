# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Personal Pilot Timesheet Logger: a daily-run Skill that harvests the user's git commits, GitHub PRs, and Google Calendar events and turns them into timesheet entries (one per time block). The requirements live in two docs; read them before implementing a story:

- `assignment-1-personal-pilot-timesheet.md` is the original assignment brief (grading criteria, Definition of Done, timeline).
- `USER_STORIES.md` is the PRD with locked architecture decisions and Given/When/Then acceptance criteria per story (US-1.1 … US-5.2). Implement against these acceptance criteria exactly (output JSON shapes, file names, CLI flags).

## Commands

Python 3, preferring the standard library. The only third-party dependencies are Google's client libraries for `fetch_calendar.py` and the `anthropic` SDK for `track_tokens.py` token counting, pinned in `requirements.txt` and installed into a gitignored `.venv`. Use `.venv/bin/python` for everything (plain `python3` is MacPorts and lacks them; the calendar tests are skipped there). Run everything from the repo root, because tests import modules as `scripts.<module>`.

```bash
python3 -m venv .venv && .venv/bin/pip install --only-binary=:all: -r requirements.txt   # setup (wheels only: no Rust here)
.venv/bin/python -m unittest discover -s tests            # all tests
.venv/bin/python -m unittest tests.test_fetch_commits     # one file
.venv/bin/python -m unittest tests.test_fetch_commits.TestFetchCommits.test_find_git_repos   # one test
.venv/bin/python scripts/fetch_commits.py --date 2026-10-06 -v   # run harvester (also: --workspace-dir, --repo, --author)
.venv/bin/python scripts/fetch_calendar.py --auth         # one-time Google consent flow -> token.json
.venv/bin/python scripts/fetch_calendar.py --date 2026-10-06 -v  # (also: --credentials, --token, --calendar-id; default calendar from gitignored calendar-id.txt, else primary)
.venv/bin/python scripts/prepare_payload.py --date 2026-10-06 --commits c.json --prs p.json --calendar e.json --blocks-out blocks.json -v   # add --failed-source calendar (repeatable) per failed harvester; --timesheet timesheet.jsonl skips unchanged blocks; --repo-labels FILE of `repo = label` lines retags sources.repos (run.sh passes gitignored repo-labels.txt)
.venv/bin/python scripts/merge_descriptions.py --blocks blocks.json --descriptions ai.json -v   # AI output via file or stdin
.venv/bin/python scripts/merge_descriptions.py --blocks blocks.json --descriptions ai.json | .venv/bin/python scripts/save_entry.py --blocks blocks.json -v   # upsert into timesheet.jsonl, re-render timesheet.md (also: --timesheet, --markdown, --allow-empty)
.venv/bin/python scripts/render_timesheet.py -v   # rebuild timesheet.md on its own (also: --timesheet, --out, '-' for stdout)
.venv/bin/python scripts/push_entries.py --date 2026-10-06 --dry-run -v   # push to the Gradion Timesheet app; drop --dry-run to write (token from GRADION_PAT or Keychain item gradion-pat; also: --blocks, --classification, --state, --base-url, --adopt/--no-adopt)
timesheet-skill/run.sh prepare 2026-10-06          # skill steps 1-4: all harvesters + prepare_payload, prints the AI payload (files in tmp/timesheet/<date>/); --refresh re-sends logged blocks
timesheet-skill/run.sh save 2026-10-06 < ai.json   # skill steps 6-7: merge + save_entry (extra args go to save_entry.py)
timesheet-skill/run.sh push 2026-10-06              # skill step 8: push_entries --adopt with the run's blocks.json (extra args, e.g. --no-adopt, go to push_entries.py)
.venv/bin/python scripts/track_tokens.py -v           # upsert per-session token usage into telemetry.csv, print daily totals; keys from ANTHROPIC_API_KEY / GEMINI_API_KEY or Keychain items anthropic-api-key / gemini-api-key (also: transcript paths, --runner, --all-sessions, --date, --csv, --exclude/--include SESSION_ID, --estimate, --gemini-model)
scripts/install_telemetry_job.sh [HH:MM]          # launchd job: run track_tokens.py daily (default 23:30), log in ~/Library/Logs/personal-pilot-timesheet-telemetry.log (also: --print, --uninstall)
```

## Architecture

The core design rule, which is what the assignment grades: **deterministic work is a `[Script]`; only real judgment goes to `[AI]`.** Never move parsing, filtering, time math, JSON reshaping, or file writes into the AI step. The AI step must receive a minimal payload (under 500 tokens of input, with a daily budget of 1,200 tokens) and must never receive raw git logs, diffs, or full calendar JSON.

Planned pipeline (each script is a standalone CLI that writes JSON to stdout, exits 0 with `[]` when there is no data, and exits non-zero with a stderr diagnostic on auth or config failures):

1. `scripts/fetch_commits.py` (US-1.1): scans `WORKSPACE_DIR` (default `/Users/van.tran/Documents/dev`, up to depth 2) for git repos and collects commits by the configured git user for the target date. Uses `--no-merges`, normalizes timestamps to the local timezone, and queries a ±1 day window and then filters by local date.
2. `scripts/fetch_prs.py` (US-1.2): `gh search prs`, authored + reviewed-by `@me`.
3. `scripts/fetch_calendar.py` (US-1.3): Google Calendar API v3 via the official client libraries (`credentials.json` / `token.json`, both gitignored). google-auth always overrides `token_uri` with Google's real endpoint, so tests patch `google.oauth2.credentials._GOOGLE_OAUTH2_TOKEN_ENDPOINT` to the fake server.
4. `scripts/prepare_payload.py` (US-2.1): buckets everything into time blocks. Calendar events become blocks, and commits outside events become focus blocks. Focus blocks split on a ≥90-minute inactivity gap, at the 12:00 and 13:00 lunch boundaries, and around events. Each block gets a stable `block_id`: the calendar `event_id`, or `<date>_focus_HHMM` anchored to the earliest commit's author time (`<date>_focus_<repo>-pr<N>` for PR-only blocks). Never use positional numbering: it shifts when activity lands between blocks and breaks the upsert.
5. **[AI]** (US-2.2): prompted by `timesheet-skill/prompts/synthesize_blocks.md` (kept short: it counts against the daily budget), returns only `{block_id: {"title": "<2-4 word topic>", "description": "<topics>. PRs: #a, #b"}}`. The title is a display label for the `timesheet.md` heading; `block_id` stays the upsert key. `scripts/merge_descriptions.py` merges this into the authoritative date, times, and sources: it drops unknown block ids, rebuilds the `PRs:` suffix from `sources.prs` (removing PR refs outside the block), falls back to a deterministic title and description for skipped blocks, and exits 1 on non-JSON output.
6. `scripts/save_entry.py` (US-3.1/3.2): idempotent upsert into `timesheet.jsonl` keyed on `(date, block_id)`, using an atomic temp-file rename. Then it re-renders `timesheet.md` via `scripts/render_timesheet.py` (US-3.2): dates oldest first, blocks by start time, headings tagged `[<repo>]` from `sources.repos` (set by `prepare_payload.py`, not the AI), output independent of JSONL row order, and the file is rewritten only when its content changes, so Git diffs stay limited to edited blocks. Re-runs must never duplicate blocks.
7. `scripts/push_entries.py` (US-3.3): pushes one date's `timesheet.jsonl` rows to the live Gradion Workspace Timesheet app through the PAT app-tool proxy (`POST /api/me/apps/timesheet/tools/<tool>/call`). The live app's tools (`log_time`, `edit_time`, `list_my_entries`, `get_classifications`) differ from the `examples/gradion-timesheet` app in the gradion-workspace repo. Remote entry ids live in gitignored `timesheet-remote.jsonl` keyed on `(date, block_id)`: new blocks are created (the heading label `[<repo>] <title>` goes in the free-text `task` field, max 150 chars), changed ones edited, entries it did not create are never overwritten (unless `--adopt` takes over the single one with exactly a block's time range, e.g. a calendar import), and nothing is pushed for a partial run. There is no delete tool, so orphaned entries are only reported. Tests run against a local fake proxy with `GRADION_PAT` set.
8. `scripts/track_tokens.py` (US-5.1): parses Claude Code (`~/.claude/projects/...`) and Antigravity (`~/.gemini/antigravity-cli/brain/.../transcript_full.jsonl`) transcripts into `telemetry.csv`, upserting one row per `(date, runner, session_id)`. Claude Code repeats a message's `usage` on every content-block line, so usage is counted once per `message.id`. By default it records only sessions and dates that called `run.sh prepare|save` (quoted mentions and heredoc bodies do not count). `ai_step_tokens` is the [AI] step alone (payload printed by `prepare`, plus the synthesis prompt when the payload is non-empty, plus the reply passed to `save`), counted with the runner's tokenizer API (Anthropic `messages.count_tokens` for the session's model, Gemini `countTokens` for Antigravity) minus the message framing; without credentials or with `--estimate` it falls back to the 3-characters-per-token estimate, and `ai_step_method` (`counted`/`estimated`/`mixed`) says which. Sessions listed in `telemetry-exclude.txt` (gitignored, like `telemetry.csv`) are skipped before any count request and their rows removed. Tests run with `--estimate` or patch `TokenCounter._request_claude` / `_request_gemini` and `subprocess.run` (Keychain), so they never call the network or read real secrets.

The deliverable is packaged as `timesheet-skill/` (`SKILL.md` + `workflow.md`, where every step is tagged `[Script]` or `[AI]`) and must work with both Claude Code and Antigravity. `IMPROVEMENT.md` is the daily log → review → improve journal.

## Conventions

- Commit messages are conventional style with the story ID, e.g. `feat(ingest): ... (US-1.1)`. Commit messages are a single subject line only, with no body (no bullet lists, explanatory paragraphs, or `Co-Authored-By` trailers).
- Scripts use type annotations and docstrings, `argparse` with a `main(argv) -> int` entry point (so tests can call `main` directly), and verbose diagnostics go to stderr only.
- Tests use `unittest` and build real temporary git repos (not mocks) where git behavior matters.
- End-to-end `[Script]` steps should finish in under 5 seconds.
