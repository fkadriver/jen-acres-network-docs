# Upstream: Starlink behind the T-Mobile gateway

**Status: live since 2026-12-20.** The house has one WAN into OPNsense (`em0`). Behind it
the **T-Mobile 5G gateway sits inline**: Starlink plugs into one of the gateway's two
Ethernet ports and its other port goes to `em0`. The gateway does the failover itself,
Starlink while its link works and T-Mobile cellular when it doesn't. OPNsense sees one
WAN and one gateway, and can't tell which path is active.

```
Starlink (CGNAT 100.64.0.0/10; router in Bypass mode, inferred)
   └─► T-Mobile gateway, WAN port         failover: Starlink first, cellular if down
         └─ LAN port (192.168.12.0/24, gateway 192.168.12.1)
               └─► OPNsense em0 ("WAN"), DHCP lease 192.168.12.139, default via 192.168.12.1
```

This replaces two earlier descriptions in this doc that were wrong or out of date:
- Until 2026-12-20 this doc said Starlink was on `em2` and the T-Mobile gateway "has no
  Ethernet WAN-in port", so failover would live in an OPNsense gateway group with the
  gateway wired in beside Starlink. The gateway (an Arcadyan TMO-G4AR) does have two
  ports and can sit inline, so there is no OPNsense gateway group.
- Starlink was in fact on `em0`, not `em2`. `em2`'s last DHCP lease is from 2026-10-20 and
  carried the same address and gateway (`100.107.111.148` via `100.64.0.1`) that `em0`
  later held, so the cable moved on or after that day. The docs weren't updated.

The original plan is kept at the end for reference. Kinetic has been off since 2026-10-20.

## Which path is carrying traffic

OPNsense can't see it, so check from outside:

```bash
curl -s https://ipinfo.io/org     # AS14593 Space Exploration = Starlink
                                  # AS21928 T-Mobile USA      = cellular
```

Seen on 2026-12-20: egress was T-Mobile (Kansas City) while the gateway rebooted for a
firmware update, then went back to Starlink (Omaha) within minutes of it returning.
`traceroute 1.1.1.1` from the firewall shows `192.168.12.1` (the gateway) and then, on
Starlink, `100.64.0.1` (Starlink's CGNAT gateway), which also means the Starlink router
is in Bypass mode (otherwise the second hop would be a private Starlink-router address;
inferred from the trace, not checked on the router). Failover was cable-pull tested on
2026-12-20, see below.

## Failover test, 2026-12-20

Starlink's cable was unplugged from the gateway, left for a few minutes, then plugged back
in. Measured from airbook (WiFi_Secure) through the firewall. The watch started after the
unplug, so the outage before it is not captured.

| | Starlink | T-Mobile cellular (gateway failover) |
|---|---|---|
| Egress (`ipinfo.io/org`) | AS14593, Omaha | AS21928, Kansas City |
| Ping to `1.1.1.1`, avg (min to max) | 24.3 ms (19.5 to 29.6, 6 pings, 0% loss) | 292 ms (169 to 420, 8 pings, 0% loss) |
| `api.github.com` total time | 0.19 to 0.24 s | 0.55 to 3.7 s (5 samples) |
| TCP connect / TLS to GitHub | 0.05 to 0.10 s / 0.12 to 0.17 s | 0.10 to 0.12 s / 0.41 to 2.1 s |
| 5 MB download (Cloudflare) | 0.65 s, about 7.6 MB/s | 318 KB in 40 s (timed out), about 8 KB/s |
| First page loads right after the switch | n/a | GitHub 3.0 s, NixOS cache 2.5 s, Bitwarden 8.0 s, Tailscale login 3.6 s |

- **Switch to cellular:** no answer 3 s after the watch started, T-Mobile egress at 7 s.
- **Switch back to Starlink:** within 9 s of the first sample after replugging. The Starlink
  router needed no real boot, since only the cable between it and the gateway had been out.
- **OPNsense never noticed:** `em0` kept its `192.168.12.139` lease and the default route
  via `192.168.12.1`. The Pi-holes, the DNS lockdown rules (direct `8.8.8.8:53` and DoH
  still blocked), Tailscale and syslog to vm02 all kept working on cellular.
- **Cellular signal during the test** (gateway status JSON): 4G band 12, 4 bars, RSRP -95
  to -97 dBm, RSRQ -7, SINR 9 to 12. That looks fine on paper but throughput was very low,
  so the limit may be the low band or cell congestion, not signal strength.
- **Verdict:** cellular is fine for DNS, chat and small pages and poor for anything bulky
  (updates, backups, Wazuh, photo sync). A long Starlink outage would make those crawl.
  Better antennas for the gateway are planned (Scott, 2026-12-20); repeat the throughput
  test afterwards. One short test, so treat the numbers as a rough baseline.

## DNS interception by the gateway

Found 2026-12-20, a few hours after the gateway went inline. **The T-Mobile gateway
transparently intercepts all DNS on port 53**, UDP and TCP, whatever the destination.

Evidence:
- A query to `192.0.2.55` (reserved test address, nothing behind it) returns real answers
  over UDP (2 ms) and TCP, and a TCP connect to `:53` succeeds while `:80` doesn't. Same
  result from the firewall itself, which has no redirect rules.
- A capture on `em0` (WAN side, after NAT) showed the "resolver" answering the SYN 0.7 ms
  after it was sent, then closing the connection (`FIN`) right after the query. TCP
  timestamps from `1.1.1.3` and `1.1.1.1` came from one continuous clock: one device
  impersonating every resolver.
- `pornhub.com` asked of `1.1.1.3` returned a real address; before the gateway went inline
  Cloudflare Family returned `0.0.0.0`.
- DNS over TLS is untouched: `1.1.1.3:853` presents Cloudflare's real `cloudflare-dns.com`
  certificate, and an address with nothing behind it doesn't answer on 853.

Effects:
- **DNSSEC broke.** Large answers (the root DNSKEY set) come back truncated over UDP and the
  TCP retry is closed, so a validator never gets the keys. The Pi-holes SERVFAILed every
  name once their cached keys expired (vm02 first), and so did `systemd-resolved` on vm01 and
  latitude (`failed-auxiliary`). That is probably why airbook had to fall back to a phone
  hotspot around 11:00; pihole01 kept answering from its cache until the fix.
- **The Cloudflare Family filtering stopped applying**, since the gateway answered instead.
- **OPNsense can't see any of this**: the gateway's own answers look like normal DNS.

What was done (all 2026-12-20):
- Pi-hole DNSSEC validation off, then a loopback-only **Unbound DoT forwarder on each
  Pi-hole** to Cloudflare Family on 853, with OPNsense rule 860 exempting the Pi-holes. Family
  filtering and DNSSEC data both work again. See
  [06_PIHOLE_SETUP.md](06_PIHOLE_SETUP.md#upstream-dns-and-the-t-mobile-gateway).
- `systemd-resolved` DNSSEC off on every NixOS host (`modules/tailscale.nix`).
- Anything else that sends port-53 queries to another resolver now gets the gateway's own
  answers; rule 850 blocks that for LAN clients, but the gateway would answer if it didn't.

Not checked: whether the gateway has a setting for it (a DNS proxy or content filter, or IP
passthrough, which would put OPNsense in front of the real internet). Its admin UI at
`http://192.168.12.1` needs the login on its label and is reachable only from the firewall.

## OPNsense configuration

| Item | State |
|---|---|
| `em0` / `WAN` | DHCP from the gateway (`192.168.12.139/24`, 7-day lease). "Block private networks" must stay **off**, since the address is private. "Block bogons" is on and works. |
| Gateway `WAN_DHCP` (`em0`) | **Monitoring disabled** (2026-12-20). With one path there is nothing to compare, and a monitor can't see which upstream the gateway is using. Its old monitor `192.168.254.254` was Kinetic's modem, so it showed "down, 100% loss" while traffic flowed. No gateway is flagged as the system default: the default route comes from `em0`'s DHCP lease. |
| `em2` / `STARLINK` | **Disabled** (2026-12-20), still assigned, nothing plugged in, kept for future use. Its gateway `STARLINK_DHCP` is disabled too. Re-enable under Interfaces → STARLINK. |
| `em3` / `MGMT_Only` | Break-glass port, unchanged. |
| Outbound NAT | Hybrid, automatic rules for `em0`. |
| Firewall | Rule 1100 no longer includes WAN (2026-12-20). Rule 1200 ("block clients from `WAN net`") now blocks `192.168.12.0/24`, the gateway's LAN, so clients can't reach the gateway's admin page. See [13_FIREWALL_RULESET.md](13_FIREWALL_RULESET.md). |

Side effects of the inline setup:
- **Double NAT** (Starlink CGNAT plus the gateway's NAT): no inbound connections. The WAN
  rule allowing Tailscale UDP 41641 (rule 1300) can't help direct connections from
  outside, so remote tailnet peers probably fall back to DERP relays. Peers on the LAN
  still connect directly. Remote latency hasn't been measured.
- **`192.168.12.0/24` overlaps the `192.168.0.0/20` secure supernet.** The gateway can't
  move it, so since 2026-12-21 `Secure_Net` is narrowed to `192.168.1.0/24` + `192.168.8.0/22` (+ Tailscale) and excludes it (see
  [13_FIREWALL_RULESET.md](13_FIREWALL_RULESET.md#aliases)). Since the same day,
  the firewall advertises only `192.168.1.0/24` + `192.168.8.0/22` to Tailscale, so it's out of
  the tailnet routes too.
- The gateway's DHCP offers itself (`192.168.12.1`) as DNS. The firewall's own resolver
  did not pick it up, so DNS is still its own Unbound plus the two Pi-holes.
- The gateway's web UI is at `http://192.168.12.1` and is reachable from the firewall
  only. Its status JSON (`/TMI/v1/gateway?get=all`) answers without a login and includes
  the cellular signal: on 2026-12-20, 4G band 12, 4 bars, RSRP -97 dBm.
- The cellular plan caps usage at 100 hours a month (130 GB), per the original plan.
- **Hardware** (from the label): Arcadyan TMO-G4AR, HW R01, made 2024 week 28, FCC ID
  `RAXTMOG4AR`, 15 V 3 A (45 W max). Admin user `admin`; the password is on the label.
  The account and device identifiers are in the private repo's `STRUCTURE.md`.
- **Gateway Wi-Fi stays on, 5 GHz only, at 25% transmit power** (2.4 GHz off; set 2026-12-21 through the
  gateway's API; the web UI doesn't show it). The LAN subnet `192.168.12.0/24` can't be
  changed on firmware 1.00.20. Details are in the private repo's `STRUCTURE.md`.
- **What the gateway's API exposes** (`/TMI/v1`, firmware 1.00.20, checked 2026-12-21):
  read-only status (device, cell signal and tower, SIM, clients, uptime) and one writable
  setting, the Wi-Fi configuration (radios, power, channel, SSID). It can also trigger a
  Wi-Fi reset, a firmware update and a reboot. It has **no** settings for the LAN subnet, DHCP,
  DNS (so the interception stays), port forwarding, passthrough or bridge mode, band locking,
  or choosing Starlink vs cellular. The device summary (`gateway?get=all`) answers
  without a login; the rest needs the admin login. The cell telemetry includes the gateway's
  GPS position. The full endpoint table is in the private repo's `STRUCTURE.md`.

## Open items

- [x] Cable-pull failover test (2026-12-20): flips to T-Mobile in about 7 s and back in
      about 9 s. Numbers above.
- [ ] Better antennas for the T-Mobile gateway, then repeat the cellular throughput test.
- [x] Home Assistant monitor for the T-Mobile failover (2026-12-20, `homeassist` repo,
      commit `a5f3774`, CI passed): `sensor.internet_provider` (ipinfo.io every 2 min),
      `sensor.internet_path`, `binary_sensor.internet_on_cellular_backup`, an iPhone push
      on each switch, and a closet dashboard section. Check on the live instance.
- [ ] Look in the gateway's admin UI for a DNS proxy, content filter or IP passthrough
      setting (see "DNS interception by the gateway").
- [ ] DNSSEC: vm02's FTL is the canary (on since 2026-12-20; validation works through the
      DoT forwarder, details in [06_PIHOLE_SETUP.md](06_PIHOLE_SETUP.md)). After a day or two,
      decide on pihole01 and `systemd-resolved` (still off on every NixOS host).
- [ ] Rebuild OTworkstation (its `systemd-resolved` still has DNSSEC on).
- [ ] Decide whether to flag `WAN_DHCP` as the system default gateway, so the default
      route doesn't depend only on `em0`'s DHCP lease.
- [ ] ~~Consider moving the gateway's LAN off `192.168.12.0/24`~~: not possible, firmware 1.00.20 has no LAN settings (checked 2026-12-21). Any fix has to be on the OPNsense side: `Secure_Net` excludes it since 2026-12-21. The Tailscale route advertisement still includes it.
- [ ] Confirm the Starlink router is in Bypass mode.
- [ ] Remote Tailscale throughput/latency through the double NAT.
- [ ] Confirm the T-Mobile plan price and cap with the account (the $10/mo discount was
      never confirmed in the original plan).
- [x] Kinetic off (2026-10-20); T-Mobile gateway inline and carrying failover (2026-12-20).

## Reference: Starlink interface settings (from when it was on `em2`)

Starlink's CGNAT range (100.64.0.0/10) can look like private/bogon space to OPNsense. When
Starlink was on `opt9`/`em2`, both "Block private networks" and "Block bogon networks"
were turned off; the doc warned the interface would silently lose connectivity otherwise.
`em0` has "block bogons" on and worked that way even when it held Starlink's CGNAT
address (2026-10 to 2026-12), so the warning may be out of date for this OPNsense
version; it was written against the old setup. If Starlink is ever plugged straight into
an OPNsense port again, turn both off anyway, as that is the safe setting. Starlink's router must be in Bypass
mode (IP passthrough), or OPNsense gets a private lease from the Starlink router.

<details>
<summary>Superseded: original plan (2026-10-08, T-Mobile as a second OPNsense WAN)</summary>

Kept for the research. It assumed the gateway had no WAN-in port and that failover lived
in OPNsense; neither turned out to be true, and none of this was implemented.

#### Original plan text

Tracking the plan to add T-Mobile Home Internet Backup (cellular) as pure Tier2
failover behind Starlink. Research done 2026-10-08, revised same day after confirming
how T-Mobile's gateway actually works.

##### Decision: T-Mobile's own gateway, no third-party router

**Using T-Mobile Home Internet Backup's included gateway directly** — no third-party
cellular router. Scott is already a T-Mobile customer, so this should land at
**$10/mo** (vs. $20/mo standalone), with 100 hrs/mo (130GB) uncapped 5G.

This **replaces an earlier RUTX50 (passthrough router) plan**. Researched and
confirmed:

- **The T-Mobile gateway has no Ethernet WAN-in port — it's LAN-out only**, like a
  basic cellular modem. It cannot take Starlink as an input and fail over on its own;
  it isn't designed to sit "in front of" another connection.
- **It also has no bridge/IP-passthrough mode** — unlike the old Kinetic T3200
  pattern. It's SIM-locked to T-Mobile's own hardware too, so a third-party router
  (RUTX50 or otherwise) can't use the T-Mobile SIM anyway.
- **Conclusion: all failover logic lives in OPNsense**, not in the cellular gateway —
  a Tier1 (Starlink) / Tier2 (cellular) gateway group, with the T-Mobile gateway's LAN
  port plugged into OPNsense's `em0` as a new `CELLULAR` interface instead of a
  passthrough-mode RUTX50.
- **Accept double-NAT** on the cellular path: T-Mobile gateway NATs, then OPNsense
  NATs again behind it. Fine for an idle, outbound-only failover link (no inbound
  hosting over cellular). `em0`/`CELLULAR` will get a private DHCP address from the
  T-Mobile gateway — apply the same "uncheck block private/bogon networks" fix already
  used for Starlink's CGNAT'd `opt9`.
- This also **eliminates the RUTX50 purchase** (~$300–350 saved); the hardware
  comparison below is now moot for this plan and kept only for reference should
  T-Mobile Home Internet Backup fall through (e.g. poor signal at the house).

<details>
<summary>Superseded hardware comparison (own-router + passthrough approach)</summary>

| Device | Price | Verdict |
|---|---|---|
| Teltonika RUTX50 | ~$300–350 | Was leading candidate for a passthrough-mode router approach. No longer needed — T-Mobile's SIM won't work in it anyway. |
| Peplink MAX BR1 Mini/Pro 5G, B One 5G | ~$500+ | More polished, adds SpeedFusion bonding — likely more than needed for pure backup. |
| GL.iNet Spitz AX (GL-X3000) | ~$170–200 | Cheapest, OpenWrt-based, but bridge/passthrough mode reported experimental. |
| USB/mini-PCIe LTE modem in the Protectli itself | varies | Protectli's backup-WAN guidance targets their Vault line; the FW41 doesn't have that slot. |
| ConnecTen (connecteninternet.com) | $99 hardware + $100/mo unlimited, or $20/day then $11/day | Bundled router+SIM+plan, MiFi/travel-hotspot oriented. No evidence of passthrough support; ~4-5x the cost of T-Mobile Home Internet Backup. |
| Own SIM in a third-party router (Visible, Tello, Boost, etc.) | ~$25/mo | More carrier flexibility, but moot without a passthrough-capable router in the mix. |

</details>

Signal strength at the house confirmed acceptable (2026-10-08). **Confirmed directly
by Scott (2026-10-20):** connection runs through T-Mobile's gateway (referred to as the
"4G router"); it only kicks in when Starlink is down — automatic failover only, never
shares load, matching the Tier1/Tier2 plan below; capped at 100 hours/month, matching
the 100 hrs/mo (130GB) figure above.

**Still to confirm:** whether the $10/mo voice-line discount applies automatically to
Scott's existing T-Mobile account/line, or requires a separate sign-up step.

##### OPNsense changes required (not yet implemented)

This is a restructuring of the current Starlink-only setup above, not just an
addition:

- **`em0` is freed up (Kinetic turned off 2026-10-20)** — repurpose as `CELLULAR`
  interface once the T-Mobile gateway's LAN port is wired in. It will hand back a
  private DHCP address (double-NAT, confirmed above) — apply the same "uncheck block
  private/bogon networks" gotcha documented above for Starlink's `opt9`.
- **New gateway `CELLULAR_DHCP`** — monitor IP TBD (pick something the carrier doesn't
  filter; Kinetic's ICMP-filtering surprise on the old `WAN_DHCP` is the cautionary
  example here).
- **Starlink (`STARLINK_DHCP`) stays Tier 1 alone.** `CELLULAR_DHCP` goes in at
  **Tier 2** — different tiers fail over only, they never share load, per the tier
  semantics in the "Prior setup" section above.
- **New Tier1/Tier2 failover group** (e.g. `STARLINK_FAILOVER`) on the same six client
  "allow to any" rules (LAN, WiFi_Secure, GUEST, SERVERS, HomeAssist, Cailin — see
  [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md)) — not a 50/50 balance like the old
  `WAN_BALANCE` group.
- **Revisit the system-default-gateway gap.** That gap (no `gw_switch_default`) was
  accepted while Kinetic was still a second physical ISP link; once there's a real
  Tier2 failover candidate again, losing Starlink should also fail over the router's
  own Tailscale/DNS/NTP traffic, not just client traffic — worth fixing as part of this
  change.
- Outbound NAT (Hybrid/`snat_mode`) should auto-cover the new interface the same way it
  did for `em2` — verify, don't assume.
- Sticky connections (`lb_use_sticky`) are already on network-wide; no change needed.

##### Open questions / next steps

- [x] Test T-Mobile cellular signal strength at the house — confirmed acceptable
      (2026-10-08).
- [ ] Sign up for T-Mobile Home Internet Backup; confirm $10/mo (not $20/mo) applies
      to Scott's existing account/line.
- [x] Kinetic/Windstream turned off (2026-10-20).
- [ ] Wire T-Mobile gateway's LAN port into freed `em0` (no passthrough config — it's
      a standalone double-NAT device; see decision above).
- [ ] Rebuild OPNsense gateway/group config per above.
- [ ] Decide on `gw_switch_default` fix for router's own traffic.
- [ ] Live failover test (pull Starlink, confirm cellular picks up) — same cable-pull
      verification pattern used for Starlink/Kinetic above.
- [ ] Update `STRUCTURE.md`'s WAN description once implemented.

</details>

## Prior setup: Starlink + Kinetic load balancing (2026-09-30 to 2026-10-20)

For reference, in case multi-WAN comes back in a similar shape — this is what was
implemented, verified, and then removed:

- Two gateways, `STARLINK_DHCP` (monitor `1.1.1.1`) and `WAN_DHCP` (monitor
  `192.168.254.254`, Kinetic's own modem — **Kinetic filters outbound ICMP to public
  destinations**, so a public monitor IP showed sustained 100% loss despite real
  HTTPS traffic working fine; monitoring the ISP's own directly-connected gateway is
  the standard fix for that), both weight 1 for an even 50/50 split.
- A `WAN_BALANCE` gateway group, both members at Tier 1 (equal tier = load-balance;
  different tiers would only fail over).
- The same 6 client-network rules had `Gateway = WAN_BALANCE` set, compiling into pf
  as `route-to { (em0 ...), (em2 ...) } round-robin sticky-address`.
- Tailscale/management traffic and DMZ were deliberately kept off the balanced group.
- Verified via two live cable-pull tests (the first of which exposed that `WAN_DHCP`
  had no active monitor at all, fixed before the second confirmed correct
  down/recovery detection in `/var/log/gateways/latest.log`).
- Known limitation at the time: no system-default-gateway failover was configured, so
  a Kinetic outage would've dropped the router's own Tailscale/SSH reachability even
  though client traffic correctly shifted to Starlink-only. Moot now that Starlink is
  the system default outright.
