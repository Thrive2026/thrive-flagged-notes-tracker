# Thrive Flagged Notes Tracker

Single-file app (`index.html`) — oversight/compliance tool for managers and directors: shows flagged peer support notes (Community, BH Linkage, Courts, Jail and Health Systems) for the staff each signed-in reviewer supervises (via the `roster` table's `manager_id`). Deployed as a static site on Render, auto-deploying from this repo's `main` branch.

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
- ~~Still open: confirm `grade-notes` checks the caller against `reviewers`.~~ Closed 12/3/26: only the cron job or a signed-in reviewer can run it.

## Live URL

`https://thrive-flagged-notes-tracker.onrender.com`, confirmed live 9/11/26. These link here:
- the `thrive-hub` landing page
- Community, Health Systems, Courts & Jail, Crisis Center and BH Linkage hubs
- the personal hubs (Sarah Neff's Community director hub first)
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
2. **Views (as of 12/16/26).** The top tabs are **Review Queue** (the default), **Escalated to Me** (directors and org-wide), **Team Notes** ("All Team Notes" for directors), **Caseload Patterns**, **Archive** and **Leadership Dashboard**. Review Queue has sub-tabs: **To review** (sorted by urgency: risk the coach didn't report → reported concern → unknown author / copy-paste across clients → Non-Compliant → repetitive → Needs Improvement → ITP update or resubmitted), **Sent back**, **Escalated** (with Director / Clinical Director / Utilization Review chips), **Approved**, **Not in Pimsy yet** and **All**. To review is grouped by coach, with bulk approve. Team Notes shows every note from the reviewer's roster, flagged or not, 100 at a time. Directors who have open escalations land on Escalated to Me.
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

Grading happens in the Supabase Edge Function `grade-notes` (source: `edge/grade-notes/index.ts`). It holds the AI connection and the rubrics: the peer UM rubric, and the clinical rubric for Clinical Notes tool notes. It runs three ways:

1. **On a schedule (pg_cron):** does the bulk of the grading, whether or not anyone has the tracker open.
2. **Auto-scan:** when a reviewer opens the tracker, it grades up to 60 ungraded notes in that reviewer's scope, newest first (`AUTO_SCAN`). This catches up recent notes between scheduled runs.
3. **Manual backfill:** org-wide reviewers can click **Grade oldest 25 now**.

Once the scheduled job reliably keeps up, you can set `AUTO_SCAN.enabled = false` to cut API cost.

**Compliance status (Privacy Officer, 42 CFR Part 2), checked 12/16/26:**
- **The live grader sends note text to Anthropic's API directly** (`api.anthropic.com`, secret `ANTHROPIC_API_KEY`), with no date masking. **Anthropic declined Thrive's API BAA**, so this path is not BAA-covered. Since 12/16 it also sends psychotherapy note text.
- **Fix, delivered 12/16:** `grade-notes Bedrock.ts` moves the grader to Claude on AWS Bedrock (AWS BAA accepted 12/8), using the same AWS secrets as `note-ai`. It has the peer, psychotherapy and case management rubrics, masks dates before sending, and has a test mode (`{"test": true}` with the service role key; grades two made-up notes, writes nothing). The 12/9 Bedrock version was either never deployed or was replaced by the 12/16 clinical-rubric update. **Every future grader change must be made on the Bedrock file**, or the function goes back to Anthropic's API.
- Decision 12/16: grading keeps running until the Bedrock version is live. Add the notes graded without a BAA to the open breach risk assessment.
- **Caller check (in place since 12/3):** only the cron job (service role) or a signed-in user in `reviewers` can run it. Supabase accepts the public anon key as a valid token, so `verify_jwt` alone wouldn't block outsiders.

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
Every card shows **Note #**. *(12/4/26: the separate Note # box was folded into the one search box. Typing `#1234`, or a number that exactly matches a note's Pimsy note #, jumps to that note in any tab.)*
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
Replaced on 12/4/26. See "Pimsy note numbers and released for review" at the end of this file. Don't run the old backfill SQL that used to be here (it set every note as released).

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
- **Archive tab:** every pre-11/23 note lives there and nowhere else. It isn't in Review Queue, Escalated to Me, any queue tab or Team Notes. The Archive tab shows how many old escalations or UR referrals are still open, and the action buttons still work there if someone wants to close them out. Searching by note # still finds archived notes, with a "Before 11/23/26" badge.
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

~~Still to confirm: the `ANTHROPIC_API_KEY` secret belongs to a BAA-covered account.~~ *(12/16/26: it doesn't. Anthropic declined the BAA. See Compliance status under How grading runs.)*

### "Doesn't apply" feedback (12/4/26)
Under each documentation issue on a card there's a **Doesn't apply?** link. One click opens a 4-option pick list:
- It's peer support, not clinical
- Doesn't fit this type of note
- It's already in the note
- Other

Marking doesn't change the note's flag or grade: the reviewer still approves or sends back as usual. Risk flags never get the link. Org-wide reviewers see a **Flag Feedback** tab on the Leadership Dashboard, for the monthly rule review:
- **Rows:** marks grouped by standard and program, against how often that standard was raised.
- **Shown for each row:** the number of different reviewers, the reasons, and example issue text.
- **Review this rule:** highlights rows with 5+ marks from 2+ reviewers at a 25%+ rate (`FEEDBACK_REVIEW` in `index.html`).
- **By reviewer:** a table showing who marks the most.

**Monthly review group:** Brandon, Sarah Neff and Muneera Novak. All three are org-wide reviewers, so all three see the Flag Feedback tab. Rule changes they agree on go into the grader rubric (`edge/grade-notes/index.ts`), `NOT_COUNTED_RULES` in `index.html`, and the manager cheat sheet.

Run once in the Supabase SQL Editor. Until then, the link doesn't show:

```sql
create table if not exists flag_disputes (
  id bigint generated always as identity primary key,
  note_id text not null,
  issue_text text not null,
  issue_tag text,
  reason text not null check (reason in ('peer_support','note_type','in_note','other')),
  program text,
  linkage_code text,
  reviewer_id uuid not null default auth.uid() references reviewers(id),
  reviewer_name text,
  created_at timestamptz not null default now(),
  unique (note_id, issue_text, reviewer_id)
);
alter table flag_disputes enable row level security;

-- Any reviewer can add and undo their own marks.
create policy "reviewers add own disputes" on flag_disputes for insert
  with check (reviewer_id = auth.uid() and exists (select 1 from reviewers where id = auth.uid()));
create policy "reviewers remove own disputes" on flag_disputes for delete
  using (reviewer_id = auth.uid());
-- Reviewers see their own marks; org-wide reviewers see everyone's (for the monthly report).
create policy "read own or org-wide" on flag_disputes for select
  using (reviewer_id = auth.uid() or exists (select 1 from reviewers where id = auth.uid() and role = 'org_wide'));

grant select, insert, delete on flag_disputes to authenticated;
```

### Note numbers (12/4/26)
Cards no longer show the tracker's internal ID as "Note #". Managers were trying to match it against Pimsy, and it never would. Until the Pimsy Notes upload fills `pimsy_note_number`, cards say **Pimsy note # pending**, with the internal ID in the tooltip. Search still finds notes by either number.

### Manager meeting changes (12/4/26)
- **Approve and escalate.** The Escalate menu now has an **Also approve the note** box on open notes, so a manager can approve the documentation and send the concern up in one step. The toast reads, for example, "Escalated to the Clinical Director and approved," with Undo for the approval. The Escalate menu also stays available on notes that are already approved.
- **Archive has the team's full history.** The first time someone opens Archive, it loads every note from their own team(s) submitted before 11/23/26, all time, not just the date window. It uses the same roster scope: managers see their team, directors their division, org-wide everything.

Check after deploying: if escalating an already-approved note shows an error, the `review_note_action` database function is refusing escalations on reviewed notes. Send me the error and the function can be adjusted.

## Pimsy note numbers and "released for review" (12/4/26)

Nothing new to upload. The Data & Staff Hub already saves each Pimsy Notes upload in Supabase. Run `pimsy-note-sync.sql` once in the Supabase SQL editor. It adds an hourly job, `sync_pimsy_note_numbers()`, that:

- Fills `pimsy_note_number` by matching each Pimsy note to the DAP note on client # digits, service date and provider. It also uses the U-code or G-code when one is present. If two Pimsy notes could be the same DAP note, it skips that note rather than guess.
- Fills `pimsy_released_at` from the Released For Review date. For now this covers Community only, because it comes from the Manager Scorecard copy of the upload. Other programs need a small Data Hub change that saves the release date with each note (field `r`).
- Returns counts. `tracker_notes_not_found_in_pimsy` is usually a client # typo, a different service date, or a note not yet entered in Pimsy.

Tracker rule: a note is hidden only if its program has release dates coming in, it was found in Pimsy, it isn't released yet, and nobody has acted on it. Notes that weren't found in Pimsy stay visible and show "Pimsy note # pending".

The Klipfolio exports have no Note # or release date, so they can't be used for this.

## Flagger meeting recap changes (12/4/26)
- **Approved tab** in the Review Queue: every note approved since 11/23/26, searchable by Note # or client. Older notes stay in Archive.
- **Coach messages:** `coachMessage()` builds the email body with each flag, up to two sentences from the note, and a suggested fix (`FIX_TIPS`). **Copy text** next to Email shows the same message in an editable box with **Copy all**.
- **Never counted** (`NOT_COUNTED_RULES`): stages of change in any standard (`stage_of_change`); case management skills (`case_mgmt_skills`); peer support language (`peer_language`). The last two never excuse issues that match `CLINICAL_ACT_RE` (diagnosing, assessing symptoms or risk, CBT/DBT/EMDR, therapy, treatment plans).
- **Grader** (`edge/grade-notes/index.ts`): the same three rules added to SCOPE OF PRACTICE. Redeploy in Supabase.
- **Safety scan** (`dap-note.html`): EMOTIONAL WARNING SIGNS section (hopeless, burden, trapped, can't go on, saying goodbye, giving things away, sudden calm). The tracker highlights these words under Why it flagged.
- **Still to do:** renewal email and copy in the Managers Hub (needs that hub's file).

### Matching update (12/4/26, after the first real run)
First run: 7,338 notes matched. The unmatched-reasons check (`pimsy-unmatched-reasons.sql`) showed most unmatched notes were sessions after the last Pimsy upload. Changes:
- **Service note wins:** when a coach has a visit note and a phone, outreach or admin note for the same client and day, the visit note is used.
- **Near-date pass:** a DAP note whose session date is 1–3 days off from Pimsy matches the closest unclaimed Pimsy note for the same client and staff. It skips the note if two are equally close or two DAP notes want the same Pimsy note. The result shows `matched_by_near_date`.
- **DAP tool:** Client Number must include the number (3+ digits) when entered. U1, U2, G and Hospital may still leave it blank, because a chart may not exist yet.
- **Upload Pimsy Notes at least weekly**, so new notes can match. *(Changed 12/16/26: upload every weekday. See PIMSY_NOTE_NUMBERS.md.)*

### Not in Pimsy yet tab (12/4/26)
Review Queue tab listing DAP-tool notes with no Pimsy note # more than `NOT_IN_PIMSY_DAYS` (7) days after they were created. First-contact Linkage notes (U1, U2, G) with no client # are left out. Empty until the Pimsy match has filled at least one note.

## Pimsy note numbers, part 2 (12/16/26)

Full details are in **PIMSY_NOTE_NUMBERS.md** in this repo. Setup SQL: `sql/Pimsy Note Numbers Setup.sql` (run in Supabase, safe to re-run). Summary:

- **Coaches can enter the Pimsy Note #** in the DAP tool (Thrive-Tools `dap-note.html`), before writing or after pasting. It saves through `set_entered_pimsy_note_number()` and shows in the tracker right away.
- **The hourly match (`sync_pimsy_note_numbers()`) was updated.** It confirms coach-entered numbers against the upload. When two Pimsy notes tie for one DAP note, it now breaks the tie on telehealth vs. in person, MH vs. SUD, and the G9009 referral type. Those matches are labeled `pimsy_match_kind = 'tiebreak'`. First run: unclear matches went from 629 to 480.
- **Stale-data banner:** the top of the tracker shows how current the uploaded Pimsy data is (`pimsy_data_freshness()`). It turns yellow at 2 business days old and red at 4. **Upload the Pimsy Notes file every weekday.**
- **Released-for-review rule:** a note whose Pimsy number was typed by the coach, and not yet confirmed by an upload, stays visible. It isn't hidden as "not released."
- **Reports** (in `sql/`, read-only): `Unclear Pimsy Matches by Coach.sql` (who has the most unmatched same-day notes) and `Check Tiebreak Matches.sql` (spot-check the tie-breaker).

## Psychotherapy notes (12/16/26)

Notes from the Clinical Notes tool (formerly Psychotherapy Note; `note_type` `'psychotherapy'` or `'case_management'`, listed in `CLINICAL_NOTE_TYPES` in `index.html`) are **not shown in this tracker**: not in any tab, count, pattern or dashboard. They're reviewed by the Clinical Director in the Clinical Director Hub's **Clinical Note Review** tab.

Rule (Brandon, 12/16/26): **every peer support note goes to this tracker** (Community, BH Linkage, Courts, Jail and Health Systems hospital notes). **Clinical notes go only to the Clinical Director.**

Still open:
- Until `grade-notes Bedrock.ts` is deployed, the live grader grades case management notes with the **peer** rubric. The Bedrock version gives them their own rubric (`CM_RUBRIC`).
- The clinical rubric, including the case management standards, is pending Muneera's sign-off.

## Alignment pass (12/16/26)

Checked against the ecosystem standard after work in another session. Already at standard: sign-in card, account menu, Feedback button, "← Thrive Services Hub" link, org name, signed-in client only, nothing in browser storage, paged reads, escaped output, review actions through `review_note_action()`.

Changes in `index.html`:
- **Clinical notes:** case management notes are kept out along with psychotherapy notes (`CLINICAL_NOTE_TYPES`). The Leadership Dashboard and its copy-paste check now leave clinical notes out too (before, they counted in Safety Trend, Compliance and Provider Coaching).
- **Health Systems notes:** one test, `isHospitalNote()` (program contains Hospital, ThriveED, Health Systems, ADAMHS or OD2A, or `note_type 'hospital'`, or `source_tool 'health-systems'`), is used by the goal/progress rule, the template-wording rule and the copy-paste skip. Before, the last two missed ADAMHS and OD2A. Hospital notes are no longer treated as BH Linkage notes (their `note_type` isn't `'standard'`, so the Linkage rules could apply to them).
- **Setting fix tip** now matches the grader rubric: ADAMHS engagements start in the ED; inpatient support after that is expected.
- **Less client data in the browser:** Caseload Patterns and the Leadership Dashboard read `sli_assessments` and `client_pattern_acks` only for the clients in the reviewer's own notes (org-wide: all), in pages of 1,000. Before, every row came to every manager's browser and was filtered there, and the reads stopped silently at 1,000 rows.

Earlier changes this file didn't describe yet:
- **Review actions (11/11/26):** every Approve / Send back / Escalate / Utilization Review action goes through the `review_note_action()` database function (`Note Reviews and Provisional Charts.sql`). It checks scope, writes only review columns, stamps the reviewer's name server-side and logs to `note_reviews`.
- **Provisional charts (11/11/26):** between a client's provisional assessment and full assessment (from `client_assessment_status`, filled by the Pimsy Notes upload), goal-link issues aren't counted.
- **Hospital rules (12/9/26):** no goal-link or progress issues; standard template wording isn't an individualization issue; no copy-paste check. Policy sign-off with Muneera still open (same as `NOT_COUNTED_RULES`).
- **Sent back, then fixed (12/14/26, fixed 12/16):** a sent-back note comes back to To review, with the send-back reason, when the coach saves it again in the DAP tool, or when the Pimsy upload shows it released again (only if the hourly sync updates `pimsy_released_at` on a re-release). The original stays "Sent back · fixed".
- **Search (12/16/26):** ignores dashes and spaces, and matches a client # on its digits, so "G-C-30220" finds "GC30220" and "30220".
