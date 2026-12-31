# Business Verification: Contractor Licenses, Company Records & Sanctions

Check a contractor, a licensed professional or a company against public records from your AI agent. Give a license number or a business name and get the license as the board publishes it: status, expiry, classifications, bond, insurance, workers' comp and public discipline. Check that a company is registered and in good standing, see its registered agent, officers and latest filings, screen it and its principals against the UK Sanctions List, or run a combined vendor check that ends in one report. The plugin covers **contractor boards in 16 US states**, **CPAs, FINRA brokers, California, Illinois, Virginia and Texas licensing boards, child care, cannabis, trucking and city business licenses**, **company registries in Florida, New York, Colorado, Connecticut and Oregon, SEC EDGAR, US nonprofits, Poland and EU legal notices**, and **the UK Sanctions List**.

It works in Claude (chat, Cowork and Claude Code) and installs as a native plugin in OpenAI Codex, Gemini CLI, GitHub Copilot, Grok, Cursor, Hermes Agent and OpenCode, with the skills usable in many more agents (see [Other AI agents](#other-ai-agents-codex-gemini-cli-copilot-and-more)). There are no developer accounts to set up. Lookups run as pay-per-record Apify Actors on your own Apify account, and you only pay for records that come back plus a small start fee per run.

The Actors are published on Apify Store by the plugin's author (FuelMyAgent; the Store lists the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid when they run. Before the first paid run in a conversation, the agent names the Actor, shows the estimated cost and waits for your yes. You can also search every source by hand on the board's or registry's own site, without Apify.

## Public records only: not a consumer reporting agency

This plugin checks **public licensing and business records**. It is **not a consumer reporting agency**, its results are **not consumer reports**, and it **must not be used to screen individuals for employment, housing or tenancy, credit or insurance**, or for any other purpose covered by the Fair Credit Reporting Act (FCRA) or similar laws. The skills decline such requests and point to the licensing board's own verification or an FCRA-compliant screening provider.

The intended use is checking a business or a licensed professional you plan to hire, buy from or work with: that a contractor's license is active and bonded, that a supplier is a registered company, that a CPA or broker is licensed, that a counterparty is not on the UK sanctions list. Answers stay limited to what the official record shows. A record found is not an endorsement, a record not found is not proof that a business is unlicensed, and nothing here is a certified verification or legal advice: confirm anything that matters on the source's own page, which every answer links.

## What you can ask

- "Is California contractor license 1000001 active, bonded and free of discipline?"
- "Check this roofer's Washington L&I registration and workers' comp."
- "Does this Florida general contractor's DBPR license expire soon?"
- "Is Arizona ROC license 123456 in good standing? Any complaints?"
- "Look up this electrician on the Texas TDLR license search."
- "Is Jane Smith a licensed CPA in New York?"
- "Check CRD 3081088 on FINRA BrokerCheck."
- "Is this moving company's USDOT number active, and what is its safety rating?"
- "Is this daycare in Houston licensed? Any enforcement actions?"
- "Is Sunshine Holdings LLC active on Sunbiz? Who is the registered agent?"
- "Find the New York DOS record for Acme Plumbing LLC."
- "Latest 10-K and 8-K filings for ticker AAPL."
- "Is this charity a registered 501(c)(3)? Revenue and expenses from its latest Form 990."
- "What does this German supplier's website Impressum say about its register number and VAT ID?"
- "Is this Polish company in bankruptcy or restructuring? KRS 0000184508."
- "Screen Acme Trading Ltd and its two directors against the UK Sanctions List."
- "Run a vendor check on Acme Roofing LLC in Washington before I sign the contract."
- "What would checking 50 California contractor licenses cost?"

The agent picks the right board or registry for the state or country, runs it, waits for the result, matches the record to the business you asked about and shows a card or a report, with the Apify cost worked out from the published prices. When a name matches several businesses, it lists them and asks which one; when nothing is found, it says which source was searched and with what input, rather than calling the business unlicensed.

## Sources covered

Every source below is an Apify Actor published by FuelMyAgent under the `muhammadafzal` account. Prices are in [Pricing](#pricing).

**Contractor licenses** (`contractor-license-check`)

| State | Source | Actor | What it adds |
|---|---|---|---|
| Arizona | Registrar of Contractors | `az-roc-contractor-license-scraper` | classifications, bond, complaints (detail pages) |
| California | Contractors State License Board | `cslb-california-scraper` | bonds, workers' comp, personnel, disciplinary actions |
| Colorado | DORA electrical and plumbing contractors | `colorado-contractor-leads` | status and dates, optional Colorado business-entity match (general contractors are licensed locally) |
| Connecticut | Department of Consumer Protection, 17 contractor credentials | `connecticut-contractor-directory-leads-scraper` | credential status and dates |
| Florida | DBPR construction licenses | `florida-dbpr-contractor-directory` | status, license class, dates (weekly data file) |
| Illinois | IDFPR roofing contractors | `illinois-roofing-contractor-directory-leads-scraper` | status and discipline |
| Louisiana | State Licensing Board for Contractors | `louisiana-contractor-license-lookup` | license type, status, expiry; search by qualifying party |
| Massachusetts | Construction Supervisor Licenses | `massachusetts-construction-license-lookup` | status and expiry |
| Michigan | LARA builders and trade contractors | `michigan-contractor-license-lookup` | status, expiry, licensee |
| Nevada | State Contractors Board | `nevada-contractor-license-lookup` | monetary limit, bonds, principals |
| North Carolina | Licensing Board for General Contractors | `nc-licensing-board-general-contractors-scraper` | limitation, classifications, qualifiers |
| Oregon | Construction Contractors Board (active licenses) | `oregon-ccb-contractor-directory-leads-scraper` | bond, insurance, workers' comp |
| Tennessee | Department of Commerce and Insurance | `tennessee-contractor-license-lookup` | monetary limit, classifications |
| Texas | Department of Licensing and Regulation | `tdlr-texas-scraper` | electricians, A/C and other TDLR programs, discipline |
| Virginia | DPOR, all contractor classes | `virginia-dpor-professional-license-scraper` | license type, expiry, status if DPOR shows one |
| Washington | L&I contractor registry and trade licenses | `washington-contractor-directory-leads-scraper` | bonds, insurance, workers' comp, violation flags |

**Professional and business licenses** (`professional-license-check`)

| Who | Source | Actor |
|---|---|---|
| CPAs, all participating states | NASBA CPAverify | `nasba-cpa-directory-scraper` |
| Stockbrokers and broker-dealer firms | FINRA BrokerCheck | `finra-brokercheck-scraper` |
| California licensees of 32 boards (nurses, pharmacists, engineers, pest control and more) | Department of Consumer Affairs | `california-dca-professional-license-scraper` |
| Illinois licensees | IDFPR | `illinois-license-scraper` |
| Virginia licensees (real estate, appraisers, engineers and more) | DPOR | `virginia-dpor-professional-license-scraper` |
| Texas licensees | TDLR | `tdlr-texas-scraper` |
| Child care providers in NY, TX, WA, PA, DE and CO | state licensing data | `daycare-license-lookup-scraper` |
| California cannabis businesses | Department of Cannabis Control | `california-cannabis-license-scraper` |
| Trucking companies and freight brokers | FMCSA SAFER | `fmcsa-carrier-safety-scraper` |
| City business licenses | city portals run by HdL | `hdl-municipal-business-license-lookup` |

**Company records** (`company-records-check`)

| Need | Source | Actor |
|---|---|---|
| Florida registration, status, agent, officers | Division of Corporations (Sunbiz) | `sunbiz-florida-business-scraper` |
| New York registration, agent, filings (active entities) | Department of State | `ny-business-entity-scraper` |
| Colorado, Connecticut, Oregon registration and agent | state open-data registries | `co-ct-or-business-entity-registry` |
| Annual reports and material events | SEC EDGAR | `sec-edgar-scraper` |
| Private offerings (Form D) | SEC EDGAR | `sec-form-d-scraper` |
| Nonprofit status and Form 990 finances | ProPublica Nonprofit Explorer (IRS data) | `guidestar-propublica-nonprofit-scraper` |
| Polish company filings | KRS financial-documents register | `poland-krs-financial-statements-scraper` |
| Polish insolvency and enforcement entries | KRS extract (Ministry of Justice) | `poland-krz-national-debtor-registry-scraper` |
| Declared legal entity, VAT ID, register number | a company website's Impressum | `impressum-eu-legal-notice-extractor` |
| Franchise filings and FDDs | Minnesota Department of Commerce | `minnesota-franchise-registrations-scraper` |
| Active franchise registrations | Wisconsin DFI | `wisconsin-franchise-search-scraper` |
| Recent published court opinions naming a company | CourtListener | `courtlistener-rss-scraper` |

**Sanctions** (`sanctions-screening`)

| List | Actor |
|---|---|
| UK Sanctions List (successor to OFSI's Consolidated List) | `uk-hm-treasury-sanctions-scraper` |

Not covered: contractor boards of the other states, company registries of the other states and countries (Delaware, California, Texas, UK Companies House and others), the US OFAC, EU and UN sanctions lists, politically exposed persons, credit reports, liens and judgments, beneficial ownership and complete litigation history. The agent says so instead of guessing. Ratings, reviews and BBB complaints are not public licensing records and are not part of this plugin.

## How to set it up

1. Install the plugin. In Claude Code (2.1.292 or newer), one command adds the FuelMyAgent marketplace and installs it:

   ```bash
   claude plugin install business-verification --marketplace FuelMyAgent/fuelmyagent
   ```

   On an older version, run `claude plugin marketplace add FuelMyAgent/fuelmyagent`, then `claude plugin install business-verification@fuelmyagent`. Claude Code downloads plugins with Git, so Git must be installed.

   If you installed the plugin earlier from this repository, remove that copy first so it does not load twice; the [changelog](CHANGELOG.md) has the command.

   In the Claude app (chat and Cowork), [open the plugin in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=business-verification). The **Add marketplace** window comes up with the address filled in: press **Sync**, then **Add** on the plugin. To do it by hand, open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`, then choose the plugin and press **Add**.
2. Connect Apify. In Claude Code the plugin brings its own **business-records** server; connect it with `/mcp` as described below this list. In the Claude app (chat and Cowork), add the FuelMyAgent connector once: open **Customize > Connectors**, choose **Add custom connector**, name it `FuelMyAgent` and paste `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`. On a Team or Enterprise plan, an owner adds it once for the organization in **Organization settings > Connectors**, and each member then presses **Connect**. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. Both are Apify's official MCP server (`mcp.apify.com`): the plugin's server is limited to its 37 Actors. The FuelMyAgent connector has no such limit: it can start any Actor on Apify, and the plugin's skills tell your AI to use only FuelMyAgent's. A browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try it without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one FuelMyAgent runs. If the plugin's page in Claude shows an Apify connector under **Connectors**, its **Connect** button may lead to Apify's general connector, which cannot start these Actors: add the FuelMyAgent connector as described above.

   In the browser, click your account on the page **Sign in with Apify**, then **Allow access** on the next page. Both pages ask for full access to your Apify account. This access goes to your AI app, not to FuelMyAgent, and you can remove it at any time in Apify, under **Settings > API & Integrations**. With Claude Code, the second page has an orange notice that Apify has not verified the application. It is about Claude Code, not about this plugin.
3. Ask for a license check, a company record, a sanctions screen or a vendor check.

In Claude Code, connect the server with `/mcp`: choose **business-records**, then **Authenticate**. Before the sign-in, `/mcp` can show "couldn't load tools" beside it; that is normal. `/business-verification:license-check 1000001 California` runs a license check directly.

## Other AI agents: Codex, Gemini CLI, Copilot and more

The skills and the **business-records** server are the same in every app; only the manifest each app reads differs. Every app signs you in to Apify in the browser, and lookups are billed to your own Apify account exactly as in Claude.

| App | Install | What loads |
|---|---|---|
| Claude (chat, Cowork, Claude Code) | [How to set it up](#how-to-set-it-up) | skills, commands, vendor-report-writer agent, business-records server |
| OpenAI Codex (CLI and app) | [OpenAI Codex](#openai-codex) | skills, business-records server |
| Gemini CLI (and Qwen Code) | [Gemini CLI](#gemini-cli) | skills, commands, vendor-report-writer subagent, business-records server |
| GitHub Copilot CLI and VS Code | [GitHub Copilot](#github-copilot-cli-and-vs-code) | skills, commands, vendor-report-writer agent, business-records server |
| Grok Build | [Grok Build](#grok-build) | skills, commands, vendor-report-writer agent, business-records server |
| Cursor and Grok Bot | [Grok Bot and Cursor](#grok-bot-and-cursor) | skills, commands, vendor-report-writer agent, business-records server |
| Hermes Agent | [Hermes Agent](#hermes-agent) | skills, business-records server |
| OpenCode | [OpenCode](#opencode) | skills, commands, vendor-report-writer subagent, business-records server |
| Antigravity, Kiro, Devin, Factory Droid, Augment, Junie, Mistral Vibe | [More agents](#more-agents) | skills and business-records server, plus commands and agent where the app supports them |
| Any other agent with skills support | [More agents](#more-agents) | skills, plus the server URL added by hand |

Version 1.0.4 passes the plugin validators of Claude Code 2.1.357 and Hermes Agent 1.0.3. On 2026-12-23 the install commands for Claude Code, Codex, GitHub Copilot CLI, Grok Build and Qwen Code were run with version 1.0.2, and the plugin installed in each. The commands for the other apps follow each app's published plugin format and were not run for this release.

### OpenAI Codex

Needs Codex CLI 0.142 or newer (`codex update`). The Codex app uses the same settings, so the plugin appears there too.

```bash
codex plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
codex plugin add business-verification@fuelmyagent
```

```bash
codex mcp login business-records
```

The last command opens Apify's sign-in page in your browser. You can also call a skill by name, for example `$contractor-license-check`. Codex loads the skills and the business-records server, but not the commands or the vendor-report-writer agent, so ask for a full report in plain words there.

### Gemini CLI

```bash
gemini extensions install https://github.com/FuelMyAgent/business-verification
```

When Gemini CLI first connects to the business-records server it opens Apify's sign-in page in your browser; if it does not, run `/mcp auth business-records` inside Gemini CLI. The extension adds the skills, the `/license-check`, `/company-check`, `/sanctions-check`, `/vendor-check` and `/vendor-report` commands and the vendor-report-writer subagent. Update it later with `gemini extensions update business-verification`.

Qwen Code installs the same extension: `qwen extensions install FuelMyAgent/business-verification:business-verification`.

### GitHub Copilot CLI and VS Code

```bash
copilot plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
copilot plugin install business-verification@fuelmyagent
```

In a Copilot CLI session, run `/mcp auth business-records` to sign in to Apify. The plugin adds the skills, the five commands, the vendor-report-writer agent and the business-records server.

In VS Code, turn on the `chat.plugins.enabled` setting, run **Chat: Install Plugin from Source** from the Command Palette and enter `FuelMyAgent/business-verification`.

### Grok Build

```bash
grok plugin install FuelMyAgent/business-verification --trust
```

`--trust` confirms that you trust the plugin; without it, Grok installs nothing. Then open `/mcps`, select **business-records** and press `i` to sign in to Apify.

### Grok Bot and Cursor

The plugin is not listed in their marketplaces yet. Once it is, add it from the marketplace and sign in to Apify when the business-records server asks.

On grok.com you can use the Actors today without the skills: open Connectors, add a custom connector and paste the server URL below.

### Hermes Agent

Needs Hermes 0.21.6 or newer, which loads Agent Plugins packages (a root `plugin.json`).

```bash
hermes plugins install FuelMyAgent/business-verification --enable
```

The package declares the business-records server, but Hermes signs in to a remote server only when your own configuration asks for it. Register the server under the same name with browser sign-in, so Hermes uses your Apify account for it. Run this in a terminal, not from a script, because Hermes starts the sign-in only when it can talk to you:

```bash
hermes mcp add business-records --auth oauth --url "https://mcp.apify.com/?tools=muhammadafzal/az-roc-contractor-license-scraper,muhammadafzal/cslb-california-scraper,muhammadafzal/colorado-contractor-leads,muhammadafzal/connecticut-contractor-directory-leads-scraper,muhammadafzal/florida-dbpr-contractor-directory,muhammadafzal/illinois-roofing-contractor-directory-leads-scraper,muhammadafzal/louisiana-contractor-license-lookup,muhammadafzal/massachusetts-construction-license-lookup,muhammadafzal/michigan-contractor-license-lookup,muhammadafzal/nc-licensing-board-general-contractors-scraper,muhammadafzal/nevada-contractor-license-lookup,muhammadafzal/oregon-ccb-contractor-directory-leads-scraper,muhammadafzal/tdlr-texas-scraper,muhammadafzal/tennessee-contractor-license-lookup,muhammadafzal/virginia-dpor-professional-license-scraper,muhammadafzal/washington-contractor-directory-leads-scraper,muhammadafzal/california-dca-professional-license-scraper,muhammadafzal/illinois-license-scraper,muhammadafzal/nasba-cpa-directory-scraper,muhammadafzal/finra-brokercheck-scraper,muhammadafzal/daycare-license-lookup-scraper,muhammadafzal/california-cannabis-license-scraper,muhammadafzal/fmcsa-carrier-safety-scraper,muhammadafzal/hdl-municipal-business-license-lookup,muhammadafzal/sunbiz-florida-business-scraper,muhammadafzal/ny-business-entity-scraper,muhammadafzal/co-ct-or-business-entity-registry,muhammadafzal/sec-edgar-scraper,muhammadafzal/sec-form-d-scraper,muhammadafzal/guidestar-propublica-nonprofit-scraper,muhammadafzal/poland-krs-financial-statements-scraper,muhammadafzal/poland-krz-national-debtor-registry-scraper,muhammadafzal/impressum-eu-legal-notice-extractor,muhammadafzal/minnesota-franchise-registrations-scraper,muhammadafzal/wisconsin-franchise-search-scraper,muhammadafzal/courtlistener-rss-scraper,muhammadafzal/uk-hm-treasury-sanctions-scraper"
```

Hermes opens Apify's consent page in your browser. After you allow access it lists the server's tools (the 37 Actors plus the run, dataset and record tools); press Enter to enable them all. `hermes mcp test business-records` confirms the connection, and `hermes mcp login business-records` signs in again later if the access is ever revoked.

Every lookup is a paid Actor run on your Apify account, so the package marks the server `untrusted`: Hermes asks before each call and refuses them in unattended runs. Your own server entry replaces the package's entry, including that setting; add `trust: untrusted` under `mcp_servers.business-records` in `~/.hermes/config.yaml` to keep the prompts.

To install only one skill instead of the whole package: `hermes skills install FuelMyAgent/business-verification/skills/contractor-license-check`. The business-records server still has to be added as above.

### OpenCode

OpenCode has no plugin bundle, so the skills, the server and the extras are added separately:

```bash
npx skills add FuelMyAgent/business-verification -a opencode -g
```

```bash
opencode mcp add business-records --url "https://mcp.apify.com/?tools=muhammadafzal/az-roc-contractor-license-scraper,muhammadafzal/cslb-california-scraper,muhammadafzal/colorado-contractor-leads,muhammadafzal/connecticut-contractor-directory-leads-scraper,muhammadafzal/florida-dbpr-contractor-directory,muhammadafzal/illinois-roofing-contractor-directory-leads-scraper,muhammadafzal/louisiana-contractor-license-lookup,muhammadafzal/massachusetts-construction-license-lookup,muhammadafzal/michigan-contractor-license-lookup,muhammadafzal/nc-licensing-board-general-contractors-scraper,muhammadafzal/nevada-contractor-license-lookup,muhammadafzal/oregon-ccb-contractor-directory-leads-scraper,muhammadafzal/tdlr-texas-scraper,muhammadafzal/tennessee-contractor-license-lookup,muhammadafzal/virginia-dpor-professional-license-scraper,muhammadafzal/washington-contractor-directory-leads-scraper,muhammadafzal/california-dca-professional-license-scraper,muhammadafzal/illinois-license-scraper,muhammadafzal/nasba-cpa-directory-scraper,muhammadafzal/finra-brokercheck-scraper,muhammadafzal/daycare-license-lookup-scraper,muhammadafzal/california-cannabis-license-scraper,muhammadafzal/fmcsa-carrier-safety-scraper,muhammadafzal/hdl-municipal-business-license-lookup,muhammadafzal/sunbiz-florida-business-scraper,muhammadafzal/ny-business-entity-scraper,muhammadafzal/co-ct-or-business-entity-registry,muhammadafzal/sec-edgar-scraper,muhammadafzal/sec-form-d-scraper,muhammadafzal/guidestar-propublica-nonprofit-scraper,muhammadafzal/poland-krs-financial-statements-scraper,muhammadafzal/poland-krz-national-debtor-registry-scraper,muhammadafzal/impressum-eu-legal-notice-extractor,muhammadafzal/minnesota-franchise-registrations-scraper,muhammadafzal/wisconsin-franchise-search-scraper,muhammadafzal/courtlistener-rss-scraper,muhammadafzal/uk-hm-treasury-sanctions-scraper"
```

```bash
opencode mcp auth business-records
```

For the commands and the vendor-report-writer subagent, copy the `opencode/commands` and `opencode/agents` folders of this repository into `~/.config/opencode/`.

### More agents

| App | How to install |
|---|---|
| Google Antigravity | `agy plugin install https://github.com/FuelMyAgent/business-verification` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then `https://github.com/FuelMyAgent/business-verification` |
| Devin (formerly Windsurf) | `devin plugins install FuelMyAgent/business-verification` |
| Factory Droid | `droid plugin marketplace add FuelMyAgent/fuelmyagent`, then `droid plugin install business-verification@fuelmyagent --scope user` |
| Augment (Auggie CLI) | `auggie plugin marketplace add FuelMyAgent/fuelmyagent`, then enable the plugin in `/plugins` |
| JetBrains Junie CLI | `/extensions marketplace add FuelMyAgent/business-verification`, then `/extensions install business-verification` |
| Mistral Vibe | clone this repository into `~/.vibe/plugins/business-verification`, run `/reload-plugins`, then `/mcp login business-records` |
| Cline, Kilo Code, Amp, Goose and other agents that read Agent Skills | `npx skills add FuelMyAgent/business-verification` installs the skills; then add the server URL below as a remote MCP server with OAuth in that app |

### Server URL

Any MCP client can use the Actors directly by adding this URL as a remote (streamable HTTP) server with OAuth:

```
https://mcp.apify.com/?tools=muhammadafzal/az-roc-contractor-license-scraper,muhammadafzal/cslb-california-scraper,muhammadafzal/colorado-contractor-leads,muhammadafzal/connecticut-contractor-directory-leads-scraper,muhammadafzal/florida-dbpr-contractor-directory,muhammadafzal/illinois-roofing-contractor-directory-leads-scraper,muhammadafzal/louisiana-contractor-license-lookup,muhammadafzal/massachusetts-construction-license-lookup,muhammadafzal/michigan-contractor-license-lookup,muhammadafzal/nc-licensing-board-general-contractors-scraper,muhammadafzal/nevada-contractor-license-lookup,muhammadafzal/oregon-ccb-contractor-directory-leads-scraper,muhammadafzal/tdlr-texas-scraper,muhammadafzal/tennessee-contractor-license-lookup,muhammadafzal/virginia-dpor-professional-license-scraper,muhammadafzal/washington-contractor-directory-leads-scraper,muhammadafzal/california-dca-professional-license-scraper,muhammadafzal/illinois-license-scraper,muhammadafzal/nasba-cpa-directory-scraper,muhammadafzal/finra-brokercheck-scraper,muhammadafzal/daycare-license-lookup-scraper,muhammadafzal/california-cannabis-license-scraper,muhammadafzal/fmcsa-carrier-safety-scraper,muhammadafzal/hdl-municipal-business-license-lookup,muhammadafzal/sunbiz-florida-business-scraper,muhammadafzal/ny-business-entity-scraper,muhammadafzal/co-ct-or-business-entity-registry,muhammadafzal/sec-edgar-scraper,muhammadafzal/sec-form-d-scraper,muhammadafzal/guidestar-propublica-nonprofit-scraper,muhammadafzal/poland-krs-financial-statements-scraper,muhammadafzal/poland-krz-national-debtor-registry-scraper,muhammadafzal/impressum-eu-legal-notice-extractor,muhammadafzal/minnesota-franchise-registrations-scraper,muhammadafzal/wisconsin-franchise-search-scraper,muhammadafzal/courtlistener-rss-scraper,muhammadafzal/uk-hm-treasury-sanctions-scraper
```

## Pricing

The plugin itself is free. Each record is billed by Apify on your account at the Actor's pay-per-event price, plus a start fee per run. Prices below are the Apify Store prices on the FREE tier as of 2026-12-29; paid Apify plans pay the same or less (about 20 percent less on the top tiers for most Actors). A lookup that finds nothing normally charges only the start fee.

| Source | Actor | Per record | Per run start | Example |
|---|---|---|---|---|
| Arizona ROC | `az-roc-contractor-license-scraper` | USD 0.134 | USD 0.006 | 1 license: about USD 0.14 |
| California CSLB | `cslb-california-scraper` | USD 0.025 | USD 0.006 | 1 license: about USD 0.03 |
| Colorado DORA | `colorado-contractor-leads` | USD 0.01 | USD 0.005 | 1 license: about USD 0.02 |
| Connecticut DCP | `connecticut-contractor-directory-leads-scraper` | USD 0.0009 | USD 0.005 | 3 credentials: about USD 0.01 |
| Florida DBPR | `florida-dbpr-contractor-directory` | USD 0.009 | USD 0.005 | 1 license: about USD 0.01 |
| Illinois roofing | `illinois-roofing-contractor-directory-leads-scraper` | USD 0.001 | USD 0.005 | 1 license: about USD 0.01 |
| Louisiana LSLBC | `louisiana-contractor-license-lookup` | USD 0.006 | USD 0.005 | 1 license: about USD 0.01 |
| Massachusetts CSL | `massachusetts-construction-license-lookup` | USD 0.01 | USD 0.006 | 1 license: about USD 0.02 |
| Michigan LARA | `michigan-contractor-license-lookup` | USD 0.01 | USD 0.005 | 1 license: about USD 0.02 |
| North Carolina NCLBGC | `nc-licensing-board-general-contractors-scraper` | USD 0.003 | USD 0.006 | 1 license: about USD 0.01 |
| Nevada NSCB | `nevada-contractor-license-lookup` | USD 0.006 | USD 0.005 | 1 license: about USD 0.01 |
| Oregon CCB | `oregon-ccb-contractor-directory-leads-scraper` | USD 0.002 | USD 0.005 | 1 license: about USD 0.01 |
| Texas TDLR | `tdlr-texas-scraper` | USD 0.025 | USD 0.006 | 1 license: about USD 0.03 |
| Tennessee | `tennessee-contractor-license-lookup` | USD 0.01 | USD 0.005 | 1 license: about USD 0.02 |
| Virginia DPOR | `virginia-dpor-professional-license-scraper` | USD 0.006 | USD 0.006 | 1 license: about USD 0.01 |
| Washington L&I | `washington-contractor-directory-leads-scraper` | USD 0.01 | USD 0.005 | 1 registration: about USD 0.02 |
| California DCA | `california-dca-professional-license-scraper` | USD 0.002 | USD 0.006 | 5 matches: about USD 0.02 |
| Illinois IDFPR | `illinois-license-scraper` | USD 0.003 | USD 0.026 | 3 matches: about USD 0.04 |
| NASBA CPAverify | `nasba-cpa-directory-scraper` | USD 0.005 | USD 0.005 | 5 matches: about USD 0.03 |
| FINRA BrokerCheck | `finra-brokercheck-scraper` | USD 0.005 | USD 0.006 | 1 CRD lookup: about USD 0.01 |
| Child care | `daycare-license-lookup-scraper` | USD 0.002 | USD 0.005 | 10 providers: about USD 0.03 |
| California cannabis | `california-cannabis-license-scraper` | USD 0.001 | USD 0.005 | 3 matches: about USD 0.01 |
| FMCSA SAFER | `fmcsa-carrier-safety-scraper` | USD 0.004 | USD 0.005 | 1 USDOT number: about USD 0.01 |
| HdL city licenses | `hdl-municipal-business-license-lookup` | USD 0.005 | USD 0.005 | 5 matches: about USD 0.03 |
| Sunbiz | `sunbiz-florida-business-scraper` | USD 0.016 | USD 0.006 | 3 matches: about USD 0.06 |
| New York DOS | `ny-business-entity-scraper` | USD 0.01 | USD 0.006 | 1 DOS ID: about USD 0.02 |
| Colorado, Connecticut, Oregon registries | `co-ct-or-business-entity-registry` | USD 0.01 | USD 0.005 | 1 entity: about USD 0.02 |
| SEC EDGAR | `sec-edgar-scraper` | USD 0.004 per filing | USD 0.005 | 10 filings: about USD 0.05 |
| SEC Form D | `sec-form-d-scraper` | USD 0.01 per filing | USD 0.025 | 5 filings: about USD 0.08 |
| ProPublica nonprofits | `guidestar-propublica-nonprofit-scraper` | USD 0.005 | USD 0.006 | 1 EIN: about USD 0.01 |
| Poland KRS filings | `poland-krs-financial-statements-scraper` | USD 0.01 per filing | USD 0.006 | 3 filings: about USD 0.04 |
| Poland insolvency and enforcement | `poland-krz-national-debtor-registry-scraper` | USD 0.01 per proceeding | USD 0.005 | no entries returned: likely USD 0.005 |
| EU Impressum | `impressum-eu-legal-notice-extractor` | USD 0.003 per website | USD 0.006 | 1 website: about USD 0.01 |
| Minnesota franchises | `minnesota-franchise-registrations-scraper` | USD 0.015 per document | none | 10 documents: about USD 0.15 |
| Wisconsin franchises | `wisconsin-franchise-search-scraper` | USD 0.014 | USD 0.006 | 1 match: about USD 0.02 |
| CourtListener | `courtlistener-rss-scraper` | USD 0.008 per item | USD 0.006 | 20 items: about USD 0.17 |
| UK Sanctions List | `uk-hm-treasury-sanctions-scraper` | USD 0.002 per row | USD 0.006 | 1 name: USD 0.01 with no hits, up to about USD 0.11 |

A standard vendor check (one license, one registry record, a sanctions screen of the company and two principals, and up to 20 recent court opinions) costs about USD 0.05 to 0.60, mostly depending on how many sanctions rows and court items come back. Before the first paid run in a conversation, and again before anything estimated above USD 0.50, the agent tells you the estimate and waits for your yes. Ask "what will this cost" to get an estimate without running anything.

## Data and privacy

- Your request (a license number, a business or person's name, an identifier, a website) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public licensing boards, business registries, SEC and IRS data, open-data portals, company websites and the UK government's sanctions file.
- Results are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service. The `/vendor-report` command and the `vendor-report-writer` agent write report files only to your working folder.
- License and registry records name people: qualifiers, officers, registered agents and individual licensees. The skills show a person's name and role only as the record you asked about shows them, give a street address only for a company's business address or to confirm a match, never compile a person's addresses, phones or history across sources, and never look up court records about a private person.
- The plugin is not a consumer reporting agency and must not be used for employment, tenant, credit or insurance screening of individuals (see [Public records only](#public-records-only-not-a-consumer-reporting-agency)).
- Results are informational, not certified verifications, good-standing certificates or legal advice. A sanctions screen covers the UK list only.
- You authorize Apify through OAuth in your app's connector or MCP settings. The plugin itself holds no Apify account details.
- Questions and requests: https://github.com/FuelMyAgent/business-verification/issues

## Frequently asked questions

**Is this an official tool of these boards or registries?** No. The plugin and the Actors are independent and not affiliated with any licensing board, registry or agency named here (including CSLB, the Arizona ROC, Florida DBPR, Texas TDLR, Washington L&I, Virginia DPOR, NASBA, FINRA, FMCSA, HdL, the Florida Division of Corporations, the New York Department of State, the SEC, ProPublica, the Polish Ministry of Justice, CourtListener or the UK government), or with Apify.

**Can I use it to screen job applicants or tenants?** No. It is not a consumer reporting agency. Use an FCRA-compliant background screening provider for employment, tenant, credit or insurance decisions about individuals.

**The license was not found. Is the contractor unlicensed?** Not necessarily. The agent checks the board, license type, number format and status filter first, and says which source was searched. The trade may be licensed by a city or county, by another state board, or not licensed at all in that state. Confirm with the board.

**Why is my state missing?** The plugin covers the boards and registries FuelMyAgent has Actors for. For other states, the agent says so and points you to the state's own lookup.

**Does the sanctions screen cover OFAC?** No. It screens the UK Sanctions List only, with substring matching. Use the US Treasury's own search for OFAC, and the EU and UN lists' own searches for theirs.

**Why does Arizona cost more?** The Arizona Actor is priced at USD 0.134 a license, against about USD 0.01 to 0.03 on most other boards. It runs a browser on the Registrar's portal and, for the bond, complaints and classifications, opens each license's detail page. The agent asks before every Arizona run.

**Do I need API keys?** No. Apify signs you in through your browser, and the Actors need no other keys.

## Skills and commands in this plugin

- **contractor-license-check**: a contractor's license on 16 state boards, with status, classifications, monetary limit, bond, insurance, workers' comp and discipline.
- **professional-license-check**: CPAs, FINRA brokers, California, Illinois, Virginia and Texas licensees, child care providers, cannabis businesses, motor carriers and freight brokers, city business licenses.
- **company-records-check**: company registration, status, registered agent, officers and filings; SEC, Form D, nonprofit, Polish court-register, Impressum and franchise records; recent court opinions naming the company.
- **sanctions-screening**: a company, its principals or a vessel against the UK Sanctions List, with each hit classified.
- **vendor-due-diligence**: the combined vendor check and its report.
- **business-verification-cost-estimate**: the Apify cost of any of the above before running it.
- **/business-verification:license-check**, **/business-verification:company-check**, **/business-verification:sanctions-check**, **/business-verification:vendor-check** and **/business-verification:vendor-report** commands (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode; without the prefix outside Claude).
- **vendor-report-writer** agent (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode): unattended vendor checks within the budget you approve (USD 3 by default, never above USD 10 without an explicit budget), with one Markdown report per vendor and a CSV summary on disk.

Codex and Hermes Agent load the skills and the business-records server only; there, ask for a vendor report in plain words. In Codex the skills can also be called by name, for example `$contractor-license-check`.

## Source and support

Source: https://github.com/FuelMyAgent/business-verification. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/FuelMyAgent/business-verification/issues. The Actors are published on Apify Store under the `muhammadafzal` account.

Last verified: 2026-12-29 for prices and 2026-12-24 for everything else. On 2026-12-29 every price was read again from the live Apify listings, and only Arizona's start fee had changed, from about USD 0.013 to USD 0.006 per run. On 2026-12-24 the inputs, output fields and prices in this plugin were compared with the live Apify listing of all 37 Actors, and the Nevada, Oregon, Tennessee and Virginia lookups were run again. Nevada and Tennessee return records again after their boards changed their websites, and Virginia now returns DPOR's own status. On 2026-12-17, 35 of the 37 Actors had one small test run with the plugin's own inputs, and every run that returned records had the fields the plugin reads. Arizona ROC and California CSLB were not run. The test runs settled three open questions: Florida's empty lists clear its Miami and general-contractor defaults, a Sunbiz lookup by page URL returns only that company without the "Disney" sample, and the Polish KRZ Actor marks a company with no entries with an `EMPTY` status. Known gaps: the Texas TDLR list of license programs is too long to read in full through Apify's tools, so the plugin names only the documented example programs, and the Polish KRS Actor currently returns filing metadata without financial figures. Known gap in Virginia: DPOR often refuses further requests after about 10 records, so the plugin sends at most 10 license numbers per run and names the ones it could not check.
