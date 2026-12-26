# MacDNS

A menu bar app for macOS that controls your DNS: run your own recursive resolver, or switch between public providers in one click.

**[Download MacDNS 1.0 (DMG)](https://github.com/aurelson101/MacDNS/releases/latest/download/MacDNS-1.0.dmg)**

Requires macOS 14 or later on Apple Silicon. Nothing else to install.

<img src="screenshots/panel.png" alt="MacDNS menu bar panel" width="360">

## Features

- **Sovereign mode**: a bundled [Unbound](https://nlnetlabs.nl/projects/unbound/about/) resolver answers directly from the root servers, with DNSSEC validation and query name minimisation.
- **Fallback**: if direct resolution fails, the engine relays to a provider over encrypted DNS (unencrypted only if encryption is blocked) and notifies you.
- **One-click providers**: Cloudflare, DNS4EU, AdGuard, CleanBrowsing, Google, or your own server, over IPv4 and IPv6.
- **Encrypted DNS profiles** (DoH / DoT) to install in System Settings.
- **Filtering**: blocked domains, always-allowed domains, blocklists by URL.
- **Private domains** and per-domain forwarding to your router, NAS or VPN.
- **Leak protection**: blocks unencrypted DNS to any other server (not available in sovereign mode).
- **Speed test** across providers.

## Screenshots

### General
<img src="screenshots/general.png" alt="General settings" width="720">

### Filters
<img src="screenshots/filters.png" alt="Filters" width="720">

### Private domains
<img src="screenshots/hosts.png" alt="Private domains" width="720">

### Speed
<img src="screenshots/speed.png" alt="Speed comparison" width="720">

Timings shown are from one machine and one network.

## Install

1. Open the DMG and drag **MacDNS** to **Applications**.
2. The app is **not signed with an Apple Developer ID and not notarized**, so macOS blocks it at first launch. Open it once, then go to **System Settings > Privacy & Security** and click **Open Anyway**.
3. MacDNS appears in the menu bar (no Dock icon).

## What it changes on your Mac

Changing DNS settings requires your administrator password.

- Sovereign mode installs the engine in `/Library/Application Support/MacDNS` and two background services in `/Library/LaunchDaemons`.
- "Stop asking" (optional) installs a sudo rule limited to a fixed list of commands. Any program running in your session can then use those commands too.
- **Uninstall the engine and services** (Settings > General) removes all of the above and restores automatic DNS. Do this before deleting the app.

## Status

This is an early release. Some paths have had little or no real-world testing, including automatic fallback, its notification and profile installation on recent macOS versions. Use it at your own risk, and please report problems in the issues.

## Licenses

This repository distributes the MacDNS binary only; the source code is not published. The DMG includes [Unbound](licenses/LICENSE-unbound.txt) 1.26.3 (BSD) and [OpenSSL](licenses/LICENSE-openssl.txt) 3.5.10 (Apache 2.0).
