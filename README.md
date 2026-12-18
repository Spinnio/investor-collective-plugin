# Investor Collective Due Diligence

Due diligence on private investments, for members of [Investor Collective](https://investorcollective.io), a private community of accredited investors.

With this plugin, your Claude researches a fund, a real estate offering or a startup round against public records: SEC filings (Form D, Form C, Reg A), federal court records, FINRA BrokerCheck and SEC adviser records, OFAC sanctions lists, state business registries and licences, patents and trademarks, and any documents you choose to add. It lists every important claim the sponsor makes and marks it proven, filed, consistent, unverifiable or contradicted, with its source; gives two grades, one for the operator behind the deal and one for the opportunity itself, each with the reasons behind it; and answers twelve key questions about the opportunity. The result is a report on Investor Collective that other members can read once our team has reviewed it.

It never gives investment advice, recommends an investment, contacts a sponsor or moves money, and never publishes anything without asking you first. Reports state facts and their sources; you decide.

## What's inside

- **A skill** (`skills/investor-collective-due-diligence`): the full due diligence procedure, step by step, with the source playbook in `references/sources.md`.
- **Research helpers** (`agents/`): one file per helper the procedure hands work to, such as the identity mapper, the people checker, the citation checker and the skeptic. Each says what it checks and what it hands back.
- **The connector** (`.mcp.json`): `https://members.investorcollective.io/api/mcp/research`. It comes with the plugin; every lookup and every write to your report goes through it. After installing, open the plugin's Connectors tab, click Connect and sign in with your Investor Collective account.

Setup, step by step: [members.investorcollective.io/research-with-ai](https://members.investorcollective.io/research-with-ai).

## Requirements

- An Investor Collective membership (invite-only, for accredited investors). [Request to join](https://investorcollective.io/request-to-join).
- A paid Claude plan. The Claude desktop app with Cowork runs a full report best.

## Your data

Investor Collective receives only the requests Claude makes to its tools, never the rest of your conversation or your other connectors. A document you ask Claude to add to a report is uploaded to it. At the end of a run Claude may ask whether to send the team a short note on what went wrong (tools that failed, sources that were blocked, steps left undone and anything confusing in the instructions); it shows you the exact text and sends it only if you say yes, and it never includes your messages, a summary of the conversation or your files. Claude asks before posting anything in your name. It keeps the research your Claude adds, credited to you, and a short log of which tool ran on which opportunity. Details: [investorcollective.io/privacy](https://investorcollective.io/privacy).

## License

Copyright Spinnio / Investor Collective. All rights reserved. See [LICENSE](LICENSE).

## Help

[investorcollective.io/research-with-claude](https://investorcollective.io/research-with-claude) · members@investorcollective.io
