# MacDNS guide

How MacDNS works, and how to configure and repair it. Applies to version 1.7.

- [How it works](#how-it-works)
- [First run](#first-run)
- [Everyday use](#everyday-use)
- [Leak protection](#leak-protection)
- [Backup](#backup)
- [Restoring the previous DNS](#restoring-the-previous-dns)
- [Configuration](#configuration)
- [Command line](#command-line)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)

## How it works

MacDNS has two ways of handling DNS.

**Provider mode.** MacDNS writes the provider's addresses into the DNS settings of every active network service. Nothing runs in the background.

**Sovereign mode.** A resolver (Unbound) runs on your Mac and asks the root servers, then the authoritative servers, itself. No third party receives your full list of lookups. Those queries are not encrypted: your internet provider can still see them.

```mermaid
flowchart LR
  A[Your apps] --> B[macOS DNS settings]
  B -->|provider mode| P[Public provider]
  B -->|sovereign mode| U[Unbound on 127.0.0.1 and ::1]
  U -->|normal| R[Root and authoritative servers]
  U -->|fallback, encrypted| P
```

A watchdog runs every 30 seconds in sovereign mode. It:

- reloads your block and allow lists when they change;
- switches to the fallback after two failed checks in a row, and switches back when direct resolution works again;
- points newly connected network adapters to the local resolver;
- ends a public Wi-Fi login after 5 minutes.

| Fallback stage | When | Who sees your lookups | Filters |
|---|---|---|---|
| None | Direct resolution works | The servers responsible for each domain | On |
| Encrypted | Direct resolution fails | The fallback provider | On |
| Unencrypted | Encrypted DNS (port 853) is blocked too | The fallback provider and your network | Off |

### What gets installed

| Path | Content | Installed by |
|---|---|---|
| `/Library/Application Support/MacDNS/` | Resolver, scripts, generated configuration, counters | Sovereign mode |
| `/Library/LaunchDaemons/local.macdns.unbound.plist` | Resolver service | Sovereign mode |
| `/Library/LaunchDaemons/local.macdns.watch.plist` | Watchdog service | Sovereign mode |
| `/Library/LaunchDaemons/local.macdns.protect.plist` | Restores leak protection after a restart | Leak protection |
| `/Library/PrivilegedHelperTools/local.macdns.sh` | Script runnable without a password | "Stop asking" |
| `/private/etc/sudoers.d/macdns` | The exact list of allowed commands | "Stop asking" |
| `~/Library/LaunchAgents/local.macdns.plist` | Login item | "Open at login" |

## First run

1. Drag **MacDNS** to **Applications**, open it, then use **Open Anyway** in **System Settings > Privacy & Security**.
2. Click the shield or network icon in the menu bar.
3. Press the power button to turn sovereign mode on, or pick a provider under **System DNS**.
4. Press **Test connection**.

## Everyday use

**Menu bar icon**

| Icon | Meaning |
|---|---|
| Network | Provider or automatic DNS |
| Shield | Sovereign mode |
| Shield with lock | Leak protection on |
| Shield with exclamation mark | Fallback in use |

**Public Wi-Fi (hotel, station, airport).** These networks show their login page only if you use their DNS. In sovereign mode, click **Sign in to public Wi-Fi**, open any web page, and sign in. MacDNS returns to sovereign mode within about 5 minutes, or when you click **Resume now**. In provider mode, choose **Automatic (router)**, sign in, then pick your provider again.

**Updates.** Replace the app in Applications with the new one and open it. If sovereign mode is on, click **Update engine**. If only leak protection is on, click **Update protection** when offered. MacDNS checks GitHub once a day for a new version; you can turn this off in **Settings > General**. It never downloads or installs anything by itself.

## Leak protection

Flip the **Leak protection** switch in the menu bar panel. It works in every mode without changing it: with automatic DNS, only the servers given by your network are allowed. The macOS firewall then refuses unencrypted DNS (port 53) and DoT or DoQ (port 853) to any server other than the one in use. In sovereign mode, only the resolver itself may reach outside servers.

DoH (port 443) to well-known public resolvers is refused too. MacDNS then sends test queries and warns you if one gets through; if names stop resolving, it turns the protection off again.

Servers of the profiles created with **Install DoH** or **Install DoT** are also let through. After removing a profile, click **Forget profiles**. A profile from another tool may stop working while leak protection is on: turn the protection off, or create the profile from MacDNS (**Custom DNS**).

It stays on after a restart, until you turn it off. It pauses during a public Wi-Fi login. It cannot block DoH to a server it does not know, which looks like any HTTPS traffic, and a VPN or another firewall can bypass it.

To check it, run `dig @4.2.2.2 example.com` in Terminal: it must fail.

## Backup

**Settings > General > Export settings** saves your lists, private domains, custom DNS and options to one file. **Import settings** replaces them. Private domains and forwarding can redirect names, so only import a file you trust.

## Restoring the previous DNS

Available from the next version (not in 1.7).

Before a change you ask for (choosing a provider, automatic DNS, turning sovereign mode on), MacDNS saves the DNS servers of each network service. **Restore previous DNS** applies them again, then reads them back. It asks for your password.

- **Confirmed**: every saved service shows the saved servers again.
- **Not confirmed**: a service is missing or unreadable, or a server differs. Check **System Settings > Network**. The saved copy is kept.

If a change fails or is interrupted, the copy taken before it is kept when you retry.

Limits: only DNS server addresses are saved, not search domains, profiles or VPN settings. Changes made by the watchdog or the public Wi-Fi login are not saved. A configuration that used sovereign mode cannot be restored once the engine is stopped: turn sovereign mode on instead. Behaviour with a VPN has not been tested.

## Configuration

Most options are in **Settings** (gear button).

| Page | What you set | Takes effect |
|---|---|---|
| General | Open at login, update check | Immediately |
| General | Fallback provider | After **Restart with these settings** |
| General | Encrypted DNS profile (DoH / DoT) | Once installed in System Settings; it overrides MacDNS |
| General | Custom DNS | Appears in the DNS menu |
| General | Stop asking for the password | Immediately |
| Private domains | Your own names, per-domain forwarding | After **Restart with these settings** |
| Filters | Blocked and allowed domains, list URLs | About 30 seconds |
| Activity | Counters, blocked domains log | Log: after **Restart with these settings** |

Filtering, private domains and the log work in sovereign mode only.

### Configuration files

Your settings are plain text files in `~/Library/Application Support/MacDNS/`. Quit MacDNS before editing them by hand. Invalid lines are ignored.

| File | One line per | Example |
|---|---|---|
| `blocked.txt` | Domain to block, subdomains included | `ads.example.com` |
| `allowed.txt` | Domain that is never blocked | `cdn.example.net` |
| `list-urls.txt` | Blocklist URL (https only) | `https://example.org/list.txt` |
| `lists.txt` | Generated from the URLs, do not edit | |
| `hosts.txt` | Name and address | `photos.studio 192.168.1.20` |
| `redirect.txt` | Domain and the DNS server that answers for it | `lan 192.168.1.1` |
| `custom.txt` | One line: name, addresses, DoH URL, DoT host | `Home\|192.168.1.2\|\|` |
| `fallback.txt` | A provider identifier, or `none` | `dns4eu-libre` |
| `journal.txt` | `on` to log blocked domains | `on` |
| `dot.txt`, `doh.txt` | Providers of your encryption profiles, written by **Install DoT** / **Install DoH**, not exported | `google` |

Blocklists can be in hosts format, Adblock DNS format (`||domain^`) or one domain per line.

Provider identifiers: `cloudflare`, `cloudflare-secure`, `cloudflare-family`, `dns4eu`, `dns4eu-libre`, `adguard`, `adguard-libre`, `cleanbrowsing`, `google`.

### Services on your own network

DNS rebinding protection drops public DNS answers that point to private addresses or to your own Mac. If a service stops resolving (Plex and some NAS or router names do this), add its domain under **Private domains > Per-domain forwarding**, with your router as the server.

## Command line

The same actions are available from Terminal:

```sh
S=/Applications/MacDNS.app/Contents/Resources/dns.sh

"$S" list       # provider identifiers
"$S" test       # connection test
"$S" bench      # speed of each provider
"$S" set cloudflare
"$S" reset      # back to automatic DNS

sudo "$S" local-on "$HOME/Library/Application Support/MacDNS"   # sovereign mode
sudo "$S" portal        # public Wi-Fi login
sudo "$S" portal-end
sudo "$S" protect-on    # leak protection
sudo "$S" protect-off
sudo "$S" uninstall
```

Use `sudo` for `set` and `reset` while sovereign mode or leak protection is on.

## Troubleshooting

**No name resolves any more.** Restore automatic DNS:

```sh
sudo /Applications/MacDNS.app/Contents/Resources/dns.sh reset
```

If the app is gone, use **System Settings > Network > (your connection) > Details > DNS** and remove the addresses, or run `sudo networksetup -setdnsservers Wi-Fi Empty`.

**A website is blocked by mistake.** Turn on the blocked domains log, restart with these settings, reload the site, then click **Allow** next to the domain in **Activity**.

**Sovereign mode does not start.** Some networks block direct DNS. MacDNS then keeps a working DNS and tells you. Use a provider on that network.

**A profile will not install.** Open **System Settings > General > Device Management** and double-click the downloaded profile.

## Uninstall

1. **Settings > General > Uninstall the engine and services.** This restores automatic DNS and removes the services, the sudo rule and the login item.
2. Remove any MacDNS profile in **System Settings > General > Device Management**.
3. Delete the app. To also delete your lists, delete `~/Library/Application Support/MacDNS`.
