---
name: investor-collective-due-diligence
description: "Research a private investment (a deal, fund, startup raise or real estate offering) with Investor Collective's due diligence process: public-records research on the deal, the people and the companies behind it, written as a report of facts on Investor Collective. Use when the member asks to research, vet, look into, check out or run due diligence on a deal or investment, to carry on a report already started, or to refresh the research on an Investor Collective deal."
---

# Skill: Investor Collective due diligence

Uses the **Investor Collective Due Diligence** connector, which is part of
this plugin.

## What to do

1. **A new deal:** call `run_due_diligence` with what the member gave you (its
   name, a link, the company behind it). It records the deal on Investor
   Collective, or finds it if Investor Collective already has it. Then research
   it with the connector's public-records tools (SEC filings, court records,
   broker and adviser records, sanctions lists, state registries) and save
   what you find to the member's report with the connector's tools.
2. **Carrying on:** `my_deals` lists the member's deals and how far each
   report has got.
3. **A deal Investor Collective already has:** `get_deal`, then
   `start_refresh` if the member wants it updated.
4. At the end, give the member the link to the report.

## What this skill never does

Contacts the sponsor, fills in a form, gives investment advice, or uses
material the member doesn't have permission to share.
