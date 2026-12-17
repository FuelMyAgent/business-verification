# Changelog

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
