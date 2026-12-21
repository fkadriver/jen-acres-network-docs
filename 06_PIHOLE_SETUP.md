# Pi-hole Setup

## Overview

Two Pi-holes provide DNS filtering and ad-blocking for all VLANs. Pi-hole is installed and
configured via **NixOS** — see the `nixos/` directory for declarative configuration. This
document covers what NixOS manages, the OPNsense-side integration steps that require manual
configuration, and verification.

**Complete after**: [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md)

---

## Hardware

| Role | Device | OS | IP | Switch Port | Tailscale Name |
|------|--------|----|----|-------------|----------------|
| **Primary** | Raspberry Pi 4 | NixOS | 192.168.10.10 | SW01 Port 2 → VLAN 10 | `pihole01` |
| **Backup** | vm02 (Shuttle Zingbox, x86; ex-log01) | NixOS | 192.168.10.11 (second static address; .22 is its own) | SW01 Port 6 → VLAN 10 | `vm02` |

The backup was a Raspberry Pi 3 (`pihole02`) until 2026-12-14. It was retired because of a
damaged power connector, and vm02 took over its address, so clients and DHCP saw no change.

Both land on VLAN 10 (SERVERS, 192.168.10.0/24). Gateway: 192.168.10.1

---

## Architecture

```
  OPNsense (Dnsmasq DHCP; Dnsmasq DNS on port 5353 for hostnames only)
       │  DHCP option 6: 192.168.10.10, 192.168.10.11
       │
  ┌────┴────────────────┐
  │                     │
Pi-hole Primary     Pi-hole Backup
192.168.10.10       192.168.10.11
  │                     │
  └────────┬────────────┘
           │ FTL → local Unbound 127.0.0.1:5335 (loopback only)
           │ DNS over TLS, port 853
       1.1.1.3 / 1.0.0.3 (Cloudflare Family)
```

Pi-hole sees **actual client IPs** (not the router IP) because Dnsmasq DHCP hands out the Pi-hole
addresses directly — clients query Pi-hole directly, bypassing OPNsense.

---

## What NixOS Manages

The following are declared in `nixos/` (see `fkadriver/nixos` repo: `modules/pihole.nix` for
both, `modules/pihole-pi.nix` for the Pi only). pihole01 is deployed with
`./scripts/deploy-piholes.sh` from latitude or vm01; vm02 with a normal `nixos-rebuild`:

- Pi-hole FTL (v6) installation and service management (`pihole-ftl.service`)
- Static IP addresses (192.168.10.10 / .11)
- DNS listening mode (`ALL` — required for cross-VLAN access)
- Upstream DNS: **Cloudflare Family** (`1.1.1.3`, `1.0.0.3`: malware and adult-content blocking), reached **over TLS on port 853 through a local Unbound** (`services.unbound` in `modules/pihole.nix`, loopback-only on `127.0.0.1:5335`; FTL's upstream is `127.0.0.1#5335`). No unfiltered fallback. **DNSSEC validation: off on pihole01, on on vm02** (the canary, since 2026-12-20); see [Upstream DNS and the T-Mobile gateway](#upstream-dns-and-the-t-mobile-gateway)
- Blocking mode: `IP` (returns Pi-hole's own IP for blocked queries)
- Conditional forwarding: per-VLAN reverse servers for 192.168.1.0/24, 192.168.10–11/24, 192.168.20–21/24, 192.168.30/24; each entry also forwards that network's `<net>.internal` domain (forward lookups) to OPNsense (2026-12-06). Pi-hole's own hosts list holds only the Cync overrides; every LAN name comes from OPNsense. `warthog-royal.ts.net` is forwarded to MagicDNS (100.100.100.100 on each Pi's tailscaled), so tailnet names come only from Tailscale and always answer with the 100.x address (2026-12-06; the LAN overrides for `opnsense` and `unifi` were removed). Home Assistant relies on this for `unifi.warthog-royal.ts.net`
- iCloud Private Relay blocked (`specialDomains.iCloudPrivateRelay = false`)
- Tailscale + `tailscale serve` (exposes web UI at `https://pihole01.<tailnet>.ts.net` / `https://vm02.<tailnet>.ts.net`)
- Web UI password from Bitwarden via sops-nix (`pihole-set-password.service`)
- Blocklists: Hagezi Multi PRO, Threat Intelligence Feeds (medium), DoH/VPN/Proxy bypass, DynDNS and the
  Samsung/Roku/Apple native lists (block), plus personal block/allow lists from
  [`fkadriver/pihole-lists`](https://github.com/fkadriver/pihole-lists). The Hagezi Referral Native allowlist was
  dropped 2026-12-18 (it un-blocked sponsored-link redirectors such as `ad.doubleclick.net`)
- Domain edits from the web UI or the Pi-hole Remote app are synced to GitHub and between the two Pi-holes
  (`pihole-lists-sync`, see [Domain edits sync](#domain-edits-sync-web-ui--phone-app))
- FTL's own NTP client is off (`ntp.sync.active = false`); systemd-timesyncd keeps the clock. It warned in the web UI
  on every Starlink-induced pool.ntp.org timeout (2026-12-18)
- dnsmasq: `dns-forward-max=500` (the default 150 overflowed during Starlink upstream stalls) and
  `trust-anchor=internal` (stops the "negative DS reply" warning for the never-delegated `.internal` TLD)
- rsyslog forwarding to the syslog bridge `vm02.warthog-royal.ts.net` (was log01) — a transitional relay; pending
  move to the universal collector `syslog.warthog-royal.ts.net:5515` (nas01), see
  [08_SECURITY_HARDENING.md](08_SECURITY_HARDENING.md#outstanding--todo)

> Do not configure these settings via the Pi-hole web UI — NixOS will overwrite them on
> the next rebuild. Individual allow/deny **domains** are the exception: add those in the web UI
> or the phone app, and they are synced (see below).

---

## Upstream DNS and the T-Mobile gateway

Since 2026-12-20 the T-Mobile gateway sits inline in front of OPNsense
([10_STARLINK_MULTIWAN.md](10_STARLINK_MULTIWAN.md)) and **intercepts all plain DNS on port
53**, UDP and TCP, to any destination: it answers UDP itself and closes TCP/53 right after
the query. That broke three things before it was found:

- **DNSSEC.** The root key set (DNSKEY) is too big for UDP, FTL's TCP retry was closed,
  no keys arrived, and every lookup returned SERVFAIL once the cached keys expired (vm02
  first, then it would have been pihole01).
- **The Cloudflare Family filtering.** Queries to `1.1.1.3` never reached Cloudflare, so
  adult sites resolved to real addresses instead of `0.0.0.0`.
- **Every NixOS host's own `systemd-resolved`,** which validates DNSSEC too, failed with
  `failed-auxiliary` (vm01, latitude).

**What the Pi-holes do now.** Port 853 (DNS over TLS) isn't intercepted: a TLS connection to
`1.1.1.3:853` shows Cloudflare's real `cloudflare-dns.com` certificate. So each Pi-hole runs
a loopback-only Unbound that forwards `.` to `1.1.1.3@853` and `1.0.0.3@853` (TLS name
`family.cloudflare-dns.com`), and FTL asks it. Unbound does **not** validate DNSSEC itself
(iterator only, no root trust anchor): Cloudflare validates upstream, the TLS connection is
authenticated, and it avoids depending on the root KSK rollover. OPNsense rule 860 blocks
853 for everything except the `Pi_hole_Sources` alias, so only the Pi-holes can use it
([13_FIREWALL_RULESET.md](13_FIREWALL_RULESET.md)).

**Checks** (run on each Pi-hole; the last two test the DoT path itself, not just FTL):

```bash
systemctl is-active unbound pihole-ftl
dig @127.0.0.1 example.com +short                  # through FTL
dig @127.0.0.1 -p 5335 pornhub.com +short          # 0.0.0.0 = Cloudflare Family answered
dig @127.0.0.1 -p 5335 . DNSKEY +dnssec | grep ANSWER   # the big answer arrives
```

**DNSSEC state.** FTL's `dns.dnssec` defaults to `false` in `modules/pihole.nix`
(`lib.mkDefault`), so pihole01 stays off. **vm02 overrides it to `true`** in
`hosts/vm02/default.nix` as the canary (2026-12-20, commit `6720027`), and
`systemd-resolved` is off on every NixOS host (`modules/tailscale.nix`).

vm02's test, 2026-12-20, through the DoT forwarder:
- Signed names return the `ad` flag (`cloudflare.com`, `ietf.org`, `nic.cz`,
  `sigok.verteiltesysteme.net`, `studentaid.gov`); deliberately broken ones
  (`sigfail.verteiltesysteme.net`, `dnssec-failed.org`) return SERVFAIL, so bad signatures are
  rejected. All DNSSEC key lookups went to `127.0.0.1#5335`, none to `1.1.1.3` on port 53.
- Unsigned names, blocking, the Cync override, device names and reverse lookups behave as
  before.
- **Side effect:** names Cloudflare Family filters (`pornhub.com`, `xvideos.com`) return
  SERVFAIL on vm02 instead of the Pi-hole's block address. Cloudflare answers `0.0.0.0` for
  them and validation rejects that rewritten answer as bogus (`+cd` shows the block address).
  They are still blocked; clients see a DNS error. pihole01 (validation off) still returns
  its block address.

Next: let vm02 run a day or two (it must survive its root keys expiring and refreshing over
the DoT path), then decide whether to turn DNSSEC on for pihole01 and `systemd-resolved`
(`allow-downgrade`; test one host first and watch for `failed-auxiliary`). Revert vm02 by
deleting its override line and redeploying.

## Part 1: OPNsense Integration

### Step 1: Keep Unbound off the client networks

Pi-hole handles all client DNS. Unbound stays enabled, but only for the firewall's own
lookups, so it must not answer on the LAN gateway addresses (an unfiltered resolver every
client could use instead of Pi-hole).

**Navigation**: Services → Unbound DNS → General

| Setting | Value |
|---------|-------|
| Enable | ✓ |
| Network Interfaces | **MGMT_Only** only (the physical break-glass port, 192.168.99.1) |

Unbound always also binds loopback, so with this setting it listens on `127.0.0.1`, `::1`
and `192.168.99.1` only. Leaving the selection **empty means all interfaces**, so don't
clear it. Click **Save** → **Apply**.

> **Why not disable it?** The firewall's `/etc/resolv.conf` lists `127.0.0.1` (Unbound)
> first, then the two Pi-holes. Unbound keeps the firewall resolving names (NTP, firmware
> checks, `ts.net` via its query forwarding to MagicDNS `100.100.100.100`) even when both
> Pi-holes are down. It does **not** supply hostnames to Pi-hole (see Step 2), and it
> can't answer LAN reverse lookups itself. Before 2026-12-06 it was the hostname source and was
> listening on every VLAN gateway; that changed when Pi-hole moved to Dnsmasq on 5353.
> Floating rule 850 ([13_FIREWALL_RULESET.md](13_FIREWALL_RULESET.md)) also blocks port 53 to
> the gateways, so this is belt and braces.
>
> | Service | Ports | Role |
> |---------|-------|------|
> | Dnsmasq DHCP | UDP 67/68 | DHCP for every VLAN |
> | Dnsmasq DNS | UDP/TCP 5353 | Answers Pi-hole's hostname lookups from DHCP leases |
> | Unbound DNS | UDP/TCP 53 on loopback + MGMT_Only | The firewall's own resolver |

### Step 2: Dnsmasq: DHCP plus DNS on port 5353

**Navigation**: Services → Dnsmasq DNS & DHCP → General

Enable **Advanced** mode (top-left toggle).

| Setting | Value |
|---------|-------|
| Enable | ✓ |
| Listen port | `5353` |

Click **Save** → **Apply**

Pi-hole's conditional forwarding (see Part 3) sends reverse and `<net>.internal` lookups to
`<gateway>#5353`, and Dnsmasq answers them from the DHCP leases and host entries, which is
how Pi-hole shows device names (`living-room-tv.iot.internal`) instead of bare IPs. Port
`53` is left to Unbound on the firewall's own addresses; port `0` would turn Dnsmasq DNS
off and Pi-hole would lose every hostname.

> **⚠️ 26.1 upgrade note**: OPNsense 26.1 changes the default IPv6 mode to use Dnsmasq.
> After a firmware upgrade, check that the listen port is still `5353` (Pi-hole sends its
> hostname lookups there, so anything else loses every device name) and that Unbound's
> Network Interfaces setting is still **MGMT_Only**.

### Step 3: Set DHCP DNS Option

Tell DHCP clients to use both Pi-holes for DNS.

**Navigation**: Services → Dnsmasq DNS & DHCP → DHCP options → **+**

| Setting | Value |
|---------|-------|
| Interface | Any |
| Type | Set |
| Option | `dns-server [6]` |
| Value | `192.168.10.10,192.168.10.11` |
| Description | Pi-hole DNS servers (primary, backup) |

> **No public fallback**: `8.8.8.8` was removed from this option. Clients don't reliably
> try servers in order, so a public resolver here lets them bypass Pi-hole. If both
> Pi-holes are down, DNS fails rather than going unfiltered.

Click **Save** → **Apply**

### Step 4: Create Pi_hole_DNS Alias

**Navigation**: Firewall → Aliases → **+**

| Setting | Value |
|---------|-------|
| Name | `Pi_hole_DNS` |
| Type | Host(s) |
| Content | `192.168.10.10`, `192.168.10.11` |
| Description | Pi-hole DNS servers |

Click **Save** → **Apply Changes**

This alias is referenced in the firewall rules (see [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md)).

### Step 5: Verify DHCP Static Leases

Pi-holes use static IPs set by NixOS, but adding static leases in OPNsense improves hostname
visibility in DHCP logs.

**Navigation**: Services → Dnsmasq DNS & DHCP → Hosts → **+**

| Field | Primary | Backup |
|-------|---------|--------|
| MAC | (from `ip link show eth0` on Pi) | — |
| IP | `192.168.10.10` | `192.168.10.11` |
| Hostname | `pihole01` | — (vm02 holds .11 statically; no entry) |

Click **Save** → **Apply**

### Step 6: Enable Host Discovery (26.1)

OPNsense 26.1 adds automatic host discovery to help resolve DHCP hostnames in Pi-hole logs.

**Navigation**: Services → Host Discovery

- **Enable**: ✓
- **Scan network**: `192.168.0.0/20` (Secure_Net supernet)

Click **Save** → **Apply**

This supplements Pi-hole's conditional forwarding — hostname data pushed to OPNsense's
internal DNS becomes resolvable via the `192.168.0.0/16 → 192.168.10.1` conditional
forwarding rule already configured in NixOS.

---

## Part 2: Tailscale Admin Configuration

After Pi-holes join the tailnet (handled by NixOS):

1. Go to `https://login.tailscale.com/admin/machines`
2. For each Pi-hole:
   - Verify machine name matches `pihole01` / `vm02`
   - **Edit tags** → add `tag:device`
   - **Disable key expiry**

### Configure Pi-hole as Tailscale DNS

**Navigation**: Tailscale Admin → DNS → Settings

- **Global nameserver**: `192.168.10.10` (Pi-hole primary, accessible via subnet route)
- **Override local DNS**: ✓

This routes all Tailscale device DNS queries through Pi-hole even when remote.

---

## Part 3: Pi-hole Web Configuration

> Most settings are managed by NixOS. These are the items that need verification or
> occasional manual adjustment via the web UI.

Access via Tailscale (HTTPS — provided by `tailscale-serve-pihole.service`):

| Pi-hole | URL |
|---------|-----|
| Primary | `https://pihole01.warthog-royal.ts.net` |
| Backup | `https://vm02.warthog-royal.ts.net/admin` |

Or from SERVERS VLAN: `http://192.168.10.10`

> The web UI password is fetched from Bitwarden at boot by `pihole-set-password.service`.
> Do not set the password via the web UI — it will be overwritten on the next reboot.

### Verify DNS Listening Mode

**Navigation**: Settings → DNS → Interface settings

- Should show **"Permit all origins"** (set by NixOS as `listeningMode = "ALL"`)

### Verify Conditional Forwarding

**Navigation**: Settings → DNS → Advanced DNS settings → Reverse server

Should show per-VLAN entries (set by NixOS via `dns.revServers`):

| CIDR | Gateway | Domain |
|------|---------|--------|
| `192.168.1.0/24` | `192.168.1.1` | `mgmt.internal` |
| `192.168.10.0/24` | `192.168.10.1` | `servers.internal` |
| `192.168.11.0/24` | `192.168.11.1` | `wifi.internal` |
| `192.168.20.0/24` | `192.168.20.1` | `guest.internal` |
| `192.168.21.0/24` | `192.168.21.1` | `iot.internal` |
| `192.168.30.0/24` | `192.168.30.1` | `cailin.internal` |

FTL also adds `server=//<gateway>` for each entry, so bare names (`unifi`, which the
UniFi APs look up to find the controller) are answered by OPNsense too.

This allows Pi-hole to resolve PTR queries (reverse DNS) through each VLAN gateway,
giving client hostnames in query logs instead of bare IPs.

### Add/Update Blocklists

**Navigation**: Group Management → Adlists

NixOS manages these lists (do not add/remove here — NixOS owns them):

| Type | Name | URL |
|------|------|-----|
| Block | Hagezi Multi PRO (was Multi Normal, `multi.txt`, until 2026-12-20) | `https://gitlab.com/hagezi/mirror/-/raw/main/dns-blocklists/adblock/pro.txt` |
| Block | Hagezi Threat Intelligence Feeds (medium) | `https://raw.githubusercontent.com/hagezi/dns-blocklists/refs/heads/main/adblock/tif.medium.txt` |
| Block | Hagezi DoH/VPN/Proxy bypass | `https://raw.githubusercontent.com/hagezi/dns-blocklists/refs/heads/main/adblock/doh-vpn-proxy-bypass.txt` |
| Block | Hagezi DynDNS | `https://raw.githubusercontent.com/hagezi/dns-blocklists/refs/heads/main/adblock/dyndns.txt` |
| Block | Hagezi native Samsung / Roku / Apple | `https://raw.githubusercontent.com/hagezi/dns-blocklists/refs/heads/main/adblock/native.{samsung,roku,apple}.txt` |
| Block | Personal blocklist | `https://raw.githubusercontent.com/fkadriver/pihole-lists/main/block.txt` |
| Allow | Personal allowlist | `https://raw.githubusercontent.com/fkadriver/pihole-lists/main/allow.txt` |
| Block / Allow | The *other* Pi-hole's synced domains | `https://raw.githubusercontent.com/fkadriver/pihole-lists/main/<host>/{block,allow}.txt` |

The Hagezi Referral Native allowlist was removed on 2026-12-18. `pihole-ftl-setup` only ever adds
lists, so retired ones are listed in `removedLists` in `modules/pihole.nix`, which deletes them on
each start.

`pihole-ftl-setup` (which adds and removes the lists) re-runs on every rebuild that changes it, and
whenever `pihole-ftl` restarts (`RemainAfterExit` + `PartOf=pihole-ftl.service`, 2026-12-18).
Before that it was an inactive oneshot after boot, which a rebuild never restarts: list changes
silently waited for the next FTL restart, and vm02 never subscribed to pihole01's synced allowlist
until the unit was restarted by hand. If a list change ever seems not to apply, check
`systemctl status pihole-ftl-setup` shows `active (exited)` and restart it.

Note that Hagezi Multi Normal (checked before the 2026-12-20 move to Pro) blocks Doubleclick's ad-serving subdomains (`googleads.g.`, `stats.g.`,
`securepubads.g.`) but not bare `doubleclick.net` or `ad.doubleclick.net`; the latter is in the
personal blocklist.

To change the personal lists, edit `allow.txt` / `block.txt` in `fkadriver/pihole-lists` and push.
Pi-hole picks the change up at the next gravity update (weekly), or run Tools → Update Gravity.
From a shell, `sudo systemctl restart pihole-ftl-setup` does the same without a sudo password
(the setup unit ends with `pihole -g`; FTL keeps answering while it runs).

Pro is a trial (started 2026-12-20). If something breaks, allowlist the domain or switch
back to `multi.txt` in `modules/pihole.nix`. Cync LAN depends on Pi-hole answering
`cm.gelighting.com`, `cm-sec.gelighting.com` and `cm-ge.xlink.cn` with 192.168.21.21;
after any list change, check `dig @192.168.10.10 cm.gelighting.com +short`.

The `doh-vpn-proxy-bypass` list also contains `||tailscale.com^` (Tailscale is a VPN
provider), which blocked the Tailscale control plane and DERP relays for every client until
2026-12-20. The personal allowlist (`allow.txt` in `fkadriver/pihole-lists`) now has exact
entries for `tailscale.com`, `login`, `controlplane`, `log`, `api`, `pkgs`, `console` and `wwwv2` (the last two are the admin console, added 2026-12-21 after it was found blocked), `derp1`, plus the DERP relay hostnames
from `tailscale debug derp-map`. Pi-hole allow lists take exact domains only (ABP `||x^`
lines are ignored), so a new DERP relay hostname must be added there, or a regex allow
(`(^|\.)tailscale\.com$`) added in each Pi-hole's web UI (regexes aren't synced).

To add extra lists without NixOS managing them, use the web UI — they persist in `gravity.db`
but won't appear in `pihole.nix`. After adding: **Navigation**: Tools → Update Gravity → **Update**

### Pi-hole Groups for VLAN-Specific Filtering

Pi-hole groups allow different blocking rules per VLAN.

**Example: Block social media on GUEST only**

1. **Group Management → Groups**: Create group `Guest Network`
2. **Group Management → Clients**: Add `192.168.20.0/24` → assign to `Guest Network`
3. **Group Management → Adlists**: Add social media blocklist → assign to `Guest Network`
4. **Tools → Update Gravity**

SERVERS/WIFI_SECURE clients remain in `Default` group with standard blocking.

### Domain edits sync (web UI / phone app)

Pi-hole v6 has no change hook, so `modules/pihole-lists-sync.nix` (in `fkadriver/nixos`, imported
by `pihole.nix`) watches `/var/lib/pihole/gravity.db` with a systemd path unit, with a 15-minute
timer as backup. About 30 s after a domain is added, removed or toggled in the web UI or Pi-hole
Remote, it exports that host's domain entries to `<host>/` in `fkadriver/pihole-lists` and pushes
if anything changed:

| File | Contents |
|------|----------|
| `<host>/allow.txt`, `<host>/block.txt` | exact allow / deny entries; the other Pi-hole subscribes to these |
| `<host>/allow-regex.txt`, `<host>/block-regex.txt` | regex entries, record only (Pi-hole lists can't hold regexes) |

When the job sees that the other host's export changed, it runs `pihole -g`, so a domain added on
one Pi-hole is active on the other within about 6–20 minutes. Each host subscribes only to the
other's files, so deleting a domain takes effect on that host immediately.

Before running `pihole -g`, the job waits until the other host's commit is 330 s old:
`raw.githubusercontent.com` caches files for up to 5 minutes (`Cache-Control: max-age=300`), and
a gravity update right after the push downloaded the old copy (found in testing, 2026-12-18).
While it waits the unit stays active, so a domain edit on this host during that window is exported
by the next timer run instead of within 30 s.

Only individual domains are synced. A list *subscription* added in the app or web UI (Lists /
Adlists) is not exported; that is deliberate.

Pushes use Scott's own GitHub key (`~scott/.ssh/id_ed25519_github` from Bitwarden). By design no
other key, deploy key included, can write to the repo (the repo is public, so anyone can read it).
Commits show as Scott, with messages like `pihole01: domain list change (pihole-lists-sync)`.

Check or trigger it:

```bash
systemctl status pihole-lists-sync.path pihole-lists-sync.timer
sudo systemctl start pihole-lists-sync    # export now
git -C ~/.local/state/pihole-lists-sync log --oneline -5
sudo journalctl -u pihole-lists-sync -n 20   # pushes, cache waits, gravity updates
```

End-to-end test (2026-12-18): an allow added from Pi-hole Remote on pihole01 was pushed within
seconds, active on vm02 after the cache wait, and its removal propagated the same way.

---

## Verification

### Test from OPNsense

**Navigation**: Interfaces → Diagnostics → DNS Lookup

- Hostname: `google.com`
- Server: `192.168.10.10`
- Should resolve successfully

Or via SSH:
```bash
ssh scott@opnsense.warthog-royal.ts.net
drill google.com @192.168.10.10    # primary
drill google.com @192.168.10.11    # backup
```

### Test from a Client on Each VLAN

```bash
# Check DNS server assigned by DHCP
nslookup google.com
# Server should show 192.168.10.10

# Test ad blocking (bare doubleclick.net is not on the lists, see above)
nslookup googleads.g.doubleclick.net
# Should return the Pi-hole's own IP (192.168.10.10 or .11): blocking mode is IP
```

### Verify Source IPs in Pi-hole

**Navigation**: Dashboard → Query Log

Client IPs should show as `192.168.X.Y` (actual device IPs), not `192.168.1.1` (router IP).
If you see only the router IP, clients are not querying Pi-hole directly: check DHCP option 6 (Step 3) and that Unbound isn't listening on the VLAN gateways (Step 1).

### Test DNS Failover

```bash
# Stop primary temporarily
ssh scott@pihole01 sudo systemctl stop pihole-ftl

# From a client — should still resolve via backup (192.168.10.11)
nslookup google.com

# Re-enable primary
ssh scott@pihole01 sudo systemctl start pihole-ftl
```

---

## Checklist

```
[ ] Unbound listens on MGMT_Only + loopback only (not the VLAN gateways)
[ ] Dnsmasq DNS listen port = 5353 (Pi-hole hostname lookups)
[ ] Floating rules 850/860/870 enabled (13_FIREWALL_RULESET.md); 860 exempts Pi_hole_Sources
[ ] Each Pi-hole: unbound active, dig @127.0.0.1 -p 5335 pornhub.com +short = 0.0.0.0
[ ] DHCP option 6 = 192.168.10.10, 192.168.10.11 (no public fallback)
[ ] Pi_hole_DNS alias created
[ ] Host Discovery enabled (26.1)
[ ] Pi-hole primary resolves DNS (dig @192.168.10.10 google.com +short)
[ ] Pi-hole backup resolves DNS (dig @192.168.10.11 google.com +short)
[ ] Source IPs visible in Pi-hole query log (device IPs, not router IP)
[ ] Tailscale admin: pihole01 tagged tag:device, key expiry disabled
[ ] Tailscale admin: vm02 tagged tag:device, key expiry disabled
[ ] Tailscale DNS configured: global nameserver 192.168.10.10
[ ] Web UI accessible at https://pihole01.warthog-royal.ts.net
```

---

## Troubleshooting

**Devices not using Pi-hole**
1. Renew DHCP lease on device (`dhclient` or disconnect/reconnect)
2. Check `nslookup google.com` — server should be 192.168.10.10
3. Verify DHCP option 6 is set in Dnsmasq (Step 3)
4. Check firewall allows UDP/TCP 53 from client VLAN to 192.168.10.10

**Every lookup on one Pi-hole returns SERVFAIL (but the other works)**
1. `systemctl is-active unbound pihole-ftl` on the failing Pi-hole; restart `unbound` if needed.
2. `dig @127.0.0.1 -p 5335 example.com`: if that fails, test the path itself:
   `echo | openssl s_client -connect 1.1.1.3:853 -servername family.cloudflare-dns.com`
   should show a valid `cloudflare-dns.com` certificate. Failing means rule 860 isn't
   letting this host out (is its source in `Pi_hole_Sources`? vm02 sends from `.22`) or
   the gateway changed what it intercepts.
3. If FTL's DNSSEC is on (it shouldn't be), `. DNSKEY` over TCP/53 is what fails: see
   [Upstream DNS and the T-Mobile gateway](#upstream-dns-and-the-t-mobile-gateway).

**Pi-hole only shows router IP in query log (not device IPs)**
1. Clients must query Pi-hole directly: check DHCP option 6 (Step 3) on the device's lease.
2. Unbound must not listen on the VLAN gateways: Services → Unbound DNS → General →
   Network Interfaces = MGMT_Only. (Floating rule 850 blocks clients from it anyway.)

**Device names missing in Pi-hole (bare IPs only)**
1. Dnsmasq DNS must listen on `5353`: Services → Dnsmasq DNS & DHCP → General → Advanced
   → Listen port. Test: `dig @192.168.21.1 -p 5353 -x 192.168.21.30 +short` from a Pi-hole.
2. Check Pi-hole's reverse servers (Part 3) still point at `<gateway>#5353`.

**Dnsmasq listen port or Unbound interfaces reset after a firmware upgrade**
- Check Services → Dnsmasq DNS & DHCP → General → Advanced → Listen port (`5353`) and
  Services → Unbound DNS → General → Network Interfaces (MGMT_Only only).

**Pi-hole not blocking**
1. Run gravity update: `sudo pihole -g`, `sudo systemctl restart pihole-ftl-setup` (no password
   needed), or Tools → Update Gravity in the web UI
2. Verify blocklists show green checks: Group Management → Adlists
3. Check domain is not whitelisted

**Cannot reach Pi-hole web UI**
```bash
# Check FTL service (v6 — web UI is built into pihole-ftl, no separate lighttpd)
ssh scott@pihole01 systemctl status pihole-ftl
ssh scott@pihole01 sudo systemctl restart pihole-ftl

# Web UI also available via Tailscale HTTPS
# https://pihole01.warthog-royal.ts.net
```

**Password prompt missing or not accepted**
```bash
# Check pihole-set-password service
ssh scott@pihole01 sudo systemctl status pihole-set-password bitwarden-secrets-sync
# If bitwarden-secrets-sync failed, the age key may not be in .sops.yaml (see nixos repo docs)
# Restart the chain:
ssh scott@pihole01 sudo systemctl restart pihole-set-password pihole-ftl
```

**Conditional forwarding not resolving hostnames**
1. Verify per-VLAN reverse server entries in Settings → DNS → Advanced → Reverse server
2. OPNsense DHCP must have static leases with hostnames set (Services → Dnsmasq → Hosts)
3. 26.1: Enable Host Discovery for better hostname population

---

## Deploying Updates

From latitude or vm01 (builds locally, deploys over SSH):

```bash
# Both piholes sequentially (preferred)
cd ~/git/nixos
./scripts/deploy-piholes.sh

# Single pihole manual deploy
sudo nixos-rebuild switch --flake .#pihole01 \
  --target-host scott@pihole01 \
  --build-host localhost \
  --sudo
```

See `fkadriver/nixos` → `docs/pihole-deployment.md` for full bootstrap and first-time setup.

---

## Related Docs

- [03_VLAN_CONFIG.md](03_VLAN_CONFIG.md) — DHCP ranges per VLAN
- [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md) — DNS firewall rules (Pi_hole_DNS alias)
- `fkadriver/nixos` repo → `modules/pihole.nix` — NixOS configuration for pihole01 and vm02 (`modules/pihole-pi.nix` adds the Pi-only parts)
