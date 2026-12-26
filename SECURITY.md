# Security Policy

## Reporting a Vulnerability

Private Vulnerability Reporting is enabled across all StellarSigncheck repositories.

To report a security issue, open a private GitHub Security Advisory on the affected repository:

- [StellarSigncheck/signcheck](https://github.com/StellarSigncheck/signcheck/security/advisories/new)
- [StellarSigncheck/signcheck-packs](https://github.com/StellarSigncheck/signcheck-packs/security/advisories/new)
- [StellarSigncheck/signcheck-action](https://github.com/StellarSigncheck/signcheck-action/security/advisories/new)

Please do not disclose unpatched vulnerabilities in public issues or pull requests.

## Secret Key Policy

Never include real Stellar secret keys (`S...`), seed phrases, keystore files, or production signing credentials in issues, pull requests, security reports, or test fixtures. StellarSigncheck operates strictly on unsigned or public XDR payloads and synthetic test fixtures.
