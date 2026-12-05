# Evidence for TUTORIAL-04-POOL-CONFIGURATION.md (page-shape pass)

This pass changed shape and wording only. No command or output was added, and none was removed.

Changed:
- Title, short description, "Terms used in this tutorial", "Before you begin" (was "Prerequisites") and "Next steps" (was "What's Next") were added or renamed. The cluster and zone lines became one sentence.
- Step and expected-output content, the field reference tables and the cleanup commands are unchanged. Their source is the previous version of the page, which came from lab runs of the driver (output blocks) and `docs/CRD-SPEC.md` (field tables).
- Wording: "should land" and "should be" became statements of fact; "above" and "below" became "over" and "under". The two `drainStartedAt` output lines had a 2026 date; they now read `<timestamp>` because the date is test history.
- Diagram `images/tutorial-04-pool-configuration.drawio.svg` (layout `diagrams/tutorial-04-pool-configuration.json`): every name comes from Steps 1a to 1d (`tiered-pool`, `standard-data`, `premium-data`, `tiered-pool-standard`, `tiered-pool-premium`, `tiered-pool-standard-share-1`, `tiered-pool-premium-share-1`, 100 and 1000 IOPS). The existing `images/tutorial-04-share-draining.drawio.svg` stays.

Not verified in this pass: that the output blocks still match driver version 0.19.5 (no cluster was used). "About 35 seconds" in the cleanup comment is a measured lab figure from an earlier run.
Step headings keep the form "Step 1a" to "Step 4e" because other pages link to the sections; the page has 4 parts and 19 sub-steps, more than the 9-step guide. A split into a series would change file names, so it is left to the lead.
