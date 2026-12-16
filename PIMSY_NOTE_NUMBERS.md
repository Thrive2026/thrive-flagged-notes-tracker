# Pimsy Note Numbers

How the Flagged Notes Tracker links a note written in the DAP tool to the official note in Pimsy.

Last updated: 12/16/26

## The short version

A coach writes a note in the DAP tool, then pastes it into Pimsy. Pimsy gives the note its own number. The tracker needs that number so reviewers can find the official note.

The number can get to the tracker in two ways:

| Way | How | How fast |
|---|---|---|
| Coach enters it | The coach types the Pimsy Note # in the DAP tool, either before writing or after pasting | Right away, then confirmed at the next upload |
| Hourly match | Supabase matches tool notes to the Pimsy Notes file uploaded in the Data & Staff Hub, by client #, date and coach | Only as current as the last upload |

Some coaches also type the Pimsy note # into the Client Number box. The hourly match handles that too.

Entering the number is optional for coaches. The hourly match still covers every note, but **only if someone uploads the Pimsy Notes file every weekday.**

## Daily task: upload the Pimsy Notes file

Owner: ______________ Backup: ______________

1. In Pimsy, export the Notes report.
2. Open the Data & Staff Hub and upload it in the Pimsy Notes section.
3. Wait for the 📊 Manager Scorecard line before clicking Confirm.

The hourly match picks up the new file within the hour.

### What happens if it's missed

The tracker shows a banner at the top of the page:

- **Gray text:** "Pimsy data current through Tue 12/15". Everything is fine.
- **Yellow banner:** the data is 2 or 3 business days old.
- **Red banner:** the data is 4 or more business days old.

Weekends don't count, so Monday morning data from Friday is still "current." Change the cutoffs in `index.html`: `PIMSY_STALE_WARN_DAYS` and `PIMSY_STALE_BAD_DAYS`.

While the data is stale:
- Notes written since the last upload show "Pimsy note # pending" unless the coach entered the number.
- The "Not in Pimsy yet" list falls behind.

## What coaches see in the DAP tool

1. **Pimsy Note # (optional)**, next to Session Date. For coaches who start the note in Pimsy first.
2. **"This note is for" box** above the generated note. It shows the client #, the Pimsy Note # and the session date, so the coach can check that the right chart is open in Pimsy before pasting. It is never copied into the note.
3. **Pimsy Note # box under the note, with a Save button.** For coaches who paste first and get the number after.

Rules:
- Pimsy note numbers look like `B-C-38525-684256`. Letters, numbers and dashes are allowed. "Note # b-c-38525-684256" is cleaned up to `B-C-38525-684256`. Spaces are removed.
- The tool refuses the client number by mistake.
- A coach can only update their own notes from the last 14 days.
- The Pimsy Note # is never sent to the AI.

## Where things live

| What | Where |
|---|---|
| DAP tool | `Thrive-Tools` repo, `dap-note.html` |
| Flagged Notes Tracker (banner, note numbers) | `thrive-flagged-notes-tracker` repo, `index.html` |
| Shared save code | `thrive-hub` repo, `shared/note-core.js` (no change needed) |
| Pimsy Notes upload | `thrive-data-hub` repo, Data & Staff Hub |
| Hourly match | Supabase function `sync_pimsy_note_numbers()` |
| Setup SQL | `Pimsy Note Numbers Setup.sql` (this repo, `sql/` folder) |

## When two Pimsy notes look the same

Sometimes a coach has two Pimsy notes for the same client on the same day. The hourly match then breaks the tie with what the DAP tool saved (added 12/16/26):

- **Telehealth vs. in person:** the session type vs. "GT" or "TeleHealth" in the Pimsy billing code
- **MH vs. SUD:** the service focus vs. "(MH)" or "(SUD)" in the billing code
- **BH Linkage G9009 referrals:** the referral type in the note (food, clothing, housing...) vs. the billing code

These matches are labeled `tiebreak`. If it's still a tie (for example, two `(H0038) Community Peer Support (SUD)` notes the same day), the match skips it. Only the coach's Pimsy Note # can settle those.

To see who has the most skipped notes, run `Unclear Pimsy Matches by Coach.sql` (in the `sql` folder). To undo every tie-break match:

```sql
update public.dap_note_analytics set pimsy_note_number = null, pimsy_released_at = null,
       pimsy_match_kind = null where pimsy_match_kind = 'tiebreak';
```

## How the hourly match treats a coach-entered number

`sync_pimsy_note_numbers()` runs every hour. For a note with a coach-entered number:

1. **The number is in the upload, within 3 days of the session date:** it's confirmed. The note gets Pimsy's exact number and release date, marked `typed`, and later passes never change it.
2. **The upload covers that date but the number isn't in it:** probably a typo. If the usual client/date/coach match finds a note, that number replaces it, and the note shows in `pimsy_note_number_check`. The run summary counts these as `entered_numbers_not_found`.
3. **The upload doesn't reach that date yet:** nothing changes until a newer upload arrives.

The coach's original entry is always kept in `pimsy_number_entered`. If a later upload contains it, step 1 puts it back.

## Supabase objects

All created by `Pimsy Note Numbers Setup.sql`. It's safe to run more than once.

| Object | Type | Purpose |
|---|---|---|
| `dap_note_analytics.pimsy_number_entered` | column | The number the coach typed, kept apart from the matched number |
| `dap_note_analytics.pimsy_number_entered_at` | column | When the coach entered it |
| `set_entered_pimsy_note_number(p_note_uid, p_email, p_number)` | function | Saves a coach-entered number. Returns how many rows it updated (0 = not found). Callable from the DAP tool. |
| `pimsy_note_number_check` | view | Notes where the coach's number and the matched number disagree. Not readable with the public key. |
| `pimsy_data_freshness()` | function | Newest Pimsy release date, for the tracker banner. Dates and counts only. Signed-in users only. |
| `sync_pimsy_note_numbers()` | function | The hourly match. Updated 12/16/26 to confirm coach-entered numbers (step 2b, `entered_numbers_not_found`) and break ties (steps 3-4, `decided_by_tiebreak`). |

Useful checks:

```sql
-- How current is the Pimsy data?
select public.pimsy_data_freshness();

-- Coach-entered numbers that disagree with Pimsy
select * from public.pimsy_note_number_check;

-- Run the hourly match by hand (the summary includes entered_numbers_not_found)
select public.sync_pimsy_note_numbers();

-- See the current hourly match code
select pg_get_functiondef('public.sync_pimsy_note_numbers'::regproc);
```

## Troubleshooting

**The banner says the data is old, but someone uploaded today.**
Run `select public.sync_pimsy_note_numbers();` and refresh the tracker. If it's still old, check that the upload saved (the 📊 Manager Scorecard line appeared before Confirm).

**A coach clicked Save and got "Could not find this note to update."**
The note didn't save with its ID, the coach's email doesn't match, or the note is older than 14 days. The hourly match will still look for it.

**A note shows the wrong Pimsy number.**
Check `pimsy_note_number_check`. If the coach's number was a typo, the number on file is usually right. If the number on file is wrong, have the coach save the right one (within 14 days), or fix `pimsy_number_entered` in the table and run the hourly match.

**A coach's number says "should look like B-C-38525-684256".**
The box needs at least three digits and only letters, numbers and dashes. Copy the number straight from Pimsy.

## Open items

- [x] Hourly match updated to confirm coach-entered numbers (12/16/26).
- [ ] Ask Pimsy about an API or a scheduled nightly export, so the daily upload can be automatic.
- [ ] Name an owner and a backup for the daily upload (above).
