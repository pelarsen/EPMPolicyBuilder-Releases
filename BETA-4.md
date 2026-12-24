# EPM Policy Builder 1.1.0 Beta 4

**New: optionally remember your VirusTotal API key between app sessions.**
The default remains session-only. This beta retains VirusTotal scores, search,
column sorting, tenant-wide hash lookups, and support-approval notifications.
[Stable 1.0.10.0](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/tag/v1.0.10.0)
remains the recommended stable download.

## Downloads

- [ARM64 + x64 MSIX bundle (recommended)](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.4/EPMPolicyBuilderBeta_1.1.0.4_beta4_arm64_x64.msixbundle)
- [ARM64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.4/EPMPolicyBuilderBeta_1.1.0.4_beta4_arm64.msix)
- [x64 MSIX](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.4/EPMPolicyBuilderBeta_1.1.0.4_beta4_x64.msix)
- [SHA256SUMS.txt](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.4/SHA256SUMS.txt)

Signed and timestamped with Endvanta's Azure Artifact Signing profile.
Both architectures include .NET and Windows App SDK runtimes.
Package identity: `EPMPolicyBuilderBeta`; package version: **1.1.0.4**.
This updates the existing beta app in place. The stable app remains separate.

## Remember API key

1. Open **VirusTotal Hashes** and enter your API key.
2. Select **Remember API key** below the masked input.
3. Confirm **Saved in Windows Credential Manager** appears.

The app restores the key, still masked, the next time it starts.
Storage is protected by Windows Credential Manager and associated with the
current Windows user on this computer. The app does not request credential
roaming and does not put the key in plain-text settings or application logs.
The beta uses a separate named credential entry from the stable app.
It is a user credential, not an app-exclusive vault: software running as that
Windows user may access it.

Changing the key saves the update when you leave the field or close the app.
Save/removal errors appear next to the checkbox without including the key.
If saving an update fails, an older saved key is unchanged.

**Uncheck Remember API key** to remove the saved key while continuing to use the
key for the current session. **Clear key** removes both the session key and the
saved credential and turns remembering off. If removal fails, retry Clear key;
the error means the old credential may still exist and return next time.

Remembering is **off by default**. With it off, the key remains session-only.
Upgrading from Beta 3 ends its session, so enter your key once more to opt in.
Uninstalling does not guarantee removal of a Windows credential. Clear the saved
key before uninstalling, or remove the
`Endvanta.EPMPolicyBuilderBeta_...VirusTotal.ApiKey` entry in Windows Credential
Manager.

## Existing behavior is unchanged

Saving or restoring a key does not contact Intune or VirusTotal.
You still explicitly load EPM rules and choose **Check remaining hashes**.
Only valid SHA-256 hashes are queried; files are not uploaded and fresh scans
are not requested. No policy or approval decision is changed automatically.
Use your own API key licensed for your organization's business workflow.

Scores show malicious / total engines after a lookup, not community reputation.
Search and all seven sortable columns remain available. Filtering changes only
the view, not the scope of the remaining-hash batch.
See [Beta 3](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA-3.md)
for score/search/sorting details,
[Beta 2](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA-2.md)
for lookup/rate-limit behavior, and
[Beta 1](https://github.com/pelarsen/EPMPolicyBuilder-Releases/blob/main/BETA.md)
for support-approval notifications.

## Validation

Regression tests cover opt-in versus session-only behavior, restoring the latest
key, saving edits, opting out, clearing, invalid input, and read/write/removal
failures without secret-bearing exception messages.
Native Windows Credential Manager save/update/read/delete tests used an isolated
synthetic credential and removed it afterward.

The signed ARM64 package was tested across actual app-process restarts with
placeholder keys, including default-off behavior, masked saving/restoration,
opting out, and Clear key. The final package also checks the corrected input
layout, existing score/search controls, notification controls, and version.
Screenshots were visually reviewed. Functional persistence tests used placeholder
keys. Final upgrade checks were read-only: automation did not read or change real
API keys and submitted no hashes. The x64 package and combined bundle were built
and signatures verified, including both nested packages.

Report non-sensitive issues through
[GitHub Issues](https://github.com/pelarsen/EPMPolicyBuilder-Releases/issues).
Do not post API keys, access tokens, confidential hashes, or unredacted tenant data.
See [PRIVACY.md](PRIVACY.md), [LICENSE](LICENSE), and the third-party notices
included with this release.
