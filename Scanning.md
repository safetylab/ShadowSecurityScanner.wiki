# Scanning

You start a scan with **Scans → New Scan**, from the command palette (`Ctrl+K` / `⌘K` → *New scan*), or by selecting hosts on the [Targets](Targets) page and clicking **Scan**. The wizard has six steps: **Targets, Template, Plugins, Settings, Credentials, Review**.

## Targets

Give the scan a name (otherwise it is called *Untitled scan*) and tick at least one host, network or target group. Targets cannot be typed into the wizard; [add them on the Targets page](Targets#adding-targets) first.

## Templates

A template sets the plugins, the ports and the pace. Picking one fills in the next two steps, and you can still change them. Each template's card says how many plugins it runs and names the first three; the **Plugins** step lists them all.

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

A template whose plugins leave out the port scan, as the **Only …** ones do, still gets one, over its checks' own ports (or the **Port range** it sets): it reads each port's banner, so every web port shows its answer under **Ports & Services** in any template.

You can add your own templates under **Scans → Templates → New Template** (a name, a description, its plugins and its scan settings), or save a finished scan's set-up with **Save as template**. Settings → **Scan Engine** shows each template's limits: tasks per host, task timeout and ports.

## Plugins

These are the check modules the scan runs. Use the search box, or **Select all** / **Deselect all**. Each plugin lists the ports it looks at. The **Plugins** page in the sidebar lists every module, including the packs you added yourself, and lets you switch one off. A plugin switched off there does not run, even when a template brings it, and the scan's log says so.

## Settings

| Option | Meaning |
|---|---|
| **Port range** | The first and last port to sweep (1–65535). Leave it empty to use each plugin's default ports plus a standard set of well-known ports. With a range set, the port scan sweeps only the ports in it. |
| **Ping hosts first** | Skip the addresses of networks and ranges that do not answer (see [below](#ping-hosts-first)). Hosts you added one by one are always scanned. Turn it off to scan every address of a network too. With it off, the scan sends no ICMP echo request for the [OS hint](Targets#the-tcpip-stack) either. |
| **Identify services** | Fingerprint what answers on each port, so checks follow the service rather than the port number. A web server on `:20080` is still examined as a web server. |
| **Grab banners** | Record what each service says when it answers. |
| **Passive scan** | Observe only, with no injection, traversal or login attempts. Intrusive checks are skipped, and so is the [OS hint](Targets#the-tcpip-stack)'s ICMP echo request. |
| **HTTP proxy** | `host:port` of a proxy for the web checks, optional. An `http://`, `https://` or `socks5://` URL works too, with a login if the proxy needs one. A proxy the web checks cannot use is refused when you start the scan. |

### Ping hosts first

The probe needs no admin rights and does not use ICMP. It tries each host with:

- TCP connections to a set of common ports, Windows' RPC and WinRM among them, to up to 56 more ports the scan's plugins look at (data stores', a domain controller's, printers' and file servers' among the first), and to every port of the **Port range** when the range spans 32 ports or fewer;
- a read-only request to each UDP service the scan checks: DNS, NTP and SNMP (with `public` and the scan's own communities, and SNMPv3's discovery request, which carries no user name, for an agent that answers SNMPv3 alone).

A connection that is accepted or refused, or any UDP reply, counts as an answer. A host that answers is scanned at once, while the others are still being asked.

A host on your local network that answers none of them is scanned all the same if it answered your computer's ARP request, which a firewall does not stop. The log then says `ping: 10.0.0.7 answered no probe but is on this network (it answered ARP: a firewall drops the probes), scanned`. A host behind a router cannot be seen that way.

An address that answers nothing is skipped only if it came with a network or a range: it gets no tasks, the scan's **Live logs** say `ping: 10.0.0.7 did not respond, skipped`, and it is marked **offline** on the Targets page. The scan's page lists these addresses under **Skipped hosts**, and **Scan them anyway** opens the new-scan wizard on them with **Ping hosts first** off.

When the network beyond your computer drops the probes, as a router or provider out of room for new connections does, they are sent again once it carries connections again. A host that still could not be asked is scanned, whatever it came with, and the log says `ping: 203.0.113.7 could not be asked: the network beyond this machine dropped its connections each time (a router or provider out of room for new ones), scanned anyway`.

A host you added by itself is scanned even when it answers nothing: the log says `ping: 10.0.0.8 did not respond; scanned anyway: it was added as a host, not with a network`. Once its port scan has found no open port, the checks that need one are skipped, and the log says so, so such a host costs little time.

When every host has been asked, the log sums up, for example `ping pre-flight: 12/254 hosts responded`, with `, 2 of them only to ARP` and `, 1 scanned anyway (added as hosts)` added when they apply.

On macOS, Local Network privacy can keep the app off your LAN (see [Installation](Installation#macos)). When the Mac itself refuses most of the hosts on private addresses, the scan's log says so and names where to allow the app: **System Settings → Privacy & Security → Local Network**. Allow it there, then scan again.

## Credentials

Everything here is optional. Without credentials, the scan is unauthenticated.

- **Application logins**: username and password, optionally limited to a scope (a URL prefix, a host or a realm).
- **SSH logins**: used by **Patch Audit** and the SSH checks. Authentication is by password or keyboard-interactive; key files are not supported. The server's host key must sign the exchange before the password is sent, and the scanner runs two read-only commands. The first reads the release, the running kernel and the installed packages. It then compares them with the distribution's advisories (Debian, Ubuntu, Red Hat and its rebuilds) or, for Windows over OpenSSH, with Microsoft's updates. On Debian it also reports fixes that came in a point release rather than an advisory (**Missing stable update** *package version*), and installed packages whose security support has ended in that release (**No security support for** *package*). The second reads what the host runs beside its distribution's packages: packages from a vendor's own repository, the images of Docker and Podman containers, and known applications under `/opt`, `/var/www` and the like. Each is listed as **Installed software:** *product release*, and matched against the CVE data as a banner's release is. Nothing installed is run, and no container's environment or arguments are read.
- **Database logins**.
- **SNMP communities**.

Secrets are stored encrypted with the scan, shown redacted afterwards, and scrubbed out of every finding, log line and report.

## Review and start

The last step summarises the scan, including its mode: **Passive** (observe only) or **Active** (probes and login attempts), and about how many tasks it runs (**Tasks (hosts × plugins)**). A very large scan gets a warning that it can run for hours. Click **Start Scan**.

## Watching a scan

**Scans** has three tabs: **Active**, **History** and **Templates**. A scan's own page shows:

- **Status and progress.** Pause, Resume and Cancel are here; a cancelled scan cannot be restarted.
- **Host filter**, with each host's risk score.
- **Ports & Services**: each open port with its banner, what was identified, and the findings on it. A web port's banner ends with the title of its page, so an application no check knows is still told by its own words. A port is named by what answered on it: *http* or *https* for a web server, by the scheme it answered over, and *ssh*, *ftp*, *smtp*, *pop3*, *imap*, *vnc*, *telnet* or *mongodb* by its banner. A check that identified the service names the port too, as nmap's version scan does: *mqtt* for a broker that answered inside TLS, *ipp* for a printer's CUPS on 631. A port whose answer does not name its protocol keeps the name its number usually carries, which is a guess: when the port gave no answer, answered in no protocol the port scan knows, or with a TLS handshake alone, the name is in italics and ends in a question mark, such as *cbt?* or *xmpp-server?*, and its tooltip says why. A name a check proved by speaking to the service stands in its place. The question mark follows the name wherever it shows: in the port's finding (*Open port 7777/tcp (cbt?)*), the **Live logs**, the **Vulnerabilities** page and its CSV, [reports](Reports#what-a-report-covers) and [Targets](Targets#a-hosts-open-ports). A web port shows what it answered to `GET /`, plain or over TLS: the scheme, the status and its reason, such as *https 200 OK* or *http 403 Forbidden*, green for 2xx, blue for a redirect (where it leads is in the tooltip), amber for 4xx and red for 5xx. When the port scan got no answer, as when a scan of many hosts lost its request, the port shows the answer the web checks got after it. A web port (*www-http*, *http*, *https* and the like) that answered neither shows a grey *http · no answer* (*https · no answer* for an HTTPS port), as port 80 of a load balancer that closes the connection without a word does. A port whose TLS server requires a client certificate, which the scanner does not have, shows a grey *https · client certificate required* instead (*tls · client certificate required* on a port that is not a web port), and its banner ends with the same words. The request names the host as a browser does, by its host name when the target has one; over TLS it waits up to 5 seconds for the page and, when nothing answers the name, asks the address instead. A host known only by its address is asked by the address, which a server with several sites on one address may answer differently than it does a browser. A UDP port the scan probes, each in the protocol registered or documented for its number (DNS, NTP, SNMP, NetBIOS, IKE, TFTP, SIP, RADIUS, OpenVPN, QUIC and many more), shows that its probe was answered; an NTP server's shows its protocol version and whether it keeps time, such as *NTP v4 server, stratum 2* or *NTP v4 server, not synchronized*. With several hosts, each host's ports sit under its name: a click on the row hides or shows them, and the copy icon beside the name copies the host as it was added, its name or address (**Copied**).
- **Attack surface**: hosts ranked by a 0–100 risk score, with KEV and exploit markers and the peak EPSS.
- **Tasks**: every plugin-and-host task with its status; hover over a failed one to see the error.
- **Changes**, after the scan has finished: what is **New**, **Regressed** or **Resolved** compared with before (see [Understanding findings](Understanding-Findings#what-changed)). A cancelled or failed scan shows no **Resolved**: a finding it never reached would look fixed.
- **Live logs**: the last 1,000 lines, kept for finished scans too.

A finished scan's page also has **Scan again** (the wizard with the targets the scan was started on, its template, plugins and settings; hosts deleted since, and plugins switched off or removed since, are left out, and the wizard says so), **Save as template** and **Report**, which opens [Reports](Reports) for that scan.

The **History** page in the sidebar groups past scans by year, month and day. Find one by name, or filter by **Status**.

If you close the app during a scan, the scan is paused and can be resumed on the next start.

## Schedules

**Schedules → New schedule** runs a scan on a cadence. You choose:

- **Frequency**: Once, Hourly, Daily, Weekly or Monthly, with the hour, minute, weekday or day of month.
- **Scan profile (template)**, or all enabled plugins.
- The hosts, groups and networks to scan. A group is not required: you can pick hosts one by one.
- **Notify webhook (optional)**: a JSON summary is POSTed when a run completes. Slack, Discord and Telegram URLs receive a message in their own format (a Telegram URL names its chat: `…/sendMessage?chat_id=…`).
- **Auto-generate report (optional)**: saved to the report history.

The webhook is checked when you save the schedule: a URL the scanner could not post to (not `http` or `https`, or a Telegram URL without its `chat_id`) is refused then, not when the schedule runs. Once saved, it is shown with everything after its host hidden, as in `https://hooks.slack.com/••••••`. Leave it so to keep it, or enter the whole new URL to change it.

Schedules run only while the app is running. A run that is still going when the next one is due is skipped. **Run now** starts one at once. A schedule switched off shows **Paused** where its next run would be, and a one-off schedule that has run shows **Ran once**.

Deleting a host, group or network takes it out of every schedule that scans it; the confirmation for deleting a group or network names those schedules. A run that starts no scan, for example because the schedule's template has been deleted, shows **did not start** under **Last run**, with the reason.

## Pace and limits

- A host is never given more parallel tasks than its template allows, even across several scans. The checks of UDP services are not counted: each sends a few datagrams and then only waits for the answers.
- Through your router, the app keeps at most 128 connections in flight, for all its scans together, and its port scans sweep one host at a time: a home router or a provider's NAT drops a share of a bigger burst, and open ports go missing. A scan of many hosts that answer nothing on their closed ports is much slower for it. Hosts on your own network are not held to this.
- Connections that leave through a VPN's tunnel, a point-to-point interface, have a limit of their own: it starts at 256 and doubles each second while the network answers, up to 4096. A VPN whose adapter the system does not mark as point-to-point is held to 128 like the router.
- When the network drops every new connection for a while, the scan's connections wait until it carries them again, the limit halves and grows back step by step, and what went unanswered meanwhile is asked again. The checks that connect on their own, such as the TLS, SMB and SSH checks, wait and ask again too.
- A host on your own network whose firewall drops what it does not serve, as Windows' does, makes every closed port wait out its timeout. Such a host is swept up to 512 ports at a time while the scan has room for it. If the host turns out not to bear that, or drops off the network for a moment, the ports asked meanwhile are asked again, more slowly.
- The web-application sweep slows down, and eventually gives up on a host, when the host stops answering. It reports how many paths it left unchecked, so missing coverage is visible.
- A host's HTTP checks and its web-application sweep take turns, in any scan: at once, on a slow web server, they slowed each other past their time. The sweep gets more time for every web port it covers, and the HTTP checks for every two, up to 30 minutes, so a host with several web ports, or slow ones, is examined to the end. The host's other checks run meanwhile.
- The port scan dials up to 128 of a host's ports at once, and a router or firewall on the way may drop part of that burst. So the ports most hosts serve on (80, 443, 22, 3389, 8080, 8443 and the like) and the ports the host had open in earlier scans are dialled first, a few at a time, before the burst, and once more after it when they were not found. Their banners, and a web port's answer, are read before the burst too, and a port among them that answers with nothing is asked once more after a pause. The **Live logs** name any port that only this second look found, as in `port scan 10.0.0.5: 443/tcp answered only a second, slower look`, and any port that only the second ask got an answer from: `port scan 10.0.0.5: 443/tcp answered only a second, slower banner grab`.
- Targets on one address, such as host names behind one load balancer, share one port scan of it in a scan: all of them get the same open ports, and each one's banners and web answers are still asked by its own name.
- A port scan that cannot cover its whole range in its time, as when many hosts are scanned at once across ports 1–65535, stops early enough to read the banners of the ports it found. Its task is marked incomplete, as is one whose ports the network kept dropping, and the ports it could not settle keep what earlier scans found.
- A host that stops answering during its port scan, as a machine switched off or a container stopped mid-scan, ends that scan once the ports found open on it stop accepting connections, asked again over about 15 seconds so that a link that dropped for a moment is not taken for the host gone. Its task is marked incomplete, and the ports the scan did not reach keep what earlier scans found.
- A host whose firewall limits new connections a second, as a router's flood guard does, refuses part of the sweep and drops the rest. When a host refused some connections and left well-known ports silent, a sample of those ports is asked again after a pause, and if one answers, the silent ports are asked again at the pace the host keeps up with.
- A task that fails because of a transient network error is retried once.
