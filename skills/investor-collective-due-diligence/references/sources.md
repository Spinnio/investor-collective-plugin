# Due diligence source playbook

**Where useful evidence has actually come from, by question, which places the research tools cover, and the websites not to rely on.** Read this at the start of every run (the main session and every research agent). Built 2026-10-21 from the citations in the first 16 reports (275 websites). A source here is a starting point, not a limit.

**The four research tools run the standard lookups for you** (2026-12-04): `research_person` (sanctions, BrokerCheck, SEC enforcement, SEC full text and federal dockets under every version of the name, plus licences and patents by role and state), `research_company` (state registers, SEC filings and offerings, enforcement, full text, federal dockets, sanctions, FINRA and Form ADV, USPTO, PCAOB, OTC Markets, CFPB, California licences, domain and website history), `research_offering` (every Form D, Reg CF and Reg A filing for the deal and its related entities, with amounts, Item 16 payments and filed-versus-expected facts) and `research_track_record` (the operator's past funds from the filings, one row per fund). Each answer gives a tool-run id per lookup to cite, nothing-found lines, unconfirmed same-name matches, what's queued, and what still needs a browser. The single-source tools below are for a follow-up on one lookup. Judgment stays with you: is it the same person, does it matter.

Rules that apply to every source: public only (never cite private material); read documents in full (`research_read`, every part); a shared name is not a match; the sponsor repeating itself is not verification; facts only.

**The newest deck is the deck of record**. When a sponsor sends a new deck, cite and check the newest one; mark the older deck's reference superseded and don't check sentences against it. Log the decision on the opportunity.

**Due diligence counts only sources a sponsor stands behind**. Two kinds of source:
- **Counts**: documents the operator sent us or attached to the opportunity; offering documents; SEC, state, court and other public filings; independent third-party records; and the sponsor's LIVE pages a visitor can reach by clicking from its site.
- **Background only**: sponsor material no live page visibly links to (a guessed URL, a page only in the sitemap, a search-engine deep link, a link hidden in the page code), material for a previous or different fund or offering, and Wayback captures of sponsor pages. Background can give leads and sit in Staff notes, but is never the basis for "contradicted", a finding, drift or a question to the sponsor, and is not cited on the member-facing report. **Grade answers follow the same rule** (Dec 2, task 95c92a66): a Wayback capture never earns a yes or partly on its own, except on R18, which names archived websites as its proof (how long the company has said what it says). A member line or grade answer resting only on a Wayback capture gets a live source or moves to Staff notes. **One exception, and its limit** (Dec 2, task b5733e38): an archived copy of an INDEPENDENT third-party publication that refuses automated reading (an Inc. profile, a news article, a Reg CF platform's figures for a raise) may support a member line, as long as the text states the capture date ("Inc.'s profile, as archived in 2024"). It is never the only basis for a contradicted claim, a finding, a red or yellow flag, or a grade answer that LOWERS a grade (a number found only on an old capture may be wrong and isn't really there now, so it shouldn't count against a company). The sponsor's own pages through Wayback stay background only. Mark such references `foundVia: wayback`.
- **Our own podcast episodes count** (2026-12-08, task 26eb2b30): an episode tagged with this deal or its operator that is published, or a recording scheduled to publish, is the sponsor's own public statement. Cite its page (`/podcast/<address>` or `/exchange/<post id>`; a relative path works) even before it goes live: it reads "publishing <date>". It gets `foundVia: our_recording`, so its spoken figures are never the sole basis for a contradicted claim or a finding (the grading rules, "Our own podcast"). An unscheduled recording is background only.
- Record how you reached each reference: `foundVia` (operator_sent, opportunity_document, filing, linked_page, sitemap_only, search_engine, wayback, url_guess, directory, third_party, our_recording) and, for a document from another fund, `appliesTo` (that fund's name). A contradicted claim or a finding whose only sources are sitemap_only, search_engine, wayback, url_guess or directory is refused. A record read on the registry or agency that keeps it (a state business registry, EDGAR, BrokerCheck, NMLS, a court docket, HMDA, a licence board, a county recorder) is `third_party`, never `directory`; `directory` is for a listing or aggregator that copies records (OpenCorporates, Crunchbase, a members list). A new reference on a .gov or registry host with no foundVia gets third_party by itself (Dec 1).

**Public vs confidential offering documents**. An offering document filed with the SEC or linked from the sponsor's live site is PUBLIC: quote and cite it like any source. One sent to us, or filed as confidential on the opportunity, is CONFIDENTIAL: it counts in full for grading and the claims ledger, but members' text carries only our conclusion from it, never its wording, page numbers or granular model figures (those go in Staff notes). Property addresses, site names, unit counts, the ownership structure and the headline terms may always be used. The rule is in the due-diligence rulebook, "Confidential documents".

**Searching inside a long source** (2026-11-13): `research_read` and `read_document` take `find` (a figure or phrase). The reply lists which parts and pages hold it, with snippets. Use it before opening the parts of a multi-part Form C, a long PPM or a court petition. `research_read` also reads Word, PowerPoint and Excel files now.

**A partial copy of a court docket never carries a party's role**. A stored docket copy showing 20 of 70 entries listed a person as "Defendant / Counter Claimant"; the live docket has no such proceeding. Label a partial docket copy "partial" in the reference note, and before a role or a party goes in a report, read the full docket (CourtListener's docket API, or the live page).

**Saved search pages often show no results**. A search UI's archived page (ICC-ES directory, permit portals, newsrooms) usually stores the empty form, not the results, and an unfiltered search can return 0 where a filtered one finds the record (ICC-ES: filter by manufacturer to find ESR-5108). Never read an empty saved search as "nothing found": run the search with its filters in the browser and save the results page as a document.

**SEC litigation releases and administrative proceedings** (2026-11-16): `research_person` and `research_company` search both SEC lists by respondent name and keep the run, so a clean result is citable as `tool-run:<id>`; `sec_litigation` does one name. Run each principal, the firm and its former names. A BLOCKED answer (a list didn't load or ignored the name) is not "nothing found". It matches respondents only, never a release's text. Use the browser only if it is BLOCKED. T17 and R20 rest on it.

**SALI's coverage is narrower than a clean result sounds** (2026-11-13, passed-deal rebuilds). The SEC action lookup covers only actions filed through 2025-09-24 that ended in a judgment or order. Write the note as "no SEC action in the SEC's litigation lookup (actions through Sep 2025 that ended in a judgment or order)", never "no SEC action". It searches INDIVIDUALS only, so that wording goes only on a sentence about a named person, with a SALI run for that person cited. For a company, the search is `sec_litigation`; write "no SEC litigation release or administrative proceeding naming <company> as a respondent (searched <date>)" and cite that run. (EDGAR full-text search does not index these releases, so a full-text "nothing found" says nothing about enforcement.) A "positive control" line needs its own stored run behind it (cite the tool run or stored copy); with nothing stored, leave the line out.

**Form D/A totals are cumulative as of the amendment date**. An amendment's "total sold" is everything sold to that date, not money raised in the first-sale year: date it to the amendment ("$4.2M sold as of the Mar 2026 amendment"). EDGAR full-text counts are FILINGS, not issuers: a Form D and its amendments count separately, so say "N filings by M issuers" or count issuers.

**Every name variant, with the full name each time**. A search on "Christopher" or "Steve" alone proves nothing. `research_person` runs the full legal name, then each variant (Chris, Steven, a middle name, a maiden name) with the last name, and cites each run; pass any maiden, former or nicknamed forms it can't guess.

**Three Form D rules**:
- The Rule 503 annual amendment is owed only by an offering that is still going on. Earlier Form Ds with $0 sold and no later sales are history, not a missed amendment and not a finding.
- A limited partnership or other vehicle with no Form D on file is a GAP, not a finding: a Reg S offering or a vehicle that never sold needs no Form D. Say what would settle it.
- A cut in the minimum investment of more than 10% is a material change that needs an amended Form D (Rule 503(a)(3)); with none on file, count it as a missed amendment, on top of any annual one missed.

**The Delaware register warns that automated tools can get access suspended** (2026-11-13). Don't capture it automatically. An incorporation date needed for R18 comes from a filing that states it (a Form D's year of incorporation, a Form C), or stays unknown with a manual check.

**Ohio** has no `state_registry` route: read businesssearch.ohiosos.gov in the browser; if it's blocked, it's a gap.

**Browser only** (2026-11-13, MFL): inc.com has no Wayback capture after May 2025, so a 2025 Inc. 5000 listing needs a browser read (save the page to the deal). Apple's iTunes *search* endpoint is blocked by robots.txt; the `lookup?id=` endpoint below still works.

**Places that block us** (Nov 13): the Ohio and Arizona business registries and California's bizfile show a CAPTCHA even in a browser, so formation records there are a manual check. Accela permit portals open a record only after an address search inside a session: archive the search-results page, not the record link (the record link archives as an empty "no results" page). EDGAR exhibits are permanent public records: if one is too large to archive, cite the EDGAR URL.

## The always-run list (cited in nearly every report)

| Source | Covered by | Used in |
|---|---|---|
| **SEC EDGAR filings** (16 of 16 reports) | `research_company` (filer record and filings), `research_offering` (every Form D and Reg CF filing with amounts sold, investors and intermediary) | offering, money, identity, issues |
| **SEC full-text search** (12) | `research_person`, `research_company`: the exact name in quotes, short forms, former names. Finds Form D related-person listings the name search misses. Search the fund name and a distinctive phrase from the pitch with `sec_full_text` yourself | entities, offering, people |
| **BrokerCheck** (16) | `research_person` (by name, then by CRD for full disclosures; pass the CRD when known); `research_company` for a FIRM, with its BrokerCheck and Form ADV | people |
| **Investment adviser records / Form ADV** (9) | `research_company`; read the Form ADV PDF with `research_read` (assets under management as filed, owners, disclosures) | people, entities, fund size |
| **OFAC sanctions** (16) | `research_person`, `research_company`: every person and entity, every name variant | people, entities |
| **CourtListener** (15) | `research_person`, `research_company`: federal dockets including bankruptcy; open a docket through `research_read`; `court_search` with `type: o` for opinions | people, issues |
| **Wayback Machine** (15) | `research_company` gives a website's first-seen date; `wayback_snapshots` lists every capture; `research_read` on captures from each year: claims that changed, team members who disappeared, past deals dropped from the site | track record, issues, drift |

## By question

### Did the raise happen, and for how much?
- `research_offering` covers it: every Form D (amount sold and investor count) and Reg CF Form C (target and maximum, then C-U progress and C-AR annual reports) for the deal and its related entities, with filed-versus-expected facts.
- Reg CF platforms' own pages (Wefunder, Republic, StartEngine, Netcapital): live pages often refuse us, so use their Wayback captures. **The campaign slug can differ from the company name**: on one report the obvious slug (wefunder.com/<name>) had no captures, while a variant with a dot in it had two captures with total raised, investor count, the full cap table and related-party rows. Try name variants with dots and dashes in `wayback_snapshots`.
- **Form C exhibits** are listed in the filing directory (`.../<accession>/`) as `document_N.pdf`; scanned ones come back from `research_read` with no text: call it again with `pageImages` and read the pages as pictures (a 56-page scanned memo, Dec 2026). `documents_list.htm` is JavaScript-only and returns nothing.
- **A StartEngine Form C memorandum follows a fixed layout** (Dec 2026): team about p.5, ownership and prior offerings pp.11-12, liquidity, debt and related parties pp.13-14, use of proceeds pp.14-15, reporting p.16, financial statements from about p.17, the state corporate documents at the end; the StartEngine profile screenshots in the middle can be skipped. Read the pages you need with `pageImages`, four a call.
- **A Form C cover's "Cost of Goods Sold" can hold total operating expenses** (one showed $366,944 on the cover and $0 cost of sales in the statements). Check any cover figure against the statements before using it.
- **Cite a long scanned PDF by page** (house pattern, decided Dec 15): page numbers written in member text aren't shown to members, so make one reference per section of the document you rely on, its link ending `#page=N` and its title naming the page ("Form C memorandum, p. 13: related parties"), and cite those.
- **Statement totals validate a reading of a scan:** tie the figures you read off a scanned statement to the Form C XML.
- **KingsCrowd** (kingscrowd.com): Reg CF raise histories and amounts (2 reports, used in money and offering). Has returned 403 to us.
- **Caplight** (caplight.com): private-company valuations and secondary data, when public.
- Missing filings: check the rule that triggers them before calling one an issue (see the main rulebook).
- **A filer's whole filing history with dates**: `data.sec.gov/submissions/CIK##########.json` (ten-digit, zero-padded CIK) through `research_read`. It showed an umbrella series filer silent for three and a half years (2026-12-10).

### Who are these people?
- `research_person` first: BrokerCheck and adviser records, SEC full text on every name variant, federal courts, sanctions, SEC enforcement, and the licences and patents that fit the stated role and state.
- **California licences** (2026-10-26; `research_person` and `research_company` run them when the role or industry and the state fit): `licence_lookup(registry: "dre", name | number)` for a real estate salesperson, broker or corporation (status, first licensed, RESTRICTED flag, the broker or officer linked), then `research_read` the live DRE record linked on the line for former names and any disciplinary action; `licence_lookup(registry: "cslb", ...)` for a contractor licence and the officers and qualifiers on it. Both from our weekly copy of the regulator's official download (the answer gives its as-of date); current licences only, so not found is not never licensed.
- Other licences at the issuing body: **California Bar** (apps.calbar.ca.gov), state CPA boards via CPAverify, NMLS Consumer Access for lending, other states' real estate boards. Behind a CAPTCHA → a manual check.
- `nih_grants(name, kind: pi)` for a claimed research career.
- **Middle names**: an EDGAR full-text search on "First Last" misses a filing that names them "First Middle Last" (a principal of a Form D filer, 2026-12-15). Search with the middle name or initial too.
- **Team pages drawn by script** (bios that appear only after the page's scripts run, e.g. buildcapital.com's About page): `research_read` and the citation checker see an empty page. Read them in a browser and cite the page.
- **Court name searches miss a company that is one of many defendants**: run a party search on the entity as well (2026-12-10: a federal suit naming one surfaced only through a review site, then a party search).
- **State banking orders**: the Connecticut Department of Banking's bulletin pages link the full order PDFs, which recite other states' earlier orders against the same people.
- Wikipedia only as a pointer to primary sources, never as the source.
- LinkedIn: public search results only (invariant #8).

### Is the entity real and in good standing?
- `research_company` covers the free state registers (CO, CT, NY, OR). **NY covers every entity**, dissolved ones too, by current or former names, with the status after each filing ("DISSOLUTION BY PROCLAMATION → Inactive" is a tax delinquency dissolution; a later "CERTIFICATE OF PAYMENT OF TAXES → Active" reinstates it) and the filed addresses. **CO** includes each entity's filing history (periodic reports, name, agent and jurisdiction changes, delinquency).
- A contractor or broker the deal depends on in California: `licence_lookup` (above).
- **OpenCorporates** pages read through `research_read` (3 reports, identity and entities): foreign qualifications and statuses that CAPTCHA-gated state sites hide. It has walled us with a CAPTCHA; try it, and if it walls, it's a manual check.
- Delaware, California, Florida, Maryland and most other states: try the registry in the browser; if it's blocked, it's a gap with the registry link.
- Domain records: `research_company` with the website (or `domain_lookup`): when the site was registered against "founded in".
- **Who owns a property, and its assessed value**: a state's parcel layer on ArcGIS read through `research_read` often works where county recorders are CAPTCHA-gated. **Vermont**: the VCGI statewide parcel layer (query the ArcGIS REST endpoint by town and owner name or address; it returned the known Killington and Dover parcels, so a miss means a miss). The GIS year differs by town (Killington 2025, Dover 2026): say which year the record is. Deeds and liens stay a manual check.

### Are the claims about partners, customers, patents and products real?
- The counterparty's own site, filings or press: a partner confirming it publicly is **proven**.
- `federal_awards(name)` for government contracts and grants (USAspending, SBIR included); `nih_grants`; `clinical_trials`; `fda_lookup` (a 510(k) is a clearance, not an approval).
- **USPTO** (2 reports): `uspto_lookup(trademark: serial or registration number)` for TSDR status and owner; `uspto_lookup(patent | application | applicant)` for the Open Data Portal's patent record (filed is not granted: check status and grant date). Both need a free USPTO API key; until it's set the tool answers BLOCKED and a person checks tsdr.uspto.gov / ppubs.uspto.gov (a manual check). TSDR has no name search: a mark by name is a person's search at tmsearch.uspto.gov. When USPTO's own record and Google Patents or Justia disagree on inventors or assignees, USPTO's record counts.
- App store listings (apps.apple.com) for product claims: the listing is the sponsor's own words.
- **Apple's iTunes lookup** (`itunes.apple.com/lookup?id=<app id>`) gives the app's original `releaseDate`, dating a "we launched in month X" claim independently; add `&country=gb` (or another country) to test "available in Europe".
- **A deleted marketing page may still be live at a sub-page URL**. Check before writing "gone".

### Are the financial statements audited by a real auditor?
- `research_company` checks the named auditor (pass `auditor`) or who audits the CIK. One lookup: `pcaob_auditor(firm | firmId)`: the auditor's Form AP filings (every SEC-issuer audit report it signed since 2017, with issuer, date and engagement partner); `pcaob_auditor(issuer | cik)`: who audits an SEC issuer. A firm on a Form AP was PCAOB-registered when it filed. From our weekly copy of the AuditorSearch download (as-of date in the answer). It does NOT show registration status, revocations or inspection reports, and an auditor of only private companies or broker-dealers files no Form AP: pcaobus.org's pages are behind a bot check, so those are a manual check.
- State CPA licence of the auditor: CPAverify (a manual check).

### Is the press independent?
- Paid wires are the sponsor's words: GlobeNewswire, PR Newswire, Business Wire, EIN Presswire, Accesswire, IBN, PRWeb, Marquis Who's Who, and syndicated copies on Yahoo Finance, MarketWatch or local news sites (e.g. pr.enewscourier.com).
- Trade press that has been useful: TechCrunch (5 reports), ImpactAlpha, Canary Media, Music Business Worldwide, LA Business Journal, CNBC, local papers (Colorado Sun, WRAL). A trade story "sourced from the company's press release" is the press release, and a sponsored piece ("in collaboration with") is the sponsor's.
- **Industry benchmarks to set a sponsor's numbers against:** Spotify's 6-K Ex.99.1 (margins, subscribers) and Music Business Worldwide's Deezer half-year pieces (for a music streaming business).

### What do customers and investors say?
- **Better Business Bureau** (bbb.org profile: rating, complaint count, unresolved complaints) for B21. Search the business name plus city; a business with no BBB profile is not a finding. If bbb.org blocks the fetch, record B21 unknown with the search you tried, never no.
- **Investor complaints and lawsuits** (T17): CourtListener party searches for the leaders and the firm, state securities regulators' enforcement pages, BrokerCheck disclosures.
- CFPB complaints for financial companies: use the `cfpb_complaints` tool, never `research_read` on a CFPB page (the pages are built by JavaScript and come back empty); BBB, Trustpilot and Glassdoor usually block automated reading (cite what's reachable; otherwise a manual check); Reddit and BiggerPockets through search. A clean `cfpb_complaints` search is a kept run: cite its tool-run.
- **Meta Ad Library** (facebook.com/ads/library, by page name) on EVERY report, not only Meta-ad leads: ads are where the boldest promises live, so what an ad says goes on the claims ledger like anything on the sponsor's site (a 'no fees' or '14% returns' ad the filings contradict is graded contradicted, and on a number investors rely on it is critical fact 6), and whether the ads break Meta's rules answers R22. Search the operator, the fund and its principals. What the ads promise and since when: read it in the browser and mark the reference `browserRead: true` with what the ads said and their start dates. `research_read` can't (robots.txt blocks it and there is no Wayback copy), so it is always a MAIN-SESSION browser read. The address `facebook.com/ads/library/?active_status=all&ad_type=all&view_all_page_id=<page id>` lists every ad, live and stopped, with its start date. Figures often sit in the ad IMAGE, not its text: write what the image says in the reference note. There is no tool: Meta's API covers only political and issue ads in the US. **Read the creatives before grading a target-return claim on a Meta-ad lead**. **Quote each Library ID's own notice**: a "this ad was disabled" notice and an off-site link on two different inactive ads are two facts, never one. An advertiser account that only shares the sponsor's name goes in Staff notes until something besides the name (the landing domain, the page's linked website, the sponsor's own link to it) ties it to them. **Read the page's transparency panel too** (the page's About / "Page transparency" in the Library): it can name the ORGANIZATION responsible for the page, its creation date and where its managers are. It can show one firm responsible for another firm's ad page. That's a proven fact about the page; that one firm runs the other is an inference until a filing says so (an agency or a shared vendor fits the same facts). Save our own dated copy: Meta's pages refuse archiving. Note the landing domain as well: two advertisers on one funnel domain share a vendor, which on its own ties nothing.

### What do the rules say?
- **State adviser exemptions**: a state's private-fund adviser exemption often forbids advertising. Read the state's administrative code on Cornell LII (law.cornell.edu/regulations/<state>), e.g. Utah Admin. Code R164-4-9; state securities sites often fail to load. A Utah GP that advertises can't use the no-filing private-fund exemption.
- **Cornell LII** (law.cornell.edu/cfr) for the text of a rule (Reg CF, Rule 506, Rule 507): cite the rule when deciding whether a filing was required. eCFR (ecfr.gov) has served a "Request Access" CAPTCHA page.

## Where positive evidence comes from (2026-10-26)

A yes on a grading question needs the same bar as a problem: a record the
person or the sponsor didn't write. In rough order of how often they settle it:

- **SEC filings since 2001** (`sec_full_text`): officer and director bios in
  S-1, 10-K, proxy (DEF 14A) and 8-K filings name the role and the years.
  The best single source for anyone who was ever an officer of a public
  company.
- **Form ADV Part 2B** (`adviser_firm`): an adviser's brochure supplements give
  each named person's education and five years of business history; ADV across
  years shows assets under management growing or shrinking.
- **BrokerCheck / IAPD employment history** (`brokercheck`): every firm a
  registered person worked at, about ten years back, plus qualifications.
- **Wire-service press releases** (PR Newswire, Business Wire, GlobeNewswire):
  "X joins Y as CFO", acquisitions, exits. Written by the company announcing
  it, not by the person: counts for the role and the date.
- **News quotes, any legitimate paper, any year**: "X, a vice president at
  Merrill Lynch, said…" confirms the employer at that date. Old archives are
  mostly paywalled (Newspapers.com, ProQuest, NewsBank): a manual check with the
  exact search, never a sign-in.
- **The employer's own team page in the Wayback Machine**
  (`wayback_snapshots`): the person listed in a given year.
- **Licence lookups at the issuer** (NMLS, state bars, CPA boards, real estate
  boards): reachable ones directly; NMLS Consumer Access and some boards refuse
  automated reads (403), so those are manual checks.
- **Patents** (Google Patents): inventor plus the assignee, which is usually
  the employer.
- **Government awards** (`federal_awards`, `nih_grants`): real customers and
  real work.

Degrees are rarely checkable (the clearinghouse is paid and needs consent):
nothing found unless an outside record confirms the exact program.

## Don't rely on (sources shown to be wrong)

A website goes here when a later, stronger source showed something it said was
wrong: a rumour site, a content farm, an aggregator that invents figures, news
that ran ahead of the facts. One line each: **site | date added | which report |
what it got wrong | what showed it**. A source on this list may still point you
to a lead, but it is never cited as evidence on its own; find the primary
record. The citation checker and the skeptic propose additions when they catch
one.

- digitalmusicnews.com (sponsored pieces) | 2026-10-21 | a Reg CF report | a DMN piece "in collaboration with" a partner company described a different product under a similar name | a sponsored piece is the partner's own words, never independent; cite it only as what the company said, and confirm the product name and website match before using it
- cbinsights.com profiles matched by name | 2026-10-21 | a Reg CF report | a profile under a similar name was a different company | match a profile by website or a second identifier (founder, address, CIK), never by name alone

## Waste of time (so far)
- Google Patents, Justia patents: blocked or 403 to us.
- Live Wefunder and Business Wire pages: 403; use Wayback captures.
- News sites that refuse `research_read` (Axios, the Washington Times, WUSA9) and state utility commission case pages (Maryland PSC): try `wayback_snapshots` first and cite the capture. A WebFetch read is a summary, not the page: it can support a sentence only as "reported by <outlet>, <date>", never as a quote, and the citation is the article's own address with a note that it was read as a summary.
- KingsCrowd and digitalmusicnews: 403.
- Bizapedia: CAPTCHA wall. OpenCorporates has walled too (see above).
- ecfr.gov: CAPTCHA wall; use Cornell LII.
- OTC Markets company pages: JavaScript only; use the SEC filings or a browser.
- Trustpilot, BBB, Glassdoor: blocked; manual check if it matters.
- Newsletter archive pages (wealthstackweekly.com, 2026-12-15) can refuse the server while single issues read fine: read the issue's own address, or the archive in a browser.

## What's not here on purpose
- Paid databases (PACER, OpenCorporates API, Cobalt, ATTOM, UniCourt): never, and never suggested. Free route for federal court papers: RECAP copies, on CourtListener or the Internet Archive (`archive.org/metadata/gov.uscourts.<court>.<pacer_case_id>` lists every document RECAP holds for a case). No free route = a gap.
- Private material (emails, call notes, forwarded files): never a source.
