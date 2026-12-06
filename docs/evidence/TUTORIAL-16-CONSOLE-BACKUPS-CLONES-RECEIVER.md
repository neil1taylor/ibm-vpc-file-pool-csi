# Evidence for TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md (shape pass)

Moved off the page:
- Run history: the backup and clone steps (old Steps 1 to 10) were run in the console of the DR lab on 5 November 2026 (driver v0.17.1, OpenShift 4.21). The restore form, its confirm box and result, the delete box and the Backups list were taken again on the production lab on 8 November 2026 (driver v0.19.4, with the name "restore point"; namespace `pool-tutorial-backup`). The receiver steps (old Steps 11 to 15) were run on 24 October 2026 (driver v0.14.1) with a second cluster and have not been run again.
- Lab names in screenshots (`tutc-backup`, `tutc-data`, `tutc-backups`, `tutc-console`) are stated on the page.
- "On the DR lab / On the lab" qualifiers on the timings (25 s resume, about 1 minute label removal, 25 s clone, 10 s receiver check, under 1 minute receiver reachable) removed; the figures stay as example results.

Structure change: 15 steps merged to 9 (create policy = old 1+2; read page and suspend = old 3+4; restore = 5; check restored data = 6; delete backups = 7; clone = old 9+10; fill in replication form = old 11+12; check connection and make policy = old 13+14; delete policy = old 15). The COS tab (old Step 8) is an unnumbered section "Send backups to COS" because it describes a screen and has no command to run. The Part A/B/C headings were removed so that no section passes 800 words. Step references inside the page were renumbered.
Wording changes: "Expected:" labels replaced by statements; "above/below" replaced by named items. Short description, goals and Terms added. The two existing diagrams are kept and not re-checked against the builder.
Could not verify: Part C against the current driver (last run on v0.14.1 plus a later console check of the Check connection result); the claim "the plugin is v0.17.1" error text in Step 9.

## Readability pass, 6 December 2026
- Lab share ID in captured output replaced by a placeholder.
