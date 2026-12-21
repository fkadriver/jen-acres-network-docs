# OPNsense Network Configuration Guide

## Network Design Overview

**Supernet Architecture:**
- **Secure_Net**: 192.168.1.0/24 + 192.168.8.0/22 + Tailscale (MGMT, SERVERS, WIFI_SECURE; was 192.168.0.0/20 until 2026-12-21)
- **Unsecure_Net**: 192.168.16.0/20 (GUEST, HomeAssist, Cailin)

**Key Design Feature**: All VLANs trunk through em1 on the Protectli to the Aruba switch. em3 is a dedicated, isolated break-glass port. em2 carries the Starlink secondary WAN (see [10_STARLINK_MULTIWAN.md](10_STARLINK_MULTIWAN.md)) — not a VLAN.
- **em1** → Aruba 2530-24G switch (single trunk, all VLANs)
- **em2** → Starlink secondary WAN (`opt9`)
- **em3** → Break-glass emergency access only (isolated /29, NOT in use for VLANs)

| Network | Interface | Physical | Purpose | Supernet | Gateway | DHCP Range |
|---------|-----------|----------|---------|----------|---------|------------|
| 192.168.1.0/24 | MGMT_LAN | em1 (native) | Management | Secure_Net | 192.168.1.1 | None (static) |
| 192.168.10.0/24 | SERVERS | em1 (VLAN 10) | Server Infrastructure | Secure_Net | 192.168.10.1 | 10.100-10.250 |
| 192.168.11.0/24 | WIFI_SECURE | em1 (VLAN 11) | Wireless Secured | Secure_Net | 192.168.11.1 | 11.100-11.250 |
| 192.168.20.0/24 | GUEST | em1 (VLAN 20) | Guest Access | Unsecure_Net | 192.168.20.1 | 20.100-20.250 |
| 192.168.21.0/24 | HomeAssist | em1 (VLAN 21) | HomeAssist/IoT | Unsecure_Net | 192.168.21.1 | 21.129-21.254 |
| 192.168.30.0/24 | Cailin | em1 (VLAN 30) | Personal (Cailin) | Unsecure_Net | 192.168.30.1 | 30.100-30.250 |
| 192.168.250.0/24 | DMZ | em1 (VLAN 250) | DMZ — router-managed, internet DNS, no internal access | — | 192.168.250.1 | 250.100-250.250 |
| 192.168.99.0/29 | MGMT_Only | em3 (isolated) | Break-glass emergency | — | 192.168.99.1 | 99.2-99.6 |

> Note: `192.168.254.0/24` is the **WAN-side** subnet Kinetic's modem hands to `em0`
> (see [10_STARLINK_MULTIWAN.md](10_STARLINK_MULTIWAN.md)) — it is unrelated to DMZ
> despite an older version of this doc set conflating the two.

## Physical Topology

```
    T3200 Kinetic
    (DSL Modem)
         │
         │  (direct — bridge/passthrough mode; see research/T3200_bridge_mode.md)
         │
                    ┌───────────────────────────────────┐
                    │      Protectli FW41 Router        │
                    │          192.168.1.1              │
                    │                                   │
    WAN ───em0──────┤  WAN (IP from T3200 / ISP)        │
     (Intel I211)   │                                   │
                    │   em1: VLAN Trunk                 │
    Aruba──em1──────┤   Native: VLAN 1 (MGMT)          │
     (Intel I211)   │   Tagged: 10, 11, 20, 21, 30, 250 │
                    │                                   │
                    │   em2: Starlink secondary WAN     │
                    │       (opt9 — see 10_STARLINK_MULTIWAN.md) │
                    │                                   │
    [Break-Glass]   │   em3: 192.168.99.1/29            │
    Laptop──em3─────┤   (isolated — not for VLANs)     │
     (Intel I211)   │   DHCP: .2-.6 (5 addrs max)      │
                    └───────────────────────────────────┘
                         │
              ┌──────────┘
              │
    ┌─────────▼──────────────────────────────────────────┐
    │      HPE Aruba 2530-24G PoE+  (J9773A)             │
    │              192.168.1.2                            │
    ├─────────────────────────────────────────────────────┤
    │ Port 1:  Trunk → em1 (VLANs 1,10,11,20,21,30,250)  │
    │ Port 2:  NAS01         (VLAN 10)                    │
    │ Port 3:  Pi-hole Primary (VLAN 10)                  │
    │ Port 4:  VM01          (VLAN 10)                    │
    │ Port 5:  Pi-hole Backup  (VLAN 10)                  │
    │ Port 7:  NAS01 iDRAC   (VLAN 10)                    │
    │ Port 13: U6Basement PoE+ (VLAN 10+11+20+21)        │
    │ Port 14: U6MainLevel PoE+(VLAN 10+11+20+21)        │
    │ Port 23: Available     —                            │
    │ Port 24: Mgmt Laptop   (VLAN 1)                    │
    │ Port 25: NetGear (SFP) (VLAN 30 native)            │
    └─────────────────────────────────────────────────────┘
```

## Step-by-Step Network Configuration (From Scratch)

### Prerequisites
- OPNsense installed and accessible (see [01_OPNSENSE_INSTALLATION.md](01_OPNSENSE_INSTALLATION.md))
- Connected via **em1** (directly or through the Aruba switch) for initial configuration — em3 break-glass is configured in [01_OPNSENSE_INSTALLATION.md](01_OPNSENSE_INSTALLATION.md)
- Aruba 2530-24G switch configured with VLANs (see [04_SWITCH_CONFIG.md](04_SWITCH_CONFIG.md))

---

## Phase 1: Create VLANs

**Navigation**: Interfaces → Devices → VLAN

Create VLANs for all tagged networks. **Use `em1` as the parent interface**.

**IMPORTANT**: Do NOT create VLAN 1. em1 already carries VLAN 1 traffic natively (it is the LAN/MGMT interface).

### VLAN 10 - Servers
- **Parent Interface**: em1
- **VLAN tag**: 10
- **Description**: SERVERS
- Click **Save**

### VLAN 11 - WiFi Secure
- **Parent Interface**: em1
- **VLAN tag**: 11
- **Description**: WIFI_SECURE
- Click **Save**

### VLAN 20 - Guest
- **Parent Interface**: em1
- **VLAN tag**: 20
- **Description**: GUEST
- Click **Save**

### VLAN 21 - HomeAssist
- **Parent Interface**: em1
- **VLAN tag**: 21
- **Description**: HomeAssist
- Click **Save**

### VLAN 30 - Cailin
- **Parent Interface**: em1
- **VLAN tag**: 30
- **Description**: Cailin
- Click **Save**

### VLAN 250 - DMZ
- **Parent Interface**: em1
- **VLAN tag**: 250
- **Description**: DMZ
- Click **Save**

**Verify**: You should see 6 VLANs listed: `em1_vlan10`, `em1_vlan11`, `em1_vlan20`, `em1_vlan21`, `em1_vlan30`, `em1_vlan250`

---

## Phase 2: Assign All Interfaces

**Navigation**: Interfaces → Assignments

You should already see WAN (em0) and LAN (em1) assigned. LAN is already assigned to em1 from the initial console configuration. No reassignment needed. Add the VLAN interfaces below.

**Add SERVERS (VLAN 10):**
1. **Device**: Select `em1_vlan10` (or `vlan 0.10 on em1`)
2. Click **Add**

**Add WIFI_SECURE (VLAN 11):**
1. **Device**: Select `em1_vlan11`
2. Click **Add**

**Add GUEST (VLAN 20):**
1. **Device**: Select `em1_vlan20`
2. Click **Add**

**Add HomeAssist (VLAN 21):**
1. **Device**: Select `em1_vlan21`
2. Click **Add**

**Add DMZ (VLAN 250):**
1. **Device**: Select `em1_vlan250`
2. Click **Add**

Also add the Tailscale interface (`tailscale0`, once the `os-tailscale` plugin is
installed — see [02_TAILSCALE_SETUP.md](02_TAILSCALE_SETUP.md)) and em3 (break-glass,
already done in [01_OPNSENSE_INSTALLATION.md](01_OPNSENSE_INSTALLATION.md)).

> **OPT numbering isn't fixed**: OPNsense assigns `opt1`, `opt2`, etc. in whatever
> order you add interfaces — it is **not** guaranteed to match the table below on a
> fresh install. The table reflects this system's current live mapping (useful as a
> reference when using the web UI), not a sequence to reproduce exactly. What matters
> functionally is the VLAN tag and description, both of which this guide gets right.

| Interface | Identifier | Device |
|-----------|------------|--------|
| [WAN]     | wan        | em0 |
| [LAN]     | lan        | em1 — Native VLAN 1 (MGMT_LAN) |
| [WiFI_Secure] | opt1   | em1 VLAN 11 (WIFI_SECURE) |
| [GUEST]   | opt2       | em1 VLAN 20 (GUEST) |
| [SERVERS] | opt3       | em1 VLAN 10 (SERVERS) |
| [Tailscale] | opt4     | tailscale0 (Tailscale VPN) |
| [HomeAssist] | opt5    | em1 VLAN 21 (HomeAssist) |
| [MGMT_Only] | opt6     | em3 — Break-glass *(configured in 01_OPNSENSE_INSTALLATION.md)* |
| [Cailin]  | opt7       | em1 VLAN 30 (Cailin) |
| [DMZ]     | opt8       | em1 VLAN 250 (DMZ) |
| [STARLINK] | opt9      | em2 (Starlink secondary WAN — see [10_STARLINK_MULTIWAN.md](10_STARLINK_MULTIWAN.md)) |

Click **Save**

---

## Phase 3: Configure Each Interface

### LAN (MGMT - Native VLAN 1 on em1)

**Navigation**: Interfaces → LAN

- **Description**: MGMT_LAN
- **IPv4 address**: 192.168.1.1
- **Subnet mask**: 24

Click **Save** → **Apply Changes**

### SERVERS (VLAN 10)

**Navigation**: Interfaces → [the OPT slot you added SERVERS as — see table above]

- **Enable**: ✓
- **Description**: SERVERS
- **IPv4 Configuration Type**: Static IPv4
- **IPv4 address**: 192.168.10.1 / 24

Click **Save** → **Apply Changes**

### WIFI_SECURE (VLAN 11)

- **Enable**: ✓
- **Description**: WIFI_SECURE
- **IPv4 address**: 192.168.11.1 / 24

### GUEST (VLAN 20)

- **Enable**: ✓
- **Description**: GUEST
- **IPv4 address**: 192.168.20.1 / 24

### HomeAssist (VLAN 21)

- **Enable**: ✓
- **Description**: HomeAssist
- **IPv4 address**: 192.168.21.1 / 24

### Cailin (VLAN 30)

- **Enable**: ✓
- **Description**: Cailin
- **IPv4 address**: 192.168.30.1 / 24

### DMZ (VLAN 250)

- **Enable**: ✓
- **Description**: DMZ
- **IPv4 address**: 192.168.250.1 / 24

> **DMZ firewall**: Block all traffic from 192.168.250.0/24 to Secure_Net (192.168.0.0/20) and Unsecure_Net (192.168.16.0/20). Allow WAN-bound traffic only. See [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md).

---

## Phase 4: Configure DHCP Services (Dnsmasq)

OPNsense uses **Dnsmasq** for DHCP. DNS is handled by Pi-hole (Dnsmasq DNS port is disabled).

### Step 1: Enable Dnsmasq DHCP

**Navigation**: Services → Dnsmasq DNS & DHCP → General

Switch **Advanced options** dropdown to **"Advanced"**.

#### DNS Section
- **Listen port**: `0` (disables DNS — Pi-hole handles DNS)
- **DNSSEC**: ☐ Unchecked

#### DHCP Section
- **DHCP FQDN**: ✓ Checked
- **DHCP default domain**: `internal`
- **DHCP local domain**: ✓ Checked

Click **Save** → **Apply**

### Step 2: Configure DHCP Ranges

**Navigation**: Services → Dnsmasq DNS & DHCP → DHCP ranges

**Domains (2026-12-06):** every range uses domain type **Interface** and a
`<net>.internal` domain, and each host entry carries its network's domain, so every
device resolves as `<name>.<net>.internal` (and by bare name) through Pi-hole, which
forwards each domain to Dnsmasq on 5353 ([06_PIHOLE_SETUP.md](06_PIHOLE_SETUP.md)).
Devices with a static IP and no DHCP (the switches) are host entries with an IP and no
MAC. Pi-hole keeps no LAN names of its own.

| Network | Domain | Was |
|---------|--------|-----|
| MGMT_LAN | `mgmt.internal` | `local` |
| SERVERS | `servers.internal` | `local` |
| WiFI_Secure | `wifi.internal` | `wifi.local` |
| GUEST | `guest.internal` | `guest.local` |
| HomeAssist | `iot.internal` | `iot.lan` |
| Cailin | `cailin.internal` | `cailin.lan` |
| DMZ | `dmz.internal` | `dmz` |
| MGMT_Only | `MGMT` (unchanged; not forwarded by Pi-hole) | |

Flat `<name>.internal` names can't be used: Pi-hole FTL always adds
`local=/internal/`, so it never forwards them. The old ones (`ha01.internal`,
`unifi.internal`, `aruba2530.internal`, ...) were retired: use `ha01.iot.internal`,
`unifi.servers.internal`, `aruba2530.mgmt.internal`, and so on.

All ranges except MGMT_Only use a 2 h lease (7200) since 2026-12-07 (HomeAssist since
2026-12-06; the others were 1 h): a reservation, name or zone change reaches a device
within about an hour, at renewal.

#### MGMT (VLAN 1)
- **Interface**: MGMT_LAN | **Start**: 192.168.1.100 | **End**: 192.168.1.250 | **Lease**: 7200 | **Domain**: mgmt.internal
  (infrastructure uses static IPs below .100; the pool is for laptops and the like)

#### SERVERS (VLAN 10)
- **Interface**: SERVERS | **Start**: 192.168.10.100 | **End**: 192.168.10.250 | **Lease**: 7200

#### WIFI_SECURE (VLAN 11)
- **Interface**: WIFI_SECURE | **Start**: 192.168.11.100 | **End**: 192.168.11.250 | **Lease**: 7200

#### GUEST (VLAN 20)
- **Interface**: GUEST | **Start**: 192.168.20.100 | **End**: 192.168.20.250 | **Lease**: 7200

#### HomeAssist (VLAN 21)
- **Interface**: HomeAssist | **Start**: 192.168.21.129 | **End**: 192.168.21.254 | **Lease**: 7200 | **Domain**: iot.internal
  (lease 2 h since 2026-12-06, was 24 h: devices pick up a zone change, new
  reservation or name within about an hour, at renewal; reservations get the same lease)
  (domain was `iot.lan` until 2026-12-06; DHCP clients resolve as `<name>.iot.internal`.
  Domain type **Interface**, not Range: a range-scoped domain covers only pool addresses,
  so reserved devices outside the pool fell back to `.lan`. Host entries also carry
  `iot.internal`, or their reverse lookups come back as a bare name.
  through Pi-hole, which forwards that domain to Dnsmasq on 5353)
  (was .100-.250, then .40-.254, until 2026-12-06: the pool is now the local-only zone,
  see the HomeAssist zones under Step 4)

#### Cailin (VLAN 30)
- **Interface**: Cailin | **Start**: 192.168.30.10 | **End**: 192.168.30.250 | **Lease**: 7200

#### DMZ (VLAN 250)
- **Interface**: DMZ | **Start**: 192.168.250.100 | **End**: 192.168.250.250 | **Lease**: 7200

#### MGMT_Only (em3 — Break-Glass)
- **Interface**: MGMT_Only | **Start**: 192.168.99.2 | **End**: 192.168.99.6 | **Lease**: 360
- Subnet: 192.168.99.0/29 — only 5 addresses available by design
- A laptop plugged into em3 receives an IP automatically with no manual configuration needed

### Step 3: Configure DNS Servers via DHCP Options

**Navigation**: Services → Dnsmasq DNS & DHCP → DHCP options

Add two entries:

| Setting | Value |
|---------|-------|
| **Interface** | Any |
| **Option** | dns-server [6] |
| **Value** | 192.168.10.10,192.168.10.11 |
| **Description** | Pi-hole DNS servers (all VLANs) |

| Setting | Value |
|---------|-------|
| **Interface** | DMZ |
| **Option** | dns-server [6] |
| **Value** | 1.1.1.2,1.0.0.2 |
| **Description** | Cloudflare 1.1.1.1 for Families (malware blocking) for DMZ |

> The DMZ-scoped option overrides the global entry for VLAN 250 clients. DMZ devices use [Cloudflare 1.1.1.1 for Families — malware only](https://blog.cloudflare.com/introducing-1-1-1-1-for-families/) (1.1.1.2 / 1.0.0.2). This blocks known malware domains without Pi-hole involvement.

Click **Save** → **Apply**

### Step 4: Add Static DHCP Mappings

**Navigation**: Services → Dnsmasq DNS & DHCP → Hosts

Add a host entry for each device that needs a stable IP. Servers take the
next free address from 192.168.10.20 upward (outside the .100-.250 pool):

| Hostname | MAC | IP | Interface |
|----------|-----|----|-----------|
| aruba2530 | (switch MAC — check label) | 192.168.1.2 | MGMT (LAN) |
| latitude (wired dock, break-glass) | 10:65:30:c0:70:3b | 192.168.1.99 | MGMT (LAN) |
| pihole01 | d8:3a:dd:29:b9:06 | 192.168.10.10 | SERVERS |
| idrac-NAS01 | 10:98:36:b4:ab:3b | 192.168.10.19 | SERVERS |
| nas01 (Dell T330) | 10:98:36:b4:ab:39 | 192.168.10.20 | SERVERS |
| vm01 | d4:81:d7:5f:5d:dd | 192.168.10.21 | SERVERS |
| vm02 (was log01) | 80:ee:73:e4:60:93 | 192.168.10.22 | SERVERS |
| sands-bak01 | c4:65:16:a8:18:5b | 192.168.10.24 | SERVERS |
| U6MainLevel | 0c:ea:14:81:bc:31 | 192.168.10.60 | SERVERS |
| U6Basement | 0c:ea:14:81:5c:75 | 192.168.10.61 | SERVERS |
| LBP162 (printer) | a0:c9:a0:32:3a:39 | 192.168.11.50 | WIFI_SECURE |
| Ender3V3KE (3D printer) | fc:ee:11:06:dd:b9 | 192.168.11.51 | WIFI_SECURE |
| ha01 (HA Green, was homeassistant) | 20:f8:3b:02:2e:85 | 192.168.21.21 | HomeAssist |
| media-sconce-right (Tuya, no WAN) | c4:82:e1:29:68:e4 | 192.168.21.140 | HomeAssist |
| media-sconce-left (Tuya, no WAN) | c4:82:e1:29:65:8c | 192.168.21.159 | HomeAssist |
| office-ble-proxy (ESPHome) | b8:7b:4d:18:eb:e8 | 192.168.21.30 | HomeAssist |
| garage-ble-proxy (ESPHome) | 90:64:9b:aa:5a:24 | 192.168.21.31 | HomeAssist |
| *(other HomeAssist reservations)* | | see the zones table below | HomeAssist |

> **latitude is normally wireless (2026-12-20).** The laptop's everyday connection is
> Wi-Fi on WiFi_Secure (a DHCP address, `192.168.11.201` that day). The wired dock port
> (switch port 24, VLAN 1) stays as the break-glass and switch-configuration
> connection: plugged in, latitude gets `192.168.1.99` from the reservation above. The
> dock's Ethernet adapter has its own MAC, `10:65:30:c0:70:3b`. The reservation used to
> be `30:24:32:4f:1d:d4`, apparently the old dock passing the laptop's own MAC through;
> that MAC is now only latitude's Wi-Fi adapter (a VLAN 11 lease). It was re-pointed on
> 2026-12-20 after the new dock; until then the wired port got a pool address
> (`192.168.1.111`). If the dock changes again, update the MAC on this host entry
> (Services → Dnsmasq DNS & DHCP → Hosts); dnsmasq needs a restart to apply it.


192.168.10.11 (backup DNS) has no entry: since 2026-12-14 it is a static second
address on vm02, set in its NixOS config (pihole02, the Pi 3B that held it, was
retired). vm02's second NIC (80:ee:73:e4:60:92) is uncabled and forced down, so it
has no entry either.

**HomeAssist (VLAN 21) zones** (2026-12-06). One VLAN, split into /27 address zones
so the firewall can treat each group differently (aliases and rules in
[05_FIREWALL_RULES.md](05_FIREWALL_RULES.md)). The zones only govern traffic that
crosses OPNsense (internet, other VLANs); devices inside the VLAN still reach each
other directly, which the lights need in order to reach Home Assistant.

| Zone | Range | Alias | Internet | Members |
|------|-------|-------|----------|---------|
| Infra | .0/27 (.1-.31) | `IoT_Infra` | yes | gateway .1, servers .2x (ha01 .21), proxies .24-.31 (BLE proxies .30, .31) |
| Cameras | .32/27 (.33-.62) | `IoT_Cameras` | yes | doorbells, chimes, Blink |
| Internet | .64/27 (.65-.94) | `IoT_Internet` | yes | TV, Rokus |
| (spare) | .96/27 | | | |
| Local | .128/25 (.129-.254) | `IoT_Local` | no (DNS to Pi-hole only) | lights, and every new or unknown device |

Dnsmasq ranges can't pick a pool from a MAC tag, so a device is put in the Infra,
Cameras or Internet zone with a reservation. Everything else stays on plain DHCP in
the pool, which *is* the Local zone: a new device gets no internet until it's given a
reservation in a zone. Plain-DHCP devices still get a name-only host entry (MAC and
hostname, no IP: `dhcp-host=<mac>,<name>`), so every device resolves as
`<name>.iot.internal`, forward and reverse, through Pi-hole. Configure integrations by
name, not IP.

| Name | MAC | IP | Zone | Device |
|------|-----|----|------|--------|
| ha01 | 20:f8:3b:02:2e:85 | .21 | Infra | Home Assistant Green |
| office-ble-proxy | b8:7b:4d:18:eb:e8 | .30 | Infra | ESPHome BLE proxy |
| garage-ble-proxy | 90:64:9b:aa:5a:24 | .31 | Infra | ESPHome BLE proxy |
| back-door-doorbell | 98:03:8e:97:19:28 | .33 | Cameras | Tapo D210 doorbell |
| garage-doorbell | 98:03:8e:97:1a:b3 | .34 | Cameras | Tapo D210 doorbell |
| office-chime | 3c:6a:d2:82:e4:0d | .40 | Cameras | Tapo D100C chime |
| dining-room-chime | 3c:6a:d2:82:e4:8d | .41 | Cameras | Tapo D100C chime |
| blink-sync-module | 74:ab:93:a3:10:e9 | .50 | Cameras | Blink Sync Module |
| blink-camera-1 | f4:b8:5e:37:03:5a | .51 | Cameras | Blink camera (which one not yet matched) |
| blink-camera-2 | f4:b8:5e:5c:57:f9 | .52 | Cameras | Blink camera (which one not yet matched) |
| living-room-tv | 7c:64:56:16:7e:03 | .65 | Internet | Samsung UN65MU6300 |
| media-room-roku | 54:4e:f0:34:21:e8 | .66 | Internet | Roku, media room |
| master-bedroom-roku | 10:59:32:4a:44:4a | .67 | Internet | Roku Express |
| roomba | 4c:b9:ea:83:f5:5c | pool | Local | iRobot Roomba j5 (was .70 Internet until 2026-12-07: HA's control is local, so a week's no-internet trial) |
| office-desk-light | 34:13:43:c3:87:d0 | pool | Local | Cync bulb |
| office-desk-lamp | 34:13:43:35:3b:6b | pool | Local | Cync bulb |
| closet-light | 34:13:43:31:9c:59 | pool | Local | Cync bulb |
| media-sconce-left | c4:82:e1:29:65:8c | pool | Local | Tuya bulb |
| media-sconce-right | c4:82:e1:29:68:e4 | pool | Local | Tuya bulb |

The sconces had fixed reservations (.159, .140), an alias and a block rule from
2026-11-27; all three went on 2026-12-06 once the zones were enforced. They're name-only
now and keep their old addresses until their leases renew.

---

## Phase 5: Configure Firewall Rules

> **em3 break-glass is not configured here.** It is set up in
> [01_OPNSENSE_INSTALLATION.md](01_OPNSENSE_INSTALLATION.md) immediately after first login,
> before VLANs or any other configuration. By the time you reach this doc, em3 is already done.

See [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md) for complete firewall configuration.

---

## Phase 6: Configure NAT/Outbound

**Navigation**: Firewall → NAT → Outbound

**Mode**: Hybrid outbound NAT rule generation (default)

Verify automatic rules exist for all VLANs → WAN.

---

## Verification and Testing

### 1. Check Interface Status

**Navigation**: Interfaces → Overview — all interfaces should show: Status: up, correct IPv4

### 2. Test VLAN Trunking

Check that devices on each VLAN can reach their gateway:

```bash
ping 192.168.1.1    # MGMT
ping 192.168.10.1   # SERVERS
ping 192.168.11.1   # WIFI_SECURE
ping 192.168.20.1   # GUEST
ping 192.168.21.1   # HomeAssist
ping 192.168.30.1   # Cailin
ping 192.168.250.1  # DMZ
```

### 3. Verify VLAN Interfaces

Check that all VLAN interfaces appear under Interfaces → Overview and show Status: up with the correct IPv4 addresses. You should see em1_vlan10, em1_vlan11, em1_vlan20, em1_vlan21, em1_vlan30, em1_vlan250 in addition to LAN (em1) and WAN (em0).

### 4. Monitor Traffic

**Navigation**: Firewall → Log Files → Live View

---

## Backup Configuration

After completing setup:

**Navigation**: System → Configuration → Backups → Download configuration

The pre-commit hook strips private keys from XML before commit. See [.githooks/README.md](../.githooks/README.md).

---

## Troubleshooting

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md#vlans-and-interfaces) for VLAN and interface issues.

---

## Next Steps

1. **Configure Aruba Switch**: See [04_SWITCH_CONFIG.md](04_SWITCH_CONFIG.md)
2. **Firewall rules**: See [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md)
3. **Setup Pi-hole**: See [06_PIHOLE_SETUP.md](06_PIHOLE_SETUP.md)
4. **Setup UniFi APs**: See [07_UNIFI_AP_SETUP.md](07_UNIFI_AP_SETUP.md)
