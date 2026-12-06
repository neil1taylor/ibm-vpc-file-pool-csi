# Evidence for USER-GUIDE.md

Sources: the page text before this pass (git history), `docs/CONTEXT.md`, the driver metrics in `pkg/metrics`.

Changes made and why:
- New title and short description; added "Terms used in this guide" (five terms, from CONTEXT.md).
- "shareSizeGB should be large enough ..." became a statement of what a size does.
- "Best practice: scale down the application ..." became a plain instruction. No source for it beyond the page itself (NFS close-to-open behaviour is stated on the same page).
- "**Key metrics:**" became a sentence; "(should be <1s in steady state)" became "(under 1 second in steady state)".

Not verified: the pool sizing figures (50-200 PVCs per share) are a rule of thumb without a recorded test. The FAQ and Compatibility Matrix sections are unchanged.
- "On rovslab, a RHEL 9 VM had its guest agent about 103 seconds after it was created" became "In a lab run, ..." (same figure as in FEATURES.md).

## Readability pass, 6 December 2026
- Multi-zone paragraph said pods in every zone can mount a pool's share and that `accessorZones` is not used. The code gives a volume topology of the home zone only, unless `accessorZones` is set; with it the StorageClass uses WaitForFirstConsumer (`pkg/pool/storageclass.go`, `pkg/driver/controller.go`). The page now says so. Cross-zone mounting stays untested.
