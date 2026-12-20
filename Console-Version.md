# Console version

`sss` is the desktop app's scanner without its window: the same scan templates, checks, CVE data and reports, run from a terminal, a script or a CI job. With `sss serve` it also shows the app's interface [in your browser](#the-interface-in-a-browser). It needs no WebView2, GTK or WebKit, and no administrator or root rights.

## Download

It comes in every release beside the desktop builds, from the same [latest release](https://github.com/safetylab/ShadowSecurityScanner/releases/latest):

| Platform | File |
|---|---|
| Windows x64 | `sss-windows-amd64.exe` |
| Windows ARM64 | `sss-windows-arm64.exe` |
| macOS, Apple Silicon | `sss-macos-arm64` |
| Linux x64 | `sss-linux-amd64` |
| Linux ARM64 | `sss-linux-arm64` |

It is one file with nothing to install. On macOS and Linux, make it executable first:

```bash
chmod +x sss-linux-amd64
./sss-linux-amd64 version
```

The macOS build is signed with an Apple Developer ID and notarized by Apple. The Windows builds are not code-signed, as the desktop app is not (see [Installation](Installation#windows)).

## Commands

| Command | What it does |
|---|---|
| `sss scan [options] <target>...` | Scans the targets and prints what was found. |
| `sss scans [options]` | Lists the scans it keeps, the newest first, with the IDs `sss report` takes. |
| `sss report [options] [scan]` | Prints, or writes, a report of an earlier scan: its ID, or `last` (the default) for the newest. |
| `sss findings [options] [target]...` | Lists what still stands of everything its scans found, each finding once. |
| `sss templates` | Lists the scan templates and the short names `-t` takes. |
| `sss update` | Downloads the newest checks and CVE data from the feed the desktop app updates from, each pack's signature checked (see [Updates](Updates)). |
| `sss serve [options]` | Runs the app's interface for a browser, until you stop it. |
| `sss version` | Tells the release of `sss`, and of the CVE data its scans use. |

`sss <command> -h` lists a command's options. Options may stand before or after the targets.

## Scanning

```bash
sss scan 192.168.1.0/24
sss scan -t quick -p 1-1024 10.0.0.1-10.0.0.50
sss scan -i hosts.txt --fail-on high -o report.pdf
```

A target is written as on the [Targets](Targets) page: an address, a host name, a network (`192.168.1.0/24`) or a range (`10.0.0.1-10.0.0.50`). A target written wrong, or a wrong option, is reported before anything is scanned.

| Option | What it does |
|---|---|
| `-t`, `--template NAME` | The scan template: `quick` (**Quick Scan**), `full` (**Full Scan**, the default), `complete` (**Complete Scan**), `stealth` (**Stealth Recon**), `http`, `database`, `ftp`, `netbios` (the **Only …** templates), `compliance` (**Compliance Scan**), `patch` (**Patch Audit**), or a template's name or ID, your own templates' too. See [Scanning](Scanning#templates). |
| `-p`, `--ports RANGE` | The ports the port scan sweeps, such as `1-1024`, or one port. |
| `--no-ping` | Scans the hosts that do not answer a ping too. |
| `-i`, `--input FILE` | Reads targets from a file, one or more a line; `-` reads them from standard input. |
| `-f`, `--format FORMAT` | What is printed: `table` (the default), `json`, `csv`, `md`, `html`, `xml`, `sarif`, `remediation` (a web page of what to fix first), or `pdf` when the output goes to a file or a pipe. |
| `-o`, `--output FILE` | Also writes a report, in the format its ending names: `.pdf`, `.html`, `.csv`, `.md`, `.xml`, `.sarif`, `.json`. |
| `--min-severity LEVEL` | The least severe finding the table lists: `critical`, `high`, `medium`, `low` (the default) or `info`. |
| `--fail-on LEVEL` | Ends with exit code 1 when a finding is this severe or more. |
| `--name NAME` | The scan's name (by default `sss` and the time). |
| `-q`, `--quiet` | No progress on standard error. |
| `--db PATH` | The database to keep scans in (see [below](#where-scans-are-kept)). |
| `-v`, `--verbose` | The scanner's log on standard error. |

`Ctrl+C` stops the scan and prints what it found by then; a second `Ctrl+C` quits at once.

The table shows the scan, each open port with what answers on it, and the findings from `--min-severity` up, the most severe first; within a severity, those attackers already use come first and are marked `[exploited]`. A finding that a host has on several ports is one line with all of them. `json` gives the scan, its targets, ports and findings as the app's API shows them, with logins and passwords hidden. The other formats are the app's [reports](Reports).

`sss report` takes `-f`, `-o`, `--min-severity`, `--fail-on` and `--db` as `sss scan` does.

## Looking back

`sss scans` lists the last 20 scans (`-n 0` lists all of them). `sss findings` looks across them all: each finding once, as the last scan that met it left it.

```bash
sss findings --kev
sss findings --cve CVE-2024-6387
sss findings --product nginx --min-severity medium 10.0.0.0/24
```

| Option | What it does |
|---|---|
| `--min-severity LEVEL` | The least severe finding listed (`low` by default). |
| `--cve CVE` | The findings of one CVE. |
| `--product NAME` | The findings about a product, such as `nginx` or `"Apache Tomcat"`. |
| `--kev` | Those with a CVE on CISA's Known Exploited Vulnerabilities list. |
| `--verified` | Those a check confirmed, not inferred from a release (see [Understanding findings](Understanding-Findings#verified-or-inferred)). |
| `--status STATUS` | `live` (open and confirmed, the default), `all`, or any of `open`, `confirmed`, `false_positive`, `risk_accepted` and `fixed`, separated by commas. |
| `-f`, `--format FORMAT` | `table` (the default), `json` or `csv`. |
| `--fail-on LEVEL` | Ends with exit code 1 when a finding listed is this severe or more. |

Targets narrow the list to those hosts, networks or ranges.

## The interface in a browser

`sss serve` runs the scanner with the desktop app's own interface, on a computer without a desktop or where you would rather use a browser:

```bash
sss serve
```

It prints a link to open in a browser on the same machine. The link lets in the first browser that opens it; stop `sss serve` and start it again for another one. `Ctrl+C` stops it.

- It listens on this machine alone, at `127.0.0.1:8088`; `--addr HOST:PORT` names another address. `sss serve -h` tells how to let other machines in, with a token or accounts, and a certificate for HTTPS.
- While it runs, [schedules](Scanning#schedules) run, and the checks and CVE data are updated every day, as in the app.
- The other `sss` commands cannot use its database meanwhile.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Done. |
| `1` | A finding at or above `--fail-on` stands: one not marked **Fixed**, **Risk accepted** or **False positive**. |
| `2` | An error: a wrong option or target, a database in use, a failed scan. |
| `130` | Interrupted; what was found by then was printed. |

In a CI job, `--fail-on high` fails the step when the scan finds anything **High** or **Critical**.

## Where scans are kept

`sss` keeps its scans in a database of its own: `sss.db` in the `console` subfolder of the desktop app's [data folder](Data-and-Settings#where-your-data-lives), with the checks `sss update` downloads beside it. The two programs keep their scans apart and can run at the same time.

- `--db PATH` names another database, as for a job that keeps its own.
- `--db gui` uses the desktop app's database, so that its scans show in the app. Close the app first: one program at a time can have a database open, and `sss` says so when another has it.

Except in `sss serve`, `sss` runs no schedules and downloads no new data on its own: `sss update` does. When the CVE data it uses is old, a scan says so.
