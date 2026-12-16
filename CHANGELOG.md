# Changelog

## 1.0.0 (2026-12-17)

First release.

- Skills: `contractor-license-check` (16 state contractor boards), `professional-license-check` (CPAs, FINRA brokers, California DCA, Illinois IDFPR, Virginia DPOR, Texas TDLR, child care, California cannabis, FMCSA carriers, HdL city business licenses), `company-records-check` (Sunbiz, New York, Colorado-Connecticut-Oregon registries, SEC EDGAR and Form D, ProPublica nonprofits, Polish KRS and KRZ, EU Impressum, Minnesota and Wisconsin franchises, CourtListener), `sanctions-screening` (UK Sanctions List), `vendor-due-diligence` and `business-verification-cost-estimate`.
- Commands: `/license-check`, `/company-check`, `/sanctions-check`, `/vendor-check`, `/vendor-report`.
- Agent: `vendor-report-writer` for unattended vendor reports within an approved budget.
- 37 Actors on Apify's hosted MCP server (`business-records`), with packaging for Claude Code, Codex, Cursor, Gemini CLI, Grok, GitHub Copilot, OpenCode, Hermes and other skills-compatible agents.
- Every skill shows the Apify cost and waits for the user's yes before the first paid run.
