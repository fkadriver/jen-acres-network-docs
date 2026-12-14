# Switch Configuration — HPE Aruba 2530-24G PoE+ (J9773A)

## Hardware Summary

| Specification | Value |
|---|---|
| Model | HPE Aruba 2530-24G PoE+ |
| Part Number | J9773A |
| Ports | 24x GE RJ45 (all PoE+) + 2x SFP uplinks (ports 25-26) |
| PoE Standard | 802.3af/at (PoE+), 195W total |
| Management | Web UI + CLI (SSH/Console) |
| Management IP | 192.168.1.2 (VLAN 1) |
| Default IP | 192.168.0.1 (check label) |
| Firmware | YA.16.11.0029 (Feb 2026) |
| Factory Reset | Hold Clear button 10+ seconds |

---

## Port Assignments

Checked against the live switch on 2026-12-04, after the closet power recabling, over
read-only SNMP: each port's learned MAC addresses matched to the DHCP reservations in
[03_VLAN_CONFIG.md](03_VLAN_CONFIG.md), plus port name, link and PVID. "Switch name" is
the port name set on the switch. The 2026-12-04 check found ports 3 and 5 named the
wrong way round (Pihole-Primary/Backup), port 12 unnamed and port 21 misspelled; they were
renamed to host names the same day, and port 23 (DSL modem, gone) was cleared and moved
back to VLAN 1.

| Port | Device (verified by MAC) | Device NIC | Switch name | Link | Mode | VLAN |
|------|--------|------|------|------|------|------|
| 1 | Router (em1) | em1 | Router-em1 | 1G | Trunk | Native VLAN 1; Tagged 10, 11, 20, 21, 30, 250 |
| 2 | nas01 (Dell T330) | eno1 | NAS01 | 1G | Access | VLAN 10 |
| 3 | Available (Servers) — was pihole02 (Pi 3, retired 2026-12-14) | — | — | down | Access | VLAN 10 |
| 4 | vm01 | enp0s31f6 | VM01 | 1G | Access | VLAN 10 |
| 5 | pihole01 (primary, Pi 4) | only NIC | pihole01 | 1G | Access | VLAN 10 |
| 6 | vm02 (eno1; was log01) — also backup DNS .11 | eno1 | vm02 | 1G | Access | VLAN 10 |
| 7 | nas01 iDRAC (192.168.10.19) | iDRAC dedicated port | iDRAC(NAS01) | 1G | Access | VLAN 10 |
| 8 | Available (Servers) | — | — | down | Access | VLAN 10 |
| 9-11 | Available (quick plug-in) | — | — | down | Access | VLAN 20 Guest |
| 12 | sands-bak01 | not checked | sands-bak01 | 1G | Access | VLAN 10 |
| 13 | U6Basement AP (PoE+) | only NIC | U6Basement | 1G | Trunk | Native VLAN 10; Tagged 11, 20, 21 |
| 14 | U6MainLevel AP (PoE+) | only NIC | U6MainLevel | 1G | Trunk | Native VLAN 10; Tagged 11, 20, 21 |
| 15-20 | Available (quick plug-in) | — | — | down | Access | VLAN 20 Guest |
| 21 | ha01 (Home Assistant Green) | only NIC | ha01-Green | 1G | Access | VLAN 21 |
| 22-23 | Available (quick plug-in; 23 was the DSL modem, removed 2026-12-04) | — | — | down | Access | VLAN 20 Guest |
| 24 | Management laptop (Latitude) | — | Mgmt-Laptop | 1G | Access | VLAN 1 |
| 25 | NetGear GS310TP (SFP uplink; LLDP sees its port g10) | — | NetGear-Trunk | 1G | Trunk | Native VLAN 30 |
| 26 | **DEAD** (SFP port failed) | — | — | — | — | — |

**Device NIC** is the interface name as the OS reports it (verified over SSH on 2026-12-11 by
matching the interface MAC to the switch's learned address). "only NIC" means the device has a
single Ethernet port (Pis, APs, Home Assistant Green); "not checked" means the host wasn't reachable to confirm. The OS name doesn't say which physical jack on the chassis it is, so check
the jack labels on the device itself before relabeling.

Multi-NIC devices, with the NICs that are *not* cabled to this switch:

| Device | NIC | MAC | Cabled to |
|--------|-----|-----|-----------|
| Router (Protectli, 4x I211) | em0 | | WAN (modem), not on this switch |
| | em1 | | **switch port 1** (trunk) |
| | em2 | | Starlink WAN, not on this switch |
| | em3 | | break-glass, normally unplugged |
| nas01 (Dell T330, 2 NICs seen by the OS; not 4) | eno1 | 10:98:36:b4:ab:39 | **switch port 2** |
| | eno2 | 10:98:36:b4:ab:3a | not cabled |
| vm02 (was log01) | eno1 | 80:ee:73:e4:60:93 | **switch port 6** |
| | enp2s0 | 80:ee:73:e4:60:92 | not cabled (no IP) |

Port 3 is a spare Servers port (VLAN 10) since the Pi 3B pihole02 was retired 2026-12-14; its switch name was cleared and port 6 renamed `log01` → `vm02` the same day (backup `configs/aruba2530-running-config-20261214.cfg` in the parent repo).

## Unused Ports

Changed 2026-12-11 so a device plugged into a spare port lands somewhere safe instead of on the
management VLAN:

- **Port 8** is a spare Servers port (VLAN 10).
- **Ports 9-11, 15-20 and 22-23** are on **Guest (VLAN 20)**: internet access only, no access to
  internal networks. Use them for quick plug-ins.
- Ports stay enabled; they are not shut down. Port 24 (Mgmt-Laptop) remains on VLAN 1.
- The config backup is `configs/aruba2530-running-config-20261211.cfg` in the parent repo.

## Cable Labels

Every cable carries the same label on both ends, so it doesn't matter which end is which:
line 1 is the switch port and device name, line 2 is the VLAN (`TRUNK` for tagged ports).
The print sheet is `cable-labels.xlsx` in the parent repo (12 cables, two labels each), imported into the Print Master app.
Re-check it against this table if a port is moved or renamed.

---

## VLAN Membership Matrix

| Port | VLAN 1 | VLAN 10 | VLAN 11 | VLAN 20 | VLAN 21 | VLAN 30 | VLAN 250 |
|------|--------|---------|---------|---------|---------|---------|----------|
| 1 (Router) | **U** | T | T | T | T | T | T |
| 2 (NAS01) | — | **U** | — | — | — | — | — |
| 3 (free, was pihole02) | — | **U** | — | — | — | — | — |
| 4 (VM01) | — | **U** | — | — | — | — | — |
| 5 (pihole01) | — | **U** | — | — | — | — | — |
| 6 (vm02) | — | **U** | — | — | — | — | — |
| 7 (NAS01 iDRAC) | — | **U** | — | — | — | — | — |
| 8 (Available) | — | **U** | — | — | — | — | — |
| 9-11 (Available) | — | — | — | **U** | — | — | — |
| 12 (sands-bak01) | — | **U** | — | — | — | — | — |
| 13 (U6Basement) | — | **U** | T | T | T | — | — |
| 14 (U6MainLevel) | — | **U** | T | T | T | — | — |
| 15-20 (Available) | — | — | — | **U** | — | — | — |
| 21 (ha01-Green) | — | — | — | — | **U** | — | — |
| 22-23 (Available) | — | — | — | **U** | — | — | — |
| 24 (Mgmt-Laptop) | **U** | — | — | — | — | — | — |
| 25 (NetGear SFP) | — | — | — | — | — | **U** | — |
| 26 (DEAD) | — | — | — | — | — | — | — |

U = Untagged (native), T = Tagged, — = Not a member

---

## PoE Budget

| Device | Port | Draw |
|--------|------|------|
| U6-Pro Basement | Port 13 | 21W |
| U6-Pro Main Level | Port 14 | 21W |
| **Total** | | **42W of 195W** |

---

## Initial Setup — Factory Reset

1. Hold **Clear** button on front panel 10+ seconds until LEDs flash — switch resets to factory defaults
2. Default management IP: 192.168.0.1 (static on VLAN 1)
3. Connect laptop to any port, set static IP 192.168.0.100/24
4. Access web UI: `http://192.168.0.1` — login: `admin` / (blank password)
5. Or connect via console cable and use CLI

---

## CLI Initial Setup (Bootstrap via console or SSH to 192.168.0.1)

```
# Set management IP
vlan 1
  ip address 192.168.1.2 255.255.255.0
  exit
ip default-gateway 192.168.1.1

# Set hostname
hostname aruba2530

# Set admin password
password manager
# Follow prompts to set password

# Save and verify
write memory
show ip
```

> After changing management IP to 192.168.1.2, reconnect to `http://192.168.1.2`.

---

## Web UI Configuration

Note that the Aruba 2530 web UI calls this "VLAN Management". Navigation paths use the Aruba ProVision web UI terminology.

### Step 1: Create VLANs

**Navigation**: VLAN → VLAN Management → Add VLAN

| VLAN ID | Name |
|---------|------|
| 1 | Default/MGMT *(exists by default)* |
| 10 | Servers |
| 11 | WiFi_Secure |
| 20 | Guest |
| 21 | HomeAuto |
| 30 | Cailin |
| 250 | DMZ |

### Step 2: Configure Port 1 — Router Trunk (all VLANs)

**Navigation**: VLAN → VLAN Management → select each VLAN → Port Configuration

> In Aruba ProVision, "Untagged" = native VLAN for that port (only one per port), "Tagged" = trunk VLAN.

For Port 1, set:

| VLAN | Port 1 Setting |
|------|---------------|
| 1 | Untagged |
| 10 | Tagged |
| 11 | Tagged |
| 20 | Tagged |
| 21 | Tagged |
| 30 | Tagged |
| 250 | Tagged |

### Step 3: Configure Ports 2, 3, 4, 5 — Server Access (VLAN 10)

For each port, remove from VLAN 1 and set VLAN 10 as Untagged:

| VLAN | Ports 2, 3, 4, 5 |
|------|-----------------|
| 1 | No (remove from VLAN 1) |
| 10 | Untagged |

### Step 4: Configure Ports 13, 14 — AP Trunk (PoE+)

For each AP port, VLAN 10 native + tagged 11, 20, 21:

| VLAN | Ports 13, 14 |
|------|-----------|
| 1 | No |
| 10 | Untagged |
| 11 | Tagged |
| 20 | Tagged |
| 21 | Tagged |

### Step 5: Configure VLAN 250 (DMZ) on Port 1

VLAN 250 is a router-managed DMZ. Add it to the Port 1 trunk (already included in Step 2 above). No dedicated access port is assigned yet — add ports as DMZ devices are connected.

### Step 6: Configure VLAN 30 (Cailin) on Port 1

VLAN 30 is routed through the Protectli (em1 trunk). Add it to Port 1:

| VLAN | Port 1 Setting |
|------|---------------|
| 30 | Tagged |

### Step 7: Configure Port 24 — Management Laptop (VLAN 1 access)

Port 24 stays on default VLAN 1 Untagged — no change needed (default).

### Step 8: Configure Port 25 (SFP) — NetGear GS310TP Trunk (Native VLAN 30)

| VLAN | Port 25 |
|------|---------|
| 1 | No |
| 30 | Untagged |

> Port 25 trunks to the NetGear GS310TP via SFP. VLAN 30 (Cailin) is the native VLAN. VLAN 254 (old modem bypass DMZ) has been removed — the T3200 now connects directly to the router's em0 WAN port.

### Step 9: Port 26 (SFP) — DEAD

Port 26 SFP is non-functional (hardware failure). Leave unconfigured / disabled.

---

## CLI Equivalent (if preferred)

```
configure

# Create VLANs
vlan 10
  name "Servers"
vlan 11
  name "WiFi_Secure"
vlan 20
  name "Guest"
vlan 21
  name "HomeAuto"
vlan 30
  name "Cailin"
vlan 250
  name "DMZ"

# Port 1 — Router trunk (all VLANs)
vlan 1 untagged 1
vlan 10 tagged 1
vlan 11 tagged 1
vlan 20 tagged 1
vlan 21 tagged 1
vlan 30 tagged 1
vlan 250 tagged 1

# Ports 2,3,4,5 — Server access (VLAN 10)
no vlan 1 untagged 2-5
vlan 10 untagged 2-5

# Ports 13,14 — AP trunk (native VLAN 10, tagged 11/20/21)
no vlan 1 untagged 13-14
vlan 10 untagged 13-14
vlan 11 tagged 13-14
vlan 20 tagged 13-14
vlan 21 tagged 13-14

# Port 25 (SFP) — NetGear GS310TP trunk (native VLAN 30)
no vlan 1 untagged 25
vlan 30 untagged 25

# Port 26 (SFP) — DEAD (hardware failure, leave unconfigured)

# Ports 6-12, 15-23 stay on VLAN 1 (default) — available

# Save
write memory
exit
```

---

## Enable PoE on Ports 13 and 14

**Navigation**: PoE → PoE Configuration

- Port 13: Admin: Enabled, Priority: High
- Port 14: Admin: Enabled, Priority: High

After connecting APs, verify power delivery under **PoE → PoE Status**.

---

## Verify VLAN Configuration

**Navigation**: VLAN → VLAN Management → select VLAN → Port Configuration

Or via CLI:

```
show vlan
show vlan 10
show vlans ports 1
show vlans ports 13
show poe status
```

Expected VLAN summary:

| ID | Name | Untagged | Tagged |
|----|------|----------|--------|
| 1 | MGMT | 1, 6-12, 15-23, 24 | — |
| 10 | Servers | 2, 3, 4, 5, 13, 14 | 1 |
| 11 | WiFi_Secure | — | 1, 13, 14 |
| 20 | Guest | — | 1, 13, 14 |
| 21 | HomeAuto | — | 1, 13, 14 |
| 30 | Cailin | 25 | 1 |
| 250 | DMZ | — | 1 |

---

## Set Management IP (if not done via CLI)

**Navigation**: IP Configuration (under General or Management menu)

| Setting | Value |
|---------|-------|
| IP Address | 192.168.1.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |

---

## Save Configuration

**Navigation**: Management → Configuration → Save

Or CLI: `write memory`

---

## Remote Logging

The HPE Aruba 2530 running ProVision YA firmware **does not support native syslog forwarding**. The only remote event notification mechanism is SNMP traps.

To capture switch logs centrally, SNMP traps would need to be enabled on the switch and a trap receiver (e.g. `snmptrapd`) would need to be configured on `vm02` (192.168.10.22, was log01) to ingest them. This has not been implemented.

---

## NetGear GS310TP — Single Trunk Uplink (Port 25 SFP)

The NetGear is connected via a single SFP uplink on Aruba Port 25. Port 26 is dead (hardware failure).

| Aruba Port | VLAN | Mode | Network |
|------------|------|------|---------|
| 25 (SFP-1) | 30 | Native (untagged) | Cailin (192.168.30.0/24) |
| 26 (SFP-2) | — | DEAD | — |

VLAN 30 (Cailin) passes untagged — no special NetGear config required for that VLAN. VLAN 254 (old modem bypass DMZ) has been removed from this trunk; the T3200 modem now connects directly to the router's em0 WAN port.

> Note: If using an SFP-to-RJ45 adapter, ensure compatibility with the Aruba 2530.

---

## Troubleshooting

- **Devices can't get IP**: Check port VLAN membership and that the correct VLAN is Untagged on that port
- **VLAN traffic not passing Port 1**: Verify VLAN is Tagged (not No) on Port 1; verify OPNsense em1 VLAN interfaces are up
- **PoE not delivering**: PoE → PoE Configuration → verify Admin = Enabled on ports 13/14; check 195W budget
- **Can't reach 192.168.1.2 after setup**: Ensure laptop is on MGMT VLAN (192.168.1.x); Port 24 should be VLAN 1 Untagged
- **Web UI unreachable**: Try CLI via console cable; verify `show ip` shows correct management IP
- **Configuration lost after reboot**: Run `write memory` after any configuration changes to persist settings

---

## Related Docs

- [03_VLAN_CONFIG.md](03_VLAN_CONFIG.md) — VLAN and subnet reference
- [07_UNIFI_AP_SETUP.md](07_UNIFI_AP_SETUP.md) — UniFi AP adoption
- [05_FIREWALL_RULES.md](05_FIREWALL_RULES.md) — OPNsense firewall rules
