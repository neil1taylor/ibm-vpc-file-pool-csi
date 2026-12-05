# Evidence for FEATURES.md

Sources: the page text before this pass (git history), `docs/specs/`, `docs/TESTING.md`, the lab notes in `docs/research/`. The statements on each feature are unchanged except as listed.

Changes made:
- New title, short description, diagram `images/features-driver.drawio.svg` (layout `diagrams/features-driver.json`) and "Terms used in this page". The diagram names appear on the page: FileSharePool, Snapshots and clones, Snapshot pool, COS bucket, Destination cluster.
- The old section "Feature Categories" (6926 words) is gone; each category heading is now a level-2 heading. Backup, Replication and OpenShift Console were split in two or four sections at bullet boundaries so each is under 800 words: "Export backups to COS and browse them", "Restore files from a backup", "Browse a backup: gateway and sessions", "Failover and replication status", "OpenShift Console: PoolBench and monitoring". The maturity in each new heading is the one of the section it was split from (Experimental, Experimental, Experimental, Beta, Beta).

Removed from the text (test and build history):
- Issue and phase numbers: "issue #92", "phase 3 first half", "phase 3 second half", "phase 4", "phase 5", "phase 6b", "phase 6c", "phase 6d", "issue #46" and "issue #100". Part numbers ("part 3: gateway", "part 2: sessions") stay because they name the build order of the browse feature.
- "On rovslab" became "In a lab run" in three places (CDI import times, the 25 GB copy, the browse timings). The figures stay as example results.
- "**Measured**" became "**Example result**".
- Phase 6d text "built and tested in code, not yet run on the lab" became "tested in code, not yet run on a cluster".
- "Tested between two clusters with Linux and Windows Server 2022 VMs" became a past-tense lab statement.
- "recommended" (golden image note, PoolBench table columns) replaced by facts: "The way to make VMs is the standard catalog"; "the VM count the test advises".

Not verified here: all lab timings (21-26 s, 41-54 MiB/s, 2.5 minutes, 134 s with 8Gi, 103 s, 0.15 s freeze); they come from lab runs recorded in the project's test notes and were not re-run.
