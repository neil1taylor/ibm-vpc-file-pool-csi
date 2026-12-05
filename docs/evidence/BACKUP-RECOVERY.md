# Evidence for BACKUP-RECOVERY.md (shape pass)

Changes: title and short description rewritten; terms added; the long sections ("Backups to a Snapshot Pool" 4118 words, "Browse a backup and restore files" 7530 words) split into H2 sections of under 800 words each by promoting subsections and adding headings where a bold lead-in began a topic; bold lead-ins turned into headings; "below"/"above" replaced by the section name; "Recommended" in a table header and a heading reworded; table captions added; example times in commands replaced by `<restore-point-time>` or a format string. No command or fact was removed except the test records listed here.

Moved off the page (test history and gaps):
- Heading "Export to COS (built; proved in stage 18 except the emergency-key and DR-cluster restores)": the export, `cos-list`, restores in the same cluster and the DR cluster, the unwrap against a real Key Protect root key, and `cos-setup` against real IBM Cloud were proved in stage 18 of the release test; last full pass was release run 1029-2259 on v0.16.2 on 30 Oct 2026, with the Jobs running the driver image (details in DEPLOYMENT-NOTES.md).
- The design documents `docs/specs/2026-10-21-backup-cos-export.md` and `docs/specs/2026-10-22-backup-file-restore.md` and issue #92 were referenced on the page; references removed.
- Speed figures for VM disks in COS were measured on the lab DR cluster on 3 Nov 2026; the figures stay on the page as "a lab run on a DR cluster".
- The helper's read of other users' files was tested on the lab on 22 Oct 2026; the result stays without the date.
- Writing of file restores is "checked by stage 20 of the release test" and reading "proven on the lab in phase 1"; the page now points to the test result in "Can the helper read other users' files?".
- Gaps removed from the page: older restore points of a VM disk in COS (phase 6d) were "built and tested in code; not yet run on the lab"; the undo-file form on a real export of a running VM "not yet proven on the lab"; the cold-read speed of an older restore point and the COS reader's speed against a real bucket "not yet measured"; non-text file names in COS "to be checked on the lab". All five remain unverified.

Contradiction in the earlier text: the section "Backup key handling" said the emergency-key restore and a restore from COS in the DR cluster were not yet proved, while the heading and the closing paragraph of "Restore from COS" said stage 18 proved both. Both statements were removed; the real state is not known from the page.

Anchors changed (links from other pages need updating): `#browse-a-backup-and-restore-files-in-development` -> `#browse-a-backup-and-restore-files`; `#files-inside-a-vm-disk-in-development` -> `#files-inside-a-vm-disk`; `#strategy-recommendations-by-workload-type` -> `#backup-strategy-by-workload-type`; `#restore-in-the-console` (already absent) is `#restore-a-backup-in-the-console`. Sections kept their names, now at H2: `#from-the-command-line`, `#restore-files-into-a-claim`, `#restore-files-in-the-console`, `#files-from-a-backup-in-cos`, `#browse-and-download-files-in-the-console`, `#browse-from-the-command-line`, `#backups-in-the-console`.

Diagrams: the four existing draw.io SVGs (snapshot pool, COS export, COS browse and the others) were kept. No new diagram was added because the page already embeds them.
Not verified in this pass: no command on the page was run; "Snapshot copy times by volume size" is an approximate table from the earlier text.
