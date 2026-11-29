# Scanning

You start a scan with **Scans → New Scan**, from the command palette (`Ctrl+K` / `⌘K` → *New scan*), or by selecting hosts on the [Targets](Targets) page and clicking **Scan**. The wizard has six steps: **Targets, Template, Plugins, Settings, Credentials, Review**.

## Targets

Give the scan a name (otherwise it is called *Untitled scan*) and tick at least one host, network or target group. Targets cannot be typed into the wizard; [add them on the Targets page](Targets#adding-targets) first.

## Templates

A template sets the plugins, the ports and the pace. Picking one fills in the next two steps, and you can still change them.

| Template | What it does |
|---|---|
| **Complete Scan** | Standard ports and every vulnerability check, including the web-application sweep (DoS tests excluded). **The recommended default.** |
| **Full Scan** | All ports (1–65535) and every check. The slowest and most thorough. |
| **Quick Scan** | Common service ports only: a fast exposure sweep. |
| **Only NetBIOS Scan** | NetBIOS and SMB shares, sessions and related checks (ports 135, 139 and 445). |
| **Only FTP Scan** | FTP service checks (port 21). |
| **Only HTTP Scan** | Web services and the web-application check sweep (ports 80, 443 and 8080). |
| **Only Database Scan** | MySQL, PostgreSQL, MSSQL, Oracle, Sybase and DB2: version disclosure and default credentials. |
| **Compliance Scan** | Controls that map to PCI DSS, CIS and NIST: TLS, web hardening, authentication exposure, and email and DNS policy. |
| **Patch Audit** | Missing security updates read over SSH (see [Credentials](#credentials)). Needs an SSH login; runs no web or other service checks. |
| **Stealth Recon** | Quiet reconnaissance: port discovery and passive-leaning identification (mDNS, SSDP, TLS) at low concurrency, with no active web probing. |

You can add your own templates under **Scans → Templates → New Template** (a name, a description, its plugins and its scan settings), or save a finished scan's set-up with **Save as template**. Settings → **Scan Engine** shows each template's limits: tasks per host, task timeout and ports.

## Plugins

These are the check modules the scan runs. Use the search box, or **Select all** / **Deselect all**. Each plugin lists the ports it looks at. The **Plugins** page in the sidebar lists every module, including the packs you added yourself, and lets you switch one off.

## Settings

| Option | Meaning |
|---|---|
| **Port range** | The first and last port to sweep (1–65535). Leave it empty to use each plugin's default ports plus a standard set of well-known ports. |
| **Ping hosts first** | Skip hosts that do not answer. The probe is a set of TCP connections to common ports, not ICMP, so it needs no admin rights. Turn it off for hosts that firewall everything except one unusual port. |
| **Identify services** | Fingerprint what answers on each port, so checks follow the service rather than the port number. A web server on `:20080` is still examined as a web server. |
| **Grab banners** | Record what each service says when it answers. |
| **Passive scan** | Observe only, with no injection, traversal or login attempts. Intrusive checks are skipped. |
| **HTTP proxy** | `host:port` of a proxy for the web checks, optional. |

## Credentials

Everything here is optional. Without credentials, the scan is unauthenticated.

- **Application logins**: username and password, optionally limited to a scope (a URL prefix, a host or a realm).
- **SSH logins**: used by **Patch Audit** and the SSH checks. Authentication is by password or keyboard-interactive; key files are not supported. The server's host key must sign the exchange before the password is sent, and the scanner runs a single read-only command to read the release, the running kernel and the installed packages. It then compares them with the distribution's advisories (Debian, Ubuntu, Red Hat and its rebuilds) or, for Windows over OpenSSH, with Microsoft's updates. On Debian it also reports fixes that came in a point release rather than an advisory (**Missing stable update** *package version*), and installed packages whose security support has ended in that release (**No security support for** *package*).
- **Database logins**.
- **SNMP communities**.

Secrets are stored encrypted with the scan, shown redacted afterwards, and scrubbed out of every finding, log line and report.

## Review and start

The last step summarises the scan, including its mode: **Passive** (observe only) or **Active** (probes and login attempts), and about how many tasks it runs (**Tasks (hosts × plugins)**). A very large scan gets a warning that it can run for hours. Click **Start Scan**.

## Watching a scan

**Scans** has three tabs: **Active**, **History** and **Templates**. A scan's own page shows:

- **Status and progress.** Pause, Resume and Cancel are here; a cancelled scan cannot be restarted.
- **Host filter**, with each host's risk score.
- **Ports & Services**: each open port with its banner, what was identified, and the findings on it.
- **Attack surface**: hosts ranked by a 0–100 risk score, with KEV and exploit markers and the peak EPSS.
- **Tasks**: every plugin-and-host task with its status; hover over a failed one to see the error.
- **Changes**, after the scan has finished: what is **New**, **Regressed** or **Resolved** compared with before (see [Understanding findings](Understanding-Findings#what-changed)). A cancelled or failed scan shows no **Resolved**: a finding it never reached would look fixed.
- **Live logs**: the last 1,000 lines, kept for finished scans too.

A finished scan's page also has **Scan again** (the wizard with its targets, template, plugins and settings; plugins switched off since are left out), **Save as template** and **Report**, which opens [Reports](Reports) for that scan.

The **History** page in the sidebar groups past scans by year, month and day. Find one by name, or filter by **Status**.

If you close the app during a scan, the scan is paused and can be resumed on the next start.

## Schedules

**Schedules → New schedule** runs a scan on a cadence. You choose:

- **Frequency**: Once, Hourly, Daily, Weekly or Monthly, with the hour, minute, weekday or day of month.
- **Scan profile (template)**, or all enabled plugins.
- The hosts, groups and networks to scan. A group is not required: you can pick hosts one by one.
- **Notify webhook (optional)**: a JSON summary is POSTed when a run completes. Slack and Discord webhook URLs receive a message in their own format.
- **Auto-generate report (optional)**: saved to the report history.

Schedules run only while the app is running. A run that is still going when the next one is due is skipped. **Run now** starts one at once. A schedule switched off shows **Paused** where its next run would be.

## Pace and limits

- A host is never given more parallel tasks than its template allows, even across several scans.
- The web-application sweep slows down, and eventually gives up on a host, when the host stops answering. It reports how many paths it left unchecked, so missing coverage is visible.
- A task that fails because of a transient network error is retried once.
