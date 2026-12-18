# Data and settings

## Where your data lives

Everything the scanner stores sits in one folder in your user profile:

| OS | Data folder |
|---|---|
| Windows | `%AppData%\ShadowSecurityScanner` (for example `C:\Users\you\AppData\Roaming\ShadowSecurityScanner`) |
| macOS | `~/Library/Application Support/ShadowSecurityScanner` |
| Linux | `~/.config/ShadowSecurityScanner` (or `$XDG_CONFIG_HOME/ShadowSecurityScanner`) |

Inside it:

| Item | What it is |
|---|---|
| `shadowsecurityscanner.db` (with `-wal` and `-shm`) | The database: targets, scans, findings, reports and settings |
| `secret.key` | The key that encrypts the credentials stored with scans |
| `catalog/` | The installed catalogue packs (see [Updates](Updates)) |
| `probes/` | Check packs you added (see [Custom checks](Custom-Checks)) |
| `desktop.log`, `desktop.log.1` | The app's log. It rotates at every launch and at 10 MB. |
| `console/` | The [console version](Console-Version)'s own database, key and downloaded data, once you have used it |

Nothing is sent anywhere. Besides your scan targets, the app connects only to the update feed, to GitHub to check for a new release, and to whatever you configure yourself (webhooks, check sources). You can switch off the feed and the release check (see [Updates](Updates)).

## Backup and moving to another machine

1. Quit the app.
2. Copy the whole data folder. Keep `secret.key` together with the database: without it, the credentials stored with scans cannot be read. Everything else still works.
3. On the new machine, put the folder in the same place, then start the app.

## Settings

| Section | What is there |
|---|---|
| **Appearance** | Theme: **Dark**, **Light** or **System** (follows your OS). Saved with the scanner's settings. |
| **Preferences** | **Language** (English or Русский); **Default report format**; **Findings per page** (25, 50 or 100); **Check for new versions**; **Notify me when a scan ends** (a system notification while the window is in the background). |
| **Scan Engine** | The engine's limits and each template's tasks per host, task timeout and ports (read-only). |
| **Check Sources** | Where checks come from, their trust level, and the data folder path (see [Custom checks](Custom-Checks#trust-levels)). |
| **Audit Updates** | The installed packs, the update schedule, **Check now** and **Re-match inventory** (see [Updates](Updates)). |
| **Data** | Storage use, retention and clean-up (below). |
| **About** | The version, the counts of audits, sources and plugins, and links. |

## Retention

Under **Settings → Data**:

- **Keep logs of finished scans**: default 90 days.
- **Keep saved reports**: default Forever.

Each can be set anywhere from 30 days to Forever. Older data is removed daily. **Compact database** gives the space that data took back to the disk. It cannot run while a scan is running (a paused one does not count): until the scan has finished, the button is off, with *A scan is running: compact the database once it has finished.* beside it.

## Clearing data

All of these ask for confirmation and cannot be undone:

| Action | Removes | Keeps |
|---|---|---|
| **Clear history** | Finished scans and the findings they produced | Running and paused scans |
| **Clear reports** | Every report kept in the history | Files already exported to disk |
| **Reset all scan data** | Scan history and saved reports together | Targets, scan templates and the audit catalogue |

To start from scratch completely, quit the app and delete the data folder.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `⌘K` on a Mac, `Ctrl+K` elsewhere, or `/` | Command palette: search findings, targets and audits; start a scan; jump anywhere |
| `?` | Show all shortcuts |
| `g` then `d`, `t`, `v`, `s`, `c`, `h`, `a`, `r`, `p` or `,` | Go to Dashboard, Targets, Vulnerabilities, Scans, Schedules, History, Audit Catalog, Reports, Plugins or Settings |
| `↑` / `↓`, `Enter` | Move through a table and open a row |
| `Esc` | Close a panel or dialog |
