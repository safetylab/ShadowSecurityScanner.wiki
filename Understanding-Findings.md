# Understanding findings

All findings from all scans are on the **Vulnerabilities** page. The **Dashboard** opens with the most exploitable open and confirmed ones (**Fix First**) and the most vulnerable hosts. A scan's page shows that scan's own findings.

## Verified or inferred

Not every finding is equally certain, and the scanner tells you which kind each one is.

| Badge | Meaning |
|---|---|
| **Verified** | A probe observed the vulnerable behaviour. |
| *(no badge)* | Medium confidence. |
| **Low confidence** | Inferred, not confirmed, usually from a version banner. Check it before acting. |

Version-based findings are titled **"Potentially vulnerable: \<product version\> — \<CVE\>"**. They are inferred because Linux distributions often backport a security fix without changing the version a service reports. A banner can therefore name a vulnerable version on a system that is already patched. The scanner reduces this where it can:

- It recognizes backport markers in banners and compares distribution package revisions with Debian, Ubuntu and Red Hat fix data.
- A banner that names its distribution but not the package revision, as nginx's and Apache's do on Debian and Ubuntu (*nginx/1.24.0 (Ubuntu)*), is read against that distribution's data too. A CVE fixed in every build of the version, or that never affected it, is not reported. One fixed in a revision of it stays, since the banner cannot show whether that revision is installed, and the finding names the latest such revision. When every CVE left is fixed only in a later release of the package, the finding says the backport caveat does not apply, and it is not lowered.
- A web server's CVEs in code the port does not run are not reported: those in its TLS on a port that speaks plain HTTP and offers no upgrade to TLS, and those in its HTTP/2 or HTTP/3 code on a port that does not offer them. To find out, the scanner tries an HTTP/2 connection to such a port and asks it to upgrade to HTTP/2, or offers HTTP/2 in its TLS handshake, and asks the same UDP port for HTTP/3; where it cannot tell, the CVEs stay. The finding, or the server's identification when no CVE is left, names the CVEs left out and why.
- A CVE that affects a product on one operating system only, as some of PHP's do on Windows, is not reported on another. The system is the one the banner names, or the [host's own](Targets#a-hosts-operating-system). Where nothing tells the system the CVE stays, marked as needing it, and does not raise the finding's severity by itself.
- A wiki's CVEs in extensions it does not run are not reported: MediaWiki lists its extensions to visitors. A wiki that only its users can read lists nothing, and keeps them all.
- A CVE in a module of Apache or nginx says which one, since a server without the module is not affected.
- A version that names only a branch, such as *Apache/2.4*, is not read as the branch's first release. Only the CVEs that every release of the branch has are reported, and the finding says how many others that leaves open.
- A version-based finding is hidden once a probe has **confirmed every one of its CVEs** on the same host and port, so you do not see the same issue twice.
- For a definite answer on a Linux or Windows host, run **Patch Audit** with an SSH login (see [Scanning](Scanning#credentials)). It reads the installed packages instead of guessing from banners.

**Verified only** in the toolbar hides everything that was not observed.

## Vulnerable dependencies

A web server may serve a web application's dependency lock file at its root: `composer.lock` or Composer's `vendor/composer/installed.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Pipfile.lock` or `poetry.lock`. Such a file names every package the application installs and the exact release of each. The **Dependency lock file check** plugin, which **Complete Scan** and **Full Scan** run, asks for these files, reports a served one as exposed, and matches each release against the CVE data. A release with known vulnerabilities gets a finding titled **"Vulnerable dependency: \<package release\> — \<CVE\>"**, or with the number of its known CVEs.

These findings carry no badge: the file names the release exactly, but it is not the running code, and a lock file left behind can lag what is installed. A package the file marks as a development dependency is marked so in the finding, since a production install leaves it out.

## Network devices

Routers, switches, printers, cameras, network storage and VPN gateways are named by model and firmware where they tell them before a login: over SNMP, UPnP, IPP, IKE or on their own web pages. Each model is matched against the known flaws of its firmware that need no account, and those on CISA KEV, such as *Potentially vulnerable: Juniper MX Series 13.3R9.13 — 169 known CVEs*. A device whose maker no longer fixes it and whose flaw is being exploited is reported by its model alone: no release of its firmware is safe, and the advice is to replace it.

## End-of-life software

A release line its vendor no longer supports gets no more security fixes, whatever its CVEs say today. Such a finding is titled **End-of-life software: \<product\> \<release line\>**. When a scan has an [SSH login](Scanning#credentials) for the host, its operating system is checked the same way. A program written in Go also carries the Go release it was built with, and a Prometheus-style metrics endpoint names it: a program built with a Go release past its end of life gets the finding for that release, such as *End-of-life software: Go 1.24*. A program that a Linux distribution built does not, since the distribution supports its own Go package on its own terms.

## A service that stopped answering

A service that answered the scan's first requests and then stopped answering gets a finding titled **Service stopped answering during the scan**, of medium severity. When the checks are done, the scanner asks each such port again, twice, five seconds apart: a connection, and on a web port a request for its home page. A port that still does not answer gets the finding, and so does one that refused connections for a while during the scan and later answered again: it was restarted while it was scanned.

A service that crashed or hung under the scan looks like this, and so does a host that began refusing the scanner (a rate limit, a ban) or went off the network. When ports on three or more hosts stopped answering and none of them answers at the end, your own network is the likelier cause: the scan's log says so, and no finding is made. A [passive scan](Scanning#settings) is not asked again.

The evidence holds what a report to the service's authors needs:

- its last answer, with the time and the check that got it;
- the requests it was sent and never answered, the earliest first, each with the time and the check that sent it;
- how many requests it was sent in the two minutes up to its last answer, and the most in one second;
- when it began refusing connections, and how it answered at the end of the scan.

Look in the service's own log at those times for a crash, an out-of-memory error or a restart. If it fell over on what it was sent, tell its authors the request, the time and its release.

## Risk signals

| Signal | What it tells you |
|---|---|
| **KEV** | The CVE is on CISA's Known Exploited Vulnerabilities list: it is actively exploited in the wild. The finding shows the **CISA KEV fix-by date** (marked *overdue* once it has passed) and when it was **added to CISA KEV**. |
| **Ransomware** | CISA lists the CVE as used in ransomware campaigns. |
| **Exploit** | A public exploit exists (Exploit-DB or Metasploit). |
| **EPSS** | FIRST.org's probability that the CVE is exploited in the next 30 days. Values of 50% and above are highlighted. |
| **CVSS** | The base score, with the vector in the tooltip. |
| **SSVC** | A recommended action, following CISA's SSVC decision model: **Act** (remediate immediately, outside the regular update cycle), **Attend** (sooner than the regular cycle), **Track\*** (within the regular cycle, and watch it closely), **Track** (within the regular cycle). |
| **CWE** | The weakness class, linked to MITRE. |

A finding that is on KEV, marked exploited by ENISA, or has an EPSS of 50% or more is raised to at least **High** severity. An EPSS alone does not raise a CVE that the host's distribution has fixed in a revision of the same version. A version-based finding whose banner shows a distribution backport is lowered, unless the CVE is known to be exploited.

**Fix first** sorts by exploitability: KEV first, then EPSS, then severity.

## The finding panel

Click a finding to open its panel:

- **Overview**: the description; the host, port, service and plugin; confidence; the affected **Software** (product and version); the weakness; the KEV dates; and when the finding was first and last seen.
- **Evidence**: what the scanner captured, with **Copy evidence**.
- **Affected**: the same issue on other systems.
- **Remediation**: how to fix it.
- **Refs**: CVE links to NVD and other references. A reference marked **attack** is a MITRE ATT&CK technique: for a CVE on CISA KEV, the techniques MITRE's Center for Threat-Informed Defense maps it to (how it is exploited, and its impact).
- **Notes**: your own notes on the finding.

## Triage

A finding is **Open** until you set another status:

| Status | Use it when |
|---|---|
| **Confirmed** | You verified that it is real. |
| **False positive** | It does not apply. |
| **Risk accepted** | It is real, but you have decided not to fix it. |
| **Fixed** | It has been remediated. |

You can set the status in the finding's panel or for many findings at once: select rows, or use **Select all N matching** for everything the current filter matches, then choose a status and click **Apply**.

Your status survives rescans. Nothing is ever marked **Fixed** automatically. If a finding you marked Fixed is seen again, it reopens and is flagged as **Came back after a fix**.

## Filtering and grouping

- Search by vulnerability, CVE or host.
- Filter by severity and status.
- Group by **Type**, **Host**, **Severity** or **Status**. The type, which the **Dashboard**'s **Findings by Type** counts too, comes from the finding's title: version-based findings, the missing updates a credentialed check found and a release out of security support are **Vulnerable Version**; open ports, identified services, installed software and the credentialed check's own reports are **Inventory**.
- The **Views** menu saves the current filters under a name.

## What changed

After a scan finishes, its **Changes** tab compares it with the state of its targets before it ran:

- **New**: findings seen for the first time. A banner calls out any new findings that are on KEV or used by ransomware.
- **Regressed**: findings that came back after being marked fixed.
- **Resolved**: open findings this scan did **not** see again. That is not proof of a fix: the service may have been down or out of the scan's scope. Check coverage before marking them Fixed.

## When the vulnerability data updates

New CVE data arrives with the [feed](Updates). The software that earlier scans found is matched against it automatically, so new CVEs appear without a rescan. To run the match yourself, use **Settings → Audit Updates → Re-match inventory**.
