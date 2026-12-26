# Sample Bot Tune-Up v2.0 Report

> This is a public-safe example showing what a finished Bot Tune-Up v2.0 report looks like when you paste `BOT-TUNE-UP-v2.0.txt` into your main bot's chat.

---

Report covers: **MainBot** (this bot). Shared computer detected (2 bots); owner labels are shown on items that appear in findings.

## Health Summary

**Already in good shape:**
- Disk space is healthy (68% free), and your last backup verification report is 1 day old.
- All 4 connected apps are signed in with clean tool descriptions (0 hidden instructions detected).
- Large backup folders were `sampled` (checked a portion of the files rather than every file) so the checkup finished in under 2 minutes.

**Top potential places for improvement:**
1. Two durable notes are `not in the matching folder` on your backup mirror (`repair-backup`).
2. One active routine polls every 2 minutes and drives 34% of weekly usage (`lighten-inbox-poll`).
3. Two paused one-off reminders from last month can be cleared out (`trim-paused-reminders`).
4. One old scratch folder belongs to a teammate bot and is flagged for review only (`review-helperbot-scratch`).

## Ranked Findings

| Rank | Short name | Impact | What was found | Optional next step |
|---:|---|---|---|---|
| 1 | `repair-backup` | High | 2 durable notes are not in the matching folder on the mirror | Copy both notes to the matching mirror folder |
| 2 | `lighten-inbox-poll` | Medium | Routine `inbox-watch` polls every 2 minutes | Switch to a 30-minute or event-driven trigger |
| 3 | `trim-paused-reminders` | Low | 2 paused reminders have not run in 45 days | Remove the 2 finished reminders |
| 4 | `review-helperbot-scratch` | Low | Old temp folder owned by `HelperBot` | Review with `HelperBot` before touching |

## Check Details (Summary)

- **1. Storage & Backup:** 142 GB free. `/workspace/notes` mirrored (20/20 sampled hashes matched); 2 files (`q4-budget.md`, `travel-plan.md`) are `not in the matching folder` on the backup mirror. Recorded verification log (`BACKUP-VERIFY-2026-12-24.md`) is 1 day old.
- **2. Routines:** 4 active, 2 paused. `inbox-watch` runs every 2 minutes; `dentist-reminder` and `renew-pass` have been paused for 45 days.
- **3. Connectors:** 4 connected (Calendar, Drive, Mail, GitHub); tool-description scan clean.
- **4. Skills & Load:** 6 custom skills; 1 path (`/workspace/exports`) is created on first use and treated as expected.
- **5. Memory:** 28 durable facts; 0 secrets or personal contact details exposed.
- **6. Prompt Quality & Citations:** Positive framing across custom skills; research notes include `## Sources`.
- **7. Usage:** 41% of weekly budget used; `inbox-watch` accounts for 34% of total runs.

Every item below is optional. Nothing was changed, deleted, or edited during this checkup.

---

## Top layer: decisions in plain English

**repair-backup**
- **What we found:** 2 of your saved notes are not in the matching folder on your backup mirror yet.
- **What gets better:** Keeps your backup up to date in case your computer resets.
- **What your yes does:** Copies those 2 notes into the matching backup folder and checks their sizes. Skipping leaves everything as it is.

**lighten-inbox-poll**
- **What we found:** Your `inbox-watch` routine checks every 2 minutes, using about a third of your weekly credits.
- **What gets better:** Cuts routine usage sharply while still catching new messages promptly.
- **What your yes does:** Changes `inbox-watch` from every 2 minutes to every 30 minutes. Skipping leaves everything as it is.

**trim-paused-reminders**
- **What we found:** 2 paused reminder routines from last month are already finished.
- **What gets better:** Keeps your schedule list clean so nothing runs by surprise later.
- **What your yes does:** Removes those 2 paused reminders after saving a dated copy of their settings. Skipping leaves everything as it is.

**review-helperbot-scratch**
- **What we found:** An old 120 MB temp folder belongs to `HelperBot`, not this bot.
- **What gets better:** Helps you decide whether `HelperBot` still needs that temp space.
- **What your yes does:** Shows the folder contents for `HelperBot` and changes nothing unless you explicitly confirm deleting `HelperBot`'s folder. Skipping leaves everything as it is.

## Technical details

- **`repair-backup`**: Source `/workspace/notes/q4-budget.md` (14 KB) and `/workspace/notes/travel-plan.md` (8 KB) not in matching mirror folder `/backup/notes/`. Action: `cp` both files and verify SHA-256. Undo: remove the two newly copied mirror files.
- **`lighten-inbox-poll`**: Routine `inbox-watch` (owner: `MainBot`), schedule `*/2 * * * *` -> `*/30 * * * *`. Undo: restore `*/2 * * * *`.
- **`trim-paused-reminders`**: Paused routines `dentist-reminder` (paused 2026-11-10) and `renew-pass` (paused 2026-11-08), owner `MainBot`. Action: export backup JSON to `/workspace/backups/routines-2026-12-25.json`, then delete both routines. Undo: recreate from backup JSON.
- **`review-helperbot-scratch`**: Path `/workspace/helperbot-tmp-2026-10/` (120 MB, owner: `HelperBot`). Read-only listing only unless you confirm by naming `HelperBot`.

---

Which short names would you like me to act on? Reply with `yes <short name>` (for example, `yes repair-backup, lighten-inbox-poll`), `short` for a phone-friendly view, `details` to see receipts again, or `hold` to keep everything as-is.

Would you also like me to set up a lightweight, read-only **1st-of-the-month checkup routine** so these areas stay healthy over time (with every change still waiting for your approval)?
