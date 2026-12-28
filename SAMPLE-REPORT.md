# Sample Bot Tune-Up v2.3 Report (Synthetic Example)

Every bot name, folder path, routine name, and count below is a synthetic example showing how the **Short-First** chat reply, the one-tap choice buttons, and the on-demand technical report look in practice.

---

## 1. Default Short-First Chat Reply (Phone-Friendly, about 140–165 words, hard cap <=180 words)

**2 things worth fixing soon — nothing broken or urgent.**
Checked this bot and shared folders (some routine text stays private from here).

**Already in good shape:**
- Disk space is healthy, and your last backup check passed.
- All connected apps are signed in with clean tool descriptions.
- Active routines succeeded on schedule, and secret files stayed closed.

**Top potential places for improvement:**
1. **Back up two saved notes (`repair-backup`)** — Two important saved files are missing from your backup folder. Saying yes copies them over and checks their fingerprints.
2. **Slow down a frequent inbox check (`lighten-inbox-poll`)** — One routine checks your inbox every 2 minutes. Saying yes switches it to every 30 minutes to save credits.

*Plus 3 optional housekeeping items you can skip for now, including `set-monthly-checkup`.*

Nothing changes unless you say yes.

### One-Tap Choice Buttons (`SendQuestion`)

- `[ Walk through #1 first ]`
- `[ See the rest of the list ]`
- `[ Open the full technical report ]`
- `[ Hold — keep everything as-is ]`

*(Typed replies also work: `yes <short name>`, `details`, `details <short name>`, `short`, or `hold`.)*

---

## 2. On-Demand Technical Report Page Preview (`details`)

Opened only when you tap **Open the full technical report** or reply `details`. On repeat runs, the Page opens with a short **What changed since last run** callout at the top. When 2 or more earlier runs are on record, the callout adds a **3-run trend** line, oldest first. Figures taken from earlier runs carry a tag saying they were not re-checked today.

> **What changed since last run:** 1 expired reminder cleaned up · 0 new routines added · weekly usage 28.0% → 26.4%.
> **3-run trend:** disk used 61% (from 2026-11-01 09:00 PT run; not re-checked today) → 60% (from 2026-12-01 09:00 PT run; not re-checked today) → 58% · usage 29.1% (from 2026-11-01 09:00 PT run; not re-checked today) → 28.0% (from 2026-12-01 09:00 PT run; not re-checked today) → 26.4% · open items 5 (from 2026-11-01 09:00 PT run; not re-checked today) → 4 (from 2026-12-01 09:00 PT run; not re-checked today) → 3.

| Rank | Short name | Impact | Owner | What was found | Optional next step |
|---|---|---|---|---|---|
| 1 | `repair-backup` | High | `MainBot` | 2 irreplaceable saved files (`/workspace/notes/q4-budget.md`, `/workspace/notes/travel-plan.md`) not in matching folder `/backup/notes/` (Bucket 1; 14 KB + 8 KB; verified via `os.path.lexists`). | Copy both files to `/backup/notes/` and verify SHA-256. Undo: remove both newly copied mirror files. |
| 2 | `lighten-inbox-poll` | Medium | `MainBot` | Live routine `Inbox Watch` (`rt-104`) polls every 2 minutes (`*/2 * * * *`). | Change schedule to `*/30 * * * *`. Undo: restore `*/2 * * * *`. |
| 3 | `trim-paused-reminders` | Low (optional) | `MainBot` | 2 paused one-off reminders (`Dentist Reminder`, `Renew Pass`) finished in November. | Export backup JSON to `/workspace/backups/routines-2026-12-26.json`, then remove both. Undo: recreate from backup JSON. |
| 4 | `review-shared-folder` | Low (optional) | `owner unclear (shared)` | `/workspace/shared-scratch/` (120 MB, Bucket 4 scratch/cache). Excluded from backup-gap totals. | List contents read-only; change nothing without an explicit yes plus this short name. |
| 5 | `set-monthly-checkup` | Low (optional) | `Bot Tune-Up` | No recurring 1st-of-the-month read-only checkup routine is configured. | Create a read-only monthly tune-up routine on the 1st of each month. Undo: delete the routine. |
