# Evidence for TUTORIAL-10-BACKUP-AND-RESTORE.md (page-shape pass)

Changed on the page:
- Title, short description, nav line order, Terms, "By the end" list and a builder diagram added. The "Prerequisites" heading is now "Before you begin"; "What you learned" is "Summary"; "Next" is "Next steps".
- "in the lab" removed from the timings (25 seconds first backup, about 5 minutes for a second restore point, about a minute for a restore, 6 to 20 seconds for `retained`, 9 restore points = 156.0 KiB). They are measured examples from the lab runs for this page; the cluster is not named on the page.
- The example `kubectl backup list` timestamp lost its date (`2026-10-22T10:05:12Z` is now `10:05:12Z`), as in Tutorial 8.
- The bold "If you do Part 17" line is a normal sentence with a link.

Sources: all commands, outputs and behaviours are the page's earlier text, which came from recorded lab runs of the BackupPolicy, `kubectl backup list`, `restore` and `delete` (see `docs/BACKUP-RECOVERY.md` and `docs/specs/`). No command was added or removed.

Not verified: none added in this pass. The VM paragraph (`FileSystemConsistent` or `CrashConsistent`) has no run on this page; it links to BACKUP-RECOVERY.md.

Diagram `images/tutorial-10-backup-restore.drawio.svg` (layout `diagrams/tutorial-10-backup-restore.json`) replaces the earlier hand-drawn file of the same name. Names `tut-data`, `tut-backups`, `tut-nightly`, `files`, `files-first` appear in Steps 1 to 7.
