# Evidence for PERFORMANCE-TUNING.md

Sources: the previous text of this page (kept); NFS option reasoning matches the driver's default mount options in `CLAUDE.md` and `docs/KNOWN-LIMITATIONS.md` (`sec=sys`, `soft,timeo=600,retrans=3`, never `hard`); IOPS limits cite IBM VPC file storage documentation.

Not verified in this pass:
- The "Expected Performance Ranges" table and the fio commands were not re-run.
- The node NFS client tuning command (raising the client concurrency value to 128) was not run in a recorded test I could find.

Changes: new title and short description; Terms section added; "Below" and "should" wording replaced with statements of fact. No numbers or commands changed.

## Readability pass, 6 December 2026
- The "Encryption in Transit" section said it can be enabled in the pool spec or mount options. The code (`pkg/ibmcloud/vpc_client.go`) only sets the mount target's `transit_encryption` to `user_managed`, and the node mounts with `sec=sys`. The page now says so. This agrees with SECURITY, KNOWN-LIMITATIONS and VPC-NETWORKING. The Go comment and CRD text that say Kerberos are in issue 463.
