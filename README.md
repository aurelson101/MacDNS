# MacDNS

A menu bar app for macOS that controls your DNS: run your own recursive resolver, or switch between public providers in one click.

**[Download MacDNS (DMG)](https://github.com/aurelson101/MacDNS/releases/latest/download/MacDNS.dmg)**

Requires macOS 14 or later on Apple Silicon. Nothing else to install.

**[Read the guide](docs/GUIDE.md)**: how it works, configuration, troubleshooting.

<img src="screenshots/panel.png" alt="MacDNS menu bar panel" width="360">

## Features

- **Sovereign mode**: a bundled [Unbound](https://nlnetlabs.nl/projects/unbound/about/) resolver answers directly from the root servers, with DNSSEC validation and query name minimisation.
- **Fallback**: if direct resolution fails, the engine relays to a provider over encrypted DNS (unencrypted only if encryption is blocked) and notifies you.
- **DNS rebinding protection**: public names cannot point to addresses on your network (use per-domain forwarding for services that rely on this).
- **New network adapters** are pointed to the local resolver while sovereign mode is on, including ones you set back to automatic by hand.
- **One-click providers**: Cloudflare, DNS4EU, AdGuard, CleanBrowsing, Google, or your own server, over IPv4 and IPv6.
- **Encrypted DNS profiles** (DoH / DoT) to install in System Settings.
- **Filtering**: blocked domains, always-allowed domains, blocklists by URL.
- **Private domains** and per-domain forwarding to your router, NAS or VPN.
- **Leak protection**: one switch, in every mode, blocks unencrypted DNS and DoT to any other server, and DoH to well-known resolvers. It is verified when turned on and stays on after a restart.
- **No repeated password**: MacDNS offers to authorize it once (optional).
- **Backup**: export and import your settings.
- **Public Wi-Fi login**: switches to the network's DNS for 5 minutes, then back.
- **Update notice** when a new version is published (can be turned off).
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

## Security notes

- MacDNS is not notarized and runs a script with administrator rights when you type your password. Another program running in your session could tamper with the app before you do. Install it only from this page and check the SHA-256 published with the release.
- Leak protection covers DNS (port 53), DoT/DoQ (port 853) and DoH to well-known public resolvers. DoH to any other server looks like normal HTTPS traffic and is not blocked. A VPN or another firewall can bypass the protection.

## Changelog

### 1.7
- Fixed: a power cut or forced stop while the sovereign engine was being replaced could leave the Mac without name resolution. DNS is now set to automatic during the replacement, so your network's DNS answers for those few seconds.

### 1.6
- Fixed: leak detection relied on a single test server that often does not answer, so **Test connection** could report "blocked" while leak protection was off. Several servers are now tried.
- Fixed: servers that leak protection allows (your network's DNS, your DoT profiles) are no longer reported as a leak.

### 1.5
- Leak protection in one switch, verified when turned on.
- DoH to well-known resolvers is blocked.
- **Forget profiles** button.
- An unreachable blocklist no longer stops the others from updating.
- Clearer main panel; speed test ranked by median time.
- Fixed: a failed resume could leave leak protection off; the app could freeze while refreshing large lists.

If you use a DoH profile, click **Install DoH** once again after upgrading.

### 1.4
- Leak protection also blocks DoT and DoQ (port 853). The engine, the DNS in use and the DoT profiles created by MacDNS are let through.
- **Test connection** reports whether DoT to another server goes through.

If you use a DoT profile, click **Install DoT** once again after upgrading, so that leak protection knows about it. A DoT profile from another tool stops working while leak protection is on.

### 1.3
- Leak protection now works in sovereign mode and survives a restart.
- Export and import of settings.
- DNS rebinding protection now also covers addresses pointing to your own Mac.
- Faster answers when authoritative servers are slow: an expired answer can be served meanwhile.
- Fixed: leak protection could be lost if sovereign mode failed to start, or during a public Wi-Fi login.
- Fixed: the watchdog could miss a failure because of cached DNSSEC data.
- Fixed: a daily "domains loaded" message appeared without any list configured.
- The app now offers to update an outdated leak protection, and refuses "Open at login" when run from the disk image.

### 1.2
- Public Wi-Fi login in sovereign mode.
- Notice when a new version is available.
- Uninstall also removes the login item.
- Fixed: after an update, the power button could restart the previous configuration without the new protections.
- Fixed: updating the engine now also replaces the password-free helper script.
- New [guide](docs/GUIDE.md).

### 1.1
- Security: the root watchdog no longer writes inside the resolver's unprivileged directory.
- DNS rebinding protection.
- Fallback no longer stays stuck if a network blocks encrypted DNS after switching to it, and never uses your custom DNS.
- Newly plugged adapters no longer bypass sovereign mode.
- A failed blocklist download no longer empties your lists.
- The app tells you when the installed engine is outdated.

Upgrading: replace the app, open it, then click **Update engine** if sovereign mode is on.

## Status

This is an early release. Some paths have had little or no real-world testing, including automatic fallback, its notification and profile installation on recent macOS versions. Use it at your own risk, and please report problems in the issues.

## Licenses

This repository distributes the MacDNS binary only; the source code is not published. The DMG includes [Unbound](licenses/LICENSE-unbound.txt) 1.26.3 (BSD) and [OpenSSL](licenses/LICENSE-openssl.txt) 3.5.10 (Apache 2.0).
