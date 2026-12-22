# Privacy policy for EPM Policy Builder

**Publisher:** Endvanta

**Effective date:** 21 December 2026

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
