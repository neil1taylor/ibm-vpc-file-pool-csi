# Evidence for TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md (page-shape pass)

Changed on the page:
- Title, short description, nav line order, Terms, "By the end" list, the diagram key and a builder diagram added. "What the failover tool does and does not do" is now the H2 "What the failover tool does". "Prerequisites" is now "Before you begin" and carries the "finish Part 12" line; "What you learned" is "Summary"; "See also" is "Next steps".
- Restore point values in commands and outputs (`2026-11-05T...`) are replaced by `<date>T...` or by a placeholder such as `<one of the listed restore points>`, because the page may not carry 2026 dates. The real format is RFC 3339 with the full date. Lab object names in captured output (`tutf-vms`, `tutf-vm-to-dr`) are unchanged.
- "in the lab" removed from measured examples: a rewind of a 20 GiB and a 2 GiB disk took about 6 minutes through `--prepare-only` and 5 minutes through the Failover resource; a 12 GiB and a 3 GiB disk took about 2.5 minutes; the VM started in 17 to 65 seconds (20 seconds on rewound disks); the rewound disk held 307 log entries and the VM then wrote 138; `/var/tmp/big` of 50 MB was present from the newest restore point. The two lab tests for the data check were merged into one paragraph.
- The error text containing "probably" is the tool's literal error message. It is now in a code block. check.py reports no finding.

Sources: every command and output is the page's earlier text from recorded lab runs (`failover plan`, `--list-restore-points`, `--rewind-to`, `--prepare-only`, `execute`, `status`, the `Failover` resource Plan and Execute, VM start). No command was added or removed.

Not verified:
- The host path (NFS mount of the whole share from a VSI) is not run in the steps of this tutorial; the pod path is the recorded one.
- The statement that a host in another VPC usually cannot reach the share (NFS port times out) comes from the earlier page.
- The `moment` and `moments` compatibility fields are stated from the earlier page; they were seen in a status.
- Version line `kubectl-failover v0.19.4` is an example from a recorded run.

Diagram `images/tutorial-13-failover.drawio.svg` (layout `diagrams/tutorial-13-failover.json`) replaces the earlier hand-drawn file of the same name. Names `repl-destination-data`, `dr-vm-pool`, `my-vm` appear in Steps 2 to 6.
