# Evidence for TUTORIAL-12-REPLICATING-RUNNING-VMS.md (page-shape pass)

Changed on the page:
- Title, short description, nav line order, Terms, "By the end" list, the diagram key and a builder diagram added. "How it works, in short" is now the H2 "How a copy works". "Prerequisites" is now "Before you begin"; "What you learned" is "Summary"; "Next" is "Next steps".
- The example output timestamps lost their date (`2026-11-05T08:17:15Z` is now `08:17:15Z`), as in Tutorial 8.
- Three measured examples were merged into one paragraph and "in the lab" removed: 20 GiB root plus 2 GiB data disk took 11 minutes; 12 GiB root plus 3 GiB data disk took about 8 minutes; another run had 12 GiB plus 2 GiB disks taking 10 minutes to copy at 20 MB/s and 4 more to send. The third run's split is not on the page now.
- "In a lab test" for the 93% write speed became "in a measured run". 15 MB/s start speed, 15 ms latency default and 20 MB/s default are from the page's earlier text and the chart values in HELM-VALUES.md.

Sources: every command and output is the page's earlier text from recorded lab runs (receiver Helm upgrade, ReplicationPolicy status, incremental copy). No command was added or removed. The `OOMKilled` statement (older 512Mi limit, 11 GiB disk) is from an earlier lab run and the current `1Gi` default in HELM-VALUES.md.

Not verified:
- cert-manager v1.20.4 install URL: from the earlier page, not re-run.
- `base64 -d` versus `base64 -D` on macOS: general, not recorded.
- The "Live migration cancels the copy" and "hot-plugged disk is skipped" list has no run on this page; source is CROSS-REGION-DR.md.

Diagram `images/tutorial-12-vm-copy.drawio.svg` (layout `diagrams/tutorial-12-vm-copy.json`) replaces the earlier hand-drawn file of the same name. Names `vm-to-dr`, `repl-destination-data`, `dr-vm-pool`, `my-vm` appear in Steps 1 to 3.

## Readability pass, 6 December 2026
- "20 MB/s by default" in "How a copy works" contradicted the default adaptive speed (starts at 15 MB/s) in Step 3. The page now states both. The 17 minutes for 20 GB applies to a fixed 20 MB/s; the measured first copy took 11 minutes with the adaptive speed.
- Lab object names in captured output replaced by the names the commands use.
