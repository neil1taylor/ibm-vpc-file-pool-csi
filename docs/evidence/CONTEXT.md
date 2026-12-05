# Evidence for CONTEXT.md (shape pass)

- Kept as a terms list. Changed the title, the short description and the "Contents" bold line (now a sentence). Split three long sections into smaller H2 groups (Storage settings, Restore and export, Backup keys and file browsing, Monitoring and performance, Plugins and abbreviations). H3 term anchors are unchanged, so links from other pages still work.
- Wording: "recommends" for the PoolBench knee became "reports" (the driver reports a VM count; source is the PoolBench definition on this page). "below" became "before it in the chain" and "no less than".
- Example timestamps changed from a 2026 date to a 2027 placeholder date, because they are format examples and not test records. The restore-folder example name changed to match.
- Facts come from the code named on the page (`api/v1alpha1/`, `pkg/`); not re-checked in this pass.
- Diagram `images/context-storage.drawio.svg` was already built with the builder; it shows pool, share, mount target, folders, SubVolume and node agent, all defined on the page.
