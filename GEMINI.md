# Business Verification: Contractor Licenses, Company Records & Sanctions

This extension checks public licensing and business records with FuelMyAgent's Actors on Apify: contractor licenses on 16 state boards (Arizona, California, Colorado, Connecticut, Florida, Illinois roofing, Louisiana, Massachusetts, Michigan, Nevada, North Carolina, Oregon, Tennessee, Texas TDLR, Virginia, Washington), professional and business licenses (NASBA CPAs, FINRA BrokerCheck, California DCA, Illinois IDFPR, Virginia DPOR, child care in six states, California cannabis, FMCSA carriers, HdL city business licenses), company records (Sunbiz, New York DOS, Colorado-Connecticut-Oregon registries, SEC EDGAR and Form D, ProPublica nonprofits, Polish KRS and KRZ, EU Impressum pages, Minnesota and Wisconsin franchise registrations, CourtListener opinions) and the UK Sanctions List. The full instructions live in the extension's skills. The extension brings the `business-records` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `contractor-license-check`: a contractor's state license with status, classifications, bond, insurance and discipline.
- `professional-license-check`: CPAs, brokers, California, Illinois and Virginia licensees, Texas TDLR trades, child care, cannabis, carriers and city business licenses.
- `company-records-check`: registration, status, registered agent, officers, SEC filings, nonprofit status, Polish court-register entries, Impressum data, franchise registrations and court opinions naming a company.
- `sanctions-screening`: a company, its principals or a vessel against the UK Sanctions List.
- `vendor-due-diligence`: a combined vendor check and report.
- `business-verification-cost-estimate`: the Apify cost of any of the above before running it.

The extension checks public records only. It is not a consumer reporting agency: never use it to screen a person for employment, housing, credit or insurance, and keep every answer to what the official record shows.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account, and the Actors are published by this extension's author. Before the first paid run in a conversation, name the Actor, say it is the author's paid Actor, give the estimate from the skill's price table and wait for the user's yes; a request for a check is not a yes. Always send the identifier or name and the result cap, because several Actors' defaults are billed sample searches. Wait for each run to finish, never quote a cost from a run's usage figures, and never invent a record.

If the business-records tools are missing, the server is not signed in yet: ask the user to run `/mcp auth business-records` and approve Apify's sign-in page in the browser.

Commands: `/license-check`, `/company-check`, `/sanctions-check`, `/vendor-check`, `/vendor-report`. Subagent for unattended vendor reports that leave files on disk: `vendor-report-writer`.
