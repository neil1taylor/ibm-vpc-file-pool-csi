# Evidence for TUTORIAL-05-GOLDEN-IMAGES.md (page-shape pass)

This pass changed shape and wording only. No command or output was added, and none was removed.

Moved off the page:
- The warning in Mode 1 said Mode 1 was not re-run in the 7 November 2026 lab run. Mode 1 changes the cluster default StorageClass and deletes DataVolumes in a shared namespace, so it was not run again. Its commands are from an earlier run and are not re-verified.
- The import-time sentence named the lab cluster and the run date. The page keeps the measured range (40 seconds to about 10 minutes; 9 to 10 minutes with two imports at once) without them.
- The `lastSyncTime` output line had a 2026 date. It now reads `<timestamp>`.

Added: title, short description, terms, "By the end" list, "Before you begin" (was "Prerequisites"), "Next steps" (was "What's Next"), diagram `images/tutorial-05-golden-images.drawio.svg` (layout `diagrams/tutorial-05-golden-images.json`). Every name in the diagram comes from Steps 2a to 2d and 5a (`centos-stream9-image-cron`, `golden-centos-stream9-image-cron`, `golden-pool`, `centos-stream9-nfs-pool`). The existing `images/tutorial-05-golden-image-syncer.drawio.svg` stays.
Wording: "recommended way" became "standard way" in the hidden-feature note (the source is the repo's own USER-GUIDE, linked there); "below" became a plain reference.

Not verified: output blocks against driver version 0.19.5 (no cluster used). The page keeps its step labels "Step 1a" to "Step 5d" (three groups, 16 sub-steps) because other pages link to them; this is more than the 9-step guide and is left to the lead.
