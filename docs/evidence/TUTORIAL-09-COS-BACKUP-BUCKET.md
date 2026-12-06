# Evidence for TUTORIAL-09-COS-BACKUP-BUCKET.md (page-shape pass)

Moved off the page:
- Test history. The steps were run on the lab on 21 October 2026 and checked, then run again on 8 November 2026 (driver v0.19.4) on the production lab with a new instance and a new bucket. `kubectl backup cos-setup` was run against real IBM Cloud in stage 18 of the release test. The lab zone `rovslab-prod-eude-allowed` was the example network zone.
- Run 2 on 8 November 2026: the extra IBM-added Writer policy on the whole instance did not appear after the HMAC key was made, even after a minute. The page now says it can appear and tells the reader to list the policies.
- Run 2: the first call after the CBR rule existed still worked; calls 80 seconds later returned 403. The page states both.
- Results table rows (Kopia create and snapshot, delete bucket 403, call from outside the zone, pod calls on the direct, public and `s3.private` endpoints, laptop 403 after about a minute) come from those runs.

Statements and sources:
- Role actions, the three left-out actions and the reasons: this page's earlier text and the spec `docs/specs/2026-10-21-backup-cos-export.md`.
- 25 hour shortest keep time: Kopia maintenance interval plus 24 hours, from the same spec.
- `kubectl backup cos-setup` deletes the one wide policy that did not exist before the HMAC key: earlier page text, from the stage 18 run.
- Delete of one object adds a delete marker: seen in the lab run.

Removed because not run:
- "A delete of a version must be refused" was stated as expected but not tested on this page. It is now guidance to check it. The release test is the planned check. Gap: no recorded run.

Not verified:
- The VPE paragraph (private address, small hourly charge, security group rule, `ibmcloud is endpoint-gateway-create`) was never run. It is marked optional and no output is claimed. IBM docs are the source to confirm.
- The export Job working with the CBR rule on is stated as a check to run; the pod-call rows show the direct endpoint works.

Diagram `images/tutorial-09-cos-bucket.drawio.svg` (layout `diagrams/tutorial-09-cos-bucket.json`) replaces the earlier hand-drawn file of the same name. Names `backup-bucket-allowed`, `PoolCsiBackupWriter`, Export Job, admin addresses and cluster VPC all appear in Steps 3 to 6. The Export Job uses the KubernetesJob icon and the bucket the CloudObjectStorage icon.

## Readability pass, 6 December 2026
- The lab resource group and network zone names are replaced by placeholders.
