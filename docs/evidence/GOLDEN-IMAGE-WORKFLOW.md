# Evidence for GOLDEN-IMAGE-WORKFLOW.md

Sources: the previous text of this page (kept), the golden image syncer in `pkg/pool/`, and the recorded run named below.

Moved off the page:
- Import timings (CentOS Stream 9 about 40 seconds, RHEL 9 about 2.5 minutes with one retry) came from a lab run on 20 October 2026 on the lab cluster "rovslab". The page keeps the figures as an example run, without date or cluster name.

Not verified:
- Console catalog creation with the boot disk on the pool is stated on the page as not yet verified; that statement was kept.
- The `make test-vm` flags and runtime (13-14 minutes) were not re-run in this pass.

Changes: new title and short description; Terms section added; two bold lines turned into plain lines. No facts added.

## Readability pass, 6 December 2026
- The note "being tested, not yet verified" about creating a VM from the console catalog is replaced by a pointer to Tutorial 15, which runs it.
