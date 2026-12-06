# Evidence for TUTORIAL-15-VM-FROM-THE-CATALOG.md (shape pass)

Moved off the page:
- Run history: run end to end on the DR lab (5 November 2026, driver v0.17.1, OpenShift 4.21), in the console and with YAML; again on the production lab (8 November 2026, driver v0.19.4). The second run changed no step.
- Timings: CentOS Stream 9 copy onto a 3000-IOPS share took about 2 minutes (console VM) and about 80 seconds (YAML VM) on the DR lab; about 80 seconds for both on the production lab; on a 100-IOPS share (24 October 2026) the first copy took about 13 minutes. The page keeps the range without dates.
- "DR lab" qualifiers on the pool-ready time and the DataSource default instance type (`u1.medium`, preference `centos.stream9`) were removed; the facts stay as example results.
- Outputs (node names, UUIDs, timestamps) are from the first run; namespace `tutc-vm`, pool `tutc-data` are lab names, stated on the page.

Wording changes: "This is the recommended way" removed (vendor advice not cited); "Expected:" labels replaced by statements; Terms, goals and a short description added; Prerequisites renamed "Before you begin".
Diagram `images/tutorial-15-vm-from-catalog.drawio.svg` kept unchanged; not re-checked against the builder.
Could not verify: the Beta status (copied from FEATURES.md as written); the OpenShift console screen text for versions after 4.21.

## Readability pass, 6 December 2026
- Lab worker node name and share ID in captured output replaced by placeholders.
