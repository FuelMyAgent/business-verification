---
description: "Run a combined vendor or contractor check - license, company registration, UK sanctions screen and recent court opinions - in chat"
argument-hint: "<vendor name> <state or country> [trade] [license number or other identifier] [principals to screen]"
---

Run a vendor check using the `vendor-due-diligence` skill from this plugin for: $ARGUMENTS

If the check is for screening a person for employment, tenancy, credit or insurance, say the plugin is not for that and stop. Otherwise collect what is missing (legal name, state or country, trade, identifiers, principals), plan the standard checks with the routing table, and show the plan as a short list (check, Actor, estimate) with the total; say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes. Run only the approved checks, at most 3 at a time, wait for each to finish, match the records, and present the report in the skill's report format: summary table, points to look at, one section per check, what was not checked, the Apify cost and the closing statement. No overall verdict or score.
