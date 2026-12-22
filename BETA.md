# EPM Policy Builder 1.1.0 Beta 1

**Experimental notification preview.** This is a separate, signed beta app.
[Stable 1.0.10.0](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.0.10.0)
remains the recommended production download.

## Downloads

- [ARM64 + x64 MSIX bundle (recommended)](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.1/EPMPolicyBuilderBeta_1.1.0.0_beta1_arm64_x64.msixbundle)
- [ARM64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.1/EPMPolicyBuilderBeta_1.1.0.0_beta1_arm64.msix)
- [x64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.1/EPMPolicyBuilderBeta_1.1.0.0_beta1_x64.msix)
- [SHA256SUMS.txt](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.1/SHA256SUMS.txt)

The installers are signed and timestamped with Endvanta's Azure Artifact Signing
profile and include .NET and Windows App SDK runtimes.
Package identity: `EPMPolicyBuilderBeta`; package version: `1.1.0.0`.
Package family: `EPMPolicyBuilderBeta_gttd7fk4ts0sj`.
The beta installs alongside the stable app, with separate Windows-local settings.
It does not replace the stable installation or copy its authentication tokens.

## New: Windows notifications for support-approved requests

While the beta is open (including minimized), connected to Intune, and monitoring
is enabled, it checks for new elevation requests every **60 seconds**.
The first successful check establishes a baseline: existing requests do not cause
a notification storm when signing in, restarting the app, or re-enabling monitoring.

New, unexpired pending requests generate a Windows notification. Multiple new
requests found in one check are grouped into a single notification. Requests already
seen during that monitoring session are not notified again.

Clicking a notification brings the beta forward and opens **Support Approval** with
the pending-only filter enabled. A notification never approves or denies a request.
The normal confirmation-protected review and policy-draft workflows remain unchanged.

Notifications contain only a new-request count and generic review instructions,
not filenames, user/device identities, request justifications, or tenant information.

## Getting started

1. Install the beta and open **EPM Policy Builder Beta**, not the stable app.
2. Enter your existing Client ID and Tenant ID in the beta's **Settings**, save, and sign in.
3. Open **Support Approval** and leave **Windows notifications (beta)** enabled.
4. Wait for the monitoring status to show the first successful check.
5. Use **Send test notification** to check Windows delivery and click-to-open behavior.

No new app registration, Graph scope, webhook service, or notification backend is
required beyond the app's existing Intune access. Intune EPM Elevation Requests >
View elevation requests is required; report permissions alone are insufficient.

Disabling the toggle or disconnecting stops monitoring and cancels outstanding checks.
Closing the app also stops monitoring. There is no Windows service, scheduled task,
autostart entry, or polling after the app exits. A previously delivered notification
can reopen the beta; reconnect before reviewing cloud data.

## Limitations

This is **polling, not real-time push**. Intune availability, network delays, and
Graph throttling can delay notifications. Only requests visible to the signed-in
administrator can be detected. Requests created and resolved between checks may
not produce an alert.

Graph Retry-After is honored, and transient errors use increasing retry delays.
Silent token refresh is used; monitoring never opens an interactive sign-in prompt.
Sign-in or permission failures pause monitoring and are shown on Support Approval.
Reconnect after resolving the underlying issue.

Windows notification settings, policy, Do not disturb, and elevated app execution
can prevent banners. Run the app without administrator elevation and check
Notification Center. Keep one beta instance open to avoid independent monitors.
The beta is not a guaranteed alerting or emergency-response system.

## Validation

Regression checks cover backlog suppression, new pending requests, duplicate IDs,
decided/expired requests, failed-delivery retry, cancellation/disconnect behavior,
permission failures, and Graph throttling, alongside the existing application tests.
The ARM64 beta was installed alongside stable 1.0.10.0. Live signed-in polling,
on/off controls, and monitoring while another page was open were checked.
The test Windows notification was delivered, and click-to-open behavior was confirmed.
No request decision or policy upload was performed during verification.
The x64 package was built and its signature verified.

## Privacy and licensing

The beta additionally saves its notification-toggle preference in Windows-local
settings. Seen request IDs are held only in memory for the current monitoring
session; disabling/restarting monitoring establishes a new baseline.
Windows manages delivered notification retention; notifications expire after one
hour and on reboot. No user or device details are put in notification content.
Other data handling is described in [PRIVACY.md](PRIVACY.md).

The beta uses the same [MIT license](LICENSE). Its release includes the applicable
third-party notices and signed-installer checksums.
Report non-sensitive beta issues through
[GitHub Issues](https://github.com/pelarsen/EPMPolicyBuilder-Releases/issues);
do not include tenant-confidential data, tokens, or unredacted screenshots.
