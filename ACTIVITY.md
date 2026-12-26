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
