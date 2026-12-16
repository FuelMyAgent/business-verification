---
description: "Check a contractor's or licensed professional's state license - status, expiry, bond, insurance and public discipline"
argument-hint: "<license number or business name> <state> [trade or profession]"
---

Check a license using the `contractor-license-check` skill (contractors and trades) or the `professional-license-check` skill (CPAs, brokers, carriers, child care, cannabis, city licenses and other professions) from this plugin for: $ARGUMENTS

Work out the state, the trade or profession and the license number or name, and route to the right board with the routing table; if the plugin has no source for that state or profession, say so and give no run. If the check is for screening a person for employment, tenancy, credit or insurance, say the plugin is not for that and stop. Send the license number or name, a small cap and the "all statuses" setting in every input. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for the run to finish, read the dataset, match the record and present a license card plus the Apify cost line. If no state or license was given, ask for it.
