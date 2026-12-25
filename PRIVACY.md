# Privacy policy for EPM Policy Builder

**Publisher:** Endvanta

**Effective date:** 25 December 2026

**Privacy contact:** per@endvanta.com

## Overview

EPM Policy Builder is a Windows desktop application for analyzing files and
creating Microsoft Intune Endpoint Privilege Management rules. Optional cloud
features use Microsoft Entra authentication and Microsoft Graph.
This release does not use an Endvanta backend to collect application or tenant data.

## Local file analysis

When you select a file or scan a directory, the app reads local file information
such as paths, names, SHA-256 hashes, product/version details, descriptions, and
Authenticode signing-certificate information.
Analysis does not itself upload the application's executable.
Detected public signing certificates can be exported as `.cer` files under
`%TEMP%\EPMPolicyBuilder_Certs` for use in rule authoring.
These files can remain after the app closes.

## Microsoft authentication and registration

Microsoft Authentication Library uses your system browser and a local loopback
redirect to sign in to a Microsoft organizational account.
Microsoft handles authentication and credentials. The app receives tokens and
account/tenant information needed for its Graph requests.

Ordinary sign-in requests delegated
`DeviceManagementConfiguration.ReadWrite.All` and
`DeviceManagementManagedDevices.Read.All`.
The optional administrator setup flow uses Microsoft's Graph PowerShell
public-client identity and requests `Application.ReadWrite.All` and
`DelegatedPermissionGrant.ReadWrite.All`.
It creates an app registration and enterprise application and attempts to grant
tenant-wide delegated consent. Redirect-URI repair can also modify an existing
registration when requested.

These are persistent changes in your organization's directory.
Disconnecting or uninstalling the app does not delete registrations or revoke
Microsoft consent.

## Intune reports and elevation requests

If you request application reports, the app creates an Intune report-export job,
polls it, downloads the export from the HTTPS URL returned by Intune, and processes
the report in memory. Report data can include application filenames, publishers,
versions, hashes, elevation types, and counts.

Support Approval reads request IDs, user and device identifiers, application
metadata (including public signing certificates when supplied), timestamps,
expiry/status information, and request/reviewer
justifications. Approve and Deny send the selected request ID and optional
reviewer justification to Microsoft Graph only after the decision is confirmed.

Creating a rule draft copies relevant file metadata into the local rule builder.
Public signing certificates from Intune's `publisherCert` field are decoded and
exported as `.cer` files under `%TEMP%\EPMPolicyBuilder_Certs` for rule authoring.
These files can remain after the app closes. When multiple signer certificates
are available, the administrator can choose which one to include in the rule.
The generated rule description can include the source request ID.
It does not itself submit a request decision or upload or assign a policy.

## Optional notification beta

The separate EPM Policy Builder Beta app can check elevation requests every
60 seconds while it is open, connected, and monitoring is enabled. This uses the
same Microsoft Graph request data described above; it is local polling, not an
Endvanta notification service. Monitoring also works while minimized and stops
when disabled, disconnected, or the app closes.

The beta saves its notification-toggle preference in its own application-local
settings. Notifications default to enabled. Request IDs used to recognize new
requests are held in memory for the monitoring session, not a notification database.
The first successful check establishes a baseline without notifying about backlog.

Windows notifications contain generic text and a request count, not user/device
identities, filenames, tenant identifiers, or justifications. Windows manages
delivered notifications; the app sets them to expire after one hour and on reboot.
Clicking a notification opens Support Approval without approving a request or
uploading a policy. Windows notification settings and Do not disturb can affect
delivery. The beta also provides an explicit test-notification button.

## Optional VirusTotal lookups (Beta 2 and later)

When you choose Load EPM rules, the beta reads policy/rule names, file names,
and SHA-256 file hashes from EPM elevation-rule policies visible to your Intune
account. This inventory and subsequent lookup results remain in process memory.
Loading rules does not itself contact VirusTotal.

When you explicitly choose Check remaining hashes, the app sends each unique valid
SHA-256 file hash to `https://www.virustotal.com/api/v3/files/{sha256}` and includes
your VirusTotal API key in the `x-apikey` request header. VirusTotal receives the
queried hashes, API key, and normal connection metadata such as your public IP
address. Hashes may identify confidential or proprietary software; use this
optional feature only for data your organization permits you to share.

Starting with Beta 5, selecting a Support Approval request also automatically
queries its valid file SHA-256 when a VirusTotal key is configured, including
selected historical requests. Request hashes and returned reports are cached in
memory for that app session; disconnecting clears this cache and changing the
key invalidates it. The request's user/device identities, justification, and
certificate data are not sent. The notification monitor does not trigger these
lookups. Results are advisory and never automatically change approval decisions
or policy matching conditions.

The app does not send files, certificates, policy/rule names, tenant identifiers,
or Microsoft Graph access tokens to VirusTotal. It does not initiate a new scan.
The API key is entered in a masked input. In Betas 2 and 3 it is session-only.
Starting with Beta 4, **Remember API key** optionally saves it in Windows
Credential Manager. This option is off by default. A saved key is protected by
Windows and associated with the current Windows user on this computer; the app
uses local-computer persistence, not credential roaming. The beta uses its own
named credential entry, separate from the stable app. The key is not written to
plain-text app settings or application logs.

When enabled, the key is restored into the masked input on startup. Edits are
saved when leaving the key field or closing the app. Unchecking the option
removes the saved credential while retaining the current session's key.
**Clear key** removes both copies. Failed saves/removals are displayed; a failed
removal means a previously saved key may still exist and be restored next time.
Retry Clear key if that happens. Uninstalling the app does not guarantee removal
of a Windows credential: clear it first or remove the
`Endvanta.EPMPolicyBuilderBeta_...VirusTotal.ApiKey` entry from Windows Credential
Manager. As with other user credentials, software running as that Windows user
may access the credential.

Without this opt-in, closing the process ends the API-key session. Windows
memory-management and diagnostic behavior can retain memory independently, as
described below. Search and sorting remain local and do not submit any hashes.

Open report opens the selected hash's VirusTotal page in your system browser,
where VirusTotal's browser cookies, authentication, and policies apply.
VirusTotal processes submitted data under its own applicable terms and policies;
Endvanta does not receive these hashes or keys through an Endvanta service.
Use an API key licensed for your organization's business use.
See [VirusTotal's privacy policy](https://docs.virustotal.com/docs/privacy-policy).

## Policy upload and recipients

When you explicitly choose upload, the app sends the generated rule/policy content
to Microsoft Graph for the selected Intune target. This can include filenames,
paths, hashes, product metadata, descriptions, rule behavior, validation options,
and selected certificate references or certificate-file contents.
Use public `.cer` certificates rather than files containing private keys.

Authentication and cloud requests use Microsoft identity and Graph HTTPS services;
report downloads use the HTTPS export URL returned by Intune.
Microsoft and your organization process this information under their applicable
agreements, policies, permissions, and retention settings.
Endvanta does not receive these credentials, tokens, reports, requests, or policies
through an Endvanta service.

## Local storage and retention

The app saves the configured client ID and tenant ID in Windows application-local
settings. Rule drafts, reports, and request collections are generally held in
process memory rather than an application report database.
Exported public certificates are a separate temporary-file exception.
Windows memory-management, diagnostic, browser, and Microsoft service behavior
can retain information independently.

Authentication tokens and account data are used in memory.
Disconnecting changes the app's connected-session state but is not a guarantee
that all cached in-memory data, browser sessions, Microsoft tokens, or temporary
certificate files have been erased. Closing the app ends its process.
Neither action deletes Intune records, policies, registrations, or consent.

## Your choices and support

Local analysis does not require Intune sign-in.
You can decline Microsoft consent prompts, cancel decision dialogs, and review
rule JSON before explicitly uploading. Use Intune/Entra administrative controls
to manage assignments, cloud records, registrations, and consent.

GitHub Issues are public. Do not include tokens, credentials, tenant identifiers,
request justifications, raw reports, confidential policies, or unredacted
user/device information. Information you voluntarily send to Endvanta for
support is used to respond to that inquiry.

Microsoft's processing is described in the
[Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)
and your organization's agreements.
For privacy inquiries concerning information held by Endvanta, contact
**per@endvanta.com**. This policy may be updated as the application changes.
