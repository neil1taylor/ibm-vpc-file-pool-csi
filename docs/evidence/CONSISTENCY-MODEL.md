# Evidence for CONSISTENCY-MODEL.md (shape pass)

- Title and short description rewritten. "might" became "can"; four bold lines became sentences or a link; "above" and "below" references now name the item.
- Facts unchanged. Sources: the copy mechanism (`cp -a`, rsync, QEMU copy) described in `ARCHITECTURE.md` and `CONTEXT.md`; the VPC share-snapshot limit (not offered in `vpc` access mode) is IBM VPC documentation as the page states it. Not re-checked in this pass.
- Diagrams: ten existing builder-made `.drawio.svg` files, each next to the claim it shows.
- Possible contradiction: the page says quiesce hooks do not help with VM disk images, while the VM section says the driver freezes the guest for running VMs. Both are kept; the first is about NFS-level hooks, the second about the QEMU copy path.
