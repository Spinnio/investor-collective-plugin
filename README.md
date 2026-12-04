# Investor Collective for Claude

Due diligence on private investments, for members of [Investor Collective](https://investorcollective.io), a private community of accredited investors.

With this plugin, your Claude researches a fund, a real estate offering or a startup round against public records: SEC filings (Form D, Form C, Reg A), federal court records, FINRA BrokerCheck and SEC adviser records, OFAC sanctions lists, state business registries and licences, patents and trademarks, and the documents you attach. It lists every important claim the sponsor makes and marks it proven, filed, consistent, unverifiable or contradicted, with its source; gives two grades, one for the operator behind the deal and one for the opportunity itself, each with the reasons behind it; and answers twelve key questions for the sponsor. The result is a report on Investor Collective that other members can read once our team has reviewed it.

It never gives investment advice, recommends an investment, contacts a sponsor, publishes anything or moves money. Reports state facts and their sources; you decide.

## What's inside

- **A skill** (`skills/investor-collective-due-diligence`): the full due diligence procedure, step by step, with the source playbook in `references/sources.md`.
- **Research helpers** (`agents/`): one file per helper the procedure hands work to, such as the identity mapper, the people checker, the citation checker and the skeptic. Each says what it checks and what it hands back.
- **The connector it works with**: `https://members.investorcollective.io/api/mcp/research`. The plugin needs it: every lookup and every write to your report goes through it. If you installed the plugin from Claude's directory, it comes with the plugin (this repository carries its `.mcp.json`); connect it from the plugin's Connectors tab and sign in with your Investor Collective account. If you downloaded the plugin from Investor Collective, add the connector first, as the setup page shows; the download leaves the connector file out so you don't end up with two.

Setup, step by step: [members.investorcollective.io/research-with-ai](https://members.investorcollective.io/research-with-ai).

## Requirements

- An Investor Collective membership (invite-only, for accredited investors). [Request to join](https://investorcollective.io/request-to-join).
- A paid Claude plan. The Claude desktop app with Cowork runs a full report best.

## Your data

Investor Collective receives only the requests Claude makes to its tools, never the rest of your conversation, your files or your other connectors. It keeps the research your Claude adds, credited to you, and a short log of which tool ran on which opportunity. Details: [investorcollective.io/privacy](https://investorcollective.io/privacy).

## License

Copyright Spinnio / Investor Collective. All rights reserved. See [LICENSE](LICENSE).

## Help

[investorcollective.io/research-with-claude](https://investorcollective.io/research-with-claude) · members@investorcollective.io
