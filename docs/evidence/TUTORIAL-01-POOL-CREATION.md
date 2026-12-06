# Evidence for TUTORIAL-01-POOL-CREATION.md

Shape changes: the 12 steps became 9. Old Step 1 (clean up earlier resources) moved to "Before you begin" with a pointer to the Cleanup section, which holds the same commands. Old Steps 2 and 3 became Steps 1 and 2. Old Steps 5 and 6 merged into Step 4. Old Steps 9 and 10 merged into Step 7. Old Steps 8a-8c became sub-headings of Step 6. Old Steps 11 and 12 became Steps 8 and 9. Commands and expected values are unchanged.

Sources: all commands, manifests, expected values (ALLOCATED=35, PVCS=3; 55 GB and 4 PVCs) and measured times (VM start 13 seconds; image download 12 minutes; SubVolume delete about 35 seconds; pool ready 30 seconds to 2 minutes) come from the page's earlier text, which recorded them from lab runs. The page now says "in one run". Dates and cluster names are not recorded in the source page.

Wording changed from "should" to fact for expected states (PVCs bind, VM starts, namespace deletes).

Not verified in this pass: no command was re-run. The Terms definitions come from the project's CONTEXT.md vocabulary and the page's own text.

Diagrams kept: `images/tutorial-01-vm-disks.drawio.svg` and `images/tutorial-01-storageclass-chain.drawio.svg` (draw.io files, not builder files; no layout JSON in the repo). Both match the text.

## Readability pass, 6 December 2026
- Example mount path replaced by a placeholder.
