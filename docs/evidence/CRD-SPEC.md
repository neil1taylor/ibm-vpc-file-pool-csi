# Evidence for CRD-SPEC.md (page-shape pass)

Changed: title, short description, Terms section after the relationship diagram, issue numbers (#92, #100) and "phase 5" removed from the text, "should have an ownerReference" turned into a statement, "below" in three sentences replaced ("under 85% full", "inside `fromCOS.prefix`", "inside the root"), bold lead-ins turned into H2 headings to split sections over 800 words: "BackupPolicy volumes and shares", "BackupFileRestore guest and COS sources", "BackupFileRestore paths and order", "PoolBench run order", "Failover safety" (was H3).
No field, type or behaviour was changed. The Go snippets and example manifests are as before; the `2026-02-15` values in example YAML are sample data, and the paths `docs/specs/2026-...` are file names.
Not verified in this pass: every field description against `api/v1alpha1/` (docs-audit covers that).
Existing diagram `images/crd-spec-relationships.drawio.svg` kept; no layout JSON in repo.
