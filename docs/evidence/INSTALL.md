# Evidence for INSTALL.md

Sources: the page text before this pass (git history), the Helm chart under `charts/ibm-vpc-file-pool-csi`, `Makefile`, `test/e2e`.

Changes made and why:
- New title and short description; added "Terms used in this guide".
- The driver flag tables moved to the end of the page as separate sections (four tables for the main flags, then key unwrap, backup gateway, browse session, browse helper), because the Step 3 section was 3437 words. All 115 flag rows are kept in the same order inside their tables. The sentence that introduced them now links to them.
- "Step 3b" heading for the user workload monitoring step (it was a sub-heading of Step 3), to keep each section under 800 words.
- "Option A: Helm Chart (Recommended)" became "Option A: Helm chart". The word "recommended" had no cited source.
- `image.pullPolicy` row: "Always recommended during iterative testing" became the fact that `Always` pulls the image at every pod start.
- Code comments with "should" were turned into statements; "above" and "below" were replaced by names.
- "You should see the pool dashboard" became a statement. It was not captured in a recorded run on this page; the console page is covered in TUTORIAL-08-MIGRATION-AND-CONSOLE.md.

Not verified and left as written:
- "Kubernetes Service: Editor (if deploying via managed add-on in the future)" in IBM Cloud Requirements. No add-on exists today; the line is a plan, not a fact.
- "Option B: Raw manifests" commands and the `make test-e2e` instructions were not run in a recorded test of this page.
- Console plugin requires OpenShift 4.14+: from the chart; not re-checked here.
- The lab name and date after the webhook certificate switch note ("Seen on rovslab-prod-eude, 2026-10-19") became "Seen in a lab run". The one-minute failure window is from that run.
