# Evidence for API-KEY-SETUP.md

Source for every statement: the previous text of this page (kept), `docs/IBM-VPC-API.md` (credential formats, pod identity), and the driver code that reads `secret-common-lib`.

Recorded in a test (kept as commands):
- Managed cluster with a trusted profile: the error "Selected trusted profile not eligible" and the fix with `trusted-profile-link-create` (`--cr-type ROKS_SA`).

Not run in any recorded test (kept as the original documented steps, not verified here):
- Option A (Service ID, API key, `ibm-cloud-credentials` secret, provider-data ConfigMap).
- Option B (`tp-create`, `tp-policy-create`, pod-identity secret, projected token).
- Key rotation on a self-managed cluster; the table of invalid-credential effects; the private-endpoint settings.

Removed because it was not run and is probably wrong: `ibmcloud iam tp-rule-create --type Profile-SAML --conditions <conditions-json>`. SAML claim rules do not link a Kubernetes service account. The page now points to the IBM Trusted profiles documentation for the link; the URL `https://cloud.ibm.com/docs/account?topic=account-create-trusted-profile` was not opened in this pass.

Changes: new title and short description; added Terms section; two bold lines turned into sentences; "should" turned into an instruction; "That's it" removed. No facts added.

## pod-identity-wording
- **Statement:** pod identity stores no static credential; the service account token expires after 600 seconds, so there is no API key to rotate or leak.
- **Source:** this page's own statement about the 600-second token (section on rotation). No IBM page was cited for a recommendation, so the page states the property and gives no recommendation.

## Readability pass, 6 December 2026
- The section "Security Best Practices" gave unsourced advice. It is now "Protect the credentials" and states what each choice holds. Not verified: that the controller never logs credentials (the page now only says to keep them out of logs).
