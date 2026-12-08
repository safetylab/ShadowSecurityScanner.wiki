# Custom checks

You can add your own checks without rebuilding the scanner. The most common way is a **check pack**: a JSON file that describes an exchange with the target and what in the reply proves the issue. A pack is data, not code. It executes nothing, so it needs no signature and no consent prompt.

## What a check pack looks like

A check says **when** it applies (`match`), **what to send** (`steps`, over HTTP, TCP, UDP or TLS), **what proves it** (`expect`), and either **what to report** (`finding`) or **which product and version it identified** (`detect`):

```json
{
  "source": "demo",
  "version": 1,
  "api": 1,
  "plugin": { "id": "pack-demo", "name": "Demo checks", "category": "web",
              "protocols": ["tcp"], "default_ports": [8099] },
  "checks": [
    {
      "id": "demo-backup-url",
      "match": { "service": "http", "ports": [8099] },
      "steps": [{
        "http": { "path": "/backup.sql" },
        "expect": { "status": [200], "body_all": ["CREATE TABLE"],
                    "not": { "body_any": ["Not Found"] } }
      }],
      "finding": {
        "title": "A database dump is downloadable from the web root",
        "severity": "critical",
        "cwes": ["CWE-200"],
        "remediation": "Remove the dump from the document root.",
        "verified": true
      }
    }
  ]
}
```

A `detect` check is often the most useful kind. You write how to read the product and version, and the scanner's own data supplies the CVEs, EPSS, KEV marks and end-of-life status for it.

The format stays read-only by design:

- HTTP checks may use GET, HEAD, OPTIONS and TRACE. A POST must be declared `intrusive`, and [passive scans](Scanning#settings) skip it.
- PUT, DELETE, PATCH and CONNECT are refused.
- There are no variables, branches or loops. A value captured in one step can be carried into the next.

A TCP or TLS step reads the reply once. With `recv_until` it reads on, however many pieces the reply arrives in, until the delimiter comes or the step's time runs out (since 1.9.15; before, it cut the first piece at the delimiter). Set it whenever the reply has an end you know, such as a line's `\n`: a reply the network splits otherwise gives only its first piece. A script's `conn.recv` with `until` reads the same way.

**Full specification and examples:**

- [`docs/check-pack/format.md`](https://github.com/safetylab/ShadowSecurityScanner/blob/main/docs/check-pack/format.md): the schema, the limits, and every reason a check can be refused
- [`docs/check-pack/examples/`](https://github.com/safetylab/ShadowSecurityScanner/tree/main/docs/check-pack/examples): a template, a pack with every shape, and small working packs
- [`docs/check-pack/writing-a-converter.md`](https://github.com/safetylab/ShadowSecurityScanner/blob/main/docs/check-pack/writing-a-converter.md): how to convert another source (Nuclei, NASL, your own feed) into packs

## Converting Nmap NSE scripts

[`tools/nse2pack`](https://github.com/safetylab/ShadowSecurityScanner/tree/main/tools/nse2pack) converts Nmap NSE scripts into packs. It needs Python 3.9 or later and no other dependencies.

```bash
cd tools/nse2pack
./nse2checkpack /usr/share/nmap/scripts/http-server-header.nse -o out
./nse2checkpack --check -v out/nse-version.json
```

It translates what the format can express and **refuses** the rest: exploitation, brute force, DoS, anything that writes to the target, and patterns with no equivalent. Everything refused is listed in a report with the reason. See its [USAGE.md](https://github.com/safetylab/ShadowSecurityScanner/blob/main/tools/nse2pack/USAGE.md).

## Installing a pack

Pick one of two ways.

1. **Drop it into the data folder.** Copy the `.json` file into the `probes` folder inside the [data folder](Data-and-Settings#where-your-data-lives), then restart the app. **Settings → Check Sources** shows the exact folder: *"The scanner reads its files from …"*.
2. **Register a folder of your own.** Go to **Settings → Check Sources → Add source → A folder of my own** and enter an absolute path. Every pack directly inside that folder is read in place at each start, so there is nothing to copy. Restart the app after adding the folder.

After the restart, the pack appears as a module on the **Plugins** page, and its checks run in scans like the built-in ones. Simple single-request web checks join the shared web sweep; the rest get their own row.

If a check is rejected, for example because it uses a refused method or exceeds a limit, the reason is written to the app's log (`desktop.log`, see [Data and settings](Data-and-Settings#where-your-data-lives)). The rest of the pack still loads. A whole pack is refused, with the reason in the same log, when its plugin `id` is already taken by a built-in plugin or by another pack.

## Trust levels

**Settings → Check Sources** lists every source of checks. Click **What the levels mean** for the full explanation.

| Level | Meaning |
|---|---|
| **bundled** | Ships with the app. Installing the app was the consent, so it cannot be edited or removed. |
| **signed** | A feed whose packs must carry a valid Ed25519 signature from the key you registered. It can be synced from its manifest URL (**Sync**), and a restart loads the new packs. |
| **unverified** | Packs you dropped in yourself, or a folder without a key. Their checks run, because a pack executes nothing. |

**Scripts** are the tier beyond packs: checks that need logic a pack cannot express, such as a login that computes a token from the server's nonce. They run only from a **signed** source whose **Allow its scripts to run** you have turned on, a separate consent from accepting its data. A script does no network I/O of its own: it asks the scanner, which enforces the scan's limits and lets it talk only to the target under scan. Credentials are handed over one declared class at a time and scrubbed out of everything the script reports. Scripts never run from unverified sources or from folders.

**Since 1.9.2, a script's signature covers all of its files**, not only its manifest. The script's `manifest.json` lists every file in its folder with its SHA-256, and `packsign -scripts` fills in that list before it signs the manifest. The scanner refuses a script until it is signed again when:

- a file differs from the SHA-256 the list gives for it;
- the folder holds a file the list does not name, or a symbolic link;
- it was signed by an earlier version, so its manifest has no list.

Sign the script again after any change to any of its files. A refused script is not loaded, and the reason is written to `desktop.log`. A file that changes while the app is running stops the script until the next start, when it is checked again.

## Questions

Ask in [Discussions](https://github.com/safetylab/ShadowSecurityScanner/discussions) if you want to share a pack or need a check the format cannot express.
