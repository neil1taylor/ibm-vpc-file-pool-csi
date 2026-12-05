# Evidence for MONITORING.md

Sources: the previous text of this page (kept); metric names and types from `pkg/metrics/`; alert rules from the Helm chart's PrometheusRule template; user workload monitoring facts cite the Red Hat OpenShift documentation linked on the page.

Moved off the page:
- "As tested on rovslab-dr-eude running 4.21.31" and "(tested on ROVS 4.21)": lab cluster name and version of an earlier run. The page keeps "the setting is the same in 4.21".
- The path to the PoolBench spec (`docs/specs/2026-10-25-poolbench.md`) was dropped; the metric table stands on its own.

Not verified in this pass:
- The Grafana dashboard JSON was not imported here (the lab cluster has no Grafana; see evidence/TUTORIAL-07-MONITORING.md).
- The metric count (37) and alert count were not re-counted against the code.

Changes: new title and short description; Terms section added; the two long H2 sections were split by promoting existing H3 headings (anchors `where-alerts-run-on-openshift`, `backup-metrics`, `poolbench-metrics` are unchanged, other pages link to them); bold labels turned into plain text or a quote; "should" and position words ("above", "below") replaced. No facts changed.
