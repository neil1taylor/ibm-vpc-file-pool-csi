# Evidence for TUTORIAL-14-CONSOLE-RESTORE.md (shape pass)

Moved off the page:
- Run history: the page was run end to end on the DR lab (rovslab-dr-eude, 5 November 2026, driver v0.17.1) and again in the console on the production lab (8 November 2026, driver v0.19.4). The second run changed no step; the restored claim held `before` and not `new-file`. The screenshots and output come from the first run.
- Namespace `tutc-console` and StorageClass `tutc-data` in the screenshots and the `oc get pvc` output are lab names; the page says so.

Statements and sources: all steps, outputs, button names, defaults table and the "about 10 seconds" restore time are the first-run record; the console behaviours (button disabled cases, outdated VM warning) are from the same run. The definition of snapshot is CONTEXT.md.
Wording changes: "Expected:" labels replaced by statements of the result; "is best" replaced by "is the strongest value" (consistency ordering not re-verified here). Intro paragraphs, Terms and "By the end" list added; Prerequisites renamed "Before you begin" and the list repaired. The diagram (`images/tutorial-14-console-restore.drawio.svg`) is unchanged and was not re-checked against the builder.
Could not verify: that the older VM warning text is still shown in current driver versions.
