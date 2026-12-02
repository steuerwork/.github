# Security policy

SteuerWork handles personal financial data. We take reports seriously and will credit reporters who want it.

## Reporting a vulnerability

Report vulnerabilities **privately** through GitHub's private vulnerability reporting: open the affected repository, go to *Security*, then *Report a vulnerability*. Please don't open a public issue, discussion or pull request for a suspected vulnerability.

Include the affected version or commit, the steps to reproduce, and the impact you expect. Use synthetic data only. **Never send real tax data, credentials, certificates or ELSTER account details**, not even your own.

We aim to acknowledge reports within a week. Once a fix is available, we publish an advisory.

## Supported versions

SteuerWork has no release yet. Until 1.0, only the latest release receives security fixes.

## Scope

In scope: the code in the repositories of the `steuerwork` organization, the release artifacts and container images published from them, and the deployment files they ship.

Out of scope: the official ELSTER services and the ERiC library (report those to the tax administration); vulnerabilities in third-party dependencies without a demonstrated impact on SteuerWork (report those upstream); and deployments that ignore the documented defaults, for example exposing an unauthenticated instance to a network.
