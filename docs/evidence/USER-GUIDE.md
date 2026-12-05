# Evidence for USER-GUIDE.md

Sources: the page text before this pass (git history), `docs/CONTEXT.md`, the driver metrics in `pkg/metrics`.

Changes made and why:
- New title and short description; added "Terms used in this guide" (five terms, from CONTEXT.md).
- "shareSizeGB should be large enough ..." became a statement of what a size does.
- "Best practice: scale down the application ..." became a plain instruction. No source for it beyond the page itself (NFS close-to-open behaviour is stated on the same page).
- "**Key metrics:**" became a sentence; "(should be <1s in steady state)" became "(under 1 second in steady state)".

Not verified: the pool sizing figures (50-200 PVCs per share) are a rule of thumb without a recorded test. The FAQ and Compatibility Matrix sections are unchanged.
- "On rovslab, a RHEL 9 VM had its guest agent about 103 seconds after it was created" became "In a lab run, ..." (same figure as in FEATURES.md).
