# EPM Policy Builder 1.0.9.0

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

## New in 1.0.9.0

**Create rule from Support Approval data.** Select a pending or historical request
and choose Create rule. Its filename, SHA-256 hash, directory, product, internal
name, version, description, and publisher populate a fresh Rule Builder draft.

The draft defaults to Support Approved with rules required for child processes.
Previous certificate, validation, and elevation settings do not leak into the
new draft. Missing/invalid filenames or SHA-256 hashes block creation with an
explanation. Review the draft, build the rule, and explicitly choose an existing
policy or Create New Policy before uploading.

Creating a draft does not approve a request, upload a policy, or assign it.
The request's existing approved status does not grant automatic elevation in
the generated rule.

## Included functionality

- Support Approval listing, details, pending/history filtering, and confirmation-protected decisions.
- Fresh request-state checks before decisions, without automatically retrying decisions.
- Intune V2 application-report export and locally filtered unmanaged elevations.
- Sortable Rule Suggestions columns.
- File analysis, certificate metadata, rule authoring, and policy JSON preview.
- About / Version showing the installed package version.

## Verification and limitations

Regression checks cover report/certificate handling, sorting, request decisions,
request-to-rule metadata conversion, safe defaults, and the generated policy payload.
The installed ARM64 UI workflow was checked with live approved and pending requests
through rule creation and new-policy preview. No policy was uploaded or assigned
during those checks. The x64 installer was built and its signature verified.

Microsoft Graph beta APIs can change. Intune licensing, consent, RBAC, and tenant
policies still apply. Review uncertain decision results before retrying, and
validate policy matching and targeting in a non-production environment first.

See the [README](https://github.com/pelarsen/EPMPolicyBuilder-Releases#readme),
[privacy policy](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/PRIVACY.md),
and [MIT license](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/LICENSE).
