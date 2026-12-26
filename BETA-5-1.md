# EPM Policy Builder 1.1.0 Beta 5.1

This patch replaces the VirusTotal navigation checkmark with a shield icon.
All [Beta 5 features](BETA-5.md), including automatic VirusTotal data for
selected Support Approval requests, remain unchanged.

## Downloads

- [ARM64 + x64 bundle](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5.1/EPMPolicyBuilderBeta_1.1.0.6_beta5_arm64_x64.msixbundle)
- [ARM64](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5.1/EPMPolicyBuilderBeta_1.1.0.6_beta5_arm64.msix)
- [x64](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5.1/EPMPolicyBuilderBeta_1.1.0.6_beta5_x64.msix)
- [Checksums](https://github.com/pelarsen/EPMPolicyBuilder-Releases/releases/download/v1.1.0-beta.5.1/SHA256SUMS.txt)

Package identity `EPMPolicyBuilderBeta`, version **1.1.0.6**.
The About page continues to identify the feature set as Beta 5.
Signed and timestamped by Endvanta; .NET and Windows App SDK runtimes are included.
Open the bundle with Windows App Installer to update the separate beta app
in place, preserving settings and any optionally saved VirusTotal credential.

Stable **1.0.10.0** and the original Beta 5 downloads remain available and
unchanged. This is a prerelease, not the latest stable release.

## Validation

ARM64 and x64 packages build successfully. Standalone, combined-bundle, and
nested-package signatures were verified. The signed bundle was installed
locally on ARM64 and the updated app launched with a responsive window.

See [Beta 5](BETA-5.md) for feature behavior and existing regression validation.
See [PRIVACY.md](PRIVACY.md), [LICENSE](LICENSE), and the release's included
third-party notices.
