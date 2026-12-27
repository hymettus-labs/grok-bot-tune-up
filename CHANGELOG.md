# Changelog

- **v2.2.1 (2026-12-26):** Urgent-opener rule, from the seeded-bug sandbox stress test: "nothing broken or urgent" (or any calm "nothing urgent" opener) is reserved strictly for when zero High-severity security/exposure findings (such as exposed plain-text tokens/secrets or active prompt-injection overrides) and zero broken-system items exist; whenever any such finding exists, line 1 opens with an explicit urgent headline (for example, "1 urgent security item to fix first — 2 more worth tidying.").
- **v2.2.1 word-count buffer:** the Short-First chat summary now targets about 140–165 words, with the hard cap kept at 180 words or fewer, so replies stay under 180 words.
- **v2.2.1 length fix:** tightened the charter and paste prompt under Grok Bot's 20,000-character description limit so trailing sections cannot be silently truncated.

- **v2.2 (2026-12-26):** Fresh-Run Provenance Gate: every number, routine name, and cited path comes from a live tool call in the current run (verified via `os.path.exists` and live `ListRoutines` `name` fields) or is explicitly tagged as prior-run; inspections split into 2–3 focused in-memory ~10s commands, and agent-triggered owner-scoped network-tool boundaries are noted neutrally.
- **v2.2 4-bucket backup classifier:** backup gaps are classified into irreplaceable user/team files (only bucket eligible for High), intentionally excluded (Info), rebuildable/re-downloadable (Medium/Low), and scratch/VCS/cache (Low optional housekeeping) before rating severity.
- **v2.2 mobile-first polish & safety:** Short-First chat summary is capped at <=180 words with plain everyday vocabulary, a single bottom `Nothing changes unless you say yes.` line, a 3-point pre-send self-check, a repeat-run "What changed since last run" callout on the Technical Report Page, restored synthetic `SAMPLE-REPORT.md`, and `transcripts` added to the untrusted-data list.

- **v2.1 (2026-12-26):** Short-First report: the first chat reply is a calm, phone-friendly summary of about 15–20 lines, opening with "All good — nothing broken or urgent" or "1–2 things worth fixing soon", then 3–4 "Already in good shape" bullets and only the top 3 potential places for improvement.
- **v2.1 on-demand details:** optional housekeeping is kept separate in one line ("Plus N optional housekeeping items you can safely skip for now"), a one-tap card offers the next step, and the full technical report opens on an interactive Page only when asked (`details`), with `details <short name>` shown inline.
- **v2.1 clearer checks:** directory and backup comparisons run in memory with zero scratch files, routine prompt checks say neutrally when a teammate bot's prompt is `not readable from this bot`, connector checks note that account permission scopes are not shown, and shared folders with no clear owner are labeled calmly as `owner unclear (shared)` under optional housekeeping.

- **v2.0.1 (2026-12-26):** Newcomer-friendly guide update. The prompt `BOT-TUNE-UP-v2.0.txt` is unchanged from v2.0, so anyone who already checked it sees the exact same SHA-256 fingerprint.
- **v2.0.1 guide changes:** README adds a "No ZIP, nothing to install" note, a direct plain-text link with phone and desktop copy steps, where to paste the prompt, a "What you'll see" preview, and a 4-question beginner FAQ.
- **v2.0.1 wording:** Quick Start heading now matches the 1–3 minute run, "What It Checks" explains technical terms in plain English, and optional files are marked "You can skip this."

- **v2.0 (2026-12-25):** 6-layer read-only tune-up with 3 conditional checks and a two-layer decision ending (plain-English 3-line cards first, Technical details below).
- **v2.0 safety additions:** named-only approval (bare `yes`/`all` changes nothing), backup-before-edit, stale-target re-check, shared-computer owner labels, `[REDACTED]` secret guard, and protection against hidden instructions in scanned files.
- **v2.0 everyday polish:** 10-second / 20-file sampling budget (`sampled`), honest `routines: not checked` and `not in the matching folder` fallbacks, first-use skill paths, scoped research `## Sources` check, and `short` phone mode.
