# WebServicers Release & Auto-Updater Hub

This repository (`webservicers-releases`) serves as the official distribution channel and update feed for **WebServicers**.

The live website's **Automated Updater** connects to this repository to discover new releases, display release notes and changelogs, verify cryptographic signatures, and automatically download and apply updates with zero downtime.

---

## Repository Structure

```
webservicers-releases/
├── manifests/
│   ├── latest.json       # Pointer to latest stable release manifest
│   ├── stable.json       # Manifest for stable channel
│   └── versions.json     # Complete version history and asset checksums
├── releases/
│   └── v1.0.1/
│       ├── release-manifest.json      # Metadata, changelog & requirements
│       ├── release-manifest.json.sig  # Ed25519 digital signature
│       └── webservicers-v1.0.1.tar.gz # Production release package
├── CHANGELOG.md          # Chronological record of all updates
└── README.md
```

---

## How the Live Auto-Updater Works

1. **Discovery:** The live website periodically checks GitHub Releases or `manifests/latest.json` for newer semantic versions.
2. **Verification:** The updater validates the SHA-256 checksum and verifies the Ed25519 cryptographic signature (`.sig`) against the embedded public key.
3. **Pre-Update Backup:** A full database and root snapshot is taken before files are modified.
4. **Zero-Downtime Activation:** The release is extracted into a versioned folder and atomically switched.
5. **LiteSpeed / Passenger Reload:** The hosting adapter touches `tmp/restart.txt` and `.htaccess` to gracefully recycle server processes.

---

## Publishing a New Release

To publish a new version:
1. Run the packager in the source repository:
   ```bash
   node scripts/package-release.mjs 1.0.2 stable tar.gz
   ```
2. Commit the new `releases/v1.0.2/` assets and update `manifests/`.
3. Create a GitHub Release with tag `v1.0.2` and attach the manifest and archive.
