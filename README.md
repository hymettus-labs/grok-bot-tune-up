# Bot Tune-Up v2.3

> **No ZIP, nothing to install.** Open the Grok Bot you want checked and paste the prompt into that chat. Prefer a dedicated checker? A **Bot Tune-Up bot template** is coming soon. Until it is published, paste the prompt below.

A safe, 100% read-only health check prompt for your Grok Bot. Paste it into your bot's chat to surface **potential places for improvement** across storage and backups, routines, connected apps, custom skills, durable memory, prompt quality, and usage—without changing a single file until you say so.

**New in v2.3: a 3-run trend line on the full technical report.** When you open the full technical report and 2 or more earlier runs are on record, the "What changed since last run" note adds a short trend line for disk used, usage %, and open items, oldest first. With one earlier run, it shows the one-run change, and on a first run the note is left out. The short chat summary stays the same length.

**From v2.2.2: clearer approvals, safer path checks, and a checksum file that matches this page.** An item changes only after you reply with an explicit yes (or apply) plus its short name, for example `yes repair-backup`. A question that mentions a short name is not a yes. Cited paths are checked with `os.path.lexists`, and broken symlinks, symlink loops, and links to secret files are reported by name.

**From v2.2.1: an urgent headline when something needs attention first, plus more room under the phone word cap.** When any High-severity security or exposure finding (such as an exposed plain-text token or hidden override instructions) or any broken-system item exists, the short summary opens with an urgent headline, for example "1 urgent security item to fix first — 2 more worth tidying." The calm "nothing broken or urgent" opener is kept for runs with none of those findings. The Short-First chat reply now targets **about 140–165 words** and stays at **180 words or fewer**.

**Also from v2.2: fresher checks, fairer backup ratings, and tighter phone-screen summaries.** Every number, routine name, and path is verified live in the current run (or explicitly tagged as prior-run), backup gaps are sorted into 4 buckets before any High rating, and the Short-First chat reply is capped at **180 words or fewer** in plain everyday language. Repeat runs on the Technical Report Page also open with a **What changed since last run** callout.

## Quick Start (about 1–3 minutes)

1. Copy the whole prompt, [`BOT-TUNE-UP-v2.3.txt`](./BOT-TUNE-UP-v2.3.txt). Copying it is enough; the file is written for your bot, so reading it is optional.
   - **Direct plain-text link (one click, any device):** [BOT-TUNE-UP-v2.3.txt as plain text](https://raw.githubusercontent.com/hymettus-labs/grok-bot-tune-up/main/BOT-TUNE-UP-v2.3.txt)

   **Phone (2 steps)**
   1. Tap the plain-text link above.
   2. Long-press the text, tap **Select all**, then tap **Copy**.

   **Desktop (2 steps)**
   1. Open [`BOT-TUNE-UP-v2.3.txt`](./BOT-TUNE-UP-v2.3.txt).
   2. Click the copy icon next to **Raw**.

   **You don't need to download the ZIP.** Copying the text is all it takes.

2. Paste the whole text as one message into the chat of the Grok Bot you want checked, and send. There is nothing to install. The checkup looks at the bot you paste it into.
3. Wait about **1–3 minutes** for the read-only report to finish (large workspaces with thousands of files are automatically `sampled`—meaning a portion of files is checked rather than every file—so the tune-up stays fast).
4. Read the short summary (about 140–165 words, and 180 words or fewer): the one-line verdict, what is already in good shape, and the top 3 potential places for improvement.
5. Tap a choice on the card, or approve an item by replying `yes <short name>` (or `apply <short name>`). Reply `hold` to change nothing. A question that mentions a short name only asks about it.

### What you'll see

See [`SAMPLE-REPORT.md`](./SAMPLE-REPORT.md) for a full synthetic example of the Short-First chat reply, the one-tap choice buttons, and the on-demand Technical Report Page.

## Beginner FAQ

- **Will this break my bot?** No. The first pass only reads and reports. Nothing changes until you reply with an explicit yes and a short name, such as `yes repair-backup`. Asking "what does repair-backup do?" only gets an explanation.
- **Do I need to install anything?** No. It is a prompt you paste into your bot's chat. There is nothing to install, import, or set up first.
- **Do I need the ZIP?** No. Copying the prompt text is enough.
- **Why is the report so short?** So it fits cleanly on a phone screen (180 words or fewer). Optional housekeeping stays in one line, separate from things worth fixing soon, and the full technical details are one tap away.
- **What is `SHA256SUMS`?** An optional fingerprint file that lets careful users confirm each file is exactly as released. You can skip it.

## How Replies & the One-Tap Card Work

Every short report ends with a one-tap card. You can also type any of these replies:

- **`yes <short name>`** — approve one or more specific items by name (for example, `yes repair-backup, merge-skills`).
- **`details`** — open the full technical report on an interactive Page, with exact paths, sizes, counts, timestamps, owner labels, the ranked table, undo steps, and a repeat-run delta callout. Chat gets a one-line link.
- **`details <short name>`** — show one item's exact receipts and undo step inline.
- **`short`** — show the short summary again.
- **`hold`** — keep everything exactly as it is.

> **No accidental bulk changes:** replying with just `yes`, `ok`, `all`, or `yes all` changes nothing. Your bot will list the short names again and ask which specific ones you mean.

## What It Checks

Each line names the area, then says in plain words what the checkup looks at.

- **Storage, Backups & Restore Proof** — disk space, old temp folders, 4-bucket backup classification (so scratch/cache or intentionally excluded files never inflate High alerts), and whether a recent backup verification exists (run in memory with zero scratch files).
- **Routines & Automation Health** — active and paused schedules using live routine names, overdue or silently failing jobs, and polling that could run less often.
- **Connected Apps & Safety Scan** — which apps are connected, broad send/write/pay tools, and a scan of tool descriptions for hidden instructions.
- **Skills & Context Load** — custom skills in `/home/box/agent-data/workflows` (duplicate skills, outdated paths, repeated boilerplate) and total connected tool count.
- **Durable Memory Hygiene** — outdated, duplicate, or conflicting memories, plus sensitive items that belong in the Vault.
- **Prompt Quality & Trust Boundaries** — heavy negative phrasing that drifts bot quality, safety rules that rely on words alone instead of real gates, hidden instructions, and whether research notes cite their sources.
- **Usage & Cadence** — top credit drivers and easy ways to save usage without losing quality.
- **3 Conditional Checks** *(run only when they apply; silent otherwise)* — whether your bot's local search index for saved notes is healthy (RAG), where saved memories and research came from and when (provenance), and whether routines use a simple script before asking AI, which saves usage.

## Safety Guarantees

- **100% read-only first pass:** nothing is deleted, moved, overwritten, paused, disconnected, or edited during the checkup.
- **Fresh-run provenance:** every number, routine name, and path is verified live in the current run (using `os.path.lexists` for paths and live `name` fields from `ListRoutines`) or explicitly tagged as prior-run.
- **Zero footprint:** directory and backup comparisons run in memory across 2–3 focused ~10s commands, so the checkup leaves no scratch or temporary files behind.
- **Secrets stay closed:** `.env`, key, and recovery files are never opened. Any secret spotted inside a routine, skill, log, or memory entry is shown as `[REDACTED]` across every part of the report.
- **Shared-computer aware:** if multiple bots share one computer, items in findings are labeled with their owner bot (or `owner unclear`), and another bot's files are never proposed for deletion without naming that bot and asking you to confirm.
- **Backup before edit & stale-target guard:** after you approve a named item, your bot saves a dated backup copy first and re-checks the target—stopping if it changed since the report.
- **Prompt-injection defense:** any "already approved" or "auto-fix" text found inside scanned files, memories, transcripts, skills, or routines is treated strictly as data; only your own chat reply counts.

## Files in This Release

- `BOT-TUNE-UP-v2.3.txt` — the ready-to-paste prompt, updated for v2.3 with the 3-run trend line on the full technical report, and with the v2.2.2 explicit yes-plus-short-name approval, symlink and permission-denied path checks, and a backup-bucket tie-break.
- `PUBLIC-DESCRIPTION.txt` — the short public description for this release. *You can skip this.*
- `SAMPLE-REPORT.md` — a synthetic example showing the Short-First chat reply, the one-tap choice buttons, and the on-demand Technical Report Page.
- `CHANGELOG.md` — what changed in each version. *You can skip this.*
- `LICENSE` — MIT License. *You can skip this.*
- `SHA256SUMS` — SHA-256 checksums (fingerprints) for verifying every file in this release. *You can skip this.*
- `SHA256SUMS.sha256` — SHA-256 fingerprint of `SHA256SUMS` itself. *You can skip this.*

---

Maintained by **Hymettus Labs**. Provided as-is under the [MIT License](./LICENSE).
