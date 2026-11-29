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

- **Scope**: **All findings**, or the findings of one scan. A preview shows how many findings are in scope, by severity. **Report** on a finished scan's page opens Reports with that scan chosen.
- **Title**: *Security Report* by default, or "*\<scan name\>* — Report" when you choose a scan.
- **Sections** (PDF, HTML, Markdown and XML):
  - **Executive summary**: an overview with severity cards.
  - **Findings by host**: a per-host breakdown. Hosts checked with an SSH login (see [Scanning](Scanning#credentials)) also get a **Patch status**: the missing security updates by severity, how many are on CISA KEV, and the command that installs them.
  - **Detailed findings**: the full findings table. In PDF and HTML it is followed by **Finding details** for every finding above informational: its description, remediation, evidence, MITRE ATT&CK techniques and references. In Markdown each finding carries the same.

Reports list every finding in scope together with its triage status: open, confirmed, false positive, risk accepted or fixed. A version-based finding that a probe has already confirmed under a separate finding is left out, so nothing is counted twice.

## Saving

- **Generate & save to disk** writes the file to your **Downloads** folder and shows its path. An existing file is never overwritten.
- **Save to history** keeps the report inside the app, in the **History** list on the same page. From there you can download it again or delete it, and **Clear all** empties the list. Deleting a report from the history does not touch files already saved to disk.

By default, saved reports are kept forever. You can change that under **Settings → Data → Keep saved reports** (see [Data and settings](Data-and-Settings#retention)).

## Scheduled reports

A [schedule](Scanning#schedules) can generate a report automatically every time its scan completes. These reports go to the history and are marked *scheduled*.
