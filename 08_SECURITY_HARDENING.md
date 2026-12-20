# OPNsense Security Hardening Guide

## Overview

After initial installation, implement security best practices to harden your OPNsense router against unauthorized access.

## Critical Security Measures

✅ Create dedicated admin user (don't use root for daily tasks)
✅ Disable root SSH login
✅ Configure SSH key authentication
✅ Disable password authentication for SSH
✅ Change default web UI port (optional)
✅ Enable two-factor authentication (2FA)
✅ Configure automatic security updates
✅ Break-glass port (em3) configured for physical emergency access

---

## Break-Glass Emergency Access (em3 / MGMT_Only)

The Protectli em3 port is a dedicated out-of-band emergency access interface. It is
**physically isolated** — not part of bridge0 and unreachable from any other network.

**Normal state**: cable unplugged. The interface is live but no device is connected.

**Use when**: Tailscale is down, the bridge misconfigured, or all normal access is lost.

### How to use

1. Plug a laptop directly into the **em3 port** on the Protectli (back panel)
2. Laptop gets a DHCP address automatically: `192.168.99.2`–`192.168.99.6`
3. Open browser → `https://192.168.99.1` (expect a cert warning — this is the local IP, not the Tailscale hostname)
4. SSH: `ssh scott@192.168.99.1`
5. After fixing the issue, **unplug the cable**

### What this port can reach

| Destination | Reachable? |
|---|---|
| OPNsense web UI (192.168.99.1:443) | ✅ Yes |
| OPNsense SSH (192.168.99.1:22) | ✅ Yes |
| MGMT_LAN (192.168.1.x) | ❌ No — firewall blocks |
| SERVERS / VLANs (192.168.10–21.x) | ❌ No — firewall blocks |
| Internet | ❌ No — no NAT rule, no route |

### Network details

```
Interface: MGMT_Only (em3)
Subnet:    192.168.99.0/29
Gateway:   192.168.99.1  (OPNsense)
DHCP:      192.168.99.2 – 192.168.99.6  (5 addresses max)
Broadcast: 192.168.99.7
```

### Security properties

- `/29` subnet limits blast radius to 5 DHCP leases — no accidental expansion
- No route to internal networks or internet — physical access is the only attack vector
- Separate from `Management_Access` alias (Tailscale floating rules do not apply here)
- em3 is not monitored by normal network tooling — treat physical access to it as root access

> **Physical security**: The em3 port is the last line of defense. Restrict physical access
> to the Protectli hardware accordingly.

---

## Part 1: User Management

### Why Not Use Root?

**Security Risks of Using Root:**
- ❌ No audit trail (can't distinguish between admins)
- ❌ Single point of compromise
- ❌ Cannot implement role-based access control
- ❌ Common target for brute-force attacks
- ❌ Accidental damage (root has unlimited power)

**Best Practice:**
- ✅ Create individual admin accounts for each administrator
- ✅ Use root only for initial setup and emergencies
- ✅ Disable root login after admin user is created
- ✅ Enable detailed logging per user

---

## Part 2: Create Admin User

### Step 1: Create New Admin User

**Navigation**: System → Access → Users

**Click: + Add**

**User Settings:**
- **Username**: your-admin-username (e.g., `scott`, `admin1`)
- **Password**: Strong password (16+ characters, mixed case, numbers, symbols)
- **Full name**: Your Name
- **Login shell**: /bin/csh (default)
- **Expiration date**: Leave empty (never expires)

**Group Membership:**
- ✓ **admins** - Full administrative access

**Authorized keys** (optional for now, we'll set this up later):
- Leave empty for now

**OTP seed** (for 2FA):
- Leave empty (we'll configure 2FA later)

**Click: Save**

### Step 2: Test New Admin User

**IMPORTANT**: Test the new user BEFORE disabling root!

1. **Open new browser tab** (don't close existing session)
2. Go to: `https://192.168.1.1`
3. Login with:
   - Username: your-admin-username
   - Password: (the password you set)
4. Verify you can access all admin functions
5. Test SSH access (if enabled):
   ```bash
   ssh your-admin-username@192.168.1.1
   ```

**If login works**: Proceed to disable root
**If login fails**: Check user settings, group membership (must be in "admins")

---

## Part 3: Disable Root Login

### Disable Root Web UI Login

**Navigation**: System → Settings → Administration

**Authentication:**
- **Disable root login**: ✓ Check this box
  - Prevents root from logging into web interface
  - Root can still login via console (for emergencies)

**Click: Save**

### Disable Root SSH Login (Recommended)

**Edit SSH configuration:**

**Via Web UI**:
**Navigation**: System → Settings → Administration

**Secure Shell:**
- **Permit root user login**: ✗ Uncheck this box
  - Root cannot SSH in
  - Only admin users can SSH

**Click: Save**

---

## Part 4: SSH Key Authentication

### Why SSH Keys?

**Benefits:**
- ✅ Much more secure than passwords
- ✅ No password to brute-force
- ✅ Convenient (no typing password)
- ✅ Can be used with SSH agent

### Generate SSH Key Pair (On Your Workstation)

**On your local machine** (not OPNsense):

```bash
# Generate ED25519 key (modern, secure)
ssh-keygen -t ed25519 -C "opnsense-admin-$(whoami)"

# Save to: /home/scott/.ssh/opnsense_admin_ed25519
# Set a strong passphrase (protects key if stolen)
```

**View public key:**
```bash
cat ~/.ssh/opnsense_admin_ed25519.pub
```

**Copy the output** (starts with `ssh-ed25519 AAAA...`)

### Add Public Key to OPNsense User

**Navigation**: System → Access → Users

1. **Click on your admin user** (e.g., scott)
2. **Authorized keys** section:
   - Paste your public key (the entire line from `.pub` file)
3. **Click: Save**

### Test SSH Key Authentication

```bash
# Test SSH with key
ssh -i ~/.ssh/opnsense_admin_ed25519 your-admin-username@192.168.1.1

# Should login WITHOUT asking for password
# (May ask for key passphrase if you set one)
```

### Configure SSH Client for Convenience

**Edit `~/.ssh/config`:**

```bash
Host opnsense
    HostName 192.168.1.1
    User your-admin-username
    IdentityFile ~/.ssh/opnsense_admin_ed25519
    IdentitiesOnly yes

# Now you can simply:
# ssh opnsense
```

---

## Part 5: Disable Password Authentication (Optional - Advanced)

**CRITICAL**: Only do this AFTER confirming SSH key authentication works!

### Disable SSH Password Login

**Navigation**: System → Settings → Administration

**Secure Shell:**
- **Permit password login**: ✗ Uncheck this box
  - SSH will ONLY accept key authentication
  - No password-based SSH login allowed

**Click: Save**

**Test from external device:**
```bash
# Should work with key:
ssh -i ~/.ssh/opnsense_admin_ed25519 your-admin-username@192.168.1.1

# Should FAIL without key:
ssh randomuser@192.168.1.1
# Expected: Permission denied (publickey)
```

---

## Part 6: Two-Factor Authentication (2FA)

### Enable TOTP 2FA

**Navigation**: System → Access → Users

1. **Click on your admin user**
2. **OTP seed**:
   - Click **"Click to generate"**
   - QR code appears
3. **Scan QR code** with authenticator app:
   - Google Authenticator
   - Authy
   - 1Password
   - Bitwarden
4. **Click: Save**

### Test 2FA Login

1. **Logout** of OPNsense web UI
2. **Login** with:
   - Username: your-admin-username
   - Password: your-password
   - **Token**: (6-digit code from authenticator app)

**IMPORTANT**: Save backup codes in secure location!

### Configure 2FA for All Admin Users

Repeat for each admin user account.

---

## Part 7: Additional Security Measures

### Change Default Web UI Port (Optional)

**Navigation**: System → Settings → Administration

**Web GUI:**
- **TCP port**: Change from 443 to custom port (e.g., 8443)
  - Reduces automated scans
  - Adds security through obscurity (not primary security)

**Access URL becomes:**
```
https://192.168.1.1:8443
```

### Check for Firmware Updates Regularly

OPNsense does not have automatic firmware updates. Check manually on a regular schedule.

**Navigation**: System → Firmware → Updates

- Click **"Check for updates"** weekly
- Review changelog before updating
- Install security updates promptly
- Schedule maintenance windows for major upgrades

### Configure Firewall for Management Access

Restrict web UI and SSH access to authorized networks using floating rules.

#### Step 1: Create Management Access Alias

**Navigation**: Firewall → Aliases

**Click:** + Add

- **Name**: `Management_Access`
- **Type**: Network group
- **Content**: `MGMT__NET`
- **Description**: `Networks allowed to access firewall management`

**Click:** Save → Apply Changes

**Note:** `MGMT__NET` is an auto-generated alias for the MGMT interface network (192.168.1.0/24). When you set up Tailscale, you'll add the `Tailscale_Net` alias to this group. See [02_TAILSCALE_SETUP.md](02_TAILSCALE_SETUP.md).

#### Step 2: Create Floating Rules for Management Access

**Navigation**: Firewall → Rules → Floating

##### Rule 1: Allow Web UI from MGMT and Tailscale

**Click:** + Add

- **Action**: Pass
- **Quick**: ✓ Apply the action immediately on match
- **Interface**: Select all: MGMT, SERVERS, WIFI_SECURE, GUEST, Tailscale
- **Direction**: in
- **TCP/IP Version**: IPv4
- **Protocol**: TCP
- **Source**: `Management_Access` (the alias you created)
- **Destination**: This Firewall
- **Destination port range**: 443 (or your custom port like 8443)
- **Description**: Allow web UI access from MGMT and Tailscale only

**Click:** Save

##### Rule 2: Block Web UI from All Other Sources

**Click:** + Add (this rule must be BELOW Rule 1)

- **Action**: Block
- **Quick**: ✓ Apply the action immediately on match
- **Interface**: Select all: MGMT, SERVERS, WIFI_SECURE, GUEST, Tailscale
- **Direction**: in
- **TCP/IP Version**: IPv4
- **Protocol**: TCP
- **Source**: any
- **Destination**: This Firewall
- **Destination port range**: 443 (or your custom port)
- **Log**: ✓ (optional, to monitor blocked attempts)
- **Description**: Block web UI access from unauthorized networks

**Click:** Save

##### Rule 3: Allow SSH from MGMT and Tailscale (if SSH enabled)

**Click:** + Add

- **Action**: Pass
- **Quick**: ✓
- **Interface**: Select all interfaces
- **Direction**: in
- **TCP/IP Version**: IPv4
- **Protocol**: TCP
- **Source**: `Management_Access`
- **Destination**: This Firewall
- **Destination port range**: 22
- **Description**: Allow SSH access from MGMT and Tailscale only

**Click:** Save

##### Rule 4: Block SSH from All Other Sources

**Click:** + Add (below Rule 3)

- **Action**: Block
- **Quick**: ✓
- **Interface**: Select all interfaces
- **Direction**: in
- **TCP/IP Version**: IPv4
- **Protocol**: TCP
- **Source**: any
- **Destination**: This Firewall
- **Destination port range**: 22
- **Log**: ✓
- **Description**: Block SSH access from unauthorized networks

**Click:** Save → Apply Changes

#### Floating Rules Order

Ensure your floating rules are ordered correctly (drag to reorder if needed):

| # | Action | Source | Dest Port | Description |
|---|--------|--------|-----------|-------------|
| 1 | Pass | Management_Access | 443 | Allow web UI from MGMT/Tailscale |
| 2 | Block | any | 443 | Block web UI from others |
| 3 | Pass | Management_Access | 22 | Allow SSH from MGMT/Tailscale |
| 4 | Block | any | 22 | Block SSH from others |

#### Verification

Test from different networks:

```bash
# From MGMT network - should work
curl -k https://192.168.1.1:443

# From Tailscale - should work
curl -k https://192.168.1.1:443

# From SERVERS network - should be blocked
curl -k https://192.168.10.1:443

# From GUEST network - should be blocked
curl -k https://192.168.20.1:443
```

Check the firewall logs for blocked attempts:
**Navigation**: Firewall → Log Files → Live View

### Enable Logging and Monitoring

**Navigation**: System → Settings → Logging

**General Logging:**
- ✓ **Enable remote syslog**: Yes (see centralized logging below)
- **Log level**: Informational
- ✓ **Log firewall default blocks**: For security monitoring

**Navigation**: System → Settings → Administration

**Secure Shell:**
- ✓ **Enable SSH login logging**

### Configure Centralized Logging

Forward OPNsense logs to `vm02` (the LAN syslog bridge; it was `log01` until 2026-12-14, same box) over the LAN for centralized monitoring.

**Navigation**: System → Settings → Logging / targets

**Add new target (or verify existing):**

| Setting | Value |
|---------|-------|
| **Transport** | UDP(4) |
| **Applications** | `audit,configd.py,dhcpd,dhcrelay,dnsmasq,filterlog,firewall,dpinger,hostwatch,charon,kea-dhcp4,kernel,ntp,ntpd,openvpn,pkg,suricata,wireguard` |
| **Levels** | `info,notice,warn,err,crit,alert,emerg` |
| **Hostname** | `192.168.10.22` (vm02's own static LAN address; the DNS-service address `.11` also works). Was `vm02.warthog-royal.ts.net` until 2026-12-20, and `log01.warthog-royal.ts.net` before that, which stopped resolving on 2026-12-14 |
| **Port** | `514` |
| **RFC 5424** | ✓ enabled |
| **Description** | `Log everything except DEBUG to vm02` |

**Click:** Save → Apply

> OPNsense sends to vm02's LAN IP, not a name, since 2026-12-20. The firewall's own
> resolver (`/etc/resolv.conf`) lists its local Unbound first, and Unbound doesn't know
> `.internal` names, so `vm02.servers.internal` fails in syslog-ng (`getaddrinfo`) even
> though `drill` finds it. A tailnet name works only while the route to it is healthy:
> syslog-ng's connected UDP socket was left sourced from the WAN address (`em0`) after
> vm02's tailnet route changed, and **no firewall logs reached vm02 from about 2026-12-15
> to 2026-12-20**. The fix was a `service syslog-ng restart` (`configctl syslog restart`
> only reloads) and the move to the LAN IP, which has no tailnet dependency. The 5 days of
> filter logs from that gap are not recoverable (NetFlow was unaffected). If the address
> of vm02 ever changes, update it here.
>
> Still configured but no longer needed for syslog: Unbound Query Forwarding of `ts.net` to
> `100.100.100.100` (Services → Unbound DNS → Query Forwarding) and
> `tailscale set --accept-dns=false` on the firewall. They let OPNsense resolve tailnet
> names, which a tailnet-FQDN destination would need.
>
> Received logs land on `vm02` under `/var/log/remote/OPNsense.internal/<program>.log`.
>
> **`vm02` is a relay here, not the final destination.** The fleet-wide collector is
> now `syslog.warthog-royal.ts.net:5515` (rsyslog + Tailscale sidecar, currently on
> nas01); every NixOS host forwards there directly. `vm02` (ex-`log01`) stays as a transitional
> receiver that relays on to it, for devices that can't be repointed yet — OPNsense
> and Pi-hole. Moving them is tracked below.

### Disable Unused Services

**Review and disable services you don't use:**

**Navigation**: System → Settings → Administration

- **Disable HTTP redirect**: Consider disabling if you use custom port
- **Disable DNS rebind checks**: Only if necessary

---

## Part 8: Access Control Summary

### Recommended Configuration

**Web UI Access:**
- ✅ Custom admin user (not root)
- ✅ Root login disabled
- ✅ 2FA enabled
- ✅ Strong password (16+ characters)
- ✅ Floating rules restrict access to MGMT and Tailscale only
- ✅ HTTPS only (port 443 or custom)
- ✅ Accessible only from MGMT VLAN (firewall rules)

**SSH Access:**
- ✅ Custom admin user (not root)
- ✅ SSH key authentication
- ✅ Root SSH login disabled
- ✅ Password authentication disabled (after key setup)
- ✅ SSH only enabled when needed
- ✅ Consider custom SSH port (e.g., 2222)

**Console Access:**
- ✅ Root still available (for emergencies)
- ✅ Physical access required
- ✅ No remote access

---

## Part 9: Backup Admin Credentials

### Secure Credential Storage

**Store in password manager:**
- Admin username
- Admin password
- 2FA backup codes
- SSH private key passphrase
- Root password (for console emergencies)

**Recommended password managers:**
- 1Password
- Bitwarden
- KeePassXC

### Backup SSH Keys

```bash
# Backup private key securely
cp ~/.ssh/opnsense_admin_ed25519 /secure/backup/location/
cp ~/.ssh/opnsense_admin_ed25519.pub /secure/backup/location/

# Encrypt backup (optional)
gpg -c ~/.ssh/opnsense_admin_ed25519
```

---

## Part 10: Security Checklist

After implementing security hardening:

- [ ] Created dedicated admin user with strong password
- [ ] Tested admin user can login to web UI
- [ ] Tested admin user can SSH
- [ ] Added SSH public key to admin user
- [ ] Tested SSH key authentication works
- [ ] Disabled root web UI login
- [ ] Disabled root SSH login
- [ ] Disabled SSH password authentication (optional)
- [ ] Enabled 2FA for admin user
- [ ] Tested 2FA login works
- [ ] Saved 2FA backup codes securely
- [ ] Configured automatic security updates
- [ ] Restricted web UI access via firewall rules
- [ ] Backed up SSH keys and credentials
- [ ] Documented admin credentials in password manager
- [ ] Verified console access (root) still works for emergencies

---

## Part 11: Emergency Access

### If Locked Out of Web UI

**Method 1: Console Access (Root)**

1. Connect keyboard/monitor to router
2. Login with root account (still works on console)
3. Reset admin user password:
   ```bash
   # From console
   passwd your-admin-username
   ```

**Method 2: Reset to Factory Defaults**

1. Boot to OPNsense loader menu
2. Select "Reset to factory defaults"
3. Reconfigure from scratch

**Prevent lockout:**
- Always test admin user BEFORE disabling root
- Keep root password documented securely
- Test SSH keys before disabling password auth

---

## Part 12: Monitoring and Auditing

### Review Login Attempts

**Navigation**: System → Log Files → System

**Filter for authentication events:**
- Search: "authentication"
- Look for failed login attempts
- Investigate suspicious activity

### Review User Activity

**Navigation**: System → Log Files → System

**Filter by username:**
- Search: "username"
- Audit administrative actions

### Set Up Alerts (Optional)

**Navigation**: System → Monit → Settings

Configure alerts for:
- Failed login attempts
- Configuration changes
- Service failures

---

## Configuration Summary

### Minimal Security Configuration

```
✅ Admin user created (not root)
✅ Root web UI login: DISABLED
✅ Root SSH login: DISABLED
✅ Strong passwords for all users
✅ Firewall rules restrict management access
✅ Automatic security updates enabled
```

### Recommended Security Configuration

```
✅ All minimal configuration items
✅ SSH key authentication enabled
✅ SSH password authentication disabled
✅ 2FA enabled for all admin users
✅ Custom web UI port (optional)
✅ Logging and monitoring configured
✅ Regular security audits
```

### Maximum Security Configuration

```
✅ All recommended configuration items
✅ Management access only via Tailscale VPN
✅ Web UI not accessible from any local VLAN
✅ SSH only accessible via Tailscale
✅ Console access required for local admin
✅ Hardware security key for 2FA (YubiKey)
```

---

## Outstanding / TODO

### OPNsense changes for the 2026-12-14 fleet rebalance

On 2026-12-14 Wazuh moved from log01 to vm01, log01 was renamed **vm02** (same
machine, same MAC, static now), and the Pi 3B **pihole02 was retired**: vm02 is the
backup Pi-hole and holds 192.168.10.11 as a second static address. See the nixos repo
(`hosts/vm02`, `modules/syslog-bridge.nix`, TODO.md §2) for the host side.

- [x] **Logging target (required).** Done 2026-12-14: Hostname
      `log01.warthog-royal.ts.net` → `vm02.warthog-royal.ts.net`, Description
      `Log everything except DEBUG to vm02` (config.xml edited directly, backup
      `/conf/backup/config-manual-syslog-vm02-20261214154454.xml`), then
      `configctl syslog restart`. Logs confirmed landing on vm02 afterwards.
- [x] **Dnsmasq host entries**, done 2026-12-14 (config.xml edit, backup
      `/conf/backup/config-manual-dnsmasq-vm02-20261214154626.xml`; the dead
      `sands-log01` 192.168.10.21 staticmap in the disabled legacy ISC `<dhcpd>`
      section was removed in the same pass). Services → Dnsmasq DNS & DHCP → Hosts, see
      [03_VLAN_CONFIG.md](03_VLAN_CONFIG.md#step-4-add-static-dhcp-mappings)):
  - rename `log01` (80:ee:73:e4:60:93, 192.168.10.22) → `vm02`, so
    `vm02.servers.internal` resolves. vm02 is static now, but the entry keeps the
    name and address reserved.
  - delete `pihole02` (b8:27:eb:d4:91:e6, 192.168.10.11). The Pi is gone, and .11 is a
    static second address on vm02.
  - delete `log01 (2nd NIC)` (80:ee:73:e4:60:92, 192.168.10.23). That NIC is
    uncabled and forced down, and the entry gave `log01.servers.internal` a dead
    second A record (.23) that broke the installer's live log on 2026-12-07.
- [x] **NetFlow: no change.** Reporting → NetFlow destination is an IP
      (192.168.10.22:2055), and vm02 kept it. Flows were verified arriving on
      2026-12-14.
- [x] **No change** to DHCP option 6 (`192.168.10.10,192.168.10.11`) or the
      `Pi_hole_DNS` alias: same addresses, and .11 now answers from vm02.
- [x] Tailscale admin console: remove the offline `pihole02` node (done 2026-12-14).
- [x] Not OPNsense, same pass (done 2026-12-14): rename Aruba port names 3 (`pihole02` → unnamed) and 6
      (`log01` → `vm02`), see [04_SWITCH_CONFIG.md](04_SWITCH_CONFIG.md).

Repoint the last direct-to-bridge senders (`vm02`, was `log01`) at the universal collector
(`syslog.warthog-royal.ts.net:5515`) so the transitional receiver+relay can be
retired and there is one syslog target fleet-wide.

- [ ] **OPNsense** — change the Logging target above from `vm02.warthog-royal.ts.net`
      / UDP 514 to `syslog.warthog-royal.ts.net` / 5515. Note the transport change:
      `vm02` listens on both UDP and TCP 514, but every NixOS sender reaches the
      collector over **TCP** (`protocol="tcp"`), so switch OPNsense's Transport to
      TCP rather than assuming UDP(4) carries over — whether the collector also
      accepts UDP on 5515 is defined in the syslog-tailscale repo, not here. Verify
      logs arrive before removing the old target; the two MagicDNS prerequisites
      above still apply.
- [ ] **Pi-hole** — `target=` in `modules/pihole-pi.nix`'s rsyslog `omfwd` action (nixos
      repo), currently `vm02.warthog-royal.ts.net` (pihole01 only; vm02's own Pi-hole
      feeds the bridge locally). See
      [06_PIHOLE_SETUP.md](06_PIHOLE_SETUP.md).
- [ ] Confirm both arrive under `/var/log/remote/` on nas01 and are ingested by Wazuh
      once, not double-counted via the old relay path.
- [ ] Once both are moved, drop the relay action from `modules/syslog-bridge.nix` (nixos
      repo) — it exists only for these two devices (and the installer ISO's live log).

> The Aruba 2530 switches are *not* part of this — their YA firmware has no syslog
> forwarding at all, only SNMP traps. See [04_SWITCH_CONFIG.md](04_SWITCH_CONFIG.md).

---

## Related Documentation

- [01_OPNSENSE_INSTALLATION.md](01_OPNSENSE_INSTALLATION.md) - Initial setup
- [02_TAILSCALE_SETUP.md](02_TAILSCALE_SETUP.md) - Secure remote access via VPN, and HTTPS certificates
