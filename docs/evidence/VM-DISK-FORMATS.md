# Evidence for VM-DISK-FORMATS.md (shape pass)

- Title and short description rewritten.
- Removed unsourced advice: "raw recommended" for Proxmox became "raw", and "every major platform defaults to or recommends raw" became a statement about the table only. The Proxmox and libvirt rows (raw, qcow2 slower on NFS, "either") were not verified in this pass.
- Contradiction: the libvirt row says "Either" while the old summary said every platform uses raw; the new summary states both.
- Diagrams: two existing builder-made `.drawio.svg` files (I/O path, CDI import).
