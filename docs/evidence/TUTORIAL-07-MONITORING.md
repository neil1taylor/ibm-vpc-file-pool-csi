# Evidence for TUTORIAL-07-MONITORING.md (light pass)

Moved off the page in this pass:
- Alert timing: `PoolNearCapacity` fired about 13 minutes after the rule was created (lab run, 7 Nov 2026). The page keeps the measured figure without the date.
- Grafana: not run on 7 Nov 2026 because the lab cluster has no Grafana and Observe > Dashboards has no import function. In that run 12 of the 14 queries in the dashboard JSON returned data; the 2 error-rate queries return nothing while no errors happen.
- Lab cluster and zone (ROKS eu-de, eu-de-1) are kept on the page as the example environment.

Diagram `images/tutorial-07-monitoring.drawio.svg` (layout `diagrams/tutorial-07-monitoring.json`): every name comes from the page text: `monitored-pool`, `ibm-vpc-file-pool-csi-controller`, `openshift-monitoring`, `vpc-file-pool-csi-critical`, `vpc-file-pool-csi-warning`, `:8080/metrics`.
Wording changes from "should" to fact: normal values stated as normal; no new claims were added.

## Readability pass, 6 December 2026
- Method B (without Helm) said to copy settings from a chart file the reader may not have. It now states what a ServiceMonitor must send and points to MONITORING.md. Gap: a hand-written ServiceMonitor without Helm was not run. What would settle it: run `helm template` for `templates/servicemonitor.yaml` and record the result.
