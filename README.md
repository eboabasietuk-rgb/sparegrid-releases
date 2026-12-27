# SpareGrid desktop downloads

Run a job on a second computer from your usual desktop. Pair your own devices on a trusted private network and choose when each worker can share. The beta is free. Payments and payouts are disabled.

[Download the beta](https://github.com/eboabasietuk-rgb/sparegrid-releases/releases) · [Beta update feed](updates/beta.json) · [Stable update feed](updates/stable.json)

## Install

- **macOS** — Open the DMG and drag SpareGrid into Applications. Launch the dashboard from Applications. The app and disk image are Developer ID signed. The beta has not been notarized by Apple. The included local model requires Apple silicon.
- **Windows x64** — Quit any previous copy and open SpareGrid-Setup.exe. Choose SpareGrid for a worker or SpareGrid Dashboard for a main computer. The beta installer is unsigned.
- **Linux x64** — In a desktop session, run `chmod +x SpareGrid-Linux-x64.run`, then `./SpareGrid-Linux-x64.run` as your normal user. The app needs a desktop with Chromium sandbox support.

Keep system protections enabled. If a security check blocks installation, wait for a signed and approved release. Check the SHA-256 digest of your download against the release checksums. The Windows and Linux packages have been cross-built and archive-tested on macOS. Native installation testing is pending.

## Updates

Open Settings → Updates & tools on the dashboard or Updates on a worker. Automatic installation is optional. Save Studio output and pause sharing before restarting. The beta channel ships test builds. The stable channel is empty until a stable build is approved.

SpareGrid checks the Ed25519 signature on each feed using a public key included in the app. It verifies the size and SHA-256 of the selected package before installation. Each release includes a detached Ed25519 signature of SHA256SUMS.txt.

This repository contains public release files only. Keep pairing files and device profiles private.
