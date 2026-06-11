# DiskLoupe — Releases

Public download host for **[DiskLoupe](https://untitledrepo.com/diskloupe/)**, a macOS disk-visualization app.

This repository contains **no source code**. DiskLoupe is closed-source; this repo
exists only to serve compiled, Developer ID-signed and Apple-notarized application
builds (and Sparkle `.delta` patches) over GitHub's CDN, free of charge.

## Where things live

- **Update feed (appcast):** <https://untitledrepo.com/diskloupe/appcast.xml>
- **Binaries:** attached as assets to the [`updates`](../../releases/tag/updates) release here.

The app's Sparkle updater reads the appcast on untitledrepo.com, which points at the
`.zip` assets hosted in this repo's releases. Downloads are free and unauthenticated;
the app itself is licensed separately.

## Releasing

Builds are produced and uploaded by `scripts/release.sh` in the private source repo.
