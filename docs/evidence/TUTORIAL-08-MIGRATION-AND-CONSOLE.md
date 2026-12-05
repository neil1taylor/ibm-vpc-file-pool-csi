# Evidence for TUTORIAL-08-MIGRATION-AND-CONSOLE.md (light pass)

Moved off the page in this pass: the status paragraph. It said the tutorial was run end to end on the production lab (rovslab-prod-eude, 8 November 2026, driver v0.19.4), in the CLI and the console; the CLI output matched the page, the checksums of the three files matched after the copy, and migrating a 10 GiB claim with 5 MB of data took 10 seconds. The page now states the 10 second figure as an example result in "By the end".
The example output timestamp `2026-02-25 10:30:15` was shortened to `10:30:15`.

Diagram `images/tutorial-08-migration-and-console.drawio.svg` (layout `diagrams/tutorial-08-migration-and-console.json`): names `ops-pool`, `legacy-app-data`, `legacy-app-data-pooled`, `ibmc-vpc-file-1000-iops`, `ibm-vpc-file-pool-csi` all appear in Steps 2 to 8.
