# Evidence for CHANGELOG.md

The release entries are not rewritten. The page got a title, a short description and a diagram only.

Release tooling check: nothing reads the first lines of `CHANGELOG.md`. `.github/workflows/release.yml` builds from the tag name and does not read the file; the Makefile and `hack/` do not mention it; `hack/mkdocs_hooks.py` only rewrites links in it. The release steps are written in the section "How versions work" in the file itself, and the entry heading `## [Unreleased]` is kept for them. The docs-audit skill reads the version headings (`## [vX.Y.Z]`), which are unchanged.

Changes made:
- Title "Read the release history of the IBM VPC File Pool CSI driver" (60 characters), short description (153 characters), diagram `docs/images/changelog-driver.drawio.svg` (layout `docs/diagrams/changelog-driver.json`).
- The sentence "All notable changes ..." moved under the diagram.

check.py findings left, all inside release entries that this pass does not change (20):
- sensory ("below" or "above" in an entry), 12 findings, lines: 54, 67, 87, 99, 117, 122, 129, 356, 373, 374, 377, 401.
- section-length, entries longer than 800 words: lines 106, 153, 213, 288 (11491 words, the oldest entries) and 623.
- unsourced-advice ("recommended"): line 398. hedge ("might"): lines 453 and 461.

Facts not verified: none added. Entry dates and issue numbers are release history and stay.
