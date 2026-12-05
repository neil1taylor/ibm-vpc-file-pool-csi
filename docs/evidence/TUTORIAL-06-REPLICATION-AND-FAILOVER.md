# Evidence for TUTORIAL-06-REPLICATION-AND-FAILOVER.md (page-shape pass)

This pass changed shape and wording only. No command was added or removed, except one argument example.

Moved off the page:
- Direct NFS note: "Not re-run on 7 Nov 2026: the lab has no route between the two clusters for direct NFS." Gap: the direct NFS steps (Step 4 and Step 5) were not run against two clusters in the latest run; their output blocks are from an earlier run.
- Step 9c note: "Steps 9c and 9d were not run in the lab for this part." The page now points to Part 13, which runs a full failover. Gap: the output blocks in Steps 9c and 9d are not from a recorded run of this page.
- Run dates: "In the lab run of 7 Nov 2026" (three small volumes took about 1 minute) became "in a lab run". The hook timing (about 53 seconds apart) keeps its figure.
- Example output timestamps (`2026-02-25T...`) became `<timestamp>`. The `--rewind-to 2026-10-20T10:30:00Z` example became `--rewind-to <restore point time>`.

Changed wording: "recommended approach" for driver-to-driver mode became "fits when ..." (no vendor source for a recommendation). "You should see directories" became a statement of the output. The bold lines "Option A" and "Option B" became H4 headings.
Structure: Step 6 and Step 9 were over 800 words. Each now has an H2 split before its second half (Steps 6e and 6f, Steps 9c and 9d). The H3 step names are unchanged, so existing links such as `#step-6c-enable-the-receiver-via-helm` still work. The page still has 9 "Step N" H2 headings.

Added: title, short description, diagram, "By the end" list, terms, "Before you begin" (was "Prerequisites"), "Next steps" (was "What's Next"). Diagram `images/tutorial-06-replication-and-failover.drawio.svg` (layout `diagrams/tutorial-06-replication-and-failover.json`): names come from the page (`repl-pool`, `dr-direct`, `dr-driver`, receiver `replication-receiver`, `kubectl failover`, ROKS eu-de and us-east, Transit Gateway). The two existing mode diagrams stay.

Not verified: any output against driver version 0.19.5 (no cluster used); the claim that the receiver writes to "the destination NFS share" is from the page's own Overview text.
