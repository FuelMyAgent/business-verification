---
description: "Check a company's registration, status, registered agent, officers and filings in official business registries"
argument-hint: "<company name or identifier> <state or country> [website for EU companies]"
---

Check a company using the `company-records-check` skill from this plugin for: $ARGUMENTS

Work out the company's legal name, where it is registered and any identifier (document number, DOS ID, registry ID, CIK, EIN, KRS, website), and pick the registry with the skill's table; if the plugin has no registry for that state or country, say so and give no run. Always send the search field and a small cap, because several Actors fall back to billed sample searches. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for the run to finish, read the dataset, match the record and present a company card plus the Apify cost line. If no company or place was given, ask for it.
