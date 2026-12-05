# Evidence for TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md

Removed from the page: the reference to issue #100 and the sentence "There is no plan to turn it on" (a roadmap statement with no source). The statements that the driver does not watch a `VolumeGroupSnapshot`, that its hooks never run and that the CSI group snapshot service is not registered come from the page's earlier text and KNOWN-LIMITATIONS.md.

Hook types, fields, defaults (timeout 30 seconds, `onError` default `Abort`) and the YAML example are unchanged. The working example is in Part 6, Step 7. No command was re-run in this pass.

Diagram kept and moved to the top of the page: `images/tutorial-03-sync-hooks.drawio.svg` (draw.io file, no layout JSON in the repo).
