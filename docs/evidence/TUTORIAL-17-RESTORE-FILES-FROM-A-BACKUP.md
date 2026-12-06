# Evidence for TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md (shape pass)

Moved off the page: "in the lab" qualifiers on the first-call time (7 to 18 seconds) and the first VM listing time (16 to 20 seconds). The figures stay as example results.

Kept on the page: the restore-point timestamps in the example output (captured output with the dates of the run; later commands use the same values). They are example output, not a statement of when the page was tested.

Statements and sources: all commands, outputs, the rights table and the notes come from the original page, which was run end to end; the page records no run dates. The rights table matches BACKUP-RECOVERY.md.
Wording changes: "Expected:" labels replaced by statements; "above/below" replaced by named items. Title, short description, goals, Terms and a diagram download line added; Prerequisites renamed "Before you begin". The existing diagram is kept and not re-checked against the builder.
Could not verify: the limit of 2 open sessions per namespace and the 3-hour COS minimum (copied from the original); the claim that the Part 10 example pool sets neither `defaultUID` nor `defaultGID`.

## Readability pass, 6 December 2026
- Step 7 now sets `POLICY` to the policy that backs up the VM disk, because the VM disk is not in the Part 10 policy unless it is labelled. Lab names in captured output replaced.
