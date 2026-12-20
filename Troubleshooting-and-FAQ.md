# Troubleshooting and FAQ

## Troubleshooting

### Windows says "Windows protected your PC"
The executable is not code-signed. Click **More info**, then **Run anyway**. Download only from the official [Releases](https://github.com/safetylab/ShadowSecurityScanner/releases/latest) page.

### The window is blank on Windows
Install the Microsoft Edge **WebView2 Runtime** and start the app again.

### Linux: "error while loading shared libraries"
Install GTK 4, WebKitGTK 6.0 and libsoup 3. On Ubuntu 24.04 or newer:

```bash
sudo apt install libgtk-4-1 libwebkitgtk-6.0-4 libsoup-3.0-0
```

### "Another copy of ShadowSecurityScanner is already running"
Only one copy can use the data folder at a time. Close the other window, or end the leftover process, and start the app again.

### The app does not start
The startup error dialog names the database and the log file. Look at the end of `desktop.log` in the [data folder](Data-and-Settings#where-your-data-lives). `desktop.log.1` is the log of the previous launch.

### A host shows no open ports or no findings
- **Ping hosts first** skips an address of a network or range that answers none of its probes, unless it is on your local network and answered ARP (see [Scanning](Scanning#ping-hosts-first)); a host you added by itself is always scanned. A skipped address gets no tasks, the scan's log says `ping: <address> did not respond, skipped`, and the scan's page lists it under **Skipped hosts**, where **Scan them anyway** scans it with the option off. For a host that exposes a single unusual port, turn the option off in the scan's **Settings** step, or set a **Port range** of at most 32 ports that includes that port.
- A host firewall or network ACL may drop the scanner's connections.
- Without a VPN, a home router or a provider's NAT may drop part of the scanner's connections. The scan keeps to what such a path carries and asks again what it dropped (see [Scanning](Scanning#pace-and-limits)); the log names a host the pre-flight could not ask, and a port scan left incomplete.
- **macOS:** check that the app may use the local network (**System Settings → Privacy & Security → Local Network**). With **Ping hosts first** on, the scan's log says so when the Mac refuses most hosts on private addresses.
- The scan's **Tasks** tab shows which checks ran on the host and why any of them failed.

### A scan of many hosts is slow without a VPN
Through your router, the app keeps at most 128 connections in flight and sweeps one host's ports at a time, because home routers and providers' NAT drop bigger bursts and open ports go missing (see [Scanning](Scanning#pace-and-limits)). Hosts that answer nothing on their closed ports take longest: each such port waits out its timeout.

### I can't add a URL as a target
Targets are hosts, addresses, networks and ranges. Enter the host name, for example `app.example.com` and not `https://app.example.com:8443/login`. Service identification finds web servers on any port, provided the port is in the scan's range or in the default set.

### A finding looks wrong because the server is patched
Version-based findings (**Low confidence**, titled *Potentially vulnerable: …*) come from version banners, which distributions keep when they backport fixes. Verify the finding, then mark it **False positive**, or run **Patch Audit** with an SSH login for an answer based on installed packages. See [Understanding findings](Understanding-Findings#verified-or-inferred).

### "Service stopped answering during the scan"
The service on that port answered the scan's first requests and then stopped: it crashed or hung, began refusing the scanner (a rate limit, a ban), or went off the network. Check the service's own log at the times in the finding's evidence, and start it again if it is still down. If the scan's requests brought it down, the evidence lists them for its authors; see [Understanding findings](Understanding-Findings#a-service-that-stopped-answering).

### "Resolved" findings are not actually fixed
**Resolved** in a scan's **Changes** tab means the scan did not see the finding again, for example because the service was down or outside the port range. Confirm before marking it **Fixed**.

### "Import a pack file" says a signed pack is required
Packs from the feed are signature-checked, and a file uploaded by hand carries no signature. Copy the `.json.gz` into the data folder's `catalog` folder and restart the app instead (see [Updates](Updates#offline-and-air-gapped-use)).

### My check pack doesn't show up
Restart the app after adding it. Then check `desktop.log` for the reason any check was refused, and make sure the file is directly inside the `probes` folder or inside your registered folder. See [Custom checks](Custom-Checks#installing-a-pack).

## FAQ

**Is it free?**
Yes. The desktop app is free to use, and its core exploit-prioritisation components are open source under the MIT licence in [this repository](https://github.com/safetylab/ShadowSecurityScanner).

**Does it send my data anywhere?**
No. There is no cloud and no telemetry. Besides your scan targets and the DNS lookups for them, the app contacts only the update feed and GitHub's release API, and you can turn off both. It also contacts anything you configure yourself, such as a schedule's webhook or a check source.

**Can other machines reach it?**
No. The desktop app's interface listens only on `127.0.0.1`, on a random port. On the same machine, only the app's own window can use its API: the same address opened in a browser has its requests refused and gets none of your data (see [Installation](Installation#how-it-runs)).

**Does it need administrator or root rights?**
No. It scans with ordinary TCP connections and UDP requests, and host discovery does not use ICMP. The one ICMP echo request a scan may send each host for its [OS hint](Targets#the-tcpip-stack) uses the system's unprivileged ping; on Linux, where `net.ipv4.ping_group_range` does not allow it, the hint goes without the echo's TTL.

**Is it safe to run against production?**
Detection is read-only and non-destructive, and denial-of-service tests are excluded. **Passive scan** goes further and skips injection, traversal and login attempts. Templates such as **Stealth Recon** keep the pace low. A fragile service can still fall over under a scan's requests, as under any heavy use; the scan then reports it, with what it was sent (see [Understanding findings](Understanding-Findings#a-service-that-stopped-answering)). Scan only with the owner's permission and preferably in an agreed window.

**Is there an Intel Mac build?**
No. The macOS build is for Apple Silicon only.

**Can I run it headless on a server?**
Yes, with the [console version](Console-Version): scans from a terminal, a script or a CI job, and `sss serve` for the app's interface in a browser.

**How do I make a target group? A schedule needs one.**
Use **New group** next to **TARGET GROUPS** on the Targets page, or **New group…** next to the group field in **Add Targets**, **Import CSV** and **Move to group** (see [Targets](Targets#groups)). Versions before 1.8.0 could not make one. A schedule does not need a group: you can pick hosts one by one.

**Can I add my own checks?**
Yes. See [Custom checks](Custom-Checks).

**How does it compare with Nessus or OpenVAS?**
See the [comparison](https://shadowsecurityscanner.com/compare/).

**Where do I report a bug or ask a question?**
Bugs go to [Issues](https://github.com/safetylab/ShadowSecurityScanner/issues), questions and ideas to [Discussions](https://github.com/safetylab/ShadowSecurityScanner/discussions).
