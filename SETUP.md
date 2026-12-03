# Thrive Flagged Notes Tracker

Single-file app (`index.html`) — oversight/compliance tool for managers and directors: shows flagged clinical notes for the staff each signed-in reviewer supervises (via the `roster` table's `manager_id`). Deployed as a static site on Render, auto-deploying from this repo's `main` branch.

## Deploy

1. New Render Static Site, connect this GitHub repo (`Thrive2026/thrive-flagged-notes-tracker`).
2. Build command: none. Publish directory: `/` (repo root — `index.html` is served directly).
3. No environment variables needed — the Supabase URL and anon key are embedded in the page, same as every other Thrive Tools hub.

## What this is

Split out of the `thrive-hub` repo (previously `tracker.html`) on 9/11/26. It doesn't share data with Data & Staff Hub — it reads its own relational `roster` table (provider_email → manager_id) plus the shared `dap_note_analytics` table — so it doesn't belong bundled with either that repo or Program Hub's board/funder-facing reporting tools. Its actual audience is any manager or director across any program, so it gets its own single deployment that every hub links out to.

## Calibration (11/12/26)

- Standard sign-in card (cream background, white card, italic "Thrive" mark, "Forgot your password or need access?" line), same as every hub.
- Account menu in the top bar ("Signed in as ▾", with Change password and Sign out), from `https://thrive-hub.onrender.com/shared/thrive-account-menu.js`. The old Sign Out button is gone, and signing out reloads the page so nothing stays on screen.
- Sign-in error messages are escaped before they're shown.
- Phones: the top bar shortens, and the scope line hides below 640px.
- Already up to standard before this pass: every request uses the signed-in Supabase client, nothing is kept in browser storage, and nothing loads before sign-in.
- **Still open:** the `grade-notes` Edge Function source (`edge/grade-notes/index.ts`) wasn't part of this review. Confirm it checks the caller against `reviewers` before grading (see Compliance checks below).

## Live URL

`https://thrive-flagged-notes-tracker.onrender.com`, confirmed live 9/11/26. These link here:
- the `thrive-hub` landing page
- Community, Hospital, Courts & Jail, Crisis Center and BH Linkage hubs
- Director Hub
- Clinical Director Hub (`HUB_LINKS.flaggedNotesTracker`)

If the URL ever changes, update every one of those.

## Flag definitions (changed 10/29/26, from Sarah Neff's feedback)

The Provider Scorecard is now the **Provider Coaching** scorecard (Leadership Dashboard → last 90 days). A "flag" means a documentation pattern worth a coaching conversation, not that a PRS reported something:

- **Documentation grade**: Needs Improvement / Non-Compliant from the UM rubric (Grade Next Batch).
- **Repetitive language**: 50%+ of 3-word phrases match another note for the same client within 90 days (whole note, or Assessment + Plan alone). Standard notes only.
- **Possible copy-paste**: the same match against a different client's note.
- **Safety concern not self-reported**: `ai_concern_flagged` without `concern_flagged`.

Self-reported concerns and ITP flags no longer count toward Flag Rate. They're shown in their own column.

All thresholds live in the `COACHING` and `SIM_*` constants in `index.html`, and the page's "How flags work" explainer is generated from them, so the two stay in sync.

**Manager column**: for `org_wide` reviewers this reads the full `roster` table plus `reviewers.id, name`. If RLS blocks either read, the column shows "No manager on roster" and nothing else breaks. Check that `org_wide` reviewers have SELECT on both tables.

**Rubric change**: new grades tag each issue with its standard (`[Goal Link] …`) so Coaching Focus can group them exactly. Older untagged grades are grouped by keyword, which is approximate.

## Triage workflow (changed 10/29/26)

This is a utilization management and oversight tool. Nobody reads every note. Every note gets scanned, and managers only work the notes that come back flagged.

1. **Scan.** The safety scan (`ai_concern_flagged`) runs when the note is submitted. When any reviewer opens the tracker, it grades the ungraded notes in their scope in the background against the UM rubric, newest first, up to 60 per visit (`AUTO_SCAN` in `index.html`). It also checks for repetitive or copied language.
2. **Two views.** **Team Notes** (the default) shows every note from the providers on the reviewer's roster, flagged or not, 100 at a time, filtered by flag type, provider and date window. Org-wide reviewers see every division. **Flagged Notes** shows only flagged notes, with the review queues: Needs Review (sorted by urgency: risk the coach didn't report → reported concern → copy-paste across clients → Non-Compliant → repetitive → Needs Improvement → ITP update), Sent Back to Coach, Director, Clinical Director, Utilization Review, and All Flagged.
3. **Prompt.** Each flagged card has a **What to review** box that says what to read and what the likely next step is.
4. **Act.** The options are Approve, **Send Back to Coach**, **Escalate to Director**, **Escalate to Clinical Director**, or **Refer to Utilization Review**. Each has its own queue tab and open count.

Send Back to Coach still writes `review_outcome = 'rejected'` so the other hubs keep working. Only the labels changed.

## Required SQL (run once in Supabase)

```sql
-- Utilization Review queue
alter table dap_note_analytics
  add column if not exists ur_referred boolean default false,
  add column if not exists ur_referred_by text,
  add column if not exists ur_referred_date timestamptz,
  add column if not exists ur_reason text,
  add column if not exists ur_resolved boolean default false,
  add column if not exists ur_resolved_by text,
  add column if not exists ur_resolved_date timestamptz,
  add column if not exists ur_outcome text;

-- Optional: route "Escalate to Director" to the director instead of the provider's manager
alter table roster add column if not exists director_id uuid references reviewers(id);
```

If you don't run the UR SQL, everything else still works. The Refer to Utilization Review button shows a "run the SQL in SETUP.md" message instead of failing silently. If `roster.director_id` is empty, Escalate to Director goes to the provider's manager, which is how it worked before.

## How grading runs (Edge Function `grade-notes`)

Grading happens in the Supabase Edge Function `grade-notes` (source: `edge/grade-notes/index.ts`). It holds the Anthropic API key and the UM rubric. It runs three ways:

1. **On a schedule (pg_cron):** does the bulk of the grading, whether or not anyone has the tracker open.
2. **Auto-scan:** when a reviewer opens the tracker, it grades up to 60 ungraded notes in that reviewer's scope, newest first (`AUTO_SCAN`). This catches up recent notes between scheduled runs.
3. **Manual backfill:** org-wide reviewers can click **Grade oldest 25 now**.

Once the scheduled job reliably keeps up, you can set `AUTO_SCAN.enabled = false` to cut API cost.

**Compliance checks (Privacy Officer, 42 CFR Part 2):**
- **The note text goes to Anthropic.** Confirm the API key in the function's secrets belongs to the BAA-covered Anthropic account, the same one the Thrive-Tools note generators use.
- **The function has to check who's calling it.** Supabase accepts the public anon key as a valid token, so `verify_jwt` on its own doesn't block outsiders. The function should look up the caller's session in `reviewers` before grading anything. Otherwise anyone with the page source can run up API cost.

## Who sees what (changed 10/29/26)

The `roster` table decides it. There's no extra setting.

| Reviewer | Rule | Sees |
|---|---|---|
| Manager | `roster.manager_id` = them | Their own team in **Team Notes** and **Flagged Notes**. |
| Director | `roster.director_id` = them | Every team under them in **All Team Notes** and **Flagged Notes**, with a Manager filter, plus an **Escalated to Me** tab: notes a manager escalated to them, open first, with a "Show handled" toggle. |
| Org-wide (`reviewers.role = 'org_wide'`) | Everything | Everything above. Escalated to Me also has **Clinical Director** and **Utilization Review** queues. |

"Escalated to Me" matches a note when `director_escalated_to` is the director's name (set when the note is escalated) **or** the roster lists them as the provider's director.

### Supabase setup for directors

```sql
alter table roster add column if not exists director_id uuid references reviewers(id);

-- Directors need to read their division's roster rows (managers already can read their own).
create policy "directors read their division roster" on roster
  for select using (director_id = auth.uid());
```

**Check this before telling directors it's live:** if `dap_note_analytics` has an RLS policy that only lets a reviewer read notes for providers where they're the *manager*, directors will see an empty page. That policy needs to allow `director_id = auth.uid()` too. I can't see your current policies from here.

### Loading the roster and access rules

Run `roster_import.sql` once in the Supabase SQL Editor. It's safe to re-run. It:
1. Lowercases every `provider_email` on notes and the roster, and adds a trigger that keeps new ones lowercase. Before this, the same person showed up under 2–4 spellings.
2. Adds `roster.director_id`.
3. Adds access rules *alongside* the existing ones, so nothing is taken away: reviewers can read each other's names, and directors can read and update their division's roster rows and notes.
4. Loads the supervision list: real manager plus director for 95 staff. The two Walkers are left out until we know who is `mwalker@` and who is `mmwalker@`.
5. Prints a check-up list: notes from people not on the roster, roster staff with no notes in 30 days, and old roster rows not on the supervision list.

Tested against a local Postgres copy of the schema, not your live database.



## Manager feedback pass (12/1/26)

### Why it flagged (on every card)
Each flagged card shows the sentences behind each flag, without opening the note:
- **Risk**: sentences with risk words. Sentences about the past ("years ago", "no longer", "history") get a *past / history* tag. If the safety scan flagged a note and there are no risk words, the card shows the setting words it may have reacted to (hospital, inpatient, ER). That tests Debra's "flagged as risk because it happened in a hospital" report.
- **Repetitive / copy-paste**: the sentences that also appear in the other note, with that note's number.
- **Documentation**: the words the grader quoted. Issues about something missing say so. Otherwise the closest sentence, labeled *best guess*.
- The same sentences are highlighted in the full note under **Review note**.
- Coach rows in the Review Queue now show the most common documentation themes and how many risk flags weren't self-reported.

This is keyword matching in the page, not a second AI read. It points the reviewer at the text, and the reviewer decides.

### Caseload Patterns
Each pattern card has **Show the notes behind this**: note #, date, coach, presentation, goal progress, stage, any concern, the risk sentences, and the full note text.

### Note numbers
Every card shows **Note #**. There's a **Note #** box next to search that finds one note in any tab, ignoring the other filters. The main search box matches note numbers too.
The number shown is `pimsy_note_number` when that column is filled. Until then, it's the tracker's own record id, which **won't match Pimsy's note number**.

### Not counted (Debra West's BH Linkage feedback)
Documentation issues that don't apply to a note stay visible on the card (struck through, with the reason) but no longer put a note in Needs Review or count on the Coaching scorecard. The rules are `NOT_COUNTED_RULES` in `index.html`, and the "How flags work" explainer lists them:
- Linkage notes: goal link / ITP / treatment plan issues (Linkage peers have no treatment plan).
- U1: "no progress from previous engagement" issues.
- U4–U9 and referral notes: every issue except Scope (they record an outcome, not a conversation).
- Scope, any program: referrals, resources and the Buckeye CM; explaining treatment or recovery options; stage of change with an observed example; "Peer presents as…"; recording what the peer shared about their own history (not when the issue mentions an assessment or screening).

Linkage = `note_type` isn't `standard`, or the program name contains "Linkage". The U-code comes from `linkage_code`, which the DAP note tool saves (U1–U9, or G for a resource referral, which counts as a referral note).

The rules match the grader's wording, so they're approximate. They're there to clear the backlog that's already graded. The real fix is the rubric (below).

**Needs Brandon's sign-off:** these are documentation-policy calls, not something the tool should decide on its own. Confirm each rule (with Muneera for the scope ones) before telling managers it's live.

### Released for review only
The tracker hides notes that haven't been released for review in Pimsy, once the release date exists. Notes someone already acted on (reviewed, escalated, referred) always stay. The scan line says how many are hidden. Nothing is hidden until at least one note has the date, so adding the columns early is safe.

```sql
alter table dap_note_analytics
  add column if not exists pimsy_note_number text,
  add column if not exists pimsy_released_at timestamptz;
```

**Still to build:** something has to fill these two columns. The Data & Staff Hub's Pimsy Notes upload already reads the export, so it's the natural place: match each Pimsy row to its `dap_note_analytics` row (client # digits + service date + provider email) and write the note number and released date. Send that file and it can be added.
When that's live, run this once so the notes already in the tracker don't disappear:

```sql
-- Only after the Pimsy upload is filling pimsy_released_at.
update dap_note_analytics set pimsy_released_at = created_at
where pimsy_released_at is null and created_at < now();
```

The `grade-notes` function should also skip notes with no `pimsy_released_at`, so it isn't paying to grade drafts.

### Grader rubric changes (edge/grade-notes/index.ts)
Not in this repo pass. Add to the rubric prompt:

1. **Quote the note.** End every issue with the exact words from the note in double quotes, e.g. `[Scope] Uses clinical staging language — "peer is in the contemplation stage"`. For something missing, end with `— (missing)`. The tracker finds the quoted words and highlights them.
2. **BH Linkage notes have no treatment plan.** Never raise Goal Link or "not tied to a treatment goal" on a Linkage note.
3. **U1 is the first engagement.** Don't ask for progress since an earlier contact.
4. **U4–U9 and referral notes document an outcome**: attendance with the provider, or the referral or resource the peer was linked to. Grade only whether the outcome is stated clearly (what, who, when). Don't ask for conversation content. The conversation was documented in the earlier note.
5. **These are PRS functions, not scope issues** (DBH, SAMHSA): explaining treatment and recovery options; linking to referrals and resources; connecting peers with their Buckeye case manager; naming a stage of change with the observed example (DBH PRS 40-hour training); "Peer presents as…" from the checkbox fields; recording what the peer shared about their own history, including past suicide attempts.

### Safety scan (separate, at note submission, Thrive-Tools)
Debra's "risk because it was in a hospital" and "past thoughts of harm" flags come from the submission-time safety scan, not this page or `grade-notes`. Suggested change, for Brandon and Muneera to decide: a hospital setting on its own isn't a risk indicator. Keep flagging past ideation, but store a short reason and a past/current label (e.g. `ai_concern_reason`). The tracker shows any `ai_concern_*` text column on the card automatically.

### Regenerated notes and the safety scan (12/1/26, after reading dap-note.html)
- **One note per Generate click.** The DAP note tool saves a row every time a coach clicks Generate, so a regenerated note showed up two or three times in Needs Review, and in Caseload Patterns, where one session could count as "3 of the last 3 sessions". The tracker now treats rows with the same coach, client, service date and note type as one note, keeps the latest, and says "Generated N times" on the card. Copies someone already acted on are kept. Edge case: two separate sessions with the same client on the same day would fold together. The card line makes that visible.
- **Safety scan categories** (`other_flags`, e.g. Safety-SI) now show on the card under "Why it flagged". Notes the scan marks `History-Only` say "history only" on the chip.

### DAP note tool changes (Thrive-Tools, dap-note.html, same day)
- U4–U9 and G-code notes are written as short, factual outcome notes. No added conversation, presentation, feelings or recovery language, and no treatment plan mentions.
- Member Response is required for U3 only, optional for U4/U6/U8/G, and hidden for U5/U7/U9 (provider attestations).
- U4 final note: "Assessment of Progress" no longer asks about treatment plan goals.
- QA checks: lower length minimums for outcome notes, no "recovery language" check on them, and a new check that flags added conversation or presentation.
- Safety scan: a hospital, ED or inpatient setting alone is no longer a flag. Clearly historical, resolved mentions are still flagged, but tagged `History-Only` so reviewers can clear them quickly.

### Start date: notes submitted on or after 11/23/26 (12/1/26, director's request)
`TRACKER_START` in `index.html` (`'2026-11-23'`). Notes submitted before it are archived:
- **Not counted:** Needs Review, All Flagged, the risk count, grading progress, and the Leadership Dashboard's Safety Trend, Compliance and Provider Coaching (the manager and coach data points).
- **Archive tab:** every pre-11/23 note lives there and nowhere else. It isn't in Review Queue, Escalated to Me, any queue tab or Team Notes. The Archive tab shows how many old escalations or UR referrals are still open, and the action buttons still work there if someone wants to close them out. The Note # box still finds archived notes, with a "Before 11/23/26" badge.
- The date window under Filters still applies, so set it to All time to see older archived notes.
- **Unchanged:** Escalations and Utilization keep their full windows.
- **Caseload Patterns** still reads full client history, but only shows a pattern that includes a note from 11/23 on.

"Submitted" = `created_at` (local date), falling back to the service date. To move the start date, change `TRACKER_START` and `TRACKER_START_LABEL`.

**Grading cost:** the `grade-notes` function should skip notes created before 11/23/26, and the "Grade oldest 25 now" button now only spends money on archived notes. Add a `created_at >= '2026-11-23'` filter to the function's ungraded-notes query.

### grade-notes function updated (12/3/26)
`edge/grade-notes/index.ts`, deployed in Supabase (Edge Functions → grade-notes → Code → Deploy):
- Only grades notes created on or after 11/23/26 (`GRADE_FROM`, matching `TRACKER_START`). Older notes are never graded, so they cost nothing.
- Sends each note's program and note kind (standard, or the U-code / G-code) with the text.
- The rubric now includes Debra's Linkage rules and the scope clarifications listed above.
- Every issue must end with the exact words from the note in quotes, or `(missing)`, so the tracker can highlight them exactly.
- The caller check was already in place: only the cron job or a signed-in reviewer can run it. That closes the earlier "Still open" item about checking callers against `reviewers`.

Still to confirm (Privacy Officer): the `ANTHROPIC_API_KEY` secret belongs to the Anthropic account covered by the BAA.

