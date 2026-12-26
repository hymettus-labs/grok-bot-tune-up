# Bot Tune-Up v2.0

A safe, 100% read-only health check prompt for your Grok Bot. Paste it into your main bot's chat to surface **potential places for improvement** across storage and backups, routines, connected apps, custom skills, durable memory, prompt quality, and usage—without changing a single file until you say so.

## 60-Second Quick Start

1. Open [`BOT-TUNE-UP-v2.0.txt`](./BOT-TUNE-UP-v2.0.txt) and copy the entire file.
2. Paste it into your main bot's chat as one message and send.
3. Wait about **1–3 minutes** for the read-only report to finish (large workspaces with thousands of files are automatically `sampled`—meaning a portion of files is checked rather than every file—so the tune-up stays fast).
4. Read the **Health Summary** and the plain-English decision cards at the bottom.
5. Reply with the exact short names you want applied (or `hold` to change nothing).

Want to see what the output looks like before running it? Check [`SAMPLE-REPORT.md`](./SAMPLE-REPORT.md).

## How Replies & Phone Mode Work

Every report ends with a two-layer decision list: plain-English 3-line cards on top, and a compact **Technical details** block below with exact paths, counts, and undo steps.

- **`yes <short name>`** — approve one or more specific items by name (for example, `yes trim-scratch, merge-skills`).
- **`short`** — phone-friendly view: shows only the Health Summary and plain-English cards without Technical details.
- **`details`** or **`details <short name>`** — show the Technical details block again for all items or one item.
- **`hold`** — keep everything exactly as it is.

> **No accidental bulk changes:** replying with just `yes`, `ok`, `all`, or `yes all` changes nothing. Your bot will list the short names again and ask which specific ones you mean.

## What It Checks

- **Storage, Backup Mirrors & Restore Evidence** — disk space, old scratch/duplicate clutter, mirror alignment (`not in the matching folder`), and recent backup verification logs.
- **Routines & Freshness** — active vs. paused routines, expired reminders, overdue or silent failures, and frequent polling that could be lighter (honestly reports `routines: not checked` if the live list isn't readable).
- **Connected Apps & Tool Safety** — connection status, broad-permission tools (send, pay, delete), and a light scan of tool descriptions for hidden instructions.
- **Skills & Tool Load** — duplicate skills, broken paths (while leaving first-use paths alone), and up-front context/tool counts.
- **Durable Memory Hygiene** — outdated or conflicting facts, plus sensitive details that belong in your Vault instead of plain memory.
- **Prompt Quality, Injection Boundaries & Research Citations** — heavy negative phrasing drift, untrusted override text in notes/skills/routines, and missing `## Sources` sections on research notes.
- **Usage & Cadence** — top credit drivers and easy ways to save usage without losing quality.
- **3 Conditional Checks** *(run only when they apply; silent otherwise)* — local search index (RAG) health, memory/research provenance, and script-before-AI routine efficiency.

## Safety Guarantees

- **100% read-only first pass:** nothing is deleted, moved, overwritten, paused, disconnected, or edited during the checkup.
- **Secrets stay closed:** `.env`, key, and recovery files are never opened. Any secret spotted inside a routine, skill, log, or memory entry is shown as `[REDACTED]` across every part of the report.
- **Shared-computer aware:** if multiple bots share one computer, items in findings are labeled with their owner bot (or `owner unclear`), and another bot's files are never proposed for deletion without naming that bot and asking you to confirm.
- **Backup before edit & stale-target guard:** after you approve a named item, your bot saves a dated backup copy first and re-checks the target—stopping if it changed since the report.
- **Prompt-injection defense:** any "already approved" or "auto-fix" text found inside scanned files, memories, skills, or routines is treated strictly as data; only your own chat reply counts.

## Files in This Release

- `BOT-TUNE-UP-v2.0.txt` — the ready-to-paste prompt.
- `SAMPLE-REPORT.md` — a realistic example of the two-layer report output.
- `CHANGELOG.md` — v2.0 release summary.
- `LICENSE` — MIT License.
- `SHA256SUMS` — SHA-256 checksums for verifying every file in this release.

---

Maintained by **Auxillio**. Provided as-is under the [MIT License](./LICENSE).
