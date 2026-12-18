# Due diligence source playbook

**Where useful evidence has come from, by question, and the sites not to rely on.** Read at the start of every run (main session and every research agent). A starting point, not a limit.

**Four research tools run the standard lookups**: `research_person`, `research_company`, `research_offering`, `research_track_record` (past funds from filings). Each gives tool-run ids to cite, nothing-found lines, unconfirmed same-name matches, what's queued and what needs a browser. Single-source tools follow up one lookup. Judgment stays yours.

## Rules for every source

- Public only. Read documents in full (`research_read`, every part). A shared name is not a match. The sponsor repeating itself is not verification. Facts only.
- **Never route around a block.** A page that refuses us (robots.txt, 403, CAPTCHA, sign-in) is recorded as blocked, never read another way. Wayback only for a page's history (earlier versions, dates), never to read a page that blocks us. The browser is for pages open to any visitor (registries, permit and code-report searches). A page behind a CAPTCHA, a bot check or a sign-in, or one that refuses automated reading, is a manual check for the person.
- **The newest deck is the deck of record**: check the newest; mark older decks superseded.
- **Only sources a sponsor stands behind count**: documents the operator sent or attached to the opportunity, offering documents, public filings (SEC, state, court), independent third-party records, and the sponsor's LIVE pages reachable by clicking from its site.
- **Background only** (leads and Staff notes; never the basis for "contradicted", a finding, drift or a sponsor question; not cited on the member report): sponsor material no live page links to (guessed URL, sitemap-only, search-engine deep link, link hidden in code), material for a different fund, and Wayback captures of sponsor pages.
- **Grade answers too**: a Wayback capture never earns a yes or partly alone (except R18, whose proof is archived sites). A member line or answer resting only on one gets a live source or moves to Staff notes. **Exception**: an archived INDEPENDENT publication (article, profile, a Reg CF platform's figures) may support a member line that states the capture date ("as archived in 2024"), never alone a contradicted claim, finding, red or yellow flag, or an answer that LOWERS a grade. `foundVia: wayback`.
- **Our own podcast episodes count**: a published episode tagged with this deal or operator is the sponsor's public statement. Cite `/podcast/<address>` or `/exchange/<post id>`. `foundVia: our_recording`: its spoken figures never alone support a contradicted claim or finding.
- **`foundVia`** on each reference: operator_sent, opportunity_document, filing, linked_page, sitemap_only, search_engine, wayback, url_guess, directory, third_party, our_recording; `appliesTo` (fund name) for another fund's document. A contradicted claim or finding resting only on sitemap_only, search_engine, wayback, url_guess or directory is refused. A record read where its registry or agency keeps it (state registry, EDGAR, BrokerCheck, NMLS, docket, HMDA, licence board, county recorder) is `third_party`; `directory` is a copying aggregator (OpenCorporates, Crunchbase, a members list). A .gov or registry reference without foundVia becomes third_party.
- **Offering documents** filed with the SEC or linked from the live site are PUBLIC (quote, cite). One sent to us or filed confidential is CONFIDENTIAL (only documents the team attached count): full weight in grading and the ledger, but members' text carries only our conclusion, never its wording, page numbers or granular figures (those go in Staff notes). Property addresses, site names, unit counts, ownership structure and headline terms may be used. Full rule: the procedure's "Confidential documents".

## Reading and searching

- **Long sources**: `research_read` and `read_document` take `find` (figure or phrase) and list the parts and pages that hold it; use it before opening a multi-part Form C, PPM or court petition. `research_read` reads Word, PowerPoint and Excel.
- **A partial docket copy never carries a party's role**: note it "partial"; read the full docket (CourtListener docket API or live page) before naming a role.
- **An empty saved search page is not "nothing found"** (it stores the form; ICC-ES needs a manufacturer filter): run it with filters in a browser and save the results.
- **Every name variant, full name each time**: "Christopher" alone proves nothing. `research_person` runs the full legal name, then variants (Chris, middle, maiden) with the last name, citing each; pass forms it can't guess. EDGAR full text on "First Last" misses "First Middle Last".
- **Form D/A totals are cumulative** to the amendment date ("$4.2M sold as of the Mar 2026 amendment"). EDGAR full-text counts are filings, not issuers ("N filings by M issuers").
- **SEC litigation releases and administrative proceedings**: `research_person`/`research_company` search both lists by respondent and keep the run (cite `tool-run:<id>`); `sec_litigation` does one name. Run each principal, the firm and former names. BLOCKED is not nothing found; browser only then. Respondents only, not release text. T17 and R20 rest on it.
- **SALI (the SEC's action lookup for individuals) covers only individuals' actions filed through 2025-09-24 that ended in a judgment or order.** Write "no SEC action in the SEC's litigation lookup (actions through Sep 2025 that ended in a judgment or order)" about a named person with that run cited, never "no SEC action". A company: "no SEC litigation release or administrative proceeding naming <company> as a respondent (searched <date>)" from `sec_litigation`. EDGAR full text doesn't index releases. A "positive control" line needs its own stored run. Run SALI once per name variant, full name each time.

**Form D rules:**
- The Rule 503 annual amendment is owed only by an ongoing offering; old $0-sold Form Ds are history, not a finding.
- A vehicle with no Form D is a GAP, not a finding (Reg S or never sold needs none); say what would settle it.
- A minimum-investment cut over 10% needs an amended Form D (Rule 503(a)(3)); none on file = a missed amendment.

**Places that block us** (manual check, or a gap with the link): Delaware's register (warns automated access gets suspended: never capture it; take R18's incorporation date from a filing or leave it unknown); Ohio (businesssearch.ohiosos.gov), Arizona and California bizfile (CAPTCHA even in a browser). Accela permit portals: archive the search-results page, not the record link. An EDGAR exhibit too large to archive: cite its EDGAR URL. Inc. 5000 listings: read on inc.com in a browser and save to the deal.

## Always run

| Source | Covered by |
|---|---|
| **SEC EDGAR** | `research_company`; `research_offering` (every Form D and Reg CF filing: amounts, investors, intermediary, Item 16, filed vs expected) |
| **SEC full text** | `research_person`, `research_company` (quoted name, short and former names; finds Form D related persons). Fund name and a pitch phrase: `sec_full_text` |
| **BrokerCheck, Form ADV** | `research_person` (name, then CRD; pass the CRD when known); `research_company` for a firm; read the ADV PDF (AUM, owners, disclosures) |
| **OFAC sanctions** | both, every person, entity and variant |
| **CourtListener** | both: federal dockets incl. bankruptcy; open dockets with `research_read`; `court_search` `type: o` for opinions |
| **Wayback** | `research_company` (first seen); `wayback_snapshots`, then captures per year: changed claims, departed people, dropped deals |
| Also in `research_company` | state registers, enforcement, sanctions, USPTO, PCAOB, OTC Markets, CFPB, California licences, domain history |

## By question

### Did the raise happen, and for how much?
- `research_offering`: Form D sold and investors; Form C target/max, C-U progress, C-AR reports. Full filing history: `data.sec.gov/submissions/CIK##########.json` (ten-digit, zero-padded) via `research_read`.
- Reg CF platforms (Wefunder, Republic, StartEngine, Netcapital): a page that refuses us is blocked. Captures only for a campaign's history, with capture date. Slugs differ from names (wefunder.com/<name> may be empty; try dot and dash variants in `wayback_snapshots`).
- **Form C exhibits**: `document_N.pdf` in `.../<accession>/` (`documents_list.htm` is JavaScript, empty). Scanned: `research_read` with `pageImages`, four pages a call.
- **StartEngine Form C layout**: team ~p.5, ownership and prior offerings pp.11-12, liquidity, debt, related parties pp.13-14, use of proceeds pp.14-15, reporting p.16, financials from ~p.17, corporate documents last.
- A Form C cover's "Cost of Goods Sold" can hold total operating expenses: check cover figures against the statements; tie scanned figures to the Form C XML.
- **Long scanned PDF**: one reference per section relied on, link ending `#page=N`, title naming the page ("Form C memorandum, p. 13: related parties").
- KingsCrowd (kingscrowd.com, has returned 403); Caplight (caplight.com) when public.
- A missing filing is an issue only if a rule triggered it.

### Who are these people?
- `research_person` first (adviser records, full text, courts, sanctions, enforcement, licences and patents by role and state).
- **California licences**: `licence_lookup(registry: "dre", name|number)` (status, first licensed, RESTRICTED, linked broker), then `research_read` the live DRE record for former names and discipline; `registry: "cslb"` for contractors and their officers. Current licences only: not found is not never licensed.
- Other licences: California Bar (apps.calbar.ca.gov), CPAverify, NMLS Consumer Access, other states' real estate boards; CAPTCHA or 403 = manual check.
- `nih_grants(name, kind: pi)` for a research career.
- Script-drawn team pages read empty: read in a browser and cite the page.
- A company among many defendants: also run a party search on the entity.
- Connecticut Department of Banking bulletins link full orders reciting other states' orders.
- Wikipedia only as a pointer to primary sources.
- **LinkedIn only through public web search** (no automated LinkedIn scraping). Never search by a person's face.

### Is the entity real and in good standing?
- Free registers CO, CT, NY, OR in `research_company`. NY: every entity incl. dissolved, by current or former name, status per filing ("DISSOLUTION BY PROCLAMATION → Inactive" = tax delinquency; "CERTIFICATE OF PAYMENT OF TAXES → Active" reinstates), addresses. CO: filing history (reports, name, agent, jurisdiction, delinquency).
- OpenCorporates via `research_read`, `foundVia: directory`; CAPTCHA = manual check.
- Other states (Delaware, California, Florida, Maryland…): try in a browser; blocked = a gap with the registry link.
- Domain registration vs "founded in": `research_company` or `domain_lookup`.
- **Property owner and assessed value**: state parcel layers on ArcGIS via `research_read`. Vermont: VCGI statewide parcels (ArcGIS REST by town and owner or address; a miss is a miss); state the GIS year. Deeds and liens: manual check.

### Partners, customers, patents, products
- A counterparty confirming on its own site, filings or press = **proven**.
- `federal_awards` (USAspending incl. SBIR), `nih_grants`, `clinical_trials`, `fda_lookup` (510(k) = clearance, not approval).
- **USPTO**: `uspto_lookup(trademark: number)` for status and owner; `uspto_lookup(patent|application|applicant)` (filed is not granted). Without a key it answers BLOCKED: a person checks tsdr.uspto.gov / ppubs.uspto.gov; marks by name at tmsearch.uspto.gov. USPTO beats Google Patents or Justia.
- App listings (apps.apple.com) are the sponsor's words; `itunes.apple.com/lookup?id=<app id>` gives `releaseDate` (`&country=gb` tests availability).
- A "deleted" page may live at a sub-page URL.

### Audited by a real auditor?
- `research_company` (pass `auditor`) or `pcaob_auditor(firm|firmId)`: Form AP filings since 2017 (issuer, date, partner); `pcaob_auditor(issuer|cik)`: who audits an issuer. A Form AP means registered when filed. No registration status, revocations or inspections, and private-company or broker-dealer auditors file none; pcaobus.org has a bot check, so those and the CPA licence (CPAverify) are manual checks.

### Is the press independent?
- Paid wires are the sponsor's words: GlobeNewswire, PR Newswire, Business Wire, EIN Presswire, Accesswire, IBN, PRWeb, Marquis Who's Who, and syndicated copies (Yahoo Finance, MarketWatch, pr.enewscourier.com). A story "sourced from the company's release" or "in collaboration with" is the sponsor's.
- Useful trade press: TechCrunch, ImpactAlpha, Canary Media, Music Business Worldwide, LA Business Journal, CNBC, local papers (Colorado Sun, WRAL).
- Benchmarks: a listed peer's filings (annual report, 6-K exhibits) and trade press on peers.

### What do customers and investors say?
- **BBB** (bbb.org) for B21, name plus city. No profile is not a finding; if blocked, B21 is unknown with the search tried, never no.
- **T17**: CourtListener party searches, state securities enforcement pages, BrokerCheck disclosures.
- CFPB: `cfpb_complaints` only (pages read empty); a clean search is citable.
- Trustpilot, Glassdoor, often BBB refuse automated reading or need sign-in: manual check. Reddit, BiggerPockets through search.
- **Meta Ad Library** (facebook.com/ads/library) on EVERY report: ad claims go on the ledger like the site (a 'no fees' or '14% returns' ad the filings contradict is contradicted; on a number investors rely on, critical fact 6); breaking Meta's rules answers R22. Ask the person to open it themselves, search the operator, fund and principals, and tell you what the ads say and their start dates (figures often in the IMAGE; the "Page transparency" panel can name the responsible organization). Record it as their read (`browserRead: true`, what they said). If they can't, it's a gap. A same-name advertiser isn't the sponsor until landing domain, linked site or the sponsor's own link ties it. One firm responsible for another's ad page is a fact about the page; that one runs the other is inference until a filing says so.

### What do the rules say?
- Rule text on Cornell LII: law.cornell.edu/cfr (Reg CF, Rule 506, 507) and law.cornell.edu/regulations/<state>. State adviser exemptions often forbid advertising (a Utah GP that advertises loses the no-filing private-fund exemption, Utah Admin. Code R164-4-9). ecfr.gov and state securities sites often fail.

## Where positive evidence comes from

A yes needs a record the person or sponsor didn't write, roughly in order: SEC bios since 2001 (`sec_full_text`: S-1, 10-K, DEF 14A, 8-K, with role and years); Form ADV Part 2B (education, five years' history, AUM trend); BrokerCheck / IAPD (every firm, ~ten years); wire releases ("X joins Y as CFO") for role and date; news quotes in any paper, any year (paywalled archives such as Newspapers.com, ProQuest, NewsBank: manual check, never a sign-in); employer team pages in Wayback; licence boards (403 = manual check); Google Patents (inventor plus assignee); `federal_awards`, `nih_grants`. Degrees are rarely checkable (paid, needs consent): nothing found unless an outside record confirms the program.

## Don't rely on

Added when a stronger source showed a site wrong: **site | date | report | what was wrong | what showed it**. May point to a lead; never cited alone. The citation checker and skeptic propose lines.

- digitalmusicnews.com (sponsored pieces) | 2026-10-21 | a Reg CF report | an "in collaboration with" piece described a different product with a similar name | sponsored = the partner's words; match product name and website first
- cbinsights.com profiles matched by name | 2026-10-21 | a Reg CF report | a similar-name profile was another company | match by website or a second identifier (founder, address, CIK)

## Waste of time

- Blocked or 403, recorded as blocked: Google Patents (often; try USPTO first), Justia, live Wefunder, Business Wire, KingsCrowd, digitalmusicnews, Axios, the Washington Times, WUSA9, state utility commission dockets (Maryland PSC).
- CAPTCHA walls: Bizapedia, OpenCorporates, ecfr.gov (use Cornell LII).
- OTC Markets pages: JavaScript only; use SEC filings or a browser.
- Newsletter archives may refuse us while single issues read: read the issue's own address.
- A WebFetch read is a summary: only "reported by <outlet>, <date>", never a quote; cite the article's address, noting the summary.

## Not here on purpose

- **No paid lookups or databases** (PACER, OpenCorporates API, Cobalt, ATTOM, UniCourt): never used, never proposed. Free federal court papers: RECAP on CourtListener or `archive.org/metadata/gov.uscourts.<court>.<pacer_case_id>`. No free route = a gap.
- Private material (emails, call notes, forwarded files): never a source.
