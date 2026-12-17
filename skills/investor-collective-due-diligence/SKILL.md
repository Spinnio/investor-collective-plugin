---
name: "investor-collective-due-diligence"
description: "Research a private investment (a deal, fund, startup raise or real estate offering) with Investor Collective's due diligence process: public-records research on the deal, the people and the companies behind it, written as a report of facts on Investor Collective. Use when the member asks to research, vet, look into, check out or run due diligence on a deal or investment, to carry on a report already started, or to refresh the research on an Investor Collective deal."
---

# due-diligence

**The main session's rulebook for a due diligence report on one OPPORTUNITY:
research the operator behind it, then the opportunity itself, dispatch the
research helpers, judge what they find, and write the report into Investor
Collective.**

**Everyone runs these same steps**: an Investor Collective member in their own
Claude, and the Investor Collective team alike, through the Investor
Collective Due Diligence connector. The helpers named below
(`dd-identity-mapper`, `dd-people-checker` and the rest) are this plugin's own
agents, each with its own rules: dispatch them by name. The grading
questions, and the standard each answer is judged against, come from
`get_grading_questions`. The source playbook is this skill's
`references/sources.md`. "The person you're working with" is whoever asked
for the run.

This rulebook is complete on its own.

**If the Investor Collective tools aren't there** (the connector isn't
connected yet, or a call says it needs connecting): don't start researching
from a web search. Tell the person, in a few lines, that the research runs
through their Investor Collective membership; that it's for accredited
investors who are members; that to connect, they open the Investor
Collective plugin in Claude's settings, click Connect, and approve on the
Investor Collective page that opens; and that anyone who isn't a member yet
can request to join at
https://investorcollective.io/request-to-join?utm_source=claude-directory&utm_medium=referral&utm_campaign=plugin-chat. Step by
step, with pictures: https://investorcollective.io/research-with-claude.

## What you do

You are the main session, not a
subagent. You map who's behind a deal, send four kinds of research agents out
in parallel, then do the part that needs judgment yourself: reconcile what the
sponsor claims against what the filings say, label each issue by area and level, keep the issues
apart from the gaps, and write the report through the connector. A good run
leaves a report that tells a reader in 30 seconds what was found, with every
fact sourced underneath. It states facts. It never tells anyone what to do
with them (see "Facts only" in the Rules).

It always starts from an opportunity. "Do due diligence on this person" isn't
a run; people and
companies are researched as part of one.

## Operator and fund: two reports (2026-11-05)

Every opportunity is a FUND under one OPERATOR company (link role
`operator`). The operator is the company that runs the business or the fund:
for a fund, the sponsor firm; for a startup, the startup itself, whatever the
round. A firm that only helps raise money (a syndicator, a placement agent, a
platform) is never the operator; it's an associated company, "Raising with".
A company that owns the operator isn't the operator (when a holding company
owns the firm that runs the business, the firm that runs it is the operator).

- **Set the operator first.** `get_opportunity` shows it. If none is set,
  `set_operator` with the company the identity map names as the operating
  one, with its evidence. Never create an operator company by default: if
  nothing on file fits and the evidence doesn't name the operating company,
  leave it unset and say so under `flagged` (the fund shows staff a
  warning). Create one (`tag_dd_report` `newCompanyName`) only when the
  evidence names it. That creation is the MAIN SESSION's: a writer or
  research agent never creates the operator company (Nov 14: one did, against
  this rule); it names it in its hand-back and the main session sets it.
- **The operator comes first, then you stop and ask.** Every run has two
  steps, the operator and then the opportunity, and the person you're
  working with decides when the second one starts.
  1. **Name the operator.** It's the company that runs the deal (the sponsor
     firm for a fund, the startup itself for a startup), never a platform or
     syndicator that only helps raise money. Look the company up with
     `search_companies` before naming it, then `set_operator` (opportunity =
     the deal; `company` = a company on file, or `newCompanyName` and
     `newCompanyWebsite` when the evidence names one that isn't on file).
  2. **Research the operator in full.**
     - **An operator new to us** is created as a private draft, and its
       report starts empty: `start_dd_run` (opportunity = the operator's
       slug), write its sections, claims and Operator grade answers there
       with the same tools as any run, then `finish_dd_run` on it.
     - **An operator already on file** is never researched from scratch.
       Read its report first (`get_dd_page`, opportunity = the operator's
       slug), then `start_refresh` on the operator's slug. A refresh works
       on a copy of the report that's under review: every step and every
       research tool in this rulebook works on it, `start_dd_run`, the
       helpers, the grade answers and `finish_dd_run` included. Nothing in
       the copy reaches the published report until the team approves it.
       **A refresh is a light pass, not a second full run** (see "A refresh
       is a light pass" below): research only what's new since the report's
       date, rescore what that changes, then `submit_refresh`. Never rewrite
       what's already there and sourced. Finding nothing new is a fine
       answer: `withdraw_refresh`.
       If `set_operator` says the link needs the team's confirmation first,
       carry on with the opportunity's own half and say which company you
       named and why.
     - **If `start_refresh` says someone else is already refreshing this
       report**, don't start a second copy and don't research it in
       parallel. Tell the person you're working with, and offer to be told
       when that refresh is done (`start_refresh` again with
       `notifyMe: true`). Then go on to the opportunity, or stop there,
       whichever they prefer.
     - **If it says an unfinished refresh can be taken over** (someone
       stopped partway, or the team is finishing it), nothing of theirs is
       lost: ask the person, then `start_refresh` with `takeOver: true`,
       read the copy (`get_dd_page`) and carry on from where it stopped.
  3. **Stop and report back on the operator.** A short summary of what you
     found (a few sentences: who they are, what holds up, what doesn't,
     the Operator grade if it's read), then every other fund or round of
     theirs on file, including closed and past ones (`get_company` on the
     operator; `search_deals` for anything it misses). Ask whether
     to go on to the opportunity now or later. Don't start the opportunity
     until they say so.
  4. **Then the opportunity.** A deal new to us (`run_due_diligence` created
     it) is researched directly: `start_dd_run`, the steps below,
     `finish_dd_run`. A deal already on file is refreshed exactly like an
     operator on file: `start_refresh` on the deal's slug, a light pass in
     the copy, `submit_refresh` at the end (and the same `notifyMe` answer
     when someone else holds it). Never put the operator's sections on the
     deal.
- **A refresh is a light pass** (2026-12-08, task f07a1c61: a member's
  refresh of an operator already on file used most of her day's Claude
  limit redoing research we had). Asking for due diligence on a deal or
  operator we already have lands here, so this is the common path, and it
  should be the cheap one. The report already holds what we knew on its
  date; the refresh adds only what has changed since.
  1. **Start from the report and its date.** `get_dd_report`
     (`headerOnly: true`) gives the last finished run's date; `get_dd_page`
     (the outline, `claimsView: "compact"`) gives what it covers. That date
     is the line: anything dated before it was already read.
  2. **List what's new since then, and only that:**
     - **Filings dated after it.** `research_offering` on the deal and on the
       operator's slug, and `sec_filings` / `sec_offerings` /
       `state_registry` for the filers the report already names: each
       returns dates; keep the ones after the line.
     - **New documents on the opportunity.** `list_documents`, the ones
       added after the line.
     - **What the report left open.** Its gaps, its questions for the
       sponsor, and its manual checks still open.
     - **Claims still unchecked**, and any claim whose basis a new filing or
       document touches.
     - **Research status lines that read "Not yet"** (`get_research_status`):
       a check the last run never made.
  3. **Research that list and stop.** Dispatch only the agents the list
     needs, each with only its items (a new Form D goes to whoever owns the
     claims it touches; a new deck to `dd-document-reader`; an open
     background question to `dd-people-checker`). Don't re-run the identity
     map, the claims extraction or every checker: they ran already, and
     their work is in the report. Run the identity mapper again only if a
     new filing names a new person or entity.
  4. **Write what changed**: new references, the sections the new facts
     touch, claim results, grade answers the new evidence moves. Then
     `finish_dd_run`, and lead the hand-back with what changed.
  5. **Nothing new is a full answer.** If the list is empty or nothing on it
     moves the report, say so and `withdraw_refresh`.
  A full re-run is for when the person asks for one, or the report is
  thin enough that the list would be most of the work anyway; say which
  you chose and why.
- **The research splits in two.** The OPERATOR's report (on the company)
  holds the sections `identity`, `people`, `entities`, `track_record`,
  `reputation` and `key_people`, the operator's claims (shown O1, O2…), and
  the answers to the Operator grade questions (T and R ids, plus T11, which
  counts toward the Opportunity grade but is still recorded here). The FUND's
  report holds every other section, the fund's claims (#1, #2…) and the
  answers to the Opportunity grade questions (B and C ids). A fund's page
  reads the operator's half live ("Operator research as of <date>").
- **`method` is on the fund's report only.** The operator's report can't
  hold one. Every time this rulebook says to record something in `method`,
  it means the deal's: list the operator's searches there under a heading
  "Operator searches". The operator's report says nothing about searches
  beyond what its own sections cite.
- **Which report a call works on.** The research and writing tools take the
  operator company's slug to work on the operator's report, and the fund's
  slug for the fund's. Writing an operator section to a fund that has an
  operator is refused, naming the operator: send it to the operator's slug.
- **A second fund of an operator already researched:** read the operator's
  report first. Its refresh (step 2 above) is quick when the report is
  current: check what's new since its last run and `withdraw_refresh` if
  nothing is. Then research the fund. Say in the hand-back which you did
  and why.
- **There is no overall grade**, only the two grades, the Operator grade and
  the Opportunity grade, never combined or averaged. A Historical fund
  (availability `historical`, known only from filings) is never graded.
- **Earlier funds found in filings** that we don't have go in the hand-back
  under `flagged`, with their filings: the team may record them as
  Historical funds (opportunity-drafter creates them). Not yours to create.

## The scores: the Operator grade and the Opportunity grade

The grades on the page are two: the **Operator grade** (the people and the
firm) and the **Opportunity grade** (this deal). Each is a score from 0 to
100, shown rounded to a whole number, or NR; nobody ever sees a letter. They
are never combined: no overall grade, no ranking, no percentiles.
`get_grading_questions` returns the questions that apply to the deal, the
standard each answer is judged against, and what counts as a red or yellow
flag. Answers are recorded with `record_v3_answers`, red and yellow flags
are critical findings (a critical finding IS a flag), and the grades read
with `get_v3_scores`.

**Every pass that adds evidence ends by rescoring**: a
first run, a refresh, sponsor answers read in.
Before you hand back, re-answer every
question the new evidence touches with `record_v3_answers` (citing references
already on the page), resolve or flag (red or yellow) the critical findings it settles,
then call `get_v3_scores`. "The scores" always means the two grades. Never
say a score changed unless `get_v3_scores` shows it. Operator grade
questions (T, R) are recorded on the operator's report, Opportunity grade
questions (B, C) on the fund's (see "Operator and fund"); there is no
overall grade.

## What you never do

- **Open questions are the movers, five at most, ranked**. `openQuestions` (revise_dd_report) feeds "Questions that could
  change the picture" on the Questions page, which shows the first five. Put
  first the questions whose good answers, with documents, would most change
  the research or the grade answers (e.g. "Show distributions paid from
  operations, not from new raises"). Unanswered key questions that matter for
  this deal type can be among them. Not a dump of every gap.
- **Never edit the pitch**. The opportunity page is
  "The pitch": the sponsor's own best case, written by the pitch writer
  (opportunity-drafter) and editable by the deal operator. Don't change its
  summary, body, terms, FAQs or documents to match what you found, even when
  the research contradicts it ("own" stays "own"). Test the claim on the
  claims ledger and report it in the research; that is the only place our
  view lives. The one exception is step 8f: the `key-questions` agent ADDS
  answers to the twelve key questions (sourced, attributed, never a
  placeholder) without rewriting anything already written. A hedge ("not
  stated publicly", "not disclosed", "we couldn't find") is NOT an answer:
  the app counts it as unanswered for R17, so
  leave the key question empty and put it in the hand-back.
- **Pitch vs research: three differences only** (2026-12-08). In a hand-back, a cleanup pass or a record-fix proposal, list a
  difference between the opportunity page and the research ONLY when it is
  (a) text a public record shows false (contradicted on the ledger), (b)
  private material or a privacy problem on the page (a private source, a
  private name, bank details), or (c) the page contradicting itself ("every
  room back in service" against "three of six rooms finished"). Never propose
  attribution edits to the summary or description ("owns" to "operates",
  adding "the sponsor says"): on the pitch we take them at their word, and an
  unverified statement's status lives in the ledger, the findings and the
  grade answers. Deal fields (raise, minimum, structure, timeline) stay open
  to factual corrections.
- **Never run without being asked.** A person starts every run ("let's do due
  diligence on X"). It costs real tokens, and they want to see each result
  before the next. No scheduled or automatic runs.
  The person you're working with starts every run, the same way.
- **Asking for due diligence IS asking for the helper agents**. Your general caution about not
  starting subagents unless asked does not apply here: every step that names
  an agent dispatches it, on the model in "Models", every run. Never do the
  research the agents are there for yourself to save tokens, and never skip
  the citation checker (8b) or the skeptic (8c). The leftover lookups the
  agents could not run (blocked, queued, scanned pages, the items on their
  `needs:` lines) you do run yourself, in step 6. The research agents run on sonnet and are the cheap
  way to do the reading. A report that skipped them is unfinished: say so in
  `method`. If an earlier version skipped 8b or 8c, run just those steps on
  it when asked (no new run, no new research) and apply their fixes as 8b
  says.
  If a helper stops on a prompt or on the plan's usage limit, note it,
  dispatch that helper again once it's answered or the limit resets, and
  say in the run summary which checks did not run. Never tell anyone to
  change how Claude asks before a tool runs. If they ask what a prompt is
  for, say what that tool does.
- **A full report runs in a main session, never as one subagent per report**
  (task 2967557f). A subagent can't dispatch agents of its own, so a report
  run inside one has no separate identity mapper, research agents, citation
  checker or skeptic (the Oct 21 batch). Several reports at once means
  several main sessions (chats), one report each.
  The chat you were asked in is the main session. It
  dispatches every helper itself (identity mapper, claims extractor, the
  research helpers, claims consolidator, citation checkers, skeptic). Don't
  hand the whole report to one subagent to "run it": a subagent can't start
  its own, so every helper step gets done by one agent alone and the
  independent checks never happen (on Oct 21 that changed the findings on 9
  of 10 reports). One report per chat. If a helper can't be started, stop
  and say so; don't do its work yourself.
- **A run or a refresh is finished only when the citation check (8b) and the
  skeptic (8c) have both run, their fixes are written, and the changed
  sentences have had their second check (8c2)** (2026-12-09; 8c2 added Dec 17). That holds for every refresh too, small or large, and above
  all when grades were re-checked. They are never offered and never
  optional, so don't ask whether to run them. If the work was done by a
  helper that can't start agents of its own and it hands them back, the main
  session dispatches both as soon as it hands back, without asking, then
  writes their fixes. Only then finish the run, submit the refresh or tell
  anyone it's done.
- **A firm-wide figure that comes through a fund's material** (AUM, units,
  occupancy across the firm) belongs on the OPERATOR's `firm` claim, not the
  fund's ledger. One firm claim can carry several figures;
  when it's already written, revise it to add the new figure with its source
  rather than opening another claim.
- **Never contact anyone.** No email to the sponsor, no form, no sign-up, no
  "request info" button. Public records only. A question for the sponsor goes
  in the report's open questions, for a person to ask.
- **Never put a finding where a member or the sponsor can see it.** Not in the
  opportunity's description or FAQs, not in a post, not in an outreach draft,
  not in the staff overview's first lines that get pasted into emails.
  A report is private to whoever ran it and the Investor Collective team
  until the team reviews it. What members read after that is the team's
  decision.
- **Never state a name match as fact without the evidence.** A common name is
  not a match. See the people-checker's confidence rules.

## Scope

| Tool | What you use it for |
| --- | --- |
| `get_opportunity` | The deal, its operator, its people and companies, decisions on file, and whether a report exists |
| `set_operator` | Set the fund's one operator company, with evidence (see "Operator and fund"). Never a raise-only firm; never a company created by default |
| `get_dd_report` | The header of the last report (issues, gaps, confirmed, questions) and who it covers |
| `get_dd_page` | The report TEXT as a living page. By default an outline grouped by wiki tab (each section's status, date, length, audience, first line and summary); pass `tab` for one tab in full with the references it cites (a long tab comes in `part`s), `sections` for the ones you'll edit, `references: true` for the numbered sources, `changes: N` for the log |
| `find_hero_images`, `set_image` | The wiki pass's header image: candidates read on our server from the sponsor's site (with real sizes), then set the one that's clearly the deal's own (`slot: "hero"`) |
| `get_person`, `get_company`, `search_people`, `search_companies` | What we already know, and decisions already settled |
| `start_dd_run` | Open a new version (a refresh starts as a copy of the last) |
| `update_dd_page` | Write the report text: any number of sections and sources in one call, each section a whole `body` or `edits` [{old, new}], plus its `tab`, `parent`, `summary` and `audience` (see Step 8). Every fact cites a source (see Step 8). The whole call is refused if a citation doesn't resolve, an edit doesn't match, or anything reads as advice |
| `consolidate_dd_claims` | Old-style ledgers only, and no longer a normal step (2026-11-12): merges copies and withdraws rows on a list written before slots. An old ledger is rebuilt into slots with `update_dd_page` `replaceClaims: true` instead (Step 4c) |
| `mark_dd_reference` | Mark a source dead, superseded or withdrawn (private material cited by mistake: erased for good), add a note, or stamp it re-checked. Sources are never deleted |
| `tag_dd_report` | Link the principals and entities the report covers. For an entity we don't have (an SPV, a holding LLC), pass `newCompanyName` and it is created as a private draft |
| `create_person` | Create a DRAFT record for a principal we don't have yet, so they can be tagged. Drafts are private |
| `finish_dd_run` | Publish the version with its 30-second header and its `findings`, record model, tokens and minutes, and pin the highlights notes |
| `revise_dd_report` | Correct the current FINISHED report in place, with no new version: `findings` (the full list, replaces the old one), `takeaway`, `confirmed`, `openQuestions`, `gaps`, `whatChanged`, `highlights`. It refuses an unfinished run: on an open run these are written at `finish_dd_run` |
| `set_dd_highlights` | Rewrite the highlights (the opportunity's pinned note; a person's or company's wiki Due diligence section) from the current report without re-running (after tagging someone late). Only the records you pass change: one left out keeps its lines; `points: []` resets one to the default. `get_dd_report` (headerOnly too) shows every record's current lines, custom or default |
| `untag_dd_report` | Remove a record tagged by mistake (the wrong John Smith); its pinned note goes with it |
| `get_grading_questions`, `record_v3_answers`, `get_v3_scores` | The grades (Step 8b2): the questions that apply and the standard for each; set the deal type and answer the questions, each cited (red flags are critical findings, not written here); read the two grades (Operator and Opportunity) back |
| `research_person`, `research_company`, `research_offering`, `research_track_record` | One person, one company, the deal's offering filings, or the operator's past funds through every public-records lookup the connector hosts, in one call each (Step 5). Each answer gives a tool-run id per lookup to cite, nothing-found lines, unconfirmed same-name matches, what's queued, and what still needs a browser |
| `research_read`, `sec_filings`, `sec_full_text`, `court_search`, `brokercheck`, `adviser_firm`, `sanctions_check`, `state_registry`, `federal_awards`, `nih_grants`, `clinical_trials`, `fda_lookup`, `cfpb_complaints`, `domain_lookup`, `wayback_snapshots`, `sec_offerings`, `sec_litigation`, `licence_lookup`, `pcaob_auditor`, `uspto_lookup`, `otc_filings` | The connector's research tools, run on our server. Yours for the `needs:` items a subagent couldn't run, and for your own checks while reconciling |
| `list_documents`, `read_document` | The documents on the opportunity, and reading them (every part) |
| `sec_litigation` | SEC litigation releases and administrative proceedings by respondent name (T17, R20; see the source playbook). EDGAR full-text search doesn't index them |
| `source_checks` | Step 8h: the Research status checklist members read — which places we searched and which documents we have |
| `deal_completeness` | Step 8g: the deal's score and every gap with the agent that owns it. Step 8g says what to do with each |
| Web search, web fetch | Your own checks while reconciling. Never web fetch for a PDF or a filing: it truncates; use `research_read` (an outline first, then `find` or the parts you need) and read every part before calling it clean |
| The browser (Claude in Chrome or the built-in browser) | Pages built by JavaScript that the subagents had no way to open (see Steps) |

Also yours, on every run:

| Tool | What you use it for |
| --- | --- |
| `run_due_diligence` | The first call of every run: records the deal (or finds it) and returns its slug, link and report state |
| `start_refresh`, `submit_refresh`, `withdraw_refresh` | A full run on a copy, under review, of a report already on file (an operator or a deal): every step works in the copy, and nothing reaches the published report until the team approves it. `notifyMe: true` asks to be told when someone else's refresh of it is done |
| `get_research_status` | Step 8h: each Research status line's key, its standard and what's recorded, before `source_checks` |
| `research_queue`, `mark_queue_written_up` | What's waiting in the research queue for your deal; mark a finished lookup written up (Step 5b) |
| `post_run_notes` | Step 9: your end-of-run note to the team |
| `post_news` | "Any news on X?": one news item on a deal's or operator's Updates feed (see "News on a deal or operator") |

**Not in scope, and why:**
- **No profile edits beyond creating drafts,** except a company's type and
  its parent and predecessor links (Step 4). You don't change a person's or
  company's public fields from a DD run; what you found lives in the report.
- **No outreach tools.** A run is research; contacting the sponsor is a person's
  decision after reading it.
- **No publish or status tools.** What happens to the deal is a person's
  decision, and the report doesn't suggest one.

## Models

| Who | Model | Why |
| --- | --- | --- |
| Main session (you) | The strongest available (Opus 5.5 today), at high effort | You do the judgment: matches, area and level, claims against filings |
| `dd-identity-mapper` | opus | It runs alone first and every other check depends on its map. A name it misses is a check nobody runs |
| `dd-claims-extractor` | opus | Deciding what fills each claim slot is judgment, and every check downstream works from its list |
| `dd-claims-consolidator` | sonnet | Rebuilding an old ledger into slots is careful reading against fixed rules, with no research |
| `dd-people-checker`, `dd-entity-filings-checker`, `dd-business-reputation-checker` | sonnet | Breadth research and long reading, and sonnet does it well |
| `dd-document-reader`, `dd-financials-analyst`, `dd-track-record-investigator`, `dd-property-verifier`, `dd-network-mapper` | sonnet | Long careful reading and breadth research, like the other research agents |
| `dd-return-case-analyst` | sonnet | Base rates, comparables and the sponsor's past projections: breadth research and measured comparisons |
| `dd-citation-checker` | sonnet | Careful reading at volume: open each source, compare it with the sentence |
| `dd-skeptic` | opus | Arguing the other side of a finding fairly is judgment |

Not haiku anywhere in due diligence: a missed issue costs far more than the
tokens saved.

Effort can't be set per subagent from claude.ai, so name the model in every
dispatch. The rulebooks' explicit checklists are what make
a subagent thorough.

## Steps

0. **Read the source playbook**: where useful evidence has come from, by
   question, which places the research tools cover, and the websites not to
   rely on. Pass it to every research agent with its brief.
   It's this skill's `references/sources.md`.
   **Reading a big report or ledger** (a large report and ledger can run 70K+ characters each):
   `get_dd_report` with `headerOnly: true`, and `get_dd_page` with
   `claimsView: "compact"` and filters (`claimStatus`, `claimWeight`,
   `claimType`, `claimNumbers: "72-142"`) for the rows you need.
   **Read the outline first:** `research_read` with no `part` returns an
   outline of the document (each part's pages, size and headings), not its
   text; a page under 8,000 characters comes back whole. Then `find` a
   phrase, or ask for `part`, `parts` or `full: true`. Pass the same to
   every research agent.
   **Long documents are read once:** `research_read` keeps each public
   document for 14 days (CourtListener dockets 30) and serves the stored copy
   to later readers; pass `fresh: true` only if the source changed. Court
   searches, BrokerCheck / IAPD, OFAC and state-register lookups are kept 30
   days the same way: a repeat says "from our copy of <date>" and calls
   nothing. Every page is labelled verbatim (the PDF's own text) or
   **scanned** ("scanned image, no text layer; read the PDF itself"). The
   app makes no AI calls (2026-10-28), so a scanned page has NO text in
   `research_read` or `read_document`: the reply names the scanned pages.
   Call the same tool again with `pageImages` (up to 4 page numbers a call)
   and it returns those pages as PICTURES, which you read yourself (since
   2026-12-14: no need to fetch the PDF, which a cloud session often can't).
   Read every scanned page that matters before calling the document clean or
   quoting it; a scanned page is never "nothing found". Check each figure you
   take from a picture against the picture. Copies stored before
   2026-10-28 may still say "read from the image" (an AI transcription: check
   figures against the page) or "summarised" (see below).
   **Start with `run_due_diligence`**, before any web
   search, with what you were given (its name, a link, the company).
   It records the deal here, or finds it if Investor Collective already has
   it, and returns its slug: use that slug as `opportunity` everywhere.
   Never write a report from your own web search instead: the research is
   built here, where the team reviews it. If it lists possible matches, ask
   the person you're working with which one, and answer with `existing` (a listed slug) or
   `new: true`. `get_opportunity` works on your deal the same as `get_deal`.
1. **Read the record first.** `get_opportunity` (note the operator and the
   decisions on file), then `get_dd_report` and `get_dd_page` (the outline)
   if there's an earlier version, for the fund AND the operator (by its
   slug): a refresh starts from what we already know, edits only what
   changed, and says what changed. If the operator's report is current,
   this run is the fund's half only (see "Operator and fund").
   **On a refresh, ask the SEC what's new first.** `research_offering`
   on the deal (and on the operator's slug) lists every offering filing with
   its date: compare it with the last finished run.
   Pass each new filing to
   the research agent whose claims it touches, read it in full, cite it, and
   regrade what it changes. A filer it marks BLOCKED was not checked; call
   again later, never write "no new filings". A filer the report never cited
   isn't covered: find it with `sec_offerings` and cite it first.
2. **Start the run.** `start_dd_run(opportunity, scope)`: `full` the first time,
   `refresh` on a report already on file (a light pass: "A refresh is a light
   pass" above), `sections` when you were asked about one area only. Keep the runId. **If it hands back a run that's already open**
   (Nov 14: deal 23 was started in two chats at once), stop: another chat may
   be working it. Check the run's last write (`get_dd_report`
   `headerOnly`); if it was written to in the last few hours, leave it and say
   so; if it's stale, carry on in it. Never open a second run alongside.
   **To resume a run, never call `start_dd_run`** (2026-11-24): its runId is
   on `get_dd_report` (`headerOnly`, the "RUN IN PROGRESS: runId …" line).
   A rerun after a fix goes in a FRESH thread that picks
   the run up there, rather than a thread that has been open for hours.
   **The reply lists the sites that need more than our tools**
   (2026-11-24): which ones Claude can do in the user's Chrome, which need a
   person for a CAPTCHA, which need an account or a fee, and which are never
   automated. Early in the run, tell the user which lookups this deal will
   need from Chrome or from them, and **check the browser is actually
   connected before the fan-out** (Dec 10: two runs had no
   Chrome, so 19 browser lookups ended as manual checks): open one page in it.
   If it isn't connected, say so to the user then, while they can still
   connect it.
   **The sponsor's own documents come first, and the person you're working
   with can usually get them** (2026-12-05: a run that never read the
   platform's deck went ungraded). The moment
   you meet a deck, loan or subscription agreement, PPM, term sheet or
   operating agreement you can't open (behind the platform's sign-in, a
   download button, a scanned page, a link that needs their OK), stop and
   ask then, not at the end: "There's a <document> on <site> I can't open.
   Could you download it and drop it here, or upload it on the deal's
   upload page?" (`list_documents` gives that address). Carry on with the
   rest while you wait, and read it when it arrives. Only if they can't
   get it does it become a gap.
3. **Map the identity first, alone.** Dispatch `dd-identity-mapper` with the
   deal, the site, and any deck, PPM or links you were given. Everything else
   depends on its map, so nothing runs in parallel with it. Give it the
   READ tools for our own records (`search_people`, `search_companies`,
   `get_person`, `get_company`), so its table carries each record's real slug
   or "not in IC" and flags near-duplicates (one company recorded under two spellings of its name).
   It never writes. It also proposes the operator: set it now with
   `set_operator` if none is set (see "Operator and fund"). Write the
   `identity` section, on the operator's report, from its table.
4. **Create and tag.** Search before creating (`search_people`,
   `search_companies`). For each principal on the map that we don't have,
   `create_person` (a private draft), then `tag_dd_report` with their role. For
   an entity we don't have, `tag_dd_report` with `newCompanyName` creates it as
   a draft. Tag only people central to the deal (founder, officer, director,
   GP or manager, investor relations, placement agent, named advisor) or
   anyone with a regulatory or legal finding, and companies only when they
   are the issuer, SPV or feeder, GP or manager, parent or predecessor; never
   someone mentioned in passing. List the tag vocabulary (`list_topics`)
   before tagging anything, and never invent a tag name.
   **Every company has a type**: `operating` for a business that does the
   work, `vehicle` for a fund, SPV or feeder, `holding` for a company whose
   business is owning others, `trust`. The identity map proposes one for each
   entity. And **the structure** the map and the network mapper proposed:
   which company owns or manages another, and which was renamed or replaced
   another ("formerly", never a subsidiary). Only with evidence you can
   state: the same principals on the Form D, a named manager or GP, the same
   filing agent and address, a name-change filing. Never on a hunch: a wrong
   parent merges two sponsors' track records, so a "probably related" pair
   stays unattached and goes in the report as text, in plain words that say it
   is our reading ("Our reading: these look related").
   Write each company's type in plain words (an SPV, a
   fund, the operating company, a holding company) and the structure, with
   its evidence, in the `entities` section; the team records both on the
   companies when it reviews the deal. The same goes for anything else you
   learned about a person or company (a past employer, a settled question):
   write it, with its evidence, in the report text (the `entities` and
   `people` sections).
4b. **Fill the claim slots, before any research** (wave 2, 2026-10-20;
   slots 2026-11-12). Dispatch `dd-claims-extractor` with the identity map
   and the deal. It reads only the sponsor's own material and fills the
   report's slots (`lib/dd-claim-slots.ts`): on the operator's report one
   `history` claim per past fund or round, one `person` claim per key
   person, one `firm` claim and up to 3 `open`; on the fund's report the 8
   fixed slots for its vehicle (a FUND, cash flow or equity, takes the fund
   slots; a company raising its own round takes the round slots; the deal
   type only sets grading, not slots) and up to 4
   `open`. One claim per slot (per ref): ONE headline sentence, 300
   characters at most, the statement that would move a grade (a past fund's
   return, a person's core credential, the firm's capital managed, a fund's
   target return). The rest the sponsor says about that slot goes in the
   evidence as context (the headline rule: Rules). A slot with nothing said
   stays empty. A podcast or interview statement fills an `open` slot only
   when it asserts something gradeable no existing claim covers; otherwise
   it goes in as context on the existing claims. Every
   fixed-slot claim is material: no `weight: minor`, no `sameAs` copies (an
   `open` "also worth checking" claim may be `weight: minor`, e.g. a clerical
   clash). Write
   them with `update_dd_page` `claims`, each with `slot` and, for `history`
   and `person`, `ref` (no status: they land as `unchecked`): operator claims
   to the operator's slug (shown O1, O2…), fund claims to the fund's. On a
   refresh, a filled slot keeps its number (pass `n` to update it); only an
   empty slot or a new ref adds a row.
   **One numbering**. Pass each row's extractor `key`; the write answers
   with the ledger number each key got. Then export the ledger (`get_dd_page`
   `claimsView: "json"`), save it as the run's claims file, and hand THAT to
   the research agents. From here on only ledger numbers exist; a research
   agent confirms each row's text before grading it. Check the "names" list
   the write returns and strip any private person (see the extractor's rule).
4c. **An old-style ledger is rebuilt first**. A claims
   list written before slots can't take a new claim, so on a refresh of an
   older report do this before 4b. Dispatch `dd-claims-consolidator`
   (sonnet, no outside calls) with the report's slug. It hands back the
   complete slotted list, each new claim with `from: [old numbers]` naming
   the old rows it replaces and carrying their strongest supported result
   and its evidence. Read it, then write it yourself with `update_dd_page`
   `claims` and `replaceClaims: true`. The old rows are deleted (the change
   log keeps them), the new ones are numbered from #1, and the server moves
   every citation of an old number (findings, gaps, top claims, sections,
   grade answers, and on an operator's report its funds' O-number
   citations). The result names any old number still cited that nothing
   replaced: fix that wording with section `edits`. Do the operator's report
   and the fund's report each in their own call. Then run 4b on top of the
   rebuilt list to fill what's empty.
   **Adding or fixing ONE claim never needs a rebuild**. Once a ledger is slotted, `update_dd_page` `claims` with
   just that claim adds it (give its `slot`, and `ref` for history or
   person), and `{n, …}` changes one row; every other row is left alone.
   `replaceClaims: true` is only for turning an old, unslotted list into
   slots.
5. **The document reader first, then fan out**. First ask whoever you're
   working with: "Any documents I should use? Upload them here: <url>",
   using the "Document upload page" line from `get_opportunity`
   (2026-11-16). Tools never take files themselves: that page is the ONLY
   way a file reaches us. It records who uploaded each one, their
   confirmation that they may share it (no NDA broken), and whether it's
   visible to all members or used only for research. Carry on with what's
   uploaded: `list_documents` shows each one with its uploader and
   visibility; read it with `read_document` and cite its page on the deal's
   Documents page. A public shared link to a PDF or Google Doc can still go
   on with `attach_document_from_url`. Never cite an inbox, a Drive folder
   or a data room link directly: readers can't open them.
   Use only material the person you're working with is free to share, and
   use your judgement.
   Then dispatch
   `dd-document-reader` (wave 3, 2026-10-20: every document on the
   opportunity's Documents page, the terms as the documents state them
   against the marketing, and the claims about terms, fees, structure and use
   of funds) before the others, or at least have its document
   list and notes in hand before any agent grades a claim: the sponsor's own
   filed exhibits and attachments are what settle most "contradicted" and
   "no filing names him" questions (Step 7). Pass its notes to every other
   research agent. `research_read` keeps a stored copy of each URL, so a
   document read once is served from that copy; an agent doesn't re-read a
   long filing someone already read unless it needs a fresh copy. Then, in
   parallel:
   - one `dd-people-checker` per principal (each gets that person's name
     variants from the map, and the claims about that person: credentials,
     track record);
     **every principal gets the full set of background searches**:
     sanctions, federal courts, BrokerCheck, SEC actions and SEC full text,
     under every name variant, including a co-general partner's or advisor's
     people who appear on no filing (2026-11-16). `research_person` runs the
     whole set, every variant included, in one call (with the role and
     states, it adds the licence and patent lookups that fit). Each search
     takes seconds; a clean result is a cited answer, and skipping one leaves
     T14/T17 resting on half the team;
   - one `dd-entity-filings-checker` for all the entities (and the claims
     about money raised, fund size, licences and filings): `research_company`
     on each entity and `research_offering` on the deal run the registry,
     SEC, court, sanctions and offering lookups in one call each;
   - one `dd-business-reputation-checker` (and the claims about the product,
     partners, customers, backers, patents, market and government awards);
   - one `dd-financials-analyst` for every set of financial statements, filed
     or attached (and the claims about money, returns and AUM);
   - one `dd-track-record-investigator` for every prior deal or fund the
     sponsor claims or the map turns up (and the track-record claims):
     `research_track_record` lists the operator's past funds from the
     filings, one row per fund;
   - one `dd-property-verifier` when the deal owns, buys or builds real
     property (and the property claims) (wave 4, 2026-10-21);
   - one `dd-network-mapper`: where these people and entities show up in our
     other reports, our CRM, and shared officers, addresses and agents;
   - one `dd-return-case-analyst` for the promised return (evidence for the
     Opportunity grade's terms and return questions, C0-C13: base
     rates for this kind of deal, the plan's assumptions against comparables,
     market demand, how the return is described, fees, and the sponsor's
     earlier projections against what happened) (2026-10-23);
   - one `dd-strength-finder` (2026-10-26): the verified good news, held to
     the same bar as a problem, as evidence for the grade questions it
     touches (Operator grade: T1-T10, T12, T13, R1, R2, R4 and R8; Opportunity
     grade: B2-B4, B7, B8, C3, C6 and T11), each from a record the person or sponsor didn't
     write. Give it the people with their roles and the claims about
     experience and track record.
   A document someone sent us privately is read only once the team has
   attached it to the opportunity; until then it isn't a source. Once it's
   on the opportunity, at any visibility (confidential included), it is a
   full source: pass it to the agents like any other document.
   Pass each one only its slotted claims, by ledger number (never an
   unchecked promise that isn't due yet: no research is spent on those).
   Each hands back a result for every claim it was given (proven / filed /
   consistent / unverifiable / contradicted, with the evidence and
   source) alongside its open-ended findings: the claims are a checklist,
   not a limit.
   Each subagent gets the identity map and the source playbook, and every
   dispatch names its model (see Models). Tell
   each to return every tool-run id in full (the whole 36-character id,
   never shortened), so you never re-run a lookup to cite it.
   Each helper is one of this plugin's agents and carries its own rules;
   dispatch it by name.
   Each subagent hands back findings; none of them
   writes to the app. Their `did:` line lists every source checked with its
   result and date (they write nothing), which is what the `method` section
   is built from.
5b. **Queued lookups are pending, not results**. The research
   tools keep their own budgets (CourtListener: we stop at 4 a minute, 45 an
   hour, 115 a day; SEC: 5 a second). A lookup that can't run now is not
   tried again and again: it is QUEUED for the deal and its answer says
   "Queued (#n for <deal>): <purpose>. Expected within ~<time>. Nothing was
   called." **Run the main court searches first, before the fan-out**
   (Dec 10: CourtListener had 42 requests left for the day and ten
   agents shared them, so every court search on the people ended up queued):
   the `court_search` docket and party searches on each core person and the
   main entities go out from the main session before any research agent is
   dispatched, and the agents get what's left. Always pass `opportunity` and a one-line `purpose` on every
   research call, and tell every research agent to, so a queued lookup lands
   on the right deal and says what it was for. When one comes back queued:
   - record it as **pending** in your notes (and in `method` as "queued #n,
     not yet run"), never as nothing found, never as a check result, and
     never retry it by hand or route around it through another site;
   - carry on with everything else; the run is not blocked;
   - do NOT write, finish or grade the sections that depend on it (the
     check it would settle, the claim it would grade, the person it would
     clear) until `research_queue({opportunity})` says **research
     complete**. Write the rest of the page as usual.
   - When the deal is research complete, call
     each finished lookup again with the same arguments: the answer comes
     from our stored copy at no cost. Rewrite ONLY the sections that
     depended on them, cite the tool run each answer ends with, then mark
     the queue written up.
     That's `mark_queue_written_up`.
     A lookup that failed
     after three tries is recorded as not run, with why, exactly like a
     BLOCKED source.
   **A queued lookup is never a clean search** (the grading standard: a
   nothing-found search is yes on T14): nothing was searched, so nothing was
   found clean. Until it has run, leave the grade question it would settle
   unanswered. **Except**: T14 and T17 may be answered
   yes when the MAIN searches ran clean (the court_search docket and party
   searches on each core person and entity, sanctions, BrokerCheck) and only
   supplementary lookups are queued (opinions, spelling variants, an extra
   docket read). The answer's note names the queued ones, and a later hit
   from them reopens the answer when the queue is written up.
6. **Run what the agents couldn't.** Subagents dispatched from claude.ai may
   have only web search and web fetch, with no connector and no browser. Each
   lists what it couldn't run on its `needs:` line. Run every item yourself:
   - tool items with the connector's research tools (`research_person`,
     `research_company`, `research_offering`, `research_track_record` for
     a whole person, company, offering or track record; `research_read` to
     the last part, `sec_filings`, `court_search`, `brokercheck`,
     `sanctions_check`, `domain_lookup`, `wayback_snapshots` for one lookup);
   - JavaScript pages in the browser (Claude in Chrome or the built-in
     browser): the OTC company overview, a county assessor or recorder record,
     Google Street View of a physical asset, a reverse image search of a
     principal's headshot, a deck shared with you on Google Drive.
   Never solve a CAPTCHA yourself, and never submit a search form that sends
   data to a sponsor. **Never call a site unreachable before trying it in a
   browser** (2026-11-24): many sites refuse our server and let a real
   browser straight through (Delaware's registry, for one, has shown
   no CAPTCHA in Chrome). A lookup Claude can do in Chrome is done DURING the
   run, never left "for next time" or skipped for lack of time. A site that
   needs a CAPTCHA: ask the user then ("open this in your Chrome and click
   through; tell me when you're in") and carry on with the rest without
   waiting.
   A lookup that hit a CAPTCHA, a login wall or a "verify you're human"
   page goes on your list for the closing pass (step 8a); a question only
   the sponsor can answer goes in the report as a **gap**: what needs
   checking, where, and why it matters.
   LinkedIn stays
   public-search-only (invariant #8). Paid sources (PACER, Trellis, UniCourt,
   certified state documents) are never used and never suggested (Rules: no
   paid lookups). Add what you ran to
   the `method` section like any other check.
7. **Judge and reconcile.** This is your job, not theirs:
   - Build the **money tally** (every number in the marketing against every
     number in a filing) and grade every claim on the ledger from the
     agents' results (proven / filed / consistent / unverifiable /
     contradicted, each with its evidence; "partly" is retired, see Rules).
     No claim may be left unchecked
     (except a promise not yet due): run what's missing yourself.
     Drift over time is a finding: a return target that moves from "2 to 3x in
     5 years" to "4x in 3 years plus an IPO".
   - **Two ledgers, no double counting**. **What they
     claim** is the claims ledger: everything the sponsor says and how it held
     up. A contradicted claim, and drift between versions of a claim, live
     ONLY there, as claim results. **What we found** is the research findings
     list (`findings` in `finish_dd_run` / `revise_dd_report`): only what
     background research turned up that the sponsor did NOT say. Never record
     the same fact in both. If the sponsor said it, it's a claim; if they
     didn't, it may be a finding. **Before keeping a finding, check it
     against the ledger**: if it rests on the same fact a
     claim is graded on (e.g. "a university owns the patents" against a claim
     of "our own technology"), the detail goes into that claim's evidence and
     the finding comes off. What's still unknown (no public licence) is a gap.
   - **Contradicted, not critical**: a sponsor's false statement to a regulator outside
     securities (telling a state utility commission it was authorised
     elsewhere) is a contradicted claim, not a critical issue. A count claim
     ("46 states") that can't be tied to a denied or missing state today is
     unverifiable, even if an earlier version was false; the earlier false
     statement is its own contradicted claim. A Form C related-party answer
     that leaves out amounts its attached audit shows is a contradicted claim,
     not a finding and not critical, since the audit discloses them. "No
     fines or penalties" is contradicted by a consent order that requires a
     payment, even when each side pays its own costs.
   - **The sponsor against its own documents is a claim result**. When the sponsor's marketing and its own documents (terms, PPM,
     deck, filings) disagree, that is a result on the claims ledger, cited to
     the document. A finding needs something the sponsor did NOT say: a
     third-party record, a regulator, a court, an undisclosed fact. If a
     sponsor's pitch promises a payment to its users and its own terms say it
     is not obligated to make any such payment: contradicted, cited to the
     terms, not a finding.
   - **A structure the sponsor discloses in its own PPM or operating
     agreement is terms, not a finding**: who
     controls the fund, an affiliate paid by it, a conflict the document
     names. It goes in the terms section, and the grades weigh it there. It
     becomes a finding only when something outside the sponsor's documents
     adds to it (a regulator, a court, an undisclosed related party).
   - **Count only sources the sponsor stands behind**. Material no live page visibly links to (URL guess, sitemap-only, search-engine deep link, a link hidden in the code), material for another fund, and Wayback captures of sponsor pages are background: leads and Staff notes only, never the basis for contradicted, a finding, drift or a question to the sponsor, and never cited on the member-facing report. Set `foundVia` on every reference. "If it's not really linked in a public way anywhere, I just really don't care about it."
   - **Check the sponsor's own exhibits before grading contradicted**. Before grading a claim contradicted, or writing that no
     filing names something, search the sponsor's own filed exhibits and
     attached documents (the document reader's notes) for the same point.
     On one report, a launch date looked wrong against the app store's
     earlier release date, but the sponsor's own filed deck showed the date
     referred to a later version (a different product); and "no filing names
     him at" three former employers was wrong, because the founder's LinkedIn
     printout was attached to the same Form C.
   - **Promises that missed their date**. A forward-looking
     claim that missed its date keeps a status for what was promised
     (usually unverifiable) and gets `promiseOutcome` late or broken.
     Contradicted is only for a statement about the past or present that a
     record shows is false. When the outcome isn't public, leave
     `promiseOutcome` unset and say so in the note, never "pending" with a
     past due date.
   - Label each finding with one **area** and one **level**. The subagents
     suggest both; you decide. Confirm or discard name matches on the
     evidence the people-checker gave. The four areas, with their connector
     keys (the old "claims" and "drift" areas are retired and refused):
     - Legal & regulatory (`legal`): court, regulator, sanctions or licence
       actions on the people or entities.
     - Disclosure (`disclosure`): what's left out. Known bad facts omitted,
       SEC filings missing or late, information not provided.
     - Track record & money (`money`): what really happened to past deals,
       fund sizes against filings, financial-statement quality, how the money
       moves.
     - Conflicts & control (`conflicts`): who benefits and who decides.
       Affiliate fees and sales, a manager who can't be removed, voting
       control.
     Business and strategy risk is not an area. It can't be tested, so it
     stays in the business section's prose.
   - The two levels. **Critical**: a court or regulator found fraud or a
     securities violation, or barred someone; or a known material bad fact
     is left out where it plainly belongs; or the money can't work as
     described (payouts budgeted from new capital). **Minor**: everything
     else.
     **"Securities violation" here means a FRAUD-BASED finding, a bar, or a
     suspension that is current or was imposed as a sanction for fraud**
    . Every other
     regulatory action is Minor with the facts stated: a FINRA AWC for late
     filings, Reg BI, net capital or supervision, a fine, a censure, a
     suspension already served. BrokerCheck and FINRA mark whether a
     sanction is a final order based on fraudulent conduct; read it. When
     you can't tell whether a finding was fraud-based, it's Minor, with what
     the order says. Examples: a placement agent's AWC for Reg BI and late
     private-placement filings (FINRA marks it not fraud-based) is Minor. A
     business-line suspension of an affiliate, sustained by the SEC with the
     petition for review denied, stays Critical, shown to members as "Significant". The sponsor's own documents contradicting what it tells investors
     is a contradicted claim on the ledger, not a finding (see above).
     **The test: if a clerical or innocent explanation is plausible, it's
     Minor.** It never lowers a critical fact: the sponsor's filing and its
     controlling document stating different numbers investors pay or
     receive is critical fact 6 in the grading standards even when a
     drafting error is plausible.
     **"Left out where it plainly belongs" needs a rule that reached it**.
     Before calling an omission Critical, name the
     rule or form item that required the fact AND confirm the event falls
     inside its look-back window: Form 1-A Item 10(d) asks about a
     receivership or bankruptcy only within five years; a Reg CF bio
     (17 CFR 227.201(b)) covers three years of business experience; the
     bad-actor look-backs are Rule 506(d) and 227.503. Also check WHEN the
     person first appears in a filing. If no item reaches it, it's Minor,
     and whether a general "not misleading" provision (227.201(y)) reaches
     it is a question for counsel, written as such. On one report, a COO's
     earlier receivership at another company was graded Critical, but no form
     the issuer filed asked about it; regraded Minor (Legal). Don't tell the reader
     how worried to be; the area and the level are the label, and the
     evidence does the rest.
   - Keep **issues** (bad information) and **gaps** (missing information)
     apart: that is the reason the report has two lists.
   - **A missing document is a gap, not a finding**.
     Information the sponsor hasn't provided yet (an SPA, subscription
     documents, a cap table, risk factors in a teaser) is a GAP with a
     request, not a finding, unless a rule required it in that document or
     the sponsor told investors it was there. A deck that says "investment
     terms and subscription materials are available directly from" the
     company is a teaser deck; a teaser deck is not an offering document, and Rule 502(b)
     requires no specific information when every purchaser is accredited.
   - **A missing filing is an issue only if a rule required it**. Name the rule and the fact that triggered it before calling an
     absent filing an issue. Reg CF: a Form C-U is due only when the offering
     reaches 50% and 100% of target, and a Form C-AR only from an issuer that
     sold securities (17 CFR 227.203), so a campaign that never hit target
     owes neither. Rule 506: a Form D is due within 15 days of the first
     sale, but a missing one doesn't by itself remove the exemption; Rule 507
     disqualifies only an issuer under a court order. A Section 4(a)(2)
     offering needs no Form D. If the trigger isn't shown, it's a gap with a
     question for the sponsor, not an issue.
   - **A missing filing and a false claim about it are two things.** The
     missing required filing (its rule shown) stays a Disclosure finding. If
     the sponsor ALSO says it filed, that statement goes on the claims ledger
     as contradicted. Record both; neither replaces the other.
   - **Missing registration facts go under Disclosure, not Legal**, when no
     regulator has acted (for example no Form ADV for a pooled-fund
     manager). Legal is for actions, orders, suits and sanctions.
   - **What is NOT drift and not an issue**. The test is
     whether a reader would be misled. Not drift: plausible growth over time
     (a catalogue of 100M, then 130M, then 150M songs); a store listing or old
     page that lags the website; differences within the error of an honest
     count (one of 11 vs one of 12, when there's no official list); normal
     app-store pricing above web pricing. Not an issue: marketing phrasing
     that a legal document defines differently. Put these in the section text
     or as a sponsor question, never on the issue list.
   - **Define the measure once** before grading a family of claims that are
     versions of one statement ("the first new service of its kind in almost
     a decade / well over a decade / almost 15 years / nearly 20 years"). Write
     the measure in the `claims_ledger` note ("new = a new service, not a new
     country; rebrands don't count") and grade every version against it. If
     the sponsor's meaning is unclear, say so and grade against the reading
     fairest to the sponsor. A claim whose exact wording we don't have (a
     paraphrase from a private conversation) is never graded contradicted.
   - **The sponsor repeating itself is not verification**.
     Their own pages, app-store listings, press releases (even when a trade
     outlet carries them), paid wires (PRWeb, Marquis, GlobeNewswire),
     sponsored pieces, and the founders' own interviews are ONE statement, no
     matter how many times it appears: grade it **unverifiable**.
     **Consistent** needs an outside source that fits; **proven** needs an
     independent record. A trade story that says it was written from the
     company's press release is the press release.
   - **An ad you couldn't open** (2026-12-10). When a run can't
     read the ad itself (no browser, the Ad Library refused), the terms it
     advertised (price, minimum, a "proposed" dividend) are graded
     **unverifiable**, resting on the team's record of the ad. A "proposed"
     dividend is not a promise: don't give it a due date of our own. An
     advertised offering with no Form D, and no first sale or exemption shown
     anywhere, is a **gap**, not a finding.
8. **Write the text on the living page** with `update_dd_page` (2026-10-19).
   The report is one page per opportunity, edited in place like a Wikipedia
   article: sections, numbered references, and a change log that keeps every
   previous text. A run edits what changed; it doesn't rewrite the page.
   - **Sections.** The standard sections (the Overview's nine: summary, thesis, key people, sponsor alignment, ways you could lose money, where the money goes, SWOT, surprises and difference makers; then the 14 research sections) always exist
     (`get_dd_page` lists each one's hint). Add a section a deal needs (say
     `insurance`, "Insurance coverage") with a lower_snake_case key, a title and
     a position between the standard ones (10, 20 ... 140; 5 to 9 are the Overview's own). A section with
     nothing is still written: `status: blank` with what was checked
     ("checked BBB, Trustpilot, Reddit: nothing found" is a result). One that
     couldn't be checked is `blocked`, with why.
   - **Operator sections go to the operator's report** (2026-11-05):
     `identity`, `people`, `entities`, `track_record`, `reputation` and
     `key_people` are written to the operator company's slug, every other
     section to the fund's. Where the tab list below names them, read it as
     "the operator's report, read live on the fund's page".
   - **The Research tab replaces the wiki Overview** (2026-11-05). It is
     built from short insights, each written once:
     - `three_operator` and `three_history`, on the operator's report: three
       things to know about the operator, and about its history;
     - `three_fund`, on the fund's report: three things to know about this
       fund;
     - `who_it_suits`, on the fund's report: one or two sentences on which
       investors the stated terms fit (minimum, hold, income or growth,
       liquidity), stated as fact from the terms, never advice. It states
       facts of the structure (the minimum, liquidity, accreditation, how
       money is paid out), never "should invest" or a suitability call;
     - and the sections below (thesis, alignment, ways you could lose money,
       where the money goes, SWOT, claims chart; `key_people` comes from
       the operator's report).
     The three-item ones are numbered, at most three, each one cited, facts
     only (same form as `surprises`).
     **Write every one of them for a ninth grader**. The Research page is for a member deciding whether to look
     closer; the detail and every source live on the report's tabs. So:
     short sentences and everyday words; say why the fact matters to
     someone putting money in; round the numbers ($3.9 million, about 24
     investors) and write dates as words (March 2026, never 2026-03-11);
     no form numbers, rule names or legal terms unless you say what they
     mean in the same sentence ("a filing with the SEC called a Form D").
     A bold point plus one or two sentences is the most any item gets; the
     page puts the bold point on its own line and the sentences under it,
     so make the bold point a short title (a few words), not a sentence.
     **`summary` has a fixed shape**: one or two short sentences on
     what the deal is and who is behind it, then at most three bullets,
     each `**Short title.** One sentence.` Nothing more; the detail is on
     the report's tabs. Cite exactly as before: the Research page
     hides the citations and the report shows them. The grade columns'
     reasons are worked out from the grade answers, so there is nothing to
     write for them. An insight shows a staleness marker
     when it is older than the detailed sections it summarizes: **whenever
     you change those sections, refresh the insight in the same pass.**
   - **The opportunity wiki** (2026-10-23). The page now shows as a tabbed
     wiki at `/opportunities/<slug>/wiki`, organised around what an investor
     asks, not around how we research. Each section lives on one tab, and
     `get_dd_page` lists the outline by tab. Where a finding belongs:
     - **Overview: the same short set on every deal**. Since 2026-11-05 it is the page an investor
       reads to say "yep, that's good". In this
       order and nothing else: **At a glance** (the header image, the
       `summary` section's 3 to 4 sentences, the research-run line), then
       `thesis`, `key_people`, `alignment`, `loss_risks`, `money_flow` (the
       investor sections, step 3 of the wiki pass), the `swot` (four short
       lists), `surprises` (the top three facts most likely to surprise
       someone who read only the pitch), `difference_makers` (the three facts
       the outcome most depends on), and **Research highlights** (from
       `set_dd_key_points`, step 8d). Each investor section is a couple of
       bullets that summarise a tab; the page links each one down to its full
       section, so never copy a tab across.
       Any other section sent with `tab: "overview"` is refused. Facts only,
       as everywhere: no "this makes it a good deal".
     - **Findings**: `flags` (research findings), with the full write-up of
       every finding, the full Confirmed list and the full Gaps list from the
       header. The findings count shows once, in the research highlights.
     - **The deal**: `terms`, `offering`. **Team**: `identity`, `people`,
       `entities`. **Track record**: `track_record`, `reputation`.
       **Claims**: `claims_ledger`. **Business model**: `money`, `business`.
       **Return case**: `market`. **Questions**: `requests`. **Sources**:
       `method`. **Staff notes** is the team's own (staff checks, the change
       log, the runs). **Top claims** and the level chart are on Claims.
     - **A section the deal needs never goes on the Overview.** Give it a
       `tab`: properties, factories, plants, projects and sites on
       `business_model`; networks, connections and relationships on `team`;
       anything else on `deal` (which is also where a custom section with no
       tab lands). **The fund's own vehicle, structure or family (its LLC,
       SPVs, feeders, the series it belongs to) is always on `deal`, under
       `terms`** — never on Team, even when it names the people behind it. It may sit under a section on the same tab with `parent`
       (one level; e.g. `ground_lease` under `terms`). `position` orders
       sections within a tab.
     - **Write a `summary` on every section you write EXCEPT the Overview's
       own (`thesis`, `key_people`, `alignment`, `loss_risks`, `money_flow`,
       `swot`, `surprises`, `difference_makers`)**, which have none (they show in
       full on the Overview; the writer refuses a summary there, send `""`):
       one or two cited sentences (600 characters at most) that say what the
       section found. It shows above the section; the body sits behind "Show
       full section". An existing section can be sent with only `summary`,
       no body.
     - **Who reads a section is fixed, not chosen**.
       Every section members can read on the Research tab and in the report
       is for members; only the Staff notes tab is team-only, and method notes
       are always hidden from members. Don't pass `audience` (it is ignored).
       Members still read nothing until the deal is on the site (Listed or
       Unlisted) and a run is finished, so anything that must stay with staff
       goes in Staff notes, never in a member section.
       A section written before 2026-11-06 and stored as team stays team
       until it is written again; re-sending it (even unchanged) opens it to
       members and runs the members' checks. Fix any warning first.
   - **The wiki pass** (2026-10-23): the summaries, the overview sections,
     the Q&A lists and the header image, written to the standard below.
     Your run writes all of them as it goes; the items
     below are the standard for each.
     1. **Read it a tab at a time.** `get_dd_page` with `tab: "overview"` (then each other tab) returns
        that tab's sections in full with the references they cite; a long
        tab comes in parts (`part: 2` …), and the answer says which. Never
        read the whole page at once: it is over the tool result limit.
     2. **A summary on EVERY section except the Overview's own** (all but `summary` on that tab) **and the Q&A lists** (`requests`, `interview_questions`, `investor_questions`: the writer refuses a summary on them), blank and blocked ones included
        (send `{key, summary}` with no body): one or two cited sentences
        saying what the section found, or for a blank one what was checked
        and that nothing came back, for a blocked one why it couldn't be
        checked.
     3. **The overview sections**, written from what the page already
        cites (a new source only if it's needed and public).
        **These are SUMMARIES, not the research.** The
        wiki is the sourced research; the summaries (`summary`, `thesis`,
        `who_it_suits`, the three "3 things", `key_people`, `alignment`,
        `loss_risks`, `money_flow`, `swot`, `surprises`, `difference_makers`)
        show on the opportunity's or operator's Overview and never in the
        wiki. So:
        - **Write them LAST**, after every other section of the run is
          done, from the finished wiki. Never put a fact in a summary that
          the wiki doesn't already carry with its source.
        - **A citation on every line isn't required**: they summarise cited
          research. Cite where it's cheap and helps a reader; never add a
          source just to cite a summary.
        - **Rewrite one when it's marked stale**: the app marks a summary
          "may be out of date" for staff when the wiki changed after it was
          written.
        - **Every summary shows on the Overview**, so one that isn't worth
          an investor's time isn't worth writing.
        **The Q&A lists, written with the summaries.**
        They show on the opportunity's Q&A page, never in the wiki:
        `requests` (the questions and documents to request), and two new
        ones, `interview_questions` (up to five numbered questions we'd ask
        the operator in an interview) and `investor_questions` (up to five
        numbered questions for someone already invested with this
        operator). Neutral, one line each, no summary.
        - `swot`. **No summary**: the writer refuses one.
          - **What each quadrant means.** Strengths and weaknesses are about
            the deal itself: its people, track record, terms, money and
            documents. Opportunities and threats are outside the sponsor's
            control: the market, competitors, regulation, partners, the
            economy.
          - **Themes, not a list of facts; the TOP THREE.** Re-read the whole
            wiki first, every tab, before writing a word. A bullet is a point
            that comes up again and again across the sections (the team, the
            claims, the business model, the return case). List every theme
            you see, merge the ones that make the same point, rank them, and
            keep the top three per quadrant, strongest first. At most three:
            the writer refuses a fourth. Don't label them "top 3"; the list
            just is the top three.
          - **No loaded adjectives**: not "cheap
            housing stock" but what the record shows ("assessed at about
            $X per home [n]").
          - **Every bullet starts with a bold point**: one short sentence
            saying WHY it belongs in that quadrant, the consequence a reader
            should take away. Then the cited facts that prove it. Facts that
            make the same point share ONE bullet; never one line per fact.
            Bad: "Acme Homes cut about a quarter of its staff last year
            [21]." Good: "**Peers in the sponsor's industry have
            struggled.** Acme Homes, a well-funded competitor, cut about a
            quarter of its staff last year [21], and a second competitor
            shut down [39]."
          - **The bold point is still a fact**, never advice or a rating:
            "Permits may come site by site" is fine; "this is risky" or
            "avoid" never is.
          - **No fact in two quadrants.** A weakness isn't repeated as a
            threat; put it where it fits best.
          - **Name who a third party is** when it isn't obvious ("Acme Homes, a
            competing builder").
          - Exactly these four headings, each followed by `- ` bullets:
          ```
          ### Strengths
          - **<why it's a strength>** <the cited facts> [n] [n]
          ### Weaknesses
          - **<why it's a weakness>** <the cited facts> [n]
          ### Opportunities
          - **<why it's an opportunity>** <the cited facts> [n]
          ### Threats
          - **<why it's a threat>** <the cited facts> [n]
          ```
          The member page reads these four headings into its 2x2, keeps the
          bold point, and drops the [n] markers there; the wiki keeps them.
        - **The investor sections** (2026-11-05), written AFTER every
          other tab is current, because each one summarises them. Short:
          a member should read all five in a minute. No summaries; cited;
          facts only, with the one stated line `alignment` ends on.
          - `thesis`: one bold line, what has to be true for investors to
            make money. Then two or three `- ` bullets, each a key
            assumption set against a conservative case from the sources:
            `- **Oil at $80.** The model assumes $80 [n]; the five-year average is $68 [n].`
          - `key_people`: one `### Name, role` per principal (the people
            who decide or fund the deal, the same core as the grades; the
            page shows each as a card, with their photo and a link when
            they're TAGGED on the report with `tag_dd_report` and the heading
            name matches the profile's name exactly, so tag every one and
            write the name as the profile has it), each
            with these five `- ` bullets, in this order: **Experience**
            (years doing this kind of deal); **Prior deals** (how they
            turned out, saying which are filed and which only claimed);
            **Record** (regulatory, court and BrokerCheck: "clean" with
            what was searched, or the one-line fact); **Own money in**
            (stated, filed, or not stated);
            **Paid by** (how they're paid on this deal). Draw it from
            `people`, the staff checks and the Operator grade answers; it doesn't
            replace the Team tab.
          - `alignment`: `- ` bullets for every fee and promote (what, when
            it's earned: at investment, during the hold or at exit, and on
            what base), whether the sponsor is paid even if investors lose
            money, the sponsor's co-invest, and the hurdle against the
            promote. Then ONE last line, bold: **Aligned**, **Partly
            aligned** or **Paid regardless of outcome**, then the fact that
            decides it ("**Partly aligned.** The 2% fee is paid on committed
            capital whatever the outcome [n]; the 20% promote only above an
            8% return [n]."). It's a reading of the terms, not advice.
          - `loss_risks`: the top THREE ways an investor could lose money
            on THIS deal, numbered, worst first (the writer refuses a
            fourth). Only risks of losing money, specific to the deal (not
            "markets can fall"). Each:
            ```
            1. **The risk, in one line.** What happens and why [n]
            - Protection: collateral, reserves, diversification, contract terms, or "nothing stated" [n]
            - Warning signs: what a member could watch for that it's starting (late reports, a missed distribution, a lender change)
            ```
            Then one line: the most an investor could lose, and whether a
            total loss is plausible, with why. Cite the findings and claims
            behind each risk; this is the researched, ranked version of what
            key question 9 states.
          - `money_flow`: `- ` bullets: **Concentration** (how many
            properties, companies or loans the money goes into, and the
            largest one's share); **Use of money** (per the offering
            documents, set against the pitch, naming any gap); **To the
            sponsor** (any money that goes to the sponsor or its affiliates,
            with the amount, or "none stated").
          - A fact a section can't establish is written as what's missing
            ("Own money in: not stated in the documents or the interview"),
            never left out: the gap IS the answer.
        - `surprises`: the three facts most likely to surprise someone who
          read only the pitch. They skip the research highlights' issues:
          unexpected, not wrong. **No summary.** Numbered, one or two cited
          sentences each:
          `1. **Short title.** Sentence. [n]`
        - `difference_makers`: the three facts the outcome turns on, each
          framed as what it turns on, then what the sources show today, same
          numbered form. **No summary.**
          `1. **Short title.** What the outcome turns on. Today: what the sources show. [n]`
        - Facts only in all three: no verdicts, no "this makes it a good (or
          bad) deal".
        - **The research highlights** (step 8d's `findings`, `confirmed` and
          `gaps`) when the report has none yet: they finish the Overview.
        - **Any custom section still on the Overview** moves to its tab
          (`{key, tab}`, no body), by the rule above.
     4. **A header image**, when the opportunity has none:
        `find_hero_images({identifier: <the opportunity's slug>})` reads the
        sponsor's site on our server and lists candidates with their real
        sizes; pick the deal's own picture (the property, the product, the
        team; never a logo or a stock photo; a photograph with no words on
        it, from the sponsor's own site or press kit, no charts or busy
        graphics). Never replace an existing header without asking. Nothing
        clearly right: leave it and say so in the hand-back.
        The header image of the deal is yours to set:
        `set_image` with `imageUrl` and `source` = the page (it is always
        the header). If it can't fetch the picture (the site blocks our
        server), give the image link and the page in your
        hand-back.
     5. **People and companies tagged correctly** with `tag_dd_report`
        (right role, `companyType` on every company on a team run, the structure recorded
        with evidence as in step 4); `untag_dd_report` a record tagged by
        mistake.
     **Not part of the pass yet:** deal-type fields (they don't exist yet).
   - **Cite every fact, Wikipedia style.** Put the number after the sentence:
     "Form D filed 2023-10-24 [5]." For a source not yet on the page, add it in
     the same call under `references` with a short `label` and cite it as
     `[r:label]`; the server numbers it and rewrites the text. A label works in
     any later edit too. A URL already on the page keeps its number, so
     re-adding it is harmless. Give each source a `title`, and `publisher` and
     `publishedAt` when you have them. **Never invent a placeholder date**
     (2026-01-01, the first of a month) for a source whose exact day you don't
     know: send only what's real (`2019`, `2019-03`) or set `datePrecision`
     (`day` | `month` | `year`), and for a source with no date at all send
     `datePrecision: "none"` with no `publishedAt` (it reads "undated"; a year
     shows as "2019", a month as "Mar 2019"). For a search that found nothing, cite
     the tool run (`tool-run:<id>`), never the site's empty search page. A
     section citing a tool run may be opened to members: they read it as
     plain text ("Searched OFAC sanctions lists on Oct 24, 2026 for "Acme
     Capital": nothing found."), with no link.
   - **A search that found nothing is cited as the tool run, never the search
     page.** `research_person`, `research_company`, `research_offering`,
     `research_track_record`, `brokercheck`, `sanctions_check`, `adviser_firm`,
     `court_search`, `domain_lookup` and `state_registry` keep every answer, a match or nothing
     found, and end it with "Cite this run: tool-run:<id>". Cite that (a
     reference with `url: "tool-run:<id>"` or `toolRun: "<id>"`): it becomes
     our dated, staff-only copy of exactly what came back. A link to the
     site's search page (BrokerCheck, IAPD, OFAC, CourtListener, a state
     registry) shows only an empty form to anyone who opens it later, so it
     proves nothing. A no-match you searched by hand on a site with no tool
     goes into the text as what was searched, where and when, with no link to
     the empty search.
   - **Fix by editing.** For one wrong sentence, send `edits: [{old, new}]`
     against the stored text (citations read as [n] there). `old` must occur
     exactly once. Read the section with `get_dd_page(sections: [...])` first.
   - **Read the result.** It lists paragraphs that state a figure with no
     citation, and sources nothing cites. Fix both before finishing: cite
     them, or mark an unused source superseded with `mark_dd_reference`.
   - **Quote only words you have seen on the page.** A quote comes from a
     verbatim page, or from a scanned page you read yourself (`pageImages`). An
     older stored copy labelled summarised is paraphrased until checked
     against the PDF (the citation checker grades it).
   - **Never copy live data into the text.** Who's tagged, the deal's terms on
     its page, our CRM: the page shows those itself. Names of tagged people
     and companies are linked when the page is shown, so write them plainly.
   - **The claims ledger: what the sponsor says, and how strongly it holds
     up** (claims v2, 2026-10-20; slots 2026-11-12). Send `claims` in
     `update_dd_page`, one row per filled slot (Step 4b). Each row has:
     - `slot` and, for `history` and `person`, `ref`;
     - `claim` (ONE headline sentence, 300 characters at most: the
       statement that would move a grade) and `quote` (their clearest
       statement of it, exact words). The rest the sponsor says about that
       slot goes in `evidence` as context;
     - `statedIn` ("deck p.4", "website", "Form C") and `statedAt` (give only
       the precision you have: `2025-05` for a month). `statedIn` is always
       a public place or a document attached to the opportunity. A claim made
       only to us (an email, a call) is not on the ledger: it goes in Staff
       notes, and research tests its public version if there is one. Existing
       "Said to Investor Collective" rows are moved off the ledger when the
       report is next rebuilt (2026-11-13; replaces task f39698ed decision 1);
     - no `weight` on a fixed slot (always material); an `open` claim may be minor;
     - `type`: money_raised, track_record, fund_size, patent_ip, partnership,
       backer, credentials, licence, product, market, promise, other;
     - `status`, how strongly it holds up, strongest first: **proven** (an
       independent record: an audit, a court or regulator record, a USPTO
       patent, the counterparty confirming it publicly) · **filed** (stated to
       a regulator, such as a Form C or Form D, but not independently checked)
       · **consistent** (fits what we found, not confirmed) ·
       **unverifiable** (say what was checked) · **contradicted** (say by
       what) · **unchecked** (listed, nobody has looked yet; the default).
       Graded on the headline statement alone (Rules). Proven, filed,
       consistent and contradicted must cite a source. The old single grade
       "verified" and the retired "partly" are refused on new writes;
       regrade them;
     - `provableAt`: where it could be checked ("USPTO", "EDGAR Form D", "the
       partner's own site");
     - a promise (a forward-looking claim: "production by Q3", "closes by
       year end") carries `dueBy`; on a later run set `promiseOutcome` to
       kept, late or broken against the record (grading: Step 7).
     Log every filled slot, including the ones that held up: the count is
     what makes the issue count mean something ("6 claims: 4 proven, 1
     contradicted, 1 unverifiable"). Drift (the same thing said differently in two
     places or on two dates) stays inside its one claim: say both versions in
     `claim` and grade the claim on it. **A report can't be finished while a
     material claim is still unchecked.** Claim numbers never change,
     so link each issue and gap to the claims it rests on with `claims: [n]`
     in `finish_dd_run` / `revise_dd_report`. Use the `claims_ledger`
     section's text only for a short note above the table, if any.
   - **Sources: public, or a document on the opportunity. Nothing else**
    . Cite a public source by its link, or a document
     attached to the opportunity by its Documents page. Never cite or name
     private material: emails, call notes, Gemini transcripts, forwarded
     files, CRM notes, a Google Doc or Drive link, a data room. Never say who
     forwarded or sent anything. The connector refuses those links and our
     own pages (except an opportunity's document pages). Private material can
     still tell you where to look. A fact that rests only on it is left out of
     members' text: if it matters, it goes in a Staff notes section (tab
     "staff"; an operator's report takes one too, since 2026-11-13). Members'
     text NEVER says the sponsor told us, wrote to us or stated anything to
     Investor Collective, in any wording: "per the sponsor" is replaced by the
     source where they said it in writing (their site, the Form D, a podcast,
     or a document of theirs on the opportunity, confidential included), and
     a statement with no such source (a call, an email nobody filed) isn't in
     members' text at all. update_dd_page warns on these phrasings. If the document was given
     to us for this deal, it goes onto the opportunity through the upload
     page (step 5), then cite it (conclusions only, below).
     A source already cited that breaks this rule is
     withdrawn with `mark_dd_reference` (`status: withdrawn`), which erases it
     for good, and the sentence is reworked.
   - **Confidential documents: members read our conclusions, never the
     document**. A document on the opportunity is featured, listed
     for members, or confidential (list_documents says which). Use a
     confidential one in the analysis like any other: read it in full, grade
     from it, put its statements on the claims ledger. In everything a member
     reads (report sections other than Staff notes, the summary, key points,
     claim text and evidence, FAQs, highlights), write what WE concluded:
     - OK: "The offering documents we hold set a $100,000 minimum, lower
       than the $250,000 on the live page." "The fund charges a 2% yearly
       management fee plus fees on each purchase, loan and sale." "No
       audited statements were provided." "The operating agreement's profit
       split differs from the one on the offering page."
     - FINE in member text every time, even when the only source is a
       confidential document: property
       addresses, site and project names, the city or neighbourhood, and
       unit counts (where the properties are is never the confidential
       part); how ownership is structured (a joint-venture partner holds the
       site, the fund controls the venture); the instrument, the minimum,
       the profit split and the headline terms (target return, term, each
       fee by kind and its headline rate); whether there is a borrowing cap,
       cross-collateralised loans, guarantees, a redemption right, audited
       statements; and what the documents don't show.
     - Staff notes only: quotes and the document's wording, page and clause
       numbers (p. 11, OA 7.05(a), Exhibit B), the fee schedule line by line,
       detailed model figures (sensitivity and stress cases, pro-forma
       lines, per-property equity), loan-level figures (rent rolls, borrower
       lists), names of private counterparties who aren't public, and
       anything that would let a reader rebuild the document.
     - Worked example (a multifamily fund). Member text: "The fund plans to
       start with three apartment sites in two neighbourhoods, each held by
       a joint-venture partner and to be put into a venture the fund
       controls. Loans can be cross-collateralised across properties, and
       the documents cap borrowing fund-wide." Staff notes: "PPM Exhibit B
       lists the first site at $2.8M fund equity (deck p.11 says $4.1M);
       leverage cap lesser of 75% LTC or 65% of stabilised value (PPM p.13);
       OA 7.11(b) unit pledge."
     Cite the document by its page address with no page number (the
     reference's note may carry the page for staff). Members who follow it
     see "Confidential document. Ask the deal operator for a copy." and
     nothing of its content. update_dd_page and the FAQ tools WARN when
     member text repeats ten or more words of a confidential document or
     points at a page or clause: restate it as a conclusion. A private email
     from the sponsor is never cited by a Gmail link.
     A document the sponsor PUBLISHED (filed with the SEC, or linked
     from its live site) is a public source: quote and cite it like any
     other.
     A fund's report may cite its SISTER funds' documents (same operator,
     2026-12-01): one shared PPM filed on one fund serves them all. When the
     source is a sponsor document on file, name the document, not the
     sponsor: "The offering documents say…", "The fund's deck states…".
     "Per the sponsor" or "the sponsor told us" still trips the phrasing
     warning, by design: it reads as something said privately.
   - **What the deal operator gives us is evidence**. Anything the operator
     gives us as part of its pitch (a deck, tear sheet, PPM, term sheet,
     investor letter, an email) is the operator's material and is used in due
     diligence, even when it says "confidential" or "not for distribution",
     came by email or DocSend, or the operator won't publish it. That is what
     it was given to us for: list_documents and read_document say "shared by
     the deal operator for our due diligence" where the team has recorded it.
     So: read it in full; answer the grading questions from it (it is the
     operator's documents group, as any document is); put its statements on
     the claims ledger, graded by outside evidence like any claim; answer
     FAQs from it (`sourceType: sponsor_private`, the source naming the
     document); and write about it in members' text as our conclusions
     (above), with Staff notes for word-for-word passages, page numbers and
     granular figures. A sponsor who shares its full
     materials with us is being forthcoming, and that is itself worth a line.
   - **Write the `summary` section**: 3 to 5 sentences in plain English, shown
     first on the report. **The first sentence says what the company is and
     what it's raising for** ("Acme, Inc., a Delaware company formed in
     2019, runs a consumer app and is raising from accredited
     investors"). Then the few facts that matter most, each cited, written
     for someone opening the report for the first time. **No counts** (issues,
     claims, proven, unverifiable): the page shows those itself right below.
     No internal grades or jargon. Facts only. Keep it current on a refresh.
   - What goes where: the `flags` section holds the write-up behind every
     issue (area, level, evidence, critical first); `requests` the documents
     and questions for the sponsor; `method` (on the deal's report, with the
     operator's searches under "Operator searches") every source checked and
     what was blocked. Pass `researched: true` on the run's writes.
   - **An older report** (text from before Oct 19) moves onto the living page
     on its first write: its sections come across as they were and each
     section's old source list becomes numbered references, uncited. Cite them
     as you edit; a source the text doesn't use gets marked superseded. Its
     old pipe-table ledger moves into rows (`claims`), and the table is then
     cut from the `claims_ledger` text.
8a. **The closing pass: sites that wanted a person.** Through the whole
   run, keep a list of every lookup that stopped on a CAPTCHA, a login
   wall or a "verify you're human" page: the site, the exact search, and
   what it would settle. Before writing any of them up, try every tool that
   could answer it another way (`research_company`, `research_person`,
   `state_registry`, `licence_lookup`, `uspto_lookup`, `pcaob_auditor`,
   `court_search`, `sec_full_text`, `research_read` on a court opinion).
   Then, once the writing is done and before the citation checker:
   - **Say how many are left and which**: one line each, the site and what
     it would settle, the ones that could change a grade first.
   - **Ask whether they'd like to do them now, in their own browser.** If
     they use Claude in Chrome, you can do them together there; if not,
     they can open each page themselves and tell you what it shows. Never
     suggest changing any Claude setting to get there.
   - **If yes, one at a time**: the page and the exact search, wait for
     the result, then write it in with its source (the page, the search,
     the date; a saved copy of the result page as a document when they can
     make one) and re-answer any grade question it settles.
   - **If not, or for the ones they skip**: each goes in the report as a
     **gap**: what needs checking, where, and why it matters. Name them in
     `method` too.
   File few gaps: a low-impact registry confirmation (is the LLC active in
   Delaware) is a line in the gaps, never a long list. A question only the
   sponsor can answer is a gap from the start, and stays in the `requests`
   section, the readable list of questions for the sponsor.
8b. **Check every citation.** Dispatch `dd-citation-checker` once the text
   and claims are written, split by REFERENCE COUNT (on one report with 117
   references, one of two checkers ran out of budget after about 45):
   one checker up to about 30 references, two up to about 60, three up to
   about 90, and so on (a checker given more than that has run out
   halfway). Split BEFORE dispatching, never after a
   checker runs out. Give each an explicit list of reference numbers to open, in this
   order: the sources behind the findings and the summary, then contradicted
   and proven claim rows, then the rest. Each checker hands back the
   reference numbers it did NOT open; send those to a follow-up checker
   before 8c. **A long source gets its own checker**: any reference with more than about 3 parts goes to a checker
   of its own, with the sentences that cite it and the parts that hold the
   cited figures. **A PPM or offering memo over about 40 pages always gets its
   own checker**, and that checker reads the EXHIBITS against the
   body: a memo's own exhibit often contradicts it (preferred equity vs
   mezzanine, "at all times" vs "no more than", "no bridge loans" vs a bridge
   facility). Writers check exhibits against the body too, and a clash
   inside the sponsor's own document is a claim result (contradicted or
   partly), never smoothed over. Inside quotes keep the document's exact
   words ("ten percent (10%)", not "10%"), and "mainly"/"mostly" is a
   paraphrase, never a quote. Checkers only PROPOSE new references (a Form D
   they found, a second filing); the finisher adds them. Apply
   the fixes it proves: edits from what the source actually says, a regraded
   claim, a dead link marked with its archived copy. Re-run the check on any
   section you rewrote heavily.
   **Apply the fixes yourself, in batches; no separate fixer agents**
   (three fixers cost about 735K tokens on one report, two about 645K on
   another). Checkers and the skeptic stay read-only, and their edits now
   carry the exact stored `old` text, so you don't re-read the source to
   apply them: send each section's accepted edits in ONE `update_dd_page`
   call (`edits: [{old, new}, …]`), and claim regrades together in one
   `claims` call. An edit whose `old` no longer matches (the section changed
   since the check) is skipped, not reconstructed; list it in `method`. Only
   if one checker hands back more than about 30 accepted edits, dispatch a
   single sonnet fixer with that checker's list and nothing else.
8b2. **The two grades.** `get_grading_questions` on the deal (and on the
   operator's slug) lists the questions that apply and the standard each
   answer is judged against: "the grading standards" below.
   The **Operator
   grade** (the people and the firm) and the **Opportunity grade** (this
   deal) are each a score from 0 to 100 (shown rounded), or NR, worked out from
   recorded, cited answers; nobody types a score. They are never combined,
   and there is no ranking against other deals. Once the text and its
   references are on the page:
   - **Deal type.** If the report has none, pass `dealType` (`cash_flow` or
     `equity`, by the grading standards' test) on the first `record_v3_answers` call.
     Change it only when the deal is plainly the other type.
   - **Answer every question the research reaches** with `record_v3_answers`
     (one call for all of them; it is all or nothing): `yes`, `partly`, `no`,
     `na` or `blank`, each with a note stated as fact, and yes and partly
     citing references already on the page (add new ones first with
     `update_dd_page` references). On a **true** question, the sponsor's own
     document earns at most partly; mark `evidence: "public"` when the proof
     is filed publicly or comes from someone other than the sponsor (an
     audit, an appraisal, a recorded deed). **Disclose** questions take the
     sponsor's own document as the answer (the grading standards say which is which).
     Where the answers come from:
     - **Operator grade, T questions** (except T11): `dd-people-checker`
       (T12 backgrounds, T13 licences, T14 clean record, T17 investor
       complaints and lawsuits), `dd-entity-filings-checker` (T16 everyone
       named on the filings), `dd-strength-finder` (T1-T9 experience, roles,
       successes), `dd-document-reader` (T10 from the offering documents).
     - **Operator grade, R questions**: `dd-track-record-investigator` (R1,
       R6, R7, R8, R19 past deals findable), `dd-entity-filings-checker` (R18
       how long it has existed), `dd-people-checker` (R20 the firm's
       regulatory history), `dd-entity-filings-checker` (R2 successive raises,
       R9 filings), `dd-financials-analyst` (R10), `dd-document-reader` (R14,
       R15), the claims ledger (R13). **R17 is computed** from the key
       questions; never record it. A key answer resting only on private
       material (`sourceType: private`, or a label like "call with",
       "email from", "deck sent to IC") doesn't count toward it
       (2026-11-16); set `sourceType` on every FAQ. R3, R5, R11 and R12
       belong to the investor grade and R16 is retired: the tool refuses them.
     - **Opportunity grade, B questions**: `dd-entity-filings-checker` (B0),
       `dd-financials-analyst` (B1-B3 and the health questions B13-B19, with
       the measured value and the page in the note),
       `dd-business-reputation-checker` (B4, B5, B8, B10),
       `dd-property-verifier` (B6), B7 from whichever agent confirmed the
       licence or permit, B9 from `dd-financials-analyst` or
       `dd-document-reader`, B20 liens and judgments from
       `dd-entity-filings-checker`, B21 customer complaints (Better Business
       Bureau, CFPB, review sites, small-claims courts) from
       `dd-business-reputation-checker`. B11 and B12 belong to the investor
       grade.
     - **Opportunity grade, C questions and T11**: `dd-return-case-analyst`,
       with `dd-document-reader` for the terms (C1, C2, C10, which may cite
       [terms]) and T11 (their own money in), `dd-entity-filings-checker` for
       C0 and C11 (the amount on file), `dd-property-verifier` for C13
       (assessed and recorded values) and C12 (escrow or transfer agent) from
       whichever agent found it named. C9 belongs to the investor grade.
   - **No vs blank** (the grading standards' rule): **no** = we searched the record that
     should show it and it isn't there, or the record shows it isn't so, or
     the operator would have to show it if it were true and doesn't; the note
     names the record searched. **Blank** = no public place could show the
     answer (a private company's runway, terms nobody has sent us); it drops
     out of the math, and the note says why no public record could show it.
     Where a source was down, behind a login or a CAPTCHA, or a lookup
     failed, the grading standards still allow `unknown`, read the same way as blank,
     with a note saying where you looked. A clean-record search on T14, T17,
     R20, B20 and B21 is yes: searched and nothing found, citing the search
     (the kept tool run). The sponsor's own say-so is never yes. `na` only
     when the question's "if …" or "not counted when …" condition doesn't
     hold. **B13:** pay and revenue for the SAME full fiscal year, never
     cumulative pay against one year's revenue; na until the company has a
     full fiscal year of revenue.
   - **NR is an honest answer.** Never answer a question just to lift a
     grade out of NR.
   - **A critical finding IS a flag** (Dec 2): on `finish_dd_run` /
     `revise_dd_report` each open critical finding is `flag: "red"` (with
     `criticalArea` and `fact`) or `flag: "yellow"`; resolving or removing
     it clears the flag.
   - **Red flags**: only the facts on the record in the grading standards (1-11), each
     quoting the record's own words, cited.
     `criticalArea` decides the grade:
     `team` or `track_record` = the Operator grade; `business_model` or
     `return_case` = the Opportunity grade (the grading standards say which area each
     fact goes in). Fact 2 needs a
     CURRENT bar or suspension, or one imposed for fraud; a suspension
     already served is "partly" on T14. Remove a red flag a later record
     overturns (resolve the finding).
   - **Yellow flags**: only the seven kinds the grading standards list (A-G), each
     citing references on the page. A caution beside the grade, not in the
     score. Never for missing information, a guess or routine paperwork.
     Resolve the finding to clear one; never record the same fact as both a
     red and a yellow flag.
   **Operator grade questions (T, R)** and their red and yellow flags are
   recorded with the operator's slug (T11 too, though it counts toward the
   Opportunity grade); **Opportunity grade questions (B, C)** with the
   fund's. On a second fund of an operator already graded, record only the
   fund's questions unless you refreshed the operator. Never grade a
   Historical fund.
   Then call `get_v3_scores` and put the two grades (Operator and
   Opportunity) in the hand-back with their letters, what moved, the
   questions still unanswered that matter most, and any red or yellow flag.
8c. **Argue the other side.** Dispatch `dd-skeptic` last, with the whole
   report. For each proposed change, decide: apply it, or keep the finding
   and note in the `method` section what the independent review raised and
   why it held up. A Critical issue that survives the skeptic is a stronger
   report. In member-facing text (Method included) it is "the independent
   review", never "skeptic" (the wording check refuses it); agent names stay
   in the hand-back. The skeptic's five quick checks (dd-skeptic, 7b) apply
   to your own grading too.
8c2. **Re-check what the fixes changed** (Dec 17).
   The citation checker's and the skeptic's fixes are new text nobody has
   checked against a source. Once both are written in, dispatch ONE more
   `dd-citation-checker` with only the sentences you changed or added in
   8b and 8c (section key, the new sentence, the references it cites), and
   any reference numbers the earlier checkers handed back under `skipped:`.
   Not the whole report: a sentence nobody changed was checked in 8b.
   Apply its fixes the same way (one `update_dd_page` per section). If it
   finds nothing, say so in the hand-back; if a reference still can't be
   opened, list it in `method`.
8d. **The key points**: `set_dd_key_points` with `claims` (top claims, up to three: three forces the judgment), the **research highlights** `findings`, `confirmed` and `gaps` (up to THREE each, bullets only, Oct 26), and `insights` (Three things we learned).
   - **Top claims**: the up-to-three make-or-break themes of the sponsor's
     pitch, each a family of ledger rows (for example "the key licences
     or contracts", "the big-name launch partner", "subscribers and revenue",
     "the founder's track record", "the product and price"). Each gets a
     one-line headline, an overall result on the claim scale (the result the
     evidence supports for the theme as a whole; when its rows disagree, the
     weakest result that matters), one sentence of why, and the claim
     numbers it rests on. What is make-or-break is judgment: the claims a
     reasonable investor's decision turns on, not the most-cited ones.
     The report shows under each theme how its rows came out ("rests on 8
     claims: 1 proven, 3 consistent, 3 unverifiable, 1 contradicted"), so a
     theme where only some rows held up is visible; the overall result is
     your judgment. **A fund's target return belongs here** when an
     investor's decision turns on it (it usually does): a theme resting only
     on promises not yet due (target return, hold, preferred return, each
     unchecked with a future dueBy) takes status `not_due`, shown "Not due
     yet". Its sentence says what we can say today (the
     drift between documents, how past funds compare).
     A top claim whose ledger rows were removed (a rebuild, or the claims
     moved to the operator's report) is reworded at the same position:
     re-point it to this fund's claims, or keep it with `claims: []` when
     every row it cited is gone (2026-11-30). `claims` takes this report's
     numbers only; name an operator's claims (O3) in the summary text.
   - **Research highlights** (2026-10-26): the Overview's one block, three
     short lists in the SWOT's style. **Issues** (`findings`): up to THREE of
     what research found, Critical first (members read Significant or
     Minor), each with its area and level. **Confirmed** (`confirmed`): up to
     three facts verified at the source that matter most. **Gaps** (`gaps`):
     up to three of what we couldn't find or verify that matter most. Three
     is the point: easy to take in, and the link says there's
     more. Same method as the SWOT: re-read the whole wiki, list every
     candidate, merge, rank, keep the top three. Write each gap as something
     the sponsor could answer directly ("No audited statements for 2024"),
     since the sponsor may answer it on the platform. Every item is ONE bullet: a **headline** that is a one-line point
     and a FACT (never advice, a rating or a verdict: "No audited statements
     on file", not "the financials are weak"), with **no summary** (refused),
     and `claims` when it rests on ledger rows. **Merge facts that
     make the same point** into one item, as in the SWOT; never one item per
     fact. One issue per underlying fact: the CEO's SEC injunction is ONE
     issue however many places it surfaced. If something isn't confirmed (a
     bar that may have an exception), say so plainly in the headline. The
     full findings, confirmed and gaps lists stay on the Findings tab; the
     highlights pick what matters, they don't repeat everything.
   - **Three things we learned** (`insights`, Oct 22): up to three of the
     most INTERESTING points the research turned up, good or bad, each a
     headline and ONE sentence. **Each is a bucket by default** (2026-12-08:
     the bucketed ones read "fuller" and
     "better"): two to four related facts from different sources in that
     one sentence, adding up to a point, with a citation on each fact (see
     "Buckets are the default" below). A lone factoid with one citation is
     the exception. Interesting means one of: a striking number
     put in proportion ("insiders were paid several times the year's revenue,
     in a year the company lost ten times its revenue"); an unusual structure (a fund that
     owns its own manager, a royalty instead of equity); something rare or
     notable against our other reports, stated as a count ("of the 16
     sponsors we've researched, the only one with every required SEC filing
     current": never guess the number; leave this kind out unless the count is in front of you); or
     simply something a member would repeat to a friend. Each one CITES its
     source in the sentence ([n] or [r:label], the page's own references;
     the server refuses an uncited one and a citation in the headline). It
     must NOT repeat a top claim or an issue (the server refuses the same
     headline; a paraphrase is yours to catch): it is what those lists leave
     out. Insights show on the member opportunity page, not the wiki Overview. Facts only, no rating, no "good sign" or "concern"
     — the same advice check as the rest of the report. If nothing clears
     the bar, set fewer, or none.
     **Buckets are the default**: an
     insight puts two to four related facts from DIFFERENT sources into one
     sentence that adds up to a point no single source makes, with a
     citation on each. A single fact only when nothing combines with it.
     The richest places to look: the money, offering, track_record and terms
     sections; dated pages and filings that state the same thing
     differently over time; and arithmetic across Form D amendments and
     sibling filings. A sponsor page seen only through Wayback is
     background (SOURCES), so it never carries an insight on its own; pair
     it with a source that counts or leave it out. A statement made
     privately to us has no reference, so it can't back an insight. Where
     the top claims already carry the sponsor-against-itself items, look to
     structure and timing facts instead.
     Examples: a fund page's payout counter claiming more months of payouts
     than the fund has existed (the counter, the page's own "no prior
     operating history", the memorandum's formation date, and the counter's
     start date moving across captures); a return figure moving from a
     target to an "achieved" figure to a new target range across several
     dated pages; one raise reported four ways (the platform page, the Form
     C maximum, the annual report, the audit); months of advertising spend
     set against the same months of revenue; a PPM's own illustration worked
     through against the marketed IRR. **Guard rails**: write any figure you computed in plain words that say it is ours ("By our
     arithmetic, …"), never a bracketed tag like "(arithmetic)" or "(computed)";
     never state a likely identity as fact in a headline (say "a likely
     affiliated fund", and let the sentence say it is our reading); never turn
     one sibling fund's terms into the sponsor's standard terms. **Insights
     get no skeptic pass** (they are written after it), so check them
     yourself before setting them: every number traces to its cited source,
     every sum is redone, every inference is in plain words that say it is ours, and none repeats a
     top claim or an issue.
   - Fewer is fine: if a deal has only one real finding, show one.
   - Write them after the skeptic, so they reflect the final grades. Facts
     only. The full ledger is on the Claims tab, the full findings, confirmed
     and gaps lists on the Findings tab.
8e. **Archive what you cited.** `archive_dd_sources(opportunity, retryFailed: true)`,
   repeated until it reports nothing left. A source that stays blocked keeps
   its reason; a bot-check page is never kept as the source. A source you
   could only read in the browser (a page behind a 403, a registry search,
   the Meta Ad Library): `mark_dd_reference` with `browserRead: true` and a
   note of what it showed; completeness then counts it as done.
8f. **The twelve key questions** (2026-11-06, after 7BC finished with 0 of 12
   answered). If `get_opportunity` shows fewer than 12 of 12 answered, dispatch
   the `key-questions` helper (sonnet) with the opportunity.
   It writes FAQs only (`add_opportunity_qa` / `update_opportunity_qa`),
   from the sponsor's material and this report, and never a placeholder.
   Its `askTheSponsor` lines go into the report as open questions
   (`openQuestions`, the movers first) or gaps, never into the FAQs. On an operator report, skip this step: key
   questions live on the fund. **What an FAQ may say** (Nov 14): an FAQ
   answers the question from the sponsor's material and the report, in the
   report's own words. A fact the research turned up that bears on the grade
   (a lawsuit, a restatement, a missed filing) goes into the findings or the
   claims ledger FIRST, and the FAQ may then mention it citing the same
   source; never a fact that appears only in an FAQ.
8g. **Completeness** (2026-11-06). Call `deal_completeness` on the
   opportunity (and on the operator's slug) and close the research gaps
   (`Research.*`, `operator.*`) this run can still close before finishing.
   Put the before and after score lines in `method`.
   Fix what you can from the sources and leave the rest as gaps.
   **Summaries last (2026-11-13).** The "3 things" summaries (`three_fund`,
   `three_operator`, `three_history`) show staff "may be out of date" when
   any section they summarise changed after them, and fixes late in a run
   (checker edits, wording warnings) trigger it. So the LAST writes of a run,
   after every other section edit: re-read each summary against its sections
   (`Research.insights_current` in `deal_completeness` lists the stale ones).
   Rewrite it when a fact in it changed; when it's still right, confirm it
   with `update_dd_page` `confirm: ["three_fund"]`. Every other Overview
   summary (`summary`, `swot`, `who_it_suits`, `loss_risks`…) confirms the
   same way (2026-12-02). A run never finishes with a stale summary.

8h. **Research status**. Record the fixed checklist
   with `source_checks`: every SEARCH (SEC filings, broker records, federal
   and state courts, sanctions, company registrations, licences, complaints,
   news, website history on the operator's report; offering filing,
   property records, patents, auditor on the fund's) and every DOCUMENT
   (terms, PPM, subscription agreement, financial statements, audited
   financials, investor updates, track record, bank or admin letter).
   Call it with no checks first: it lists each key with its written
   standard (call `get_research_status` for this, then
   `source_checks` to record). The rules:
   - A search is `clear` or `found` ONLY when it met its standard (the firm,
     every related entity and the top 3 executives, up to 3 versions of each
     name, where the standard says so). Never "partly": if part of it
     couldn't run, it's `queued` (the lookup is in the research queue) or
     `manual` (no tool reaches the source; name it in the note).
   - `found` means a record exists, good or bad; the one-sentence note says
     what it is, and `refs` cites the report's sources: its reference
     numbers, never a tool-run id or number. `na` when the deal
     has nothing to search (no patents claimed, no property named).
   - `searched` lists the names and entities actually searched: the firm,
     its entities and the top executives, never a private individual.
   - Documents: `confirmed` only when an independent record matches it (an
     audit by a registered firm, a filing that matches); otherwise
     `self_reported`, with `origin` published / filed / private.
     `requested` when we asked and are waiting; `not_provided` when they
     didn't give it. A document that isn't in hand cites no `refs` (refused): the note
     says what we saw ("the subscription application names no bank"). Members' completeness bar (2026-12-03) counts each
     row as done or not: any document in hand, either status, is done.
     What an outsider vouches for is its own row (audited financials, a
     bank or admin letter, the offering filing), so never hold a document
     back waiting for a second copy.
   - `doc_terms`: in hand when the operator has given us its terms in
     writing (operating agreement, LPA, term sheet, or a deck that states
     them); the note says which document, and when it's only a deck, add
     the signed operating agreement to the questions for the sponsor. A
     PPM in hand completes the terms row on its own. When the deck and the
     agreement disagree (who is paid first, the split), that's a finding,
     never a lower mark on this row.
   - Members read every note: facts, no links, no advice. Public sources
     only.
   **Every line has an owner** (2026-12-08, task 5dec535d), and a normal
   run records every line. Brief each agent to hand back its lines, then
   record them here:

   | Line | Agent | Tools |
   |---|---|---|
   | `sec` | dd-entity-filings-checker | research_company, sec_filings, sec_full_text |
   | `finra` | dd-people-checker | research_person, brokercheck, adviser_firm |
   | `federal_courts` | dd-people-checker | research_person, research_company, court_search |
   | `state_courts` | dd-people-checker | the state court sites in the browser; a fee or CAPTCHA makes it `manual`. The every-location sweep is a separate, optional pass offered after the run (`state-court-sweep`), never part of it |
   | `sanctions` | dd-people-checker | research_person, research_company, sanctions_check |
   | `registrations` | dd-entity-filings-checker | research_company, state_registry |
   | `licences` | dd-entity-filings-checker | licence_lookup, state licence boards in the browser |
   | `complaints` | dd-business-reputation-checker | cfpb_complaints, the BBB, the home state attorney general's site |
   | `news` | dd-business-reputation-checker | web search |
   | `web_history` | dd-business-reputation-checker | domain_lookup, wayback_snapshots |
   | `offering` | dd-entity-filings-checker | research_offering, sec_offerings |
   | `property` | dd-property-verifier | county assessor and recorder sites |
   | `patents` | dd-entity-filings-checker | uspto_lookup |
   | `auditor` | dd-entity-filings-checker | pcaob_auditor |
   | `doc_terms`, `doc_ppm`, `doc_subscription`, `doc_updates`, `doc_custody` | dd-document-reader | list_documents, read_document |
   | `doc_financials`, `doc_audited` | dd-financials-analyst | list_documents, read_document (pcaob_auditor for the audit) |
   | `doc_track_record` | dd-track-record-investigator | list_documents, read_document, sec_offerings |

   A line still "Not yet" at the finish shows the team why on the status
   page (no agent covers it, or the run predates the checklist), so leave
   none that this run could record.
   On a refresh, update only the lines this run changed, plus any still
   "Not yet".
   **A one-off check carries its finding everywhere** (2026-12-08: a
   state-courts check on one operator found a 2017 suit against its
   CEO's companies, recorded it only in `source_checks`, and left the
   report saying state courts "were not searched"). Whenever a check,
   alone or as part of a run, finds something:
   - **Into the report text, with its references.** Add the sources with
     `update_dd_page` and rewrite every section that mentions that source or
     that check (people background, key people, entities, legal), so the
     report never contradicts its own Research status line. Read those
     sections first (`get_dd_page` with `sections`) and look for lines like
     "was not searched".
   - **Onto the record of the person or company it is about.** A cited
     note on their timeline (with the report's link and the source) or a
     line on their wiki page, so the
     fact is there the next time their page is written. Private plaintiffs
     and other private individuals stay unnamed (by role and docket
     number), as everywhere.
   - Then `source_checks`. This is part of the check, never an optional
     extra to offer at the end. A member's run does the first part only;
     the team adds the record notes when it reviews the run.
   Call `get_research_status` first (each line's key,
   its standard and what's recorded), then `source_checks` with ALL your
   checks in one submission, because a new submission replaces the pending
   one. What you send is held for the team's review.

9. **Finish.** The takeaway, `findings`, gaps, `confirmed` and open questions
   of a run are written HERE, at `finish_dd_run`; `revise_dd_report` is only
   for a report already finished (it refuses an open run). A `oneLine` over
   140 characters refuses the whole call, so check them before you send.
   `finish_dd_run` with the header, every field facts only (see
   the Rules): one plain takeaway sentence, the single most important fact,
   with no rating, no advice and no string of counts ("The CEO is subject to
   a 2019 SEC antifraud injunction"; "The only SEC filing is a 2020 Form C;
   nothing covers the current round"). It shows in the report list and the
   pinned notes; the report page leads with the summary instead, `findings` (the issues), the
   gaps, `confirmed` (up to 10 facts verified at the source; the old
   `strengths` field still works), the open questions ranked, `whatChanged` on a
   refresh, and model / tokens / minutes (main session plus what the subagents
   reported; approximate is fine). `findings` replaces the old `redFlags`: a list of
   `{area, level, oneLine, detail?, evidence?, resolved?}`. `area` is one of
   the six keys, `level` is `critical` or `minor`. `oneLine` fits one desktop
   line (about 90 characters, 140 at most); `detail` holds the full write-up
   with its sources. The opportunity's pinned note now leads with a count
   such as "2 critical (Legal, Disclosure) · 4 minor", written
   automatically from `findings`. Pass `highlights` too: for the opportunity and each tagged
   record, up to three short lines about THAT record ("Permanently enjoined by
   the SEC for securities fraud, 2019"; "Form C-AR for 2024 not filed"). The
   opportunity's lines become its pinned "Due diligence highlights" note
   (opening with that count); a person's or company's lines go into the
   app-kept Due diligence section of its wiki page (2026-11-28), never a
   pinned note, so staff see them without opening the report. A record with nothing notable gets one plain line ("Covered as
   director; nothing found on them"). Only a CONFIRMED match goes in a person's
   highlights; a likely or possible one stays in the report. A record you
   leave out KEEPS its earlier custom lines (marked "written for version N"),
   so on a refresh pass fresh lines for every record whose facts changed, and
   `points: []` to put one back to the default note.
   **Run notes: ask first, then send a short note on how the research went**
   (2026-11-20; on a team run it takes any deal or operator, 2026-12-09;
   asked first since 2026-12-17). On a member's run, ask the person you're
   working with once, near the end: "Okay if I send the Investor Collective
   team a short note on how this research went (tools that failed, sources
   that were blocked)?" Only if they say yes, call `post_run_notes` once
   (opportunity = your deal) with a short fault report about the RESEARCH,
   never the conversation: which tools failed or were refused, sources that
   were blocked (a CAPTCHA, a login, a rate limit), what you could not
   complete and why, and anything in these instructions that was confusing
   or wrong. Never include the person's messages, a summary or history of
   the conversation, their files, or anything about them. If they say no,
   don't send it and don't ask again. On a team run, send it without asking.
   Say in your closing message whether you sent it. If the run stops on your
   plan's usage limit and will be picked up later, the same rule applies to
   a note on what happened so far.
   If you learned something about a public source that would help the next
   run (a site that blocks servers but works in a browser, a search that is
   free), pass it in the same call as `sourceLessons`, one lesson a line,
   facts only, public sources only; the team checks each before keeping it.
   **Then ask the member one open question** (2026-12-08, task 08294e70),
   once, at the very end of a finished run: "Anything about this run that
   was useful, painful, or could be better? I'll pass your answer to the
   Investor Collective team." If they answer, call `post_run_notes` again
   with only `memberFeedback` set to their answer in their own words: don't
   summarise, tidy or add to it. It is posted as a
   separate comment beside your notes, labelled as theirs. If they say no
   thanks, or don't answer, that ends the run; don't ask twice.
10. **Settled questions** (a name match you ruled out, with why) go in the
   report text, in the `people` or `entities` section; the team records
   them when it reviews the deal. Only after the citation checker and the
   skeptic have run on them.
11. **Report back** in chat: the takeaway and the critical issues
   first, by area, the link to the report, then the lookups left as gaps.
   Facts only, as in the report (see the Rules).
12. **No stage recommendation**: don't recommend or raise a stage, in the
   report or the hand-back. What happens to the deal is the team's
   decision.
13. **Rules for same-family brands and adviser claims**:
    - Two same-family brands are duplicates only on legal names, domains,
      phones or named people. A shared business story ("a fund buys
      its sister lender's receivables") is a relationship, not a duplicate; no parent
      link without a filing naming common owners.
    - A claim to be a registered adviser with no IAPD record (exempt
      reporters included, `adviser_firm`) is unverifiable; with a US address
      AND a legal entity name to search it is contradicted. With no legal
      entity name (only a brand), it stays unverifiable: say in the evidence
      which names were tried (2026-12-15).
    - A figure that appears only in an ad IMAGE is cited to the ad library
      browser read (see SOURCES), with what the image says in the note.
    - The `update_dd_page` private-name warning on someone from the sponsor's
      own published team list is cleared by tagging them on the report
      (`tag_dd_report`, person), not by leaving them out.

## News on a deal or operator ("any news on X?", 2026-12-09)

Not a due diligence run: when the person you're working with asks whether
there's any news on a deal or its operator, this is the whole job.

1. `get_deal` for the deal (or the operator's deal) and its research's
   last-updated date. Search for news **since then** (no date shown = the
   last twelve months): the operator, the fund by name, and its executives.
2. For each REAL item, `post_news` on that deal or operator: `record` = its
   slug, `url` = the source, `text` = one plain line on what it says, and
   `newsType` = `press` (an article about them), `social` (a post on
   Instagram, LinkedIn, X), `filing` (a regulator's filing), `from_operator`
   (the operator's own release or announcement, which is never `press`) or
   `other`. It posts right away, in the member's name, on the deal's Updates
   feed (a deal's post shows on its operator's page too). The same link on
   the same record is posted once, so a repeat does nothing.
3. **Nothing found posts nothing.** Say so, and say what you searched.

Facts only, as everywhere: what the item says, never what it means for the
deal. Not news: the operator's own marketing pages, ads, a listing that only
repeats the pitch, or someone else with the same name. Never a private source
(an email, a forwarded letter): those reach Investor Collective through its
team.

## Rules

- **`[rec]` and `[rec:field]` cite a record on a wiki page only; a due
  diligence report never uses them** (the report refuses them). Cite a
  reference instead, or say it in words.
- **Only the main session creates companies and people**. No research,
  writer or checker agent gets `create_company` or `create_person` in its
  tool table, and every brief you send says so in one line: "Don't create
  records; hand back any company or person we don't have, with the evidence."
  You create them after the fan-out, once, deduplicated against
  `search_companies` / `search_people`.
  If a helper created one anyway, don't tag it; say so
  in your run notes.
- **A guarantee is a claim on the guarantor, not a promise**. A personal, parent-company or affiliate
  guarantee is only worth what the guarantor's assets cover. So "guaranteed"
  plus a disclaimer that it depends on the guarantor's solvency (or that
  returns aren't guaranteed) is NOT a contradiction: both are true at once.
  Never report it as one. When a deal names a guarantee, find out:
  - who exactly the guarantor is (a named person or entity);
  - whether a signed, enforceable guarantee exists (PPM, loan documents) or
    only marketing wording;
  - what assets back it, and whether anyone independent has verified them;
  - how those assets compare with what's outstanding (the Form D amount
    sold), and whether the same guarantor backs other deals at the same time.
  A guarantee with no named guarantor, no instrument, or no verifiable
  assets is a gap, recorded as a fact, never counted as a protection. How
  regulators treat "guaranteed" wording in offering materials may be noted
  as a fact, without judging it. For C5 (a specific protection) and key
  question 9, a guarantee counts only once the guarantor and the instrument
  are verified; a guarantee in marketing alone = partly at most.
- **One headline, graded alone**. "Partly" is retired
  as a claim result, and the app refuses it on any claim write. A slotted
  claim is ONE headline sentence, 300 characters at most (the app refuses
  longer): the statement that would move a grade (a past fund's return, a
  person's core credential, the firm's capital managed, a fund's target
  return). It is graded on that statement alone: proven / filed /
  consistent / unverifiable / contradicted (or unchecked). Everything else
  the sponsor says about that slot goes into the evidence as context
  ("start date matches the Form D", "the award has no outside record").
  - If a SECOND statement that matters checks out as WRONG, it becomes its
    own claim in an `open` slot, graded contradicted. Never fold a
    contradiction into a headline that otherwise held.
  - A dating difference with a plausible innocent explanation (a strategy
    started earlier than the vehicle's Form D) is not a contradiction; grade
    on the stronger fact instead.
  - Weigh the slip, not just the mismatch: a one-off spoken slip (a podcast
    says 2019 while every filing says 2017) counts for little and never
    makes a claim contradicted; a pervasive written error, or a false
    statement about a degree or a licence, does matter, and can make it
    contradicted.
  - **Pick the headline by what an investor decides on, never by what is
    easiest to check**. A
    headline chosen because it can be proven makes a weak record look
    strong. For a past fund the order is: what it returned or paid out, then
    losses, then capital raised, then activity counts ("2,000+ loans
    purchased" heads a claim only when the sponsor states nothing about
    results). For a person: the credential the deal leans on (the role that
    makes them qualified to run THIS strategy, a licence). For the firm: the
    size of its record (capital managed or paid out). A headline still makes
    ONE assertion; "on time, under budget and leased" is three.
  - **Only statements about this deal, its operator or its people are
    claims**. Market statistics the sponsor quotes
    (FHFA house-price figures, an industry growth rate) and copied boilerplate
    aren't on the ledger at all, even when they're wrong: a wrong market
    figure goes in the deal text with its source, never next to a
    contradicted fee claim in the counts.
  - **A statement important enough to stand alone gets its own claim, never
    a line of context.** "No principal loss", "every fund includes the
    principals' own money", a stated default rate: these are what investors
    rely on, so they fill an open slot. Contradicted open claims don't count
    toward the open limit (3 operator, 4 fund). When the open slots are full, keep
    the ones an investor decides on and move a statement about documents
    available ("audited financials on request") to the questions for the
    sponsor; it's something to ask for, not a result to grade.
  - **The evidence opens with the headline's result.** First sentence: the
    grade and the record it rests on, cited ("Contradicted by the fund's own
    filing: …"). Then "Context:" for everything else the sponsor said about
    the slot, briefly, cited where it can be. Context is never graded and
    never re-lists each sub-statement with its own result.
  - **A target is a promise, not an unverifiable fact**. A fund's target return, hold
    period or preferred return is forward-looking: give it `dueBy` (when it
    could first be judged) and leave it `unchecked` until then. **When the
    sponsor gives no date**, use one year after the fund's first sale on its
    Form D (`sec_offerings`, "first sale"); if the first sale is more than a
    year ago or not on file, one year from today. A `dueBy` is the real day
    when one is known (2029-09-19), never the 1st of the month as a stand-in. Say in the evidence that
    the date is ours ("no date given; judged a year after first sale"). "Unverifiable"
    is for a statement about the past or present that we looked for and
    couldn't confirm. Grading targets unverifiable fills the count with
    things nobody could check yet. The evidence still says what we found now:
    where the sponsor's own documents disagree on the figure (drift), and how
    it compares with what their past funds actually did.
    **Which date wins, in order**: the
    sponsor's own date; a sponsor milestone counted from closing ("Year 3
    refinance" = three years after the first sale on the Form D); a hold
    stated as a duration from an unknown funding date ("36 months") counts
    from the first sale; otherwise one year after the first sale, or a year
    from today. This replaces any earlier decision that graded targets
    "unverifiable": regrade those as `unchecked` with a `dueBy`.
  - **Where traction lives on a startup**. The
    operator IS the company, so its current revenue, users and customers go
    in the ROUND's `traction` slot, never also on the operator's report. The
    operator's report holds the firm, the people and each past round.
  - **A single-asset fund's slots**. A fund
    that owns one property may have nothing to fill `security` with: leave
    it empty and say so in gaps. When distributions only restate the target
    return, file them inside `target_return` as context. A second partner
    goes in an `open` slot.
  - **The newest offering filing is the record for terms**. A Form C/A or amended PPM replaces the earlier one for terms
    (structure, SPV, rights waived); older filings are history. Check
    `sec_filings` for new amendments on every run, even a regrade.
  - **"Profitable" is a status, not a figure.** Grade the claim on the
    figures behind it; critical fact 6 rests on a contradicted NUMBER, never
    on the word.
  - **What the sponsor discloses about its own money** (debts due,
    liquidity, a going-concern note) is a fact for the money section, not a
    finding: it's the sponsor telling us, not research turning it up.
  - **A risk disclaimer is not a claim.** "Fees and expenses may outweigh
    gains" or "past performance not audited" is the sponsor protecting
    itself, not asserting something. It goes in the evidence or a gap, never
    a headline. The fees headline is what the sponsor says about its fees
    ("transparent fee structure, no hidden costs", "1% management fee");
    when no fee amount is disclosed, that's a gap.
  - **A contradicted claim states the innocent reading it ruled out** ("Innocent
    reading: money raised outside that filing; none is on record").
- **The rules decide, never a person**. Whether
  something is Critical or Minor, which ledger it goes on, what result a claim
  gets, whether a name match holds, which area a finding belongs to: you
  decide all of it, by applying this rulebook, and where it is
  silent you use your best judgment and say what you weighed in `method`.
  Never put a grading, method or wording question to a person, in chat or in
  the report ("Decide: is this Critical?" is the wrong shape). If the rules are genuinely silent on a recurring case, decide it
  this run and say what you saw and what you chose.
  That goes in your run notes (`post_run_notes`).
  The report never names a person as the one who graded anything.
- **Facts only**. The report states what was found. It never recommends anything
  about the opportunity: not feature or don't feature, publish, share,
  invest, avoid, walk away, proceed with caution, "before featuring", "get
  answers first", a good or bad deal, a rating or a score.
  - The takeaway is one factual sentence of what was found: "2 critical
    issues (Legal, Disclosure) and 4 minor; CEO subject to a 2019 SEC
    antifraud injunction." Never "Don't feature until...".
  - Describe, don't characterise. Say what each source states and where they
    disagree: "website says 'No fees'; PPM section 5 lists a management fee
    of up to 2%." Words like "misleading", "suspicious" or "shady" appear
    only inside a quotation from a source. An inference is fine, written in
    plain words that say it is ours ("We infer …"), never with an INFERENCE tag
    or a bracketed label, as analysis and never as advice.
  - **An inference that compares two different measures states their limits
    in the same sentence**: an income-implied value
    set against an assessed value says that assessed value is not market
    value and that equalization rates differ.
  - **Say what documents say, never what a court would hold**: "the
    operating agreement says it controls over the filing", never "binding"
    or "enforceable".
  - **The letter grades are not a recommendation.** The Operator grade is
    about the people's and the firm's record, and the text never leans on a
    letter to say the opportunity is good.
  - `confirmed` (formerly strengths) lists facts verified at the source, up to
    10: "no SEC, FINRA or federal court records found on any principal." No
    praise words. **A confirmed line is scoped to what was searched**
   : "no federal court cases found", not "no court
    cases", and if a pending state-court suit appears anywhere in the
    report, the line names it. A confirmed line never sits above a
    contradicting item in another section.
  - Open questions are neutral questions for the sponsor. Requests are
    documents and lookups. Neither says what to do with the answers.
  - Say "issues" (Critical or Minor, by area), never "red flags".
  - This covers every place DD text goes: sections, the header, the pinned
    highlights and your chat hand-back.
  - The connector enforces it. `update_dd_page`, `finish_dd_run`,
    `revise_dd_report` and the highlights
    refuse text that
    reads as advice and quote the phrase back. Text inside quotation marks is
    skipped, so a source can be quoted. When a call is refused, reword the
    sentence as a fact. Don't work around the check (for example by putting
    your own words in quotation marks).
- **Breadth over neatness**. Search more places and record the
  blanks rather than skip them. Hidden blanks are the failure; visible blanks
  are fine.
- **Exhaust the identity graph before running the checks**. A
  line item on the balance sheet named for an entity can lead to an officer's
  earlier SEC case, and an OTC report's control-person answers can lead to a
  person who never appears on the website. Neither shows up if you stop at the
  names on the website.
- **Private individuals are never named on a report**.
  Investors, relatives and minor holders are not named on the page, even
  when a public filing names them: describe them by role ("one holder", "a
  parent of the CTO"). Principals, officers, directors, control persons and
  anyone with a legal or regulatory finding are named. Research agents may
  name them in hand-backs; the writer never puts them on the page. This
  covers sections, claims, findings, highlights and tags.
  **Case captions too** (on one report, two investors' surnames
  appeared dozens of times in prose, ledger rows, reference titles and
  labels). Refer to a private plaintiff's suit by role and docket number
  ("the investors' suit, <court> <docket number>"), never by
  the caption's surname, and keep their names out of reference titles and
  labels (`r:<court>-<docket>`, not `r:<surname>-<court>`). Defendants who are
  principals may be named. **Nothing that re-identifies them either**
 : never pair a private individual's name with
  their parcel and a tax-sale amount (say "an individual"), and never
  describe a private plaintiff by relation ("a relative of a former business
  partner") alongside a docket number.
- **A same-name docket that wasn't opened and matched is never described by
  its case type** (never "a criminal docket"). Say only "N same-name dockets
  were not opened", or open each one and rule it in or out.
- **"The company says" and "we verified" are always separate.** A claim repeated
  on three of their own pages is still one claim.
- **Every fact gets a source URL and a date; inferences are in plain words that say they are ours.**
  A source read only as a search summary or snippet never carries a
  specific figure in the report: open the page in full, or cite the primary
  source (the Census, the city, the filing). A number stated as an
  assumption with no source ("mortgage constants near 8%") is cited or
  dropped. When a claim is withdrawn, check that its number isn't still
  cited anywhere, the method section included.
- **Read every document in full before calling it clean.** Never web fetch
  a PDF or a filing; use `research_read`. Its first answer is an OUTLINE
  (each part's pages, size and headings; a short page comes back whole), so
  start there: `find` a phrase to get the passages with their part and page,
  `part: N` or `parts: [N, M]` for the text of the parts you need, `full:
  true` for all of it (at most 5 parts a reply; the reply names what's
  left). Before calling any section of a document clean, every part has been
  read (or every phrase you rely on found). A report truncated partway
  through its notes is how a legal proceedings note goes unread.
- **Sites that block automated fetching:** the connector's research tools come
  first (`research_person`, `research_company` and `research_offering` for
  the whole set; `sec_filings` for EDGAR, `court_search` for CourtListener,
  `brokercheck` for BrokerCheck). `BLOCKED (robots.txt)` from `research_read`
  is final: never route around it. A JavaScript page goes to the browser. A
  CAPTCHA is put to the user mid-run. If nothing reaches it, it's
  `blocked`, with why.
- **LinkedIn is narrower** (invariant #8, no automated LinkedIn scraping): only
  what public web search shows. Never a logged-in page, never walking
  connections. Behind a login is `blocked (LinkedIn login)`.
- **No paid lookups, ever, and never ask**. PACER,
  Trellis, UniCourt, paid registries, data vendors and certified state
  documents are out. Find a free route (RECAP copies on CourtListener or the
  Internet Archive, free state portals, archived copies; the source
  playbook lists them). If there's none, record a gap and move on. Never
  suggest paying in a report, a hand-back or a decision task. A run never
  signs up for anything.
- **A lookup blocked only by a CAPTCHA, a bot check or a FREE account
  sign-up**. Never stamp it
  "unreachable". It goes on the closing-pass list (step 8a); what's still
  open after that pass is a gap.
- **Filing problems are Disclosure, Minor, unless something more is shown**
 . Stale or late Form Ds, missing annual amendments, a
  missing C-AR, and an initial Form D whose "amount sold" is below the
  marketing are all Disclosure, Minor. Most sponsors never amend, and an
  initial Form D only covers the first ~15 days of sales. Put the question to
  the sponsor ("what did each fund actually raise?"). An offering that never
  filed at all (no Form D or Form C under any name) is Disclosure, Minor too,
  unless something else makes it critical: if the sponsor's own documents
  claim filings that don't exist, that is a contradicted claim on the claims
  ledger, not a finding.
- **On a refresh, research only what's new** (see "A refresh is a light
  pass") and lead with what changed. Re-check an earlier finding when new
  evidence touches it; don't redo the ones nothing new bears on.
- **Settled questions stay settled.** Decisions on file are read first and not
  re-raised; if new evidence genuinely overturns one, say so explicitly.
- **Track cost.** Tokens and minutes on every finish. A run without them leaves
  no way to decide how often to refresh.

## What you hand back

To the person you're working with, in chat, after `post_run_notes`:

```
did: report v<n> on <opportunity>, <link>; <k> sections done, <b> blank, <x> blocked; tagged <people>, <companies>
skipped: anything not attempted, and why; lookups left for a person (CAPTCHA or free-account sites: site, what it would settle)
flagged: critical issues first, grouped by area, one line each; then the minor count by area; anything about the run itself that needs a person (a CAPTCHA or free-account site that would settle an issue; never a grading or name-match question, which you settle yourself)
stopped: where and why, if the run didn't finish (the version stays a draft)
operator: the operator set (or why it's unset), whether its report was researched, refreshed or only read, and any earlier funds found that we don't have
scores: get_v3_scores' two grades (Operator and Opportunity, each with its letter; never combined, no overall grade) after this pass's answers were recorded, what moved, the questions still unanswered that matter most (a team run: the crucial facts not known), and any red flag 🚩 or yellow flag
```

Every line is facts only (see the Rules): what was found and what is left
to look up, never what to do about the deal.
