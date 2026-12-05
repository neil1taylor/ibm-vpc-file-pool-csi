# Evidence for START-HERE.md

Source: the page's own header comment (`executed` run on a lab ROKS cluster in eu-de, 9 Nov 2026). Every command and every output block on the page was captured in that run. The lab cluster name, the date and the run are not shown on the page.

- Step 1 to Step 5 commands and outputs: recorded run. Zone `eu-de-2` is the lab zone; the page tells the reader to replace it.
- Pool settings (100 GB share, 100 IOPS, 3 shares at most, 80% threshold): the pool manifest in Step 2.
- "Creating the share takes between 30 seconds and 2 minutes": observed range in the run.
- User 107: the pool's `defaultUID` and `defaultGID` in Step 2.
- The Next steps table links to pages by file; titles change with the rewrite of those pages.
- No change in this pass except the Next steps link labels; no finding from check.py.

Not verified: that the 6/6 container count holds for every chart option (it is the value in the run).
