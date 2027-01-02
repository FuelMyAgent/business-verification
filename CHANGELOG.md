# Changelog

## 1.0.6 (2027-01-02)

- Arizona costs less on Apify since 2027-01-02: USD 0.003 a license, not USD 0.134. One license is now about USD 0.01 instead of USD 0.14, in line with the other 15 state boards. The README, the price table and the skills no longer call it the most expensive lookup, and the agent no longer asks before every Arizona run. It still asks before the first paid run in a conversation and before anything estimated above USD 0.50.
- The Arizona Actor no longer uses a browser, so the notes that called it slow are gone. Two input fields that it no longer has (`resultsPerPage`, `maxConcurrency`) are out of the contract.
- Every other price was read again on Apify on 2027-01-02 and has not changed.

## 1.0.5 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify; on a Team or Enterprise plan an owner adds it once for the organization and each member presses Connect. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector. The texts no longer depend on one named server or on the plugin's Connectors tab.
- The skills tell your AI to use only this plugin's Actors: never to search the Apify Store for another Actor and never to run another publisher's Actor, even when a connector's own instructions say to search the Store first. When no connected tool can start an Actor, they give you the FuelMyAgent connector link.
- A run started with `call-actor` gets a spending limit (`maxTotalChargeUsd`): its estimate plus the price of two more results. With an Actor's own tool, the input fields that cap the work are always sent.
- When Apify refuses a spending limit below an Actor's lowest allowed one, the skill starts the run once more at that limit. A run that returned everything asked for is complete, even when it says it stopped at the maximum charge limit. The reason why a run's own usage figures are never quoted as its cost now holds for every account.
- Each run is started once. A skill reads a run that has started with `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, and never starts the Actor again to read, wait for or check it. Several inputs still mean several runs, and a failed run may be tried once more.
- Skill descriptions also match "use Apify" and "with Apify". 4 descriptions were shortened to make room; their trigger phrases, names and prices are unchanged.

## 1.0.4 (2026-12-29)

- Arizona: the start fee fell from about USD 0.013 to USD 0.006 per run, because the Actor needs less memory since 2026-12-28. One license now costs about USD 0.14 instead of USD 0.15.
- Every other price was read again on Apify on 2026-12-29 and has not changed.

## 1.0.3 (2026-12-24)

- Virginia: the lookup now returns DPOR's own status, such as `REVOKED` or `TERMINATED`, and says when a record has a Complaints tab. Until now the plugin judged a Virginia license by its expiry date alone, so a revoked license with a future date looked current. DPOR shows a status on few licenses, so the expiry date still counts for the others.
- Virginia: DPOR often refuses further requests after about 10 records, and sometimes from the start. The skills now send at most 10 license numbers per run, one run after another, and report a number without an answer as not checked, never as "not found".
- Every skill now treats a run that finishes `SUCCEEDED` with a message that starts "Blocked" as a failed check, as it already did for "Failed".
- Nevada works again. The board changed its search page on 2026-12-17, and the Actor has been repaired.
- Tennessee works again. The board changed its search form, lookups failed on 2026-12-23, and the Actor was repaired on 2026-12-24. The skill now knows that a monetary limit can be unlimited, that a name search matches any word of the name, and that a long name search can stop early.
- Oregon: the bond date is no longer reported, because in the state's list it only repeats the license expiry date.
- On 2026-12-24 the inputs, output fields and prices in the plugin were compared with all 37 Actors on Apify. Only the Virginia fields had changed. Prices are unchanged.

## 1.0.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install business-verification --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `business-verification@fuelmyagent-verification` keeps working and updating. To switch, first run `claude plugin marketplace remove fuelmyagent-verification`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.
- The skills, commands and prices are unchanged.

## 1.0.1 (2026-12-17)

Fixes from a live smoke test: 35 of the 37 Actors had one small test run with the plugin's own inputs.

- Every skill now reads a run's status message before reporting "not found". A run can finish `SUCCEEDED` with no records and a message that starts "Failed", as the Nevada Actor did after the board's search page changed. That is now reported as a check that was not done.
- Texas TDLR: the license-number example now uses TDLR's own format (`TACLA00028749C`). The previous example, Electricians `80019`, returned nothing. A number search that finds nothing now leads to a business-name search, not "not found".
- Polish KRZ: the contract and skill now describe the observed `EMPTY`, `DATA` and `PARTIAL` signals instead of "not documented".
- Confirmed by test runs and documented: Florida's empty lists clear the Miami and general-contractor defaults, a Sunbiz lookup by page URL does not run the "Disney" sample, and a clean KRZ lookup costs only the start fee.
- Virginia DPOR: check the name in each row, because the first match of a name search can be a different business.
- Illinois roofing: `licenseNumber` can be null on old records.
- UK sanctions: a run takes about 80 seconds, because every run downloads the whole list.

## 1.0.0 (2026-12-17)

First release.

- Skills: `contractor-license-check` (16 state contractor boards), `professional-license-check` (CPAs, FINRA brokers, California DCA, Illinois IDFPR, Virginia DPOR, Texas TDLR, child care, California cannabis, FMCSA carriers, HdL city business licenses), `company-records-check` (Sunbiz, New York, Colorado-Connecticut-Oregon registries, SEC EDGAR and Form D, ProPublica nonprofits, Polish KRS and KRZ, EU Impressum, Minnesota and Wisconsin franchises, CourtListener), `sanctions-screening` (UK Sanctions List), `vendor-due-diligence` and `business-verification-cost-estimate`.
- Commands: `/license-check`, `/company-check`, `/sanctions-check`, `/vendor-check`, `/vendor-report`.
- Agent: `vendor-report-writer` for unattended vendor reports within an approved budget.
- 37 Actors on Apify's hosted MCP server (`business-records`), with packaging for Claude Code, Codex, Cursor, Gemini CLI, Grok, GitHub Copilot, OpenCode, Hermes and other skills-compatible agents.
- Every skill shows the Apify cost and waits for the user's yes before the first paid run.
