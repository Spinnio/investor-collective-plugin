# Investor Collective for Claude

Due diligence on private investments, for members of [Investor Collective](https://investorcollective.io), a private community of accredited investors.

With this plugin, your Claude researches a fund, a real estate offering or a startup round against public records: SEC filings (Form D, Form C, Reg A), federal court records, FINRA BrokerCheck and SEC adviser records, OFAC sanctions lists, state business registries and licences, patents and trademarks, and the documents you attach. It lists every important claim the sponsor makes and marks it proven, filed, consistent, unverifiable or contradicted, with its source; gives two grades, one for the operator behind the deal and one for the opportunity itself, each with the reasons behind it; and answers twelve key questions for the sponsor. The result is a report on Investor Collective that other members can read once our team has reviewed it.

It never gives investment advice, recommends an investment, contacts a sponsor, publishes anything or moves money. Reports state facts and their sources; you decide.

## What's inside

- **A connector** (`.mcp.json`): `https://members.investorcollective.io/api/mcp/research`. Connect it from the plugin's Connectors tab and sign in with your Investor Collective account.
- **A skill** (`skills/investor-collective-due-diligence`): starts the process. The process itself is served by Investor Collective at the start of every run, so it improves without reinstalling the plugin.

## What Claude asks permission for

Claude asks you before it uses a tool, and you decide each time. A report uses:

- **The Investor Collective Due Diligence connector**: lookups that only read (SEC filings, court records, FINRA and SEC adviser records, sanctions lists, state registries, the deal's documents), and the tools that save research to your own report on Investor Collective. None of them publish a deal, contact anyone or move money. Your report stays private to you and our team until we review it.
- **Web search and web fetch**, to read the sponsor's public pages.
- **Subagents**, to run the helper agents that check the research independently.

The plugin ships no settings, hooks or commands, and doesn't change Claude's permission settings.

## Requirements

- An Investor Collective membership (invite-only, for accredited investors). [Request to join](https://investorcollective.io/request-to-join).
- A paid Claude plan. The Claude desktop app with Cowork runs a full report best.

## Your data

Investor Collective receives only the requests Claude makes to its tools, never the rest of your conversation, your files or your other connectors. It keeps the research your Claude adds, credited to you, and a short log of which tool ran on which opportunity. Details: [investorcollective.io/privacy](https://investorcollective.io/privacy).

## Help

[investorcollective.io/research-with-claude](https://investorcollective.io/research-with-claude) · members@investorcollective.io
