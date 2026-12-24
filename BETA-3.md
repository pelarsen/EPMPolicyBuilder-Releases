# EPM Policy Builder 1.1.0 Beta 3

**New: a dedicated VirusTotal detection score, search, and sortable columns.**
This beta retains the tenant-wide hash lookups from
[Beta 2](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA-2.md)
and Windows support-approval notifications from
[Beta 1](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA.md).
[Stable 1.0.10.0](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.0.10.0)
remains the recommended stable download.

## Downloads

- [ARM64 + x64 MSIX bundle (recommended)](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.3/EPMPolicyBuilderBeta_1.1.0.2_beta3_arm64_x64.msixbundle)
- [ARM64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.3/EPMPolicyBuilderBeta_1.1.0.2_beta3_arm64.msix)
- [x64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.3/EPMPolicyBuilderBeta_1.1.0.2_beta3_x64.msix)
- [SHA256SUMS.txt](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.3/SHA256SUMS.txt)

Signed and timestamped with Endvanta's Azure Artifact Signing profile.
Both architectures include .NET and Windows App SDK runtimes.
Package identity: `EPMPolicyBuilderBeta`; package version: **1.1.0.2**.
This updates the existing beta app in place, retaining its beta settings.
The stable app and its settings remain separate and unchanged.
An upgrade ends the open session; reconnect and re-enter a session-only API key.

## Dedicated VT score

The **VT score** column shows malicious engines / total engines, for example
**2/72**, after an existing VirusTotal report has been retrieved. This is a
detection ratio, not the VirusTotal community reputation score.
Suspicious-engine counts remain visible separately under **Report**.

Unchecked hashes show **Not checked**. Hashes absent from VirusTotal show
**Not found**; reports without usable analysis statistics show **Unavailable**.
Rules without a valid file hash show **N/A** and a skipped reason.
These states are never displayed as a measured zero-detection score.
Zero detections, an old report, or a missing report does not prove a file is safe.

## Search and column sorting

Search updates immediately as you type. It matches policy names, rule names,
filenames, SHA-256 hashes, scores, report status, and displayed analysis dates,
ignoring case. Multiple words must all match, but can match different fields.
The showing/total count and no-matches message make the active filter visible.
Clearing search restores the full loaded inventory without losing lookup results.

Click **Policy**, **Rule**, **File**, **SHA-256**, **VT score**, **Report**, or
**Last analysis** to sort; click the same header again to reverse the order.
The active header shows an arrow.
Scores sort numerically by detection ratio, not as text; their first click sorts
highest first. Analysis dates sort chronologically, newest first on the first
click. Unknown scores and dates stay after known values in either direction.
Search and sorting update as lookup results arrive.

**Filtering changes the view only. Check remaining hashes still checks the full
loaded rule inventory, including rows hidden by search.**
Duplicate hashes still share one lookup; filtering does not trigger a lookup.
Search text, sorting, inventory, and results remain local in process memory.

## Using VirusTotal

Connect to Intune, open **VirusTotal Hashes**, and choose **Load EPM rules**.
Enter your appropriately licensed VirusTotal API key, set a rate within your
allowance, then choose **Check remaining hashes** to populate scores.
The default is four requests per minute, so a large batch takes time.
**Cancel** retains completed results; checking remaining hashes resumes unchecked
hashes. Reloading rules clears results and permits fresh lookups.

Only valid SHA-256 file hashes are sent to the VirusTotal file-report API.
Files are never uploaded, and a fresh scan is not requested.
No Graph access token, API key in report URLs, policy/rule name, or tenant ID is
sent to VirusTotal. The masked API key is session-only and can be cleared.
No policy or approval decision is changed based on a report.
Intune permissions, rate/quota handling, and notification behavior are unchanged
from Beta 2.

Use an API key licensed for your organization's business workflow.
VirusTotal's Public API restrictions exclude business workflows that only
retrieve reports without contributing files; a conservative rate does not
override those terms. See
[VirusTotal API terms](https://docs.virustotal.com/reference/public-vs-premium-api)
and [file-report API](https://docs.virustotal.com/reference/file-info).

## Validation

The regression harness passed, including score formatting, measured zero versus
unknown states, numeric ratio sorting, chronological sorting, unknowns last,
search across fields, live report updates, duplicate reuse, and full batch scope
while a filter hides rows. Existing report, certificate, support-request,
notification-monitor, inventory, and VirusTotal HTTP-fixture tests also passed.

The signed ARM64 package was installed and passed seven UI checks, including
live Intune inventory, immediate filtering, no-matches state, all seven header
toggles, actual filename ordering, navigation persistence, and notification
controls. Four screenshots were visually reviewed. The x64 package was built
and its signature verified. The combined bundle and nested packages were
verified. Automated testing did not submit tenant hashes to VirusTotal; API
responses and numeric scores were tested with controlled fixtures.

Report non-sensitive issues through
[GitHub Issues](https://github.com/pelarsen/EPMPolicyBuilder-Releases/issues).
Do not post API keys, access tokens, confidential hashes, or unredacted tenant data.
See [PRIVACY.md](PRIVACY.md), [LICENSE](LICENSE), and the third-party notices
included with this release.
