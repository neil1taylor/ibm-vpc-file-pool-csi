# Evidence for OVERVIEW.md (shape pass)

- Title, short description and a "Terms used in this page" section added. The term definitions are standard Kubernetes meanings; no driver claims were added.
- Body text unchanged. Its facts come from `ARCHITECTURE.md` (Pool Manager, Node Agent, auto-expand) and `CONTEXT.md`.
- Diagram `images/overview-controller-and-node-agent.drawio.svg` was already built with the builder; checked against the text (PVC, controller, SubVolume CR, node agent, bind-mount).
- Not verified: the timings in the summary table (CreateVolume under 1 second, NFS mount 1-5 seconds) have no recorded test in this pass.
