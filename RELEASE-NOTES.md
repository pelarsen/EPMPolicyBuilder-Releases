# EPM Policy Builder 1.0.10.0

Signed direct-download release from Endvanta for Windows ARM64 and x64.

## Downloads

- **MSIX bundle:** recommended; Windows selects native ARM64 or x64.
- **ARM64 MSIX:** standalone Windows-on-ARM installer.
- **x64 MSIX:** standalone Intel/AMD x64 installer.
- **SHA256SUMS.txt:** checksums for the signed installers.
- **LICENSE** and **THIRD-PARTY-NOTICES.txt:** application license and dependency notices.

All installers include .NET and Windows App SDK runtimes and are signed and
timestamped using Endvanta's Azure Artifact Signing profile.
Package family: `EPMPolicyBuilder_gttd7fk4ts0sj`.

## Fixed in 1.0.10.0

**Signing certificates are now included when creating a rule from Support Approval.**
The app previously copied file metadata but omitted Intune's `publisherCert` data.
It now imports the public signing certificates and includes the selected certificate
in the generated policy JSON, alongside the filename, SHA-256 hash, directory,
product, internal name, version, and description supplied by Intune.

- A request with one certificate automatically selects it for the draft.
- Requests with multiple signer certificates offer a signer selector in Rule Builder.
- Certificate subject, thumbprint, and expiry are displayed for review.
- Missing certificate data is explained; the draft can still use the required file hash.
- Malformed certificate data blocks draft creation instead of silently omitting the certificate.
- Unreadable certificate files produce an explicit build error, not a path string in the policy payload.
- Previous request certificates are cleared when loading a new unsigned request draft.

Imported certificates are exported as public `.cer` files in
`%TEMP%\EPMPolicyBuilder_Certs`. Importing does not validate the original file's
signature or establish certificate trust. Review the signer and policy conditions.

The draft still defaults to **Support Approved** with rules required for child
processes. Creating a draft does not approve a request, upload a policy, or assign it.
Existing request approval does not silently grant automatic elevation in the rule.

All functionality from [1.0.9.0](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.0.9.0)
remains available, including Support Approval decisions, Intune V2 application reports,
sortable Rule Suggestions, file analysis, policy authoring, and About / Version.

## Verification and limitations

Regression checks cover certificate decoding, duplicate and multiple signers,
invalid certificate data, draft isolation, complete file metadata, and exact
certificate content in the policy payload, alongside existing report and request tests.
The installed ARM64 app was checked with two live signed requests, including a
multi-signer request. Changing the signer was verified through the final policy
JSON preview. No policy was uploaded or assigned during those checks.
The x64 installer was built and its signature verified.

Microsoft Graph beta APIs can change. Intune licensing, consent, RBAC, and tenant
policies still apply. Review uncertain decision results before retrying, and
validate policy matching and targeting in a non-production environment first.

See the [README](https://github.com/pelarsen/EPMPolicyBuilder-Releases#readme),
[privacy policy](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/PRIVACY.md),
and [MIT license](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/LICENSE).
