# Updates

Two things update separately: **the app itself**, and **the check and vulnerability data** it scans with. The data changes every day, while new app versions come out less often.

## App updates

The app asks GitHub for the latest release at most once every 12 hours. Nothing about your machine is sent. When a newer version exists, the header shows a **vX.Y.Z available** pill linking to the release. **Settings → About** says the same.

To update:

1. Download the new build from [Releases](https://github.com/safetylab/ShadowSecurityScanner/releases/latest).
2. Replace the old executable or app.

Your data stays where it is. The app does not install updates by itself. To stop the check, turn off **Settings → Preferences → Check for new versions**.

## Check and vulnerability data

The scanner keeps its knowledge in packs:

- the CISA KEV catalogue;
- the web-application checks;
- the CVE matching rules that turn a product and version into findings;
- the audit catalogue you can browse under **Audit Catalog**, among others.

Every release contains a full set, so the app works out of the box, offline as well. Fresh packs are published to a signed feed every day.

### How the feed works

- About half a minute after start, and then once a day by default, the app asks the feed whether any pack has a newer version.
- It downloads only those packs. Each one must match the SHA-256 checksum the feed lists and carry a valid **Ed25519 signature** from the key built into the app. Anything else is refused.
- A new CVE pack takes effect without a restart. The software that earlier scans found is matched against it again, so newly published CVEs show up without a rescan.

### Settings → Audit Updates

- **Installed catalog**: each source with its version and number of entries, and whether signed updates are enforced.
- **Automatic checks**: Off, Every 6 hours, Every 12 hours, Daily (the default) or Weekly.
- **Check now**: check immediately.
- **Re-match inventory**: match the software found by earlier scans against the CVE data installed now.

## Offline and air-gapped use

1. Set **Automatic checks** to **Off**. The app then makes no connection to the feed, and everything already installed keeps working.
2. To refresh catalogue packs on a machine without internet access:
   1. On a connected machine, download the packs listed in [`catalog-manifest.json`](https://shadowsecurityscanner.com/feed/catalog-manifest.json). Each file sits next to it, for example `https://shadowsecurityscanner.com/feed/kev.json.gz`.
   2. Copy the catalogue packs into the `catalog` folder inside the [data folder](Data-and-Settings#where-your-data-lives). These are every `.json.gz` file in the manifest except `nuclei_probes.json.gz`: `kev.json.gz`, `sss_chk.json.gz`, `nuclei.json.gz`, `exploitdb.json.gz` and so on.
   3. Restart the app. Files in that folder are read at start, and a pack replaces the installed one only if its version is newer.
3. Newer CVE matching data also arrives with every app release, so installing a new version brings the offline machine fully up to date.

The CVE data is considered stale after 14 days without an update, and the app notes this in its log. When the newest data the feed has delivered is more than 14 days old, **Settings → Audit Updates** also warns **The feed's data is old** (while **Automatic checks** are on), and so does **Check now**: the feed may have stopped, or a mirror may be serving old packs.
