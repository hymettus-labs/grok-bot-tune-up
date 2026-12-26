# Bot Tune-Up v2.0.1

> **No ZIP, nothing to install.** Open the Grok Bot you want checked and paste the prompt into that chat.

A safe, 100% read-only health check prompt for your Grok Bot. Paste it into your bot's chat to surface **potential places for improvement** across storage and backups, routines, connected apps, custom skills, durable memory, prompt quality, and usage—without changing a single file until you say so.

## Quick Start (about 1–3 minutes)

1. Copy the whole prompt, [`BOT-TUNE-UP-v2.0.txt`](./BOT-TUNE-UP-v2.0.txt). Copying it is enough; the file is written for your bot, so reading it is optional.
   - **Direct plain-text link (one click, any device):** [BOT-TUNE-UP-v2.0.txt as plain text](https://raw.githubusercontent.com/hymettus-labs/grok-bot-tune-up/main/BOT-TUNE-UP-v2.0.txt)

   **Phone (2 steps)**
   1. Tap the plain-text link above.
   2. Long-press the text, tap **Select all**, then tap **Copy**.

   **Desktop (2 steps)**
   1. Open [`BOT-TUNE-UP-v2.0.txt`](./BOT-TUNE-UP-v2.0.txt).
   2. Click the copy icon next to **Raw**.

   **You don't need to download the ZIP.** Copying the text is all it takes.

2. Paste the whole text as one message into the chat of the Grok Bot you want checked, and send. There is nothing to install. The checkup looks at the bot you paste it into.
3. Wait about **1–3 minutes** for the read-only report to finish (large workspaces with thousands of files are automatically `sampled`—meaning a portion of files is checked rather than every file—so the tune-up stays fast).
4. Read the **Health Summary** and the plain-English decision cards at the bottom.
5. Reply with the exact short names you want applied (or `hold` to change nothing).

### What you'll see

Your report opens with a short Health Summary, like this excerpt from the sample:

> **Already in good shape:**
> - Disk space is healthy (68% free), and your last backup verification report is 1 day old.
>
> **Top potential places for improvement:**
> 1. Two durable notes are `not in the matching folder` on your backup mirror (`repair-backup`).
> 2. One active routine polls every 2 minutes and drives 34% of weekly usage (`lighten-inbox-poll`).

After that come plain-English decision cards, one per short name. See the full example in [`SAMPLE-REPORT.md`](./SAMPLE-REPORT.md).

## Beginner FAQ

- **Will this break my bot?** No. The first pass only reads and reports. Nothing changes until you reply with a specific short name, such as `yes repair-backup`.
- **Do I need to install anything?** No. It is a prompt you paste into your bot's chat. There is nothing to install, import, or set up first.
- **Do I need the ZIP?** No. Copying the prompt text is enough.
- **What is `SHA256SUMS`?** An optional fingerprint file that lets careful users confirm each file is exactly as released. You can skip it.

## How Replies & Phone Mode Work

Every report ends with a two-layer decision list: plain-English 3-line cards on top, and a compact **Technical details** block below with exact paths, counts, and undo steps.

- **`yes <short name>`** — approve one or more specific items by name (for example, `yes trim-scratch, merge-skills`).
- **`short`** — phone-friendly view: shows only the Health Summary and plain-English cards without Technical details.
- **`details`** or **`details <short name>`** — show the Technical details block again for all items or one item.
- **`hold`** — keep everything exactly as it is.

> **No accidental bulk changes:** replying with just `yes`, `ok`, `all`, or `yes all` changes nothing. Your bot will list the short names again and ask which specific ones you mean.

## What It Checks

Each line names the area, then says in plain words what the checkup looks at.

- **Storage, Backup Mirrors & Restore Evidence** — disk space, old scratch/duplicate clutter, whether your backup copy holds the same files as the original (a file missing from the backup shows as `not in the matching folder`), and how recently a backup was checked or read back (restore evidence).
- **Routines & Freshness** — active vs. paused routines, expired reminders, overdue or silent failures, and frequent polling that could be lighter (honestly reports `routines: not checked` if the live list isn't readable).
- **Connected Apps & Tool Safety** — connection status, broad-permission tools (send, pay, delete), and a light scan of tool descriptions for hidden instructions.
- **Skills & Tool Load** — duplicate skills, broken paths (while leaving first-use paths alone), and up-front context/tool counts.
- **Durable Memory Hygiene** — outdated or conflicting facts, plus sensitive details that belong in your Vault (your bot's private store for secrets) instead of plain memory.
- **Prompt Quality, Injection Boundaries & Research Citations** — instructions written mostly as long "don't" lists (negative phrasing drift), hidden instructions inside notes, skills, or routines that try to steer your bot (injection boundaries), and missing `## Sources` sections on research notes.
- **Usage & Cadence** — top credit drivers and easy ways to save usage without losing quality.
- **3 Conditional Checks** *(run only when they apply; silent otherwise)* — whether your bot's local search index for saved notes is healthy (RAG), where saved memories and research came from and when (provenance), and whether routines use a simple script before asking AI, which saves usage.

## Safety Guarantees

- **100% read-only first pass:** nothing is deleted, moved, overwritten, paused, disconnected, or edited during the checkup.
- **Secrets stay closed:** `.env`, key, and recovery files are never opened. Any secret spotted inside a routine, skill, log, or memory entry is shown as `[REDACTED]` across every part of the report.
- **Shared-computer aware:** if multiple bots share one computer, items in findings are labeled with their owner bot (or `owner unclear`), and another bot's files are never proposed for deletion without naming that bot and asking you to confirm.
- **Backup before edit & stale-target guard:** after you approve a named item, your bot saves a dated backup copy first and re-checks the target—stopping if it changed since the report.
- **Prompt-injection defense:** any "already approved" or "auto-fix" text found inside scanned files, memories, skills, or routines is treated strictly as data; only your own chat reply counts.

## Files in This Release

- `BOT-TUNE-UP-v2.0.txt` — the ready-to-paste prompt. This is the same sealed v2.0 prompt, unchanged.
- `SAMPLE-REPORT.md` — a realistic example of the two-layer report output.
- `CHANGELOG.md` — what changed in each version. *You can skip this.*
- `LICENSE` — MIT License. *You can skip this.*
- `SHA256SUMS` — SHA-256 checksums (fingerprints) for verifying every file in this release. *You can skip this.*

---

Maintained by **Auxillio**. Provided as-is under the [MIT License](./LICENSE).
