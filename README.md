# EPM Policy Builder

**EPM Policy Builder** is a Windows desktop application published by **Endvanta**
for creating Microsoft Intune Endpoint Privilege Management elevation rules.
This repository distributes signed installers and documentation, not application
source code. It is an independent tool, not a Microsoft product.

## Download and install

Current release: **[1.0.10.0](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.0.10.0)**.

**Optional beta:** [1.1.0 Beta 5.1](BETA-5-1.md) uses a shield icon for
VirusTotal navigation and retains Beta 5's automatic VirusTotal checks
for selected Support Approval requests. It retains optional API-key persistence
using Windows Credential Manager. It retains VirusTotal detection scores,
search, sortable columns, hash lookups for existing Intune EPM rules, and Windows
notifications for new support-approved requests. It updates the separate beta
app; the stable release below is unchanged. VirusTotal requires your own
appropriately licensed API key.

| Download | Use |
| --- | --- |
| [Signed ARM64 + x64 MSIX bundle](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.0.10.0/EPMPolicyBuilder_1.0.10.0_arm64_x64.msixbundle) | Recommended: Windows selects the appropriate architecture |
| [ARM64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.0.10.0/EPMPolicyBuilder_1.0.10.0_arm64.msix) | Windows on ARM |
| [x64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.0.10.0/EPMPolicyBuilder_1.0.10.0_x64.msix) | Intel/AMD x64 Windows |

Open the downloaded installer with Windows App Installer. The packages include
the .NET and Windows App SDK runtimes; no separate runtime installation is needed.
They are signed and timestamped using Microsoft's Azure Artifact Signing service
with publisher **Endvanta**. Do not bypass signature or publisher warnings.
The package family is `EPMPolicyBuilder_gttd7fk4ts0sj`.

Windows 11 is recommended. The package declares Windows 10 version 1809 or later;
Microsoft's current Windows and runtime support policies still apply.
Only ARM64 and x64 builds are provided. This is a packaged application; portable
ZIPs are not included.

Verify downloads with the release's **SHA256SUMS.txt**:

```powershell
Get-FileHash .\EPMPolicyBuilder_1.0.10.0_arm64_x64.msixbundle -Algorithm SHA256
```

## Features

- Analyze files and scan folders for file metadata, SHA-256 hashes, and signing certificates.
- Build elevation rules with validation and child-process behavior settings.
- Read Intune's application elevation report and sort Rule Suggestions.
- View support-approved elevation requests, application details, and review history.
- Approve or deny pending requests after confirmation, with optional reviewer justification.
- Create rule drafts from pending or historical support-approved requests, including file hashes and available signing certificates.
- Preview rule JSON and add a rule to an existing EPM policy or create a new policy.
- View the installed application version in About / Version.

## Create a policy from support-approved request data

1. Connect to Intune and open **Support Approval**.
2. Turn off **Only pending requests** to include approved and other historical requests.
3. Select a request and choose **Create rule**.
4. Review the draft in **Rule Builder**, then choose **Build Rule & Go to Policy Upload**.
5. Choose an existing policy or **Create New Policy**, review the target and name, then explicitly upload.

A valid filename and SHA-256 hash are required. The draft carries the file
directory, product, internal name, version, description, publisher, and public
signing certificates where available. Certificates from Intune's `publisherCert`
field are imported and selected for inclusion in the policy. When a request has
multiple signers, choose the certificate in Rule Builder. Missing certificates
are explained; unreadable certificate data blocks draft creation rather than
silently creating a rule without its certificate. Importing certificate data
does not validate the original file's signature or establish certificate trust.

The draft defaults to **Support Approved** with rules required for child
processes. You can change the elevation behavior before uploading.
Creating a draft does not approve a request, upload a policy, or assign it.
Existing request approval does not silently turn the draft into an automatic-elevation rule.

## Intune setup and permissions

Cloud features require an Intune tenant with the EPM add-on, an appropriate
Microsoft Entra application registration, delegated Graph consent, and Intune RBAC.
The app can use an existing registration or its optional administrator setup flow.

Ordinary Intune sign-in requests:

- `DeviceManagementConfiguration.ReadWrite.All`
- `DeviceManagementManagedDevices.Read.All`

Optional registration setup requests `Application.ReadWrite.All` and
`DelegatedPermissionGrant.ReadWrite.All`. It creates persistent directory objects
and attempts to grant tenant-wide delegated consent. Review Microsoft prompts and
your organization's approval requirements before using it.

Report access requires **Endpoint Privilege Management Policy Authoring >
View Reports** (`EpmPolicy.ViewReports`).
Request access separately requires **Endpoint Privilege Management Elevation Requests >
View elevation requests** and, for decisions, **Modify elevation requests**.
Policy authoring requires the appropriate policy-management rights.
Graph consent alone does not replace Intune RBAC.

## Important limitations

The app uses Microsoft Graph beta Intune APIs, which can change.
Application reports are exported using `EpmAggregationReportByApplicationV2`;
unmanaged filtering is performed locally because the V2 report does not support
server-side filters. Report data is not necessarily real-time.

Approving a request permits the named user to elevate the named file on the named
device for 24 hours. Approval and denial require explicit confirmation and are
not automatically retried. Refresh before retrying an uncertain decision.
Denial may require manually notifying the requester.

Policy upload is separate from policy assignment. Review the generated matching
conditions and your Intune targeting before deployment. Use public `.cer`
certificates for publisher rules, not private-key-containing certificate files.
Test changes in a non-production environment first.

## Privacy, license, and support

Read [PRIVACY.md](PRIVACY.md) before using cloud features.
Endvanta's application and documentation are licensed under the [MIT license](LICENSE).
Third-party components retain their own licenses; see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
See [RELEASE-NOTES.md](RELEASE-NOTES.md) for this release's changes.

Report non-sensitive problems through
[GitHub Issues](https://github.com/pelarsen/EPMPolicyBuilder-Releases/issues).
Do not post credentials, tokens, tenant-confidential data, user/device identities,
raw reports, or unredacted screenshots. Privacy inquiries: **per@endvanta.com**.
