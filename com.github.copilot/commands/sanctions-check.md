---
description: "Screen a company, its named principals or a vessel against the UK Sanctions List and sort the hits"
argument-hint: "<name> [more names] [identifiers such as date of birth, country, registration or IMO number]"
---

Screen names against the UK Sanctions List using the `sanctions-screening` skill from this plugin for: $ARGUMENTS

Build one distinctive search term per name, with a cap of 50 rows. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table (one run per name) and wait for a yes. Then run, wait for each run to finish, read the rows, group them by designation and classify each as a likely match, a possible match needing review or not a match, with the reason. Present the result per name, the line that only the UK list was screened (not OFAC, EU, UN or PEP lists) and the Apify cost line. If no name was given, ask for it.
