# ShadowSecurityScanner

ShadowSecurityScanner is a free network vulnerability scanner for Windows, macOS and Linux. It finds the services running on your hosts, names their products and versions, matches them against known CVEs, runs active web checks, and ranks the results by how likely they are to be exploited (CISA KEV, FIRST EPSS) rather than by CVSS alone. Everything runs and is stored on your own machine.

This wiki is the **user guide for the desktop app** and its [console version](Console-Version).

## Start here

- **[Installation](Installation)**: download, first launch and system requirements
- **[Quick start](Quick-Start)**: from installing the app to your first findings in five minutes

## Using the scanner

- **[Targets](Targets)**: hosts, networks, groups and CSV import, and a host's ports and operating system
- **[Scanning](Scanning)**: templates, options, credentials, schedules and watching a scan
- **[Understanding findings](Understanding-Findings)**: verified versus inferred findings, vulnerable dependencies, KEV, EPSS, SSVC and triage
- **[Reports](Reports)**: formats and options
- **[Console version](Console-Version)**: `sss`, the same scanner in a terminal, a script or a CI job

## Keeping it current and extending it

- **[Updates](Updates)**: app releases, the check and vulnerability data feed, and offline use
- **[Custom checks](Custom-Checks)**: your own check packs
- **[Data and settings](Data-and-Settings)**: where data lives, retention, backup, reset, preferences and shortcuts
- **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)**

## Use it responsibly

Scan only systems you own or are explicitly authorized to test. Detection is read-only and non-destructive, denial-of-service tests are excluded, and a [passive scan](Scanning#settings) skips active probing altogether. Any scan is still network traffic, and the owner of the target should have agreed to it.

## Links

- Website: <https://shadowsecurityscanner.com/>
- Downloads: [Releases](https://github.com/safetylab/ShadowSecurityScanner/releases/latest)
- Questions and ideas: [Discussions](https://github.com/safetylab/ShadowSecurityScanner/discussions)
- Bugs: [Issues](https://github.com/safetylab/ShadowSecurityScanner/issues)
