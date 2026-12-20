# Reports

**Reports** turns findings into a document you can share or feed into other tools.

## Formats

| Format | Best for |
|---|---|
| **PDF** | Print-ready documents for management and auditors |
| **HTML** | An interactive report in any browser |
| **Markdown** | Readable as text, easy to paste into tickets and wikis, and machine-parseable |
| **XML** | Machine-readable, in the classic Shadow Security Scanner XML layout |
| **CSV** | Raw data for spreadsheets and scripts |
| **SARIF** | CI pipelines and GitHub code scanning (SARIF 2.1.0) |

The default format is PDF. You can change it in **Settings → Preferences → Default report format**.

## Options

- **Scope**: **All findings**, or the findings of one scan. With a scan chosen, a preview shows how many findings it produced, by severity. **Report** on a finished scan's page opens Reports with that scan chosen.
- **Title**: *Security Report* by default, or "*\<scan name\>* — Report" when you choose a scan.
- **Sections** (PDF, HTML, Markdown and XML):
  - **Executive summary**: an overview with severity cards.
  - **Findings by host**: a per-host breakdown. Hosts checked with an SSH login (see [Scanning](Scanning#credentials)) also get a **Patch status**: the missing security updates by severity, how many are on CISA KEV, and the command that installs them.
  - **Detailed findings**: the full findings table, the most severe first. Within a severity, what attackers already use comes first: CVEs used in ransomware campaigns, then the rest of CISA KEV, then those with a public exploit. A finding that a host has on several ports is one row with all of them. In PDF and HTML the table is followed by **Finding details** for every finding above informational: its description, remediation, evidence, MITRE ATT&CK techniques and references. When there are more than 500 of them, a PDF details the 500 most severe and says so; the rest stay in its table. In Markdown each finding carries the same. What is only noted (open ports, the names of services and technologies, key fingerprints) is listed apart, after the findings, as **Ports and services**: an inventory with a row for each port.

## What a report covers

A report covers the **open** and **confirmed** findings in its scope. Findings marked false positive, risk accepted or fixed are left out, and every format but CSV says how many, for example: *Covers open and confirmed findings. 3 findings in other states are not included: 1 false positive, 1 risk accepted, 1 fixed.* A version-based finding that a probe has already confirmed under a separate finding is left out too, so nothing is counted twice. CSV, XML, SARIF and the counts in every format go by finding, so a finding on three ports is three of them there and one row in the tables of PDF, HTML and Markdown.

A service named only by what its port's number usually carries, because the port's answer did not give its name (no answer, an answer in no protocol the scan knows, or a TLS handshake alone), ends in a question mark, as in *cbt?*. SARIF and XML keep the name as it is and mark it instead: `service_guessed` in SARIF, `serviceGuessed` in XML.

Every format but CSV also says when the report was made and how current its data is. PDF and HTML print it under the title, for example *Generated 2026-12-02T10:30:00Z · scan started 2026-11-01T10:00:00Z, finished 2026-11-01T10:42:00Z · EPSS data of 2026-12-01* (times in UTC). Markdown and XML record the same dates as metadata, and SARIF its generation and EPSS dates. A CSV is rows only, so it gives each finding's **First seen** and **Last seen** in two columns instead. A CSV cell that starts with `=`, `+`, `-` or `@` gets a leading `'`, so a spreadsheet shows it as text rather than running it as a formula.

In SARIF, a rule is one kind of finding at one severity: its id is the kind (a catalog check, a CVE, or a check such as `http:sqli`) followed by the severity, as in `http:sqli/high`, so the severity code scanning shows for a rule is true of each of its results. A result's location is the address and port it was found on, written as a URI such as `tcp://10.0.0.5:80`, with the host's name given as a logical location. The rule ids took this form in 1.9.2: the first upload from 1.9.2 or later closes the alerts under the old ids in GitHub code scanning and opens them again under the new ones, once.

## Saving

- **Generate & save to disk** writes the file to your **Downloads** folder and shows its path. An existing file is never overwritten.
- A report's file is named after its title and the day it was made, for example *Weekly DMZ 2026-12-02.pdf*; a report without a title gets the format's default one.
- **Save to history** keeps the report inside the app, in the **History** list on the same page. From there you can download it again or delete it, and **Clear all** empties the list. Deleting a report from the history does not touch files already saved to disk.

By default, saved reports are kept forever. You can change that under **Settings → Data → Keep saved reports** (see [Data and settings](Data-and-Settings#retention)).

## Scheduled reports

A [schedule](Scanning#schedules) can generate a report automatically every time its scan completes. These reports go to the history and are marked *scheduled*.
