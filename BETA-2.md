# EPM Policy Builder 1.1.0 Beta 2

**New: check existing EPM rule hashes against VirusTotal.**
This signed beta also retains the Windows notifications introduced in
[Beta 1](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.1.0-beta.1).
[Stable 1.0.10.0](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.0.10.0)
remains the recommended stable download.

## Downloads

- [ARM64 + x64 MSIX bundle (recommended)](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.2/EPMPolicyBuilderBeta_1.1.0.1_beta2_arm64_x64.msixbundle)
- [ARM64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.2/EPMPolicyBuilderBeta_1.1.0.1_beta2_arm64.msix)
- [x64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.2/EPMPolicyBuilderBeta_1.1.0.1_beta2_x64.msix)
- [SHA256SUMS.txt](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.2/SHA256SUMS.txt)

Signed and timestamped with Endvanta's Azure Artifact Signing profile.
Both architectures include .NET and Windows App SDK runtimes.
Package identity: `EPMPolicyBuilderBeta`; package version: **1.1.0.1**.
This updates Beta 1 in place, retaining its beta settings. The stable app and
its settings remain separate and unchanged. Windows App SDK was updated to 2.7.2,
including the XAML compiler fix needed to build the new page reliably.

## VirusTotal Hashes

Open the beta's new **VirusTotal Hashes** page and choose **Load EPM rules**.
The app reads all EPM elevation-rule policies visible to the connected
administrator, following both policy and settings pagination.
Each row retains its policy name, rule name, filename, and file hash locally.
Policies outside your Intune RBAC scope cannot be included.

Enter your VirusTotal API key, set a request rate within your licensed allowance,
then select **Check remaining hashes**. Only valid SHA-256 file hashes are sent
to VirusTotal's file-report API. No files, certificates, rule names, tenant IDs,
or Microsoft Graph tokens are sent to VirusTotal.

Duplicate hashes use one lookup and show the result on every matching rule.
Rules without a hash, such as certificate-only rules, and malformed hashes are
shown as skipped, not silently reported as checked.
Results show malicious/suspicious engine counts and the last analysis date.
**Open report** opens that hash's VirusTotal report in your browser.

This retrieves **existing reports**, not a fresh scan. Unknown hashes, missing
analysis data, and zero detections are distinguished; none proves a file is safe.
No rules are changed, no policies are uploaded, and nothing is automatically
approved or denied based on a report.

## API key, rate limits, and cancellation

The masked API-key input is session-only. The key is not written to app settings
or included in report links. **Clear key** removes it from the input.
Rule inventory and lookup results are also held in memory.

The default rate is **4 requests per minute**, adjustable to a whole number from
1 to 120 within your API licence and quota. Lookups run sequentially, so pauses
between requests are expected. **Cancel** interrupts a request or rate-limit wait
and retains completed results. **Check remaining hashes** resumes unchecked hashes.
Reloading rules clears the results and enables fresh lookups.

Authentication, rate/quota, and network failures stop the batch with an error.
Server Retry-After is respected on the next attempt; daily quotas may require a
longer wait. Disconnecting cancels work and clears the rule inventory.
A changed Intune connection requires reloading rules before sending more hashes.

**Use an API key licensed for your organization's business workflow.**
VirusTotal's Public API restrictions exclude business workflows that only
retrieve reports without contributing new files. A conservative request rate
does not override those licensing restrictions.
See [VirusTotal API terms and quotas](https://docs.virustotal.com/reference/public-vs-premium-api)
and [file-report API](https://docs.virustotal.com/reference/file-info).

## Windows notifications remain available

Support Approval still checks for new pending requests every 60 seconds while
the app is open (including minimized), connected, and monitoring is enabled.
The first successful poll ignores the existing backlog. Clicking a notification
opens Support Approval; it does not approve the request.
Closing the app stops monitoring. There is no background service or autostart.
See [Beta 1 details](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA.md).

## Validation and feedback

Automated regression tests cover policy/settings pagination, hash extraction,
duplicate hashes, skipped rules, detection counts, unknown/missing analysis,
authentication/quota errors, rate limiting, Retry-After, cancellation, and changed
Intune connections, alongside the existing report/certificate/request tests.
The ARM64 beta was installed and checked for startup, navigation, masked key
input, live Intune rule inventory/layout, and continued notification monitoring.
The x64 package was built and its signature verified. VirusTotal API responses
were tested with controlled HTTP fixtures, not a live licensed API key.
Automated verification did not submit tenant hashes to VirusTotal.

Report non-sensitive issues through
[GitHub Issues](https://github.com/pelarsen/EPMPolicyBuilder-Releases/issues).
Do not post API keys, access tokens, confidential hashes, or unredacted tenant data.
See [PRIVACY.md](PRIVACY.md), [LICENSE](LICENSE), and the third-party notices
included with this release.
