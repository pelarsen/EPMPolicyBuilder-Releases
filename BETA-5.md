# EPM Policy Builder 1.1.0 Beta 5

**New: VirusTotal data in Support Approval.**
With a configured API key, selecting a request automatically retrieves the
existing report for its valid SHA-256 file hash.
Stable 1.0.10.0 remains unchanged.

## Downloads

- [ARM64 + x64 bundle](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5/EPMPolicyBuilderBeta_1.1.0.5_beta5_arm64_x64.msixbundle)
- [ARM64](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5/EPMPolicyBuilderBeta_1.1.0.5_beta5_arm64.msix)
- [x64](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5/EPMPolicyBuilderBeta_1.1.0.5_beta5_x64.msix)
- [Checksums](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5/SHA256SUMS.txt)

Signed and timestamped by Endvanta. Runtimes are included.
Package identity `EPMPolicyBuilderBeta`, version **1.1.0.5**.
Updates the separate beta app in place, preserving its saved credential.

## Support Approval

Configure your licensed API key and rate on **VirusTotal Hashes**, then connect
to Intune, open **Support Approval**, and select a request.
The selected-request panel shows the malicious/total detection score, report
summary, last analysis date, and **Open VirusTotal report** link.
The approval/denial confirmation includes the currently available advisory result.
No file upload or fresh scan is requested.

Selecting a request submits its hash automatically when a key is configured.
Only the SHA-256 and API authentication are sent; user/device identities, request
justifications, certificates, policy names, and Graph tokens are not sent.
This includes historical requests when selected, not only pending requests.
Matching request hashes reuse session results. Disconnecting clears this cache;
changing the key invalidates it. Reloaded selections can reuse existing results.
Selection changes cancel stale checks so another request's result is not shown.

The configured request rate and VirusTotal service are shared with rule-hash
checks. Waiting for that rate is normal. Errors, unavailable analysis, missing
reports, missing keys, and invalid hashes remain distinct from measured zero.
**Retry VirusTotal** retries an unavailable lookup; completed cached reports are
reused. Results are not continuously refreshed and may describe older analysis.

Results never automatically approve, deny, or block policy creation. Creating a
rule still uses the original request metadata and certificates, not VirusTotal
data as policy matching conditions. Review the current result before making a
decision. Zero detections or a missing report does not establish file safety.
The notification monitor does not scan requests in the background.

## Validation

Regression tests cover configured/missing keys, duplicate-hash reuse, invalid
hashes, disconnect/key cache invalidation, stale-selection cancellation, scores,
missing reports and safe errors. Existing report, certificate, notification,
rule-hash and credential tests remain covered.
ARM64 installed-app checks and signature verification accompany this release.
VirusTotal responses are tested using controlled fixtures rather than submitting
tenant hashes automatically during verification. The x64 installer is built and
signed; the combined bundle and nested payloads are verified.

See [Beta 4](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA-4.md)
for saved-key behavior and
[Beta 3](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA-3.md)
for rule-hash score/search/sorting.
See [PRIVACY.md](PRIVACY.md), [LICENSE](LICENSE), and included third-party notices.
Report non-sensitive issues through GitHub Issues; do not post keys, tokens,
confidential hashes, or unredacted request data.
