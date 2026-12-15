# Documentation audit: yogaedu-org/lnmy-reader

> TL;DR Gap map of this repo's documentation, checked against its code, config and history on 2026-12-15. Proposals only: nothing in the docs was changed. Tracked in kaanchan/mooladhara epic #1284.

- Default branch at audit: `main`, last commit 2026-11-12; 18 tracked files, 2 operational docs (README, CLAUDE.md/AGENTS.md, docs/, specs, setup guides; content such as chapters and transcripts excluded).
- Sources: a mechanical pass (`docaudit.py`, 0.0 s for this repo) over every operational doc, plus, where present below, a judgment pass by a Claude reviewer who read the main docs and checked claims against code. Mechanical leads are leads, not verdicts: in the repos reviewed by hand, roughly half of the path and push leads were false alarms (relative paths, other repos, runtime files).
- Full machine-readable findings: `claude-duet/reports/docs-audit-findings.json` on this branch.

## Judgment pass (claims checked by reading docs and code)

### What the docs say vs what is there
Yes, with one wrong promise. README and CLAUDE.md match this small public repo closely: the four inputs, `build.py --out index.html`, 13 decks, the three tests, CI with `CI_REQUIRE_BROWSER=1`, and a branch + PR rule for changes. But README says the page makes "no network calls" and works opened from disk, while the template and built page load Google Fonts and `marked.js` from a CDN (the page degrades without marked, it does not fail). The upstream private repo and its `export_lnmy_reader.py` are referred to but never named.

### Checked claims
| Doc:line | Claim (short) | Result | Evidence |
|---|---|---|---|
| README.md:7 | live at yogaedu-org.github.io/lnmy-reader/ | UNVERIFIABLE | Pages host not reachable from this session (same proxy refusal as other yogaedu-org Pages) |
| README.md:9-10 | single self-contained file, no network calls, works from disk | WRONG | template.html:6-9 loads fonts.googleapis.com and cdnjs marked 12.0.2; index.html has 3 such refs; template.html:544 falls back when marked is absent |
| README.md:31 | `python build.py --out index.html` | OK | build.py:202 `--out`; note bare `python build.py` writes config "output" = `yajna-reader.html` (build.py:3, :99), not index.html |
| README.md:32, CLAUDE.md:17 | pytest; browser guards need playwright, skip unless CI_REQUIRE_BROWSER=1 | OK | .github/workflows/tests.yml sets `CI_REQUIRE_BROWSER: "1"` and installs playwright chromium |
| README.md:35, CLAUDE.md:19 | build stamps the commit; reproducible | OK | build.py:60-61 `git log -1 --format=%h ...` |
| README.md:43 | decks.json has 13 decks | OK | `decks` list length 13 |
| CLAUDE.md:20 | CI runs on every push and PR, includes test_index_in_sync | OK | tests.yml `on: push, pull_request`; tests/test_index_in_sync.py tracked |
| CLAUDE.md:21 | changes via branch + draft PR, never straight to main | OK | log: PRs #6, #14, #15 merged 2026-11-12 from wave27/28 branches |
| README.md:76, CLAUDE.md:4 | exported by `export_lnmy_reader.py` in a private repo | UNVERIFIABLE | script not here; private repo not named in either doc |
| .claude/pm/PENDING-TASK.md | resume file | UNVERIFIABLE (empty) | file is 0 bytes |

### Missing documentation
- Which private repo is upstream and who runs the export (CLAUDE.md:3-4 says "a private working repo" only) - a fresh agent cannot find where to make a READINGS change upstream vs here.
- `build.py --apply` and `--select` modes (build.py:203-204: edit-mode patch, single hostable deck) are not in README.
- The occasion dates in config.json (8-12 September 2026) are past; no note on whether the reader is archived or reused.
- PM resume file is empty; evidence file .claude/pm/evidence/wave28-proof-2026-11-09.md is the only state record.

### KA rules
- Rule 1 (push): compliant. CLAUDE.md:21 branch + draft PR, main is live; consistent with "push the branch, main waits for KA".
- Rule 2 (timing): not compliant. Mechanical `tests-no-runtime`; CI step `python -m pytest tests/ -q` has no `--durations` or timing.
- Rule 3 (config): mostly compliant: config.json drives occasion, tabs, theme, output name. One fallback literal: build.py:99 `cfg.get("output", "yajna-reader.html")`; CDN URLs hardcoded in template.html:6-9. No notification pipeline (static page).

### Mechanical leads reviewed
- tests-no-runtime tests/test_index_in_sync.py -> confirmed.
- No other mechanical findings; the network-calls contradiction above was found by reading template.html.

## KA rule 1: pushing is mandatory (old "never push" rule retired)

No push-rule wording found in this repo's docs or PM files.

## Mechanical findings

| Kind | Count |
|---|---|
| Tests exist but none report run time (KA standard) | 1 |

### Tests exist but none report run time (KA standard)

- `tests/test_index_in_sync.py:0` `3 test files, no sign any of them report run time`: KA standard: every long-running test, harness or suite reports how long it took (guess)

## Proposed next steps (for KA to accept or decline)

1. Make the test runner print its total run time (e.g. pytest --durations=0 plus a wall-clock line).

The common docs standard and the cross-repo summary are on kaanchan/mooladhara, branch `claude-duet/inbox`, folder `claude-duet/proposals/` (see the epic).
