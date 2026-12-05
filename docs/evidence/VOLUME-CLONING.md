# Evidence for VOLUME-CLONING.md (page-shape pass)

Changed: title, short description, "Terms used in this page" added, "Phase 4b" and "Phase 4a" mentions removed from the opening, status line (Implemented v0.4.0) removed from the page, "Architecture" split with a new H2 "How the clone worker runs", "recommended" and "Best practice" turned into plain instructions, "might" and "should" turned into facts.
Facts kept unchanged from the page's earlier text; no new claims. Terms come from the page's own text (SubVolume path, `cp -a`, NFS close-to-open).
Moved off the page: the status line "Implemented (v0.4.0)" (release history, see CHANGELOG.md).
Stays on the page: the example SubVolume CR timestamps `2026-02-16...` are sample YAML values, not test history.
Not verified in this pass: all design statements (job-based worker, metric names, error cases) were not re-run; they are as in the source page.
Existing diagrams (`images/volume-cloning-*.drawio.svg`, `images/architecture-clone-volume.drawio.svg`) were kept; they have no layout JSON in the repo, so they were not rebuilt.
