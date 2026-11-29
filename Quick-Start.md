# Quick start

From a fresh install to your first findings. Before you start, make sure you are authorized to scan the target.

## 1. Add a target

1. Open **Targets** and click **Add Targets**.
2. Enter a host or a network, for example `192.168.1.10`, `server.example.com` or `192.168.1.0/24`. You can put several entries on separate lines or separate them with commas.
3. Confirm. A network is added as one entry, as its own group. The hosts that answer show up inside it after a scan.

More in [Targets](Targets).

## 2. Start a scan

1. Open **Scans** and click **New Scan**. Alternatively, select hosts on the Targets page and click **Scan**.
2. Go through the wizard:
   - **Targets**: tick the host, network or group.
   - **Template**: **Complete Scan** is the recommended default. **Quick Scan** is faster when you only want an overview.
   - **Plugins**, **Settings** and **Credentials**: the template fills these in, and the defaults are fine for a first scan.
   - **Review**: check the summary.
3. Click **Start Scan**.

More in [Scanning](Scanning).

## 3. Watch it run

The scan page shows the progress, the open **Ports & Services**, an **Attack surface** ranking of hosts by risk, the individual **Tasks**, and a **live log**. You can **Pause**, **Resume** or **Cancel** a scan. When it finishes, a notification sums up what it found.

## 4. Review the findings

1. Click **View findings** to open **Vulnerabilities**, filtered to this scan.
2. Turn on **Fix first** to put known-exploited (KEV) and high-EPSS findings on top.
3. Click a finding to see its evidence, the affected software and the remediation.
4. Set its status (**Confirmed**, **False positive**, **Risk accepted**, **Fixed**) as you triage.

A finding marked **Low confidence** was inferred from a version banner, not observed. Check it before acting; [Understanding findings](Understanding-Findings) explains why.

## 5. Export a report

1. Open **Reports**.
2. Pick a format (PDF, HTML, Markdown, XML, CSV or SARIF), set **Scope** to your scan, and click **Generate & save to disk**.
3. The file goes to your **Downloads** folder.

More in [Reports](Reports).
