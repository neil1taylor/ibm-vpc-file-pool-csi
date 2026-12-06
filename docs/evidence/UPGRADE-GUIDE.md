# Evidence for UPGRADE-GUIDE.md

Sources: the page text before this pass (git history) and `CHANGELOG.md`. The upgrade notes for each release are unchanged.

Changes made:
- New title and short description; added "Terms used in this guide".
- The 5161-word "Version-Specific Upgrade Notes" section is now an introduction plus eight level-2 groups (v0.19.5 to v0.19.2, v0.19.1 to v0.17.2, v0.17.1 to v0.16.1, v0.16.0 to v0.15.1, v0.15.0 to v0.14.1, v0.14.0, v0.13.2 to v0.10.0, v0.9.0 to v0.1.0), each under 800 words. Each release keeps its level-3 heading, so existing anchors such as `#upgrading-to-v0195-from-v0194` still work.
- "should be" statements in the checklist became statements; "see below" and "below" were replaced by names; "never below 15 MB/s" became "never under 15 MB/s".

Not verified: the `kubectl` examples were not re-run in this pass.

## Readability pass, 6 December 2026
- Issue and pull request numbers removed from the text. They stay in the repository history and CHANGELOG.
