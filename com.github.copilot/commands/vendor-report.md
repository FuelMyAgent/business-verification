---
description: "Build vendor check reports for one or more vendors and save them as Markdown files with a CSV summary"
argument-hint: "<vendor, or a file or list of vendors with state and identifiers> [budget in USD]"
---

Build vendor check reports for: $ARGUMENTS

Read the vendors (from the arguments or a CSV or text file the user names): name, state or country, trade, identifiers and principals. If the reports are for screening people for employment, tenancy, credit or insurance, say the plugin is not for that and stop. Plan the standard checks for each vendor with the `vendor-due-diligence` skill and its routing table, show the run plan as a table (vendor, check, Actor, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; never exceed the budget the user gives. After the runs finish, write one `<vendor>-vendor-check-<YYYY-MM-DD>.md` per vendor in the skill's report format and a `vendor-checks-<YYYY-MM-DD>.csv` with one row per vendor (name, license status, registration status, sanctions result, court items, points to look at, report file) in the working folder, or as downloadable files in chat. Finish with the summary per vendor, the cost and the file paths. For an unattended or scheduled batch, hand the approved plan and budget to the `vendor-report-writer` agent.
