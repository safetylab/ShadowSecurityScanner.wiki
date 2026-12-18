# Installation

ShadowSecurityScanner is a single desktop application. There is no installer and no account, and it needs no administrator or root rights. It scans with ordinary TCP connections and UDP requests, and host discovery does not use ICMP. The one ICMP echo request a scan may send each host for its [OS hint](Targets#the-tcpip-stack) uses the system's unprivileged ping.

## Download

Get the build for your platform from the [latest release](https://github.com/safetylab/ShadowSecurityScanner/releases/latest):

| Platform | File |
|---|---|
| Windows x64 | `ShadowSecurityScanner-windows-amd64.exe` |
| Windows ARM64 | `ShadowSecurityScanner-windows-arm64.exe` |
| macOS, Apple Silicon | `ShadowSecurityScanner-macos-arm64.dmg` |
| Linux x64 | `ShadowSecurityScanner-linux-amd64` |
| Linux ARM64 | `ShadowSecurityScanner-linux-arm64` |

Download only from the Releases page of this repository. The same release holds the [console version](Console-Version), `sss`, for scans from a terminal, a script or a CI job.

## System requirements

| | Requirement |
|---|---|
| Windows | Windows 10 or 11 with the Microsoft Edge **WebView2 Runtime**. Windows 11 and up-to-date Windows 10 already have it; otherwise install it from Microsoft. |
| macOS | macOS 13.3 Ventura or later on Apple Silicon (M1 or newer). There is no Intel build. |
| Linux | GTK 4, WebKitGTK 6.0 and libsoup 3. Builds are made on Ubuntu 24.04, so use a distribution at least that recent. |

## Windows

1. Download the `.exe` and run it.
2. The executable is not code-signed, so Windows SmartScreen may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. If the window stays blank, install the WebView2 Runtime and start the app again.

## macOS

1. Open the `.dmg` and drag **ShadowSecurityScanner** to **Applications**.
2. Start it from Applications. The app is signed with an Apple Developer ID and notarized by Apple, so it opens like any other app.
3. On macOS 15 and later, macOS may ask whether the app may find and connect to devices on your local network. Choose **Allow**: without it, scans of hosts on your LAN fail. If you declined, turn it on under **System Settings → Privacy & Security → Local Network**.

## Linux

```bash
# Ubuntu 24.04 or newer, Debian-based distributions
sudo apt install libgtk-4-1 libwebkitgtk-6.0-4 libsoup-3.0-0

chmod +x ShadowSecurityScanner-linux-amd64
./ShadowSecurityScanner-linux-amd64
```

On other distributions, install the GTK 4, WebKitGTK 6.0 and libsoup 3 runtime packages.

## How it runs

The app starts its scanning engine inside itself and shows the interface in its own window. The interface and its API listen only on `127.0.0.1`, on a random port, so nothing is reachable from other machines on your network. On your own machine, only the app's window can use the API: the app lets it in with a one-time link at each start, and refuses everything else. The same address opened in a browser, or reached by another program or user account, gets none of your data. One copy runs per user at a time.

## Upgrading

Download the newer release and replace the old file or app. Your targets, scans, findings and settings are kept, because they live in your user profile folder and not next to the program (see [Data and settings](Data-and-Settings#where-your-data-lives)). The app tells you when a new version is out (see [Updates](Updates)).

## Uninstalling

Delete the executable or the app. To remove your data as well, delete the [data folder](Data-and-Settings#where-your-data-lives).

Next: [Quick start](Quick-Start).
