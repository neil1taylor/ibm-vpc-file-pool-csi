# Evidence for CONSISTENCY-MODEL.md (shape pass)

- Title and short description rewritten. "might" became "can"; four bold lines became sentences or a link; "above" and "below" references now name the item.
- Facts unchanged. Sources: the copy mechanism (`cp -a`, rsync, QEMU copy) described in `ARCHITECTURE.md` and `CONTEXT.md`; the VPC share-snapshot limit (not offered in `vpc` access mode) is IBM VPC documentation as the page states it. Not re-checked in this pass.
- Diagrams: ten existing builder-made `.drawio.svg` files, each next to the claim it shows.

## Readability pass, 6 December 2026
- Group snapshots are not active (KNOWN-LIMITATIONS, checked against the code: nothing watches a `VolumeGroupSnapshot`). The page said group snapshot hooks give application consistency. It now says the hooks never run. Replication hooks (`preSyncHooks`, `postSyncHooks`) are active: the replication controller runs them (`pkg/pool/replication_controller.go`).
