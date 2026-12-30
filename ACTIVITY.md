# Open-source activity · English master record

| Date (KST) | Project | Contribution | Validation |
|---|---|---|---|
| 2026-12-23 | [release-scope](https://github.com/lsszz2100/release-scope) | Initial public CLI release; English, Korean, Japanese and Chinese documentation | 6 tests passed; 14 staged files checked; public main verified |

The initial version is available as [v0.1.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.1.0). The README was improved with a workflow diagram and a JSON example. GitHub discovery topics were added. Product Hunt and Reddit drafts are prepared; no external launch has been submitted.

- 2026-12-23 · [AutoLog](https://github.com/lsszz2100/autolog/commit/d4156b6bfc8cdab033d3784c9cd0cb110cda681b) — Fixed recognition and renumbering of `3) 준비물`. Five Python tests passed. Windows UI untested.

- 2026-12-23 · [release-scope v0.2.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.0) — Added personal data checks (ID numbers, cards, mobile numbers, home folder paths) and pipx installation. Twelve unit tests passed.

- 2026-12-23 · [release-scope v0.2.1](https://github.com/lsszz2100/release-scope/releases/tag/v0.2.1) — Fixed a crash on full-width digits and missed numbers next to CJK text. Fifteen unit tests passed.

- 2026-12-23 · [skilltrigger v0.1.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.1.0) — Trigger-rate evaluation harness for Agent Skills: labelled queries run through Claude Code, Skill tool-call detection, PASS/FAIL per query, zero dependencies. 38 tests passed; CI green on Python 3.9–3.13; the bundled weekly-report example passed 12/12 in the offline demo run. Updated the profile showcase (lsszz2100/lsszz2100) with the December releases and current star counts.

- 2026-12-24 · [Release Scope ](https://github.com/lsszz2100/release-scope/commit/b80077009f05b979005c261055d61a83d5b41d22) · Fixed credential line numbers after blank lines. 16 tests passed (LF, CRLF).

- 2026-12-24 · [release-scope](https://github.com/lsszz2100/release-scope/commit/c82e3bb1b594b15ca6f6746f8fb19dc871e3e952) — Random-input tests found a missed card number after a phone number; fixed, along with slow scans of very long lines. 20 tests passed.

- 2026-12-24 · [skillweight v0.1.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.1.0) — Context-weight checker for Agent Skills: validates SKILL.md frontmatter against the Agent Skills specification, estimates startup metadata and body tokens against a budget, flags overlapping descriptions (Jaccard on word sets) and missing references. Zero dependencies, 73 tests passed, three example skills. Documentation in English, Korean, Japanese and Chinese. GitHub topics added; launch drafts prepared for Product Hunt, Reddit and Hacker News (not posted).

- 2026-12-24 · [VibeHacking](https://github.com/lsszz2100/VibeHacking/commit/077d9daf0def1836ad5ddf6600933c7ec5859837) — Fixed 630 wargame challenges that showed "undefined" as their category, and added direct play links to the READMEs. Verified in a headless browser.

- 2026-12-25 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/cd624aa2034c4ef8b7eced8f05bc6530d39c3050) — Count newlines between credential matches within each rule. All 21 tests passed.

- 2026-12-25 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/583daf55605d3be212ba1b995e4b1942f6e2f6f6) — Added a gold-set evaluation harness (nunchi.evaluate, also python -m nunchi.run eval) with 21 hand-labelled rows, eight new tests (36 total), CI on Python 3.11–3.13, a CI badge, and README.ja.md and README.zh.md. Shipped records score decisions 21/21, eligibility 7/8 (one reviewer disagreement on ev-007), blocking gate 12/12, zero-call silences 12/12 and citations 16/16.

- 2026-12-26 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/5e35c14628011795d2634c36352ae6c2b998de1d) — Detect quoted credential assignments after shell `export`. All 22 tests passed.

- 2026-12-26 · [kshorts-studio](https://github.com/lsszz2100/kshorts-studio/commit/b6ed4b4c1447fd9e19ee19cf004b6d71e10b4a57) — Project library: filters for scheduled and published shorts, a length filter (under 30 s, 30–60 s, 60 s+), per-status counts with total runtime, and CSV export of the visible list (UTF-8, spreadsheet formula guard). 36 new checks (462 total, all passing). Added GitHub Actions CI ([ci.yml](https://github.com/lsszz2100/kshorts-studio/commit/9eb9d52b5a0b9172cb1ecfa6b611a20c682be746)) on Node 20 and 22 (install, build, type check, feature suite) — both jobs green — a CI badge, and full Japanese and Chinese READMEs.

- 2026-12-27 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/a4fdd4b4c8e4b1662033976c3719a1d36abcc260) — Fixed missed first-line credentials in UTF-8 files with a BOM. All 23 tests passed.

- 2026-12-27 · [skillweight v0.2.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.2.0) ([commit](https://github.com/lsszz2100/skillweight/commit/5a77fefcc6bc87f1427f549cf3521de60fb25e4a)) — Baseline snapshots and a growth gate: `--save-baseline FILE` records a scan, `--baseline FILE` adds a `Baseline` block (token totals before → after, skills added/removed, per-skill changes, new and resolved findings; a `baseline` object in `--json`), and `--max-growth N` exits 1 when startup metadata grows by more than N tokens. Missing or foreign baselines exit 2. 23 new tests (96 total) pass on Python 3.9–3.13; README and Korean, Japanese, Chinese docs updated.

- 2026-12-27 · [grok-builders-kit v0.4.0](https://github.com/lsszz2100/grok-builders-kit) ([commit](https://github.com/lsszz2100/grok-builders-kit/commit/9427cc34a8eee2773cb32ce74b45867643de9a61)) — Image understanding: `grok-kit ask --image PATH|URL --image-detail low|high|auto` and `Grok.ask(images=...)`, with local files sent as base64 data URLs (JPEG/PNG/WebP/ICO, 25 MiB limit) ahead of the `input_text` prompt; the MCP tool `grok_ask` accepts the same arguments. Default base URL moved to `https://api.grok.com/v1` (the Grok API host since 2026-12-17; `api.x.ai` still accepted via `--base-url`), and `GROK_API_KEY` is read when `XAI_API_KEY` is unset. 30 new tests (145 total) and ruff pass; CI green on Python 3.9–3.13; README in four languages, architecture notes and `examples/07_vision.py` updated.

- 2026-12-28 · [nunchi-agent](https://github.com/lsszz2100/nunchi-agent/commit/72a58a65bdaac3adbe418c4ce11fd85b64cb69c7) — Deadline calendar export: `GET /export.ics` follows the dashboard's decision, search, due and sort filters and writes one all-day iCalendar event per upcoming deadline — silent runs and past deadlines skipped, detected extensions honoured, a reminder one day before; a single run exports from `/d/<run_key>/calendar.ics`. Escaping and 75-octet folding per RFC 5545. 10 new tests (67 total); CI green on Python 3.11–3.13; README in four languages updated.

- 2026-12-28 · [skilltrigger v0.3.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.3.0) ([commit](https://github.com/lsszz2100/skilltrigger/commit/196b9ddbef1241b8428ad42852be9a13927f3b30)) — `--jobs N` runs up to N queries in parallel against a real agent while the report keeps query-file order (demo agent unchanged, JSON records `jobs`, table header shows `Jobs: N`). 7 new tests (59 total), including a barrier test proving queries overlap; CI green on Python 3.9–3.13; README and docs in four languages, CHANGELOG and ACTIVITY updated.

- 2026-12-28 · [Release Scope](https://github.com/lsszz2100/release-scope/commit/435afd6e868a6da6ec395d104cd4de55c8eff9bf) — Fixed missed credentials and wrong line numbers with mixed CR, CRLF and LF. All 24 tests passed.

- 2026-12-29 · [Skillweight v0.3.0](https://github.com/lsszz2100/skillweight/releases/tag/v0.3.0) ([commit](https://github.com/lsszz2100/skillweight/commit/6d45f0e59a615ad3579059967102c5b25b730a2d)) — Reference weight for the text files a skill reads on demand (`Refs` column, `reference_tokens` in JSON), `W055` duplicate-body and `W056` unreferenced-file warnings, and `--ignore GLOB` to skip skills. 108 tests, CI on Python 3.9–3.13.

- 2026-12-29 · [Release Scope v0.3.0](https://github.com/lsszz2100/release-scope/releases/tag/v0.3.0) ([commit](https://github.com/lsszz2100/release-scope/commit/c9d4f2fd7d74bb58b6de03dda27c670826c64a65)) — `--range A..B` inspects a commit range or pull request from the end commit's tree, `--all` inspects every file tracked in HEAD, `--install-hook` / `--uninstall-hook` manage a pre-commit hook, and staged checks from a subdirectory use repository-relative paths. 34 tests.
- 2026-12-30 · [skilltrigger v0.4.0](https://github.com/lsszz2100/skilltrigger/releases/tag/v0.4.0) ([commit](https://github.com/lsszz2100/skilltrigger/commit/652b4f26177750902eea6b59726327ccc6637cb3)) — CI outputs: `--md FILE` writes a GitHub-flavored Markdown report (summary, per-query table, misses and unwanted triggers, and the baseline delta with `--compare`; `-` prints it to stdout instead of the table) and `--badge FILE` writes a shields.io endpoint JSON badge with five color bands. 12 new tests (71 total); CI green on Python 3.9–3.13; README, docs in four languages, CHANGELOG and ACTIVITY updated.

- 2026-12-30 · [research-brief-kit v0.2.0](https://github.com/lsszz2100/research-brief-kit/releases/tag/v0.2.0) ([commit](https://github.com/lsszz2100/research-brief-kit/commit/46d753a34383f21a2c0b146a2c9f8a98b99c286f)) — Source filters run before extraction: `--max-per-domain N` keeps at most N sources per host, `--exclude-domain LIST` drops domains with their subdomains and kept sources are renumbered from [1]; `--diff PREV.json` compares with a previous manifest, adds a changed-since-previous-brief section (new and gone sources) and a `diff` object to the manifest. 19 new tests (38 total); CI green on Python 3.11–3.12; README in four languages updated.
