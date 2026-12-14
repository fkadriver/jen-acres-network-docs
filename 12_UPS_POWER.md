# UPS / Power Protection

**Status: arrived and powered on 2026-11-27. Since 2026-12-03 the USB cable and NUT server are on **vm01** (moved back from nas01, where the driver kept going stale). vm01 is the upsmon primary and stays up on its laptop battery through the outage. nas01, vm02 (ex-log01) and sands-bak01 are NUT clients, and HA reads it from vm01. OPNsense isn't (since 2026-12-03): it rides the outage out and loses power when the outlets are cut. Two power-down tests on 2026-12-03 both failed the same way: the CyberPower USB link drops mid-discharge (39%, then 28%), so the clients shut down early. In test 2 vm01 couldn't cut the outlets (config-path bug) and the UPS ran flat. Both bugs are fixed; a third test is next. The outlet layout is still to do.** Power budget below is derived from actual
hardware specs in `~/git/nixos` and the switch config doc, not guesses. Pairs with
[11_CLOSET_COOLING.md](11_CLOSET_COOLING.md) — same closet, same rack.

## Power Budget

| Device | Hardware | Est. load |
|---|---|---|
| nas01 | Dell PowerEdge T330, Xeon E3-1270 v5 (80W), 5 spinning drives (1×500GB + 3×4TB + 1×18TB) | **70W measured** via iDRAC `racadm getsensorinfo` (2026-10-07) — System Board Pwr Consumption 70W, PS1 0.6A/120V≈72W, PS2 idle/standby (confirms redundant PSUs, only one active). Original 120–180W estimate was too high; this reading is at low/idle-ish load (CPU 37°C, fan at 20% PWM, only 1 of 4 DIMM slots populated) — expect it to climb somewhat under a ZFS scrub or simultaneous drive spin-up, but 70W is a solid real-world anchor rather than a guess |
| vm01 | Dell Latitude E7270, headless | ~15–20W |
| OPNsense router | Protectli FW41 | ~6W idle (documented spec, see [01_OPNSENSE_INSTALLATION.md](01_OPNSENSE_INSTALLATION.md)) |
| vm02 (was log01) | Shuttle Zingbox, Celeron N4000 | ~10–15W |
| Aruba 2530-24G switch + 2× UniFi U6-Pro APs | Switch baseline + 42W of 195W PoE budget actually used (see [04_SWITCH_CONFIG.md](04_SWITCH_CONFIG.md)) | ~70–85W |
| sands-bak01 | HP ProDesk 600 G4 Desktop Mini | ~15–25W |
| 15" Compaq monitor | LCD, confirmed | ~20–30W |
| pihole01 | Raspberry Pi 4B (pihole02, a Pi 3B, retired 2026-12-14) | ~5W |
| Starlink Gen 5 dish + Gen 3 router | Dish is outdoors, powered over its cable from the router's PSU in the closet — the whole kit draws through one closet outlet | Dish **21W measured** (Starlink app, 15-min average, 2026-11-15). The app reports dish power only, so add an estimated ~10–15W for the Gen 3 router: **~30–40W typical**. Snow-melt heating will push it much higher; budgeted at ~100W peak until there's a winter reading |
| T-Mobile 5G gateway | Tier2 cellular backup WAN ([10_STARLINK_MULTIWAN.md](10_STARLINK_MULTIWAN.md)) | **~10–15W typical** (T-Mobile publishes 10–14W ready-state across its gateway models), 45W theoretical max |

**Typical running total: ~245–310W** (nas01 and the Starlink dish measured). **Realistic peak (nas01 under scrub/spin-up, Starlink heating,
everything else at the high end): ~500–600W.**

The existing 450VA UPS (~250–280W) can't carry this. Typical load alone is at or over
its rating, and it's almost certainly simulated sine wave (see below).

## Sizing

Rule of thumb: size for ~1.5–2× real running load, not peak — headroom for inrush
current (HDD spin-up draws a brief surge above steady-state), keeps the UPS from
running near its ceiling continuously, and buys more runtime at actual load than the
rated-capacity runtime number implies. ~280W typical load → **~1000VA / 600W**
would size it tightly. 1500VA / 900W keeps peak load near 65% and gives roughly
20 minutes of runtime at typical load.

## Two things that matter more than capacity

1. **Pure sine wave output, not simulated/stepped.** nas01's Dell PSU (and most
   enterprise server PSUs) use active PFC, which can misbehave, buzz, or refuse to run
   on a simulated-sine-wave UPS once it switches to battery. Non-negotiable here.
2. **NUT (Network UPS Tools) compatibility** — needed for the Home Assistant
   integration (battery %, load wattage, runtime, clean "on battery" / shutdown
   signal). APC's `usbhid-ups` driver support is the most battle-tested; CyberPower's
   PFC-series also works well via the same driver.

## Outlet / power strip layout

Keep the existing **network power strip**: one button power-cycles the whole
network stack and leaves the servers alone. That strip plugs into a single UPS battery
outlet, which is also what makes the outlet count work.

| UPS outlet | What's on it |
|---|---|
| Battery 1 | **nas01 PSU1**, plugged in directly (no strip) |
| Battery 2 | **nas01 PSU2**, plugged in directly (optional: same UPS, so it only protects against a PSU failure, not a power-feed failure) |
| Battery 3 | **Network strip** (the reset button): Aruba switch (+ AP PoE), OPNsense, Starlink router/PSU, T-Mobile gateway, Pi-holes. ~125–155W typical, up to ~250W at peak |
| Battery 4 | **Server strip**: vm01, vm02 (was log01), sands-bak01. ~40–65W |
| Battery 5–6 | Spare |
| Surge-only | 15" Compaq monitor (doesn't need battery) |

Notes:
- Strips plugged into the UPS should be **plain power strips, not surge protectors**.
  UPS makers (APC and CyberPower) say not to chain a surge suppressor behind a UPS:
  the suppressor's MOVs can fight the UPS's output on battery, and doing it can void
  the UPS's equipment-protection warranty. The UPS already provides surge protection.
- Power both Pi-holes from one dual-port USB charger on the network strip, so they
  take one strip outlet instead of two.
- A network-strip reset hard-cuts power to the Pis. The SD-card corruption risk is
  the same as today, so it's no reason to change the setup.
- nas01 and its NUT shutdown signal aren't on any reset strip, so a network reset
  never hard-cuts the ZFS box.

### Option B: two UPSes (keep the existing 450VA for WAN gear)

The layout above is **Option A**: everything on the one 1500VA UPS. That's the simplest
setup, and the network outlasts or matches the servers.

If the existing 450VA (~250–280W) stays in service, split by what the graceful
shutdown depends on, not by "network vs servers". The switch and OPNsense carry the
NUT shutdown signal and the LAN, so they stay on the big UPS with the servers. Only
the WAN gear goes on the 450:

| UPS | What's on it | Est. load |
|---|---|---|
| 1500VA | nas01 (direct), server strip (vm01, vm02, sands-bak01), **core network strip** (Aruba switch + AP PoE, OPNsense, Pi-holes) | ~205–255W typical → ~20–25 min |
| 450VA | **WAN strip**: Starlink router/dish, T-Mobile gateway | ~40–55W typical, ~145W snow-melt peak → roughly 25–40 min on a healthy battery |

Trade-offs:
- The LAN stays up as long as the servers do, so NUT can always deliver the
  shutdown. Internet may drop first if the 450 runs out, but shutdown doesn't need it.
- The 450 ends up lightly loaded and gets decent runtime, unlike putting the whole
  network stack on it (~125–155W typical, ~250W peak, near its limit).
- **The one-button reset splits in two.** Cycling the core strip resets the switch,
  OPNsense and the Pi-holes. Starlink and T-Mobile need their own strip cycled. That's
  usually fine, because modem/WAN resets and LAN resets are different problems.
- A 450VA is almost certainly simulated sine wave. That's fine for the Starlink and
  T-Mobile power adapters; only nas01's active-PFC PSU needs pure sine.
- Replace the 450's battery if it's more than ~3 years old.

**For either option:** run the NUT server on **vm01**, with the UPS USB cable plugged
into it (decided 2026-12-03). vm01 is a laptop. Its own battery (worn, about 9% of
design capacity, roughly 20–30 min) keeps it up after the UPS cuts its outlets, so it
can stay the upsmon primary for the whole outage. On low battery it raises FSD and
the other hosts (nas01, vm02, sands-bak01) shut down. vm01 doesn't:
`ups-endgame` waits until nas01 stops answering ping, adds a 60 s margin, and sends
the UPS `shutdown.return` (outlets off after 60 s, back on 120 s after mains returns).
Once mains is back it clears FSD by restarting NUT. OPNsense stays out of NUT
(decided 2026-12-03): it's what everything needs to reconnect when power returns,
it boots on AC by itself, and its root is ZFS (copy-on-write, so a hard power cut
doesn't corrupt it). It keeps 100 config versions in `/conf/backup`. Off-box,
nas01 pulls the full config nightly at 00:30 (nixos `opnsense-backup.nix`, kept in
`/pool/opnsense-backups` when changed, off-site via IDrive), and manual snapshots go in
the private network repo's `configs/`. Rejected: keeping it as
a secondary. In test 2 its 15 s DEADTIME halted it first, which cut remote access to
the rest of the closet mid-test and gained nothing. vm01 never powers itself off
(decided 2026-12-04): in a long outage it runs until its own battery is flat. Its BIOS
has no power-on-AC option, so a clean poweroff would leave it off, but a laptop whose
battery died starts again when AC returns, and it then sends Wake-on-LAN to vm02 (ex-log01) and
sands-bak01 (upower's poweroff at 5% was removed for this). HA (the Green) and OPNsense don't shut
down: they lose power when the outlets are cut and boot when they return (decided
2026-12-03; HA's FSD shutdown lasted one test). Once mains is back, `ups-endgame`
clears FSD after 15 s, before the outlets return at 120 s, so a fast-booting client
doesn't see FSD and shut down again. Rejected: the server on nas01, with
nas01 shutting down last (the original plan, live 2026-11-30 to 12-03). Its USB link
to the UPS went stale four times in three days, versus none in three days on vm01.
upsd also stopped seconds after FSD, too fast for HA to see. And nas01 had to send
kill-power as the last step of its own shutdown, so nothing was left to watch the
outage or bring hosts back.

Do **not** put the UPS or anything behind it on a switchable smart plug — see the power
safety note in [11_CLOSET_COOLING.md](11_CLOSET_COOLING.md).

## Recommendation

**CyberPower CP1500PFCLCD** (1500VA/900W, pure sine wave, LCD status panel, 10
outlets — 6 battery+surge, 4 surge-only, ~$200) — about 30% loaded at the ~280W typical
load, well supported under NUT, and its 6 battery outlets fit the layout above with
2 to spare. Tower form factor, fits the wire shelving better than a
rack-mount unit.

Alternative with a more proven NUT track record, at a price step-up: **APC Smart-UPS
SMC1500** or **SMT1500** (1500VA/900W, pure sine wave, ~$400–500) — the
homelab-community gold standard for USB/NUT monitoring.

## Outstanding / TODO

- [x] Pull nas01's live power draw from iDRAC — 70W measured, 2026-10-07
- [x] Confirm whether the 15" Compaq monitor is LCD or CRT — confirmed LCD
- [x] Read Starlink dish draw from the app: 21W average, 2026-11-15
- [ ] Grab a winter Starlink reading while snow-melt is running to replace the ~100W peak estimate
- [ ] Swap any surge-protector strips that will sit behind the UPS for plain power strips
- [ ] Decide Option A (single 1500VA) vs Option B (1500VA + existing 450VA for WAN)
- [x] Purchase UPS (CyberPower CP1500PFCLCD or APC Smart-UPS SMC1500/SMT1500) — ordered 2026-11-24, arriving Friday 2026-11-27
- [x] <!-- todo: Install closet UPS --> Wire UPS and rack into power (UPS arrives 2026-11-27). Ticked on
      the phone by 2026-11-30.
- [~] Set up NUT talking to the UPS over USB. Interim, 2026-11-27: USB in **vm01**, NixOS module
      `nut-server.nix` in `~/git/nixos` (`usbhid-ups`, UPS name `closet`, upsd on 3493 opened only on
      `tailscale0`, upsmon primary, read-only `homeassistant` user; passwords generated on the host
      in `/var/lib/nut-passwords`). First reading: model CP1500PFCLCDa, OL, 100% charge, 25% load,
      ~27 min runtime, 119V in. HA reaches `100.84.68.105:3493` over Tailscale; HA's NUT integration
      added 2026-11-27 (first HA reading 231 W, ~38 min runtime). Kill-power (UPS cuts
      its outlets at the end of a low-battery shutdown) is **off** while the server is on vm01:
      vm01 would cut nas01's power before nas01 shut down. Turn it on (`killPower = true`) on nas01.
- [x] <!-- todo: Move UPS USB to nas01 --> Move the UPS USB cable and `services.nutServer` from vm01 to
      nas01, make the other hosts NUT clients, enable kill-power on nas01, and repoint HA's NUT
      integration. **Done 2026-11-30.** Cable and server on nas01 (`usbhid-ups` with `pollonly`),
      kill-power on. upsmon secondaries, all logged in to `closet@100.73.114.76:3493` as user
      `secondary`: vm01 and log01 (`nut-client.nix`), sands-bak01 (`setup.sh` step 18, `nut-client`
      apt package), and OPNsense (`os-nut` plugin in netclient mode, set through the plugin's model so
      it's in config.xml; needed the 26.7.8_2 → 26.7.10p1 update first; low battery halts it via
      `rc.halt`). HA's NUT entry reconfigured in place to nas01. The CyberPower driver twice stayed
      stale after a USB I/O error (14:55 during a rebuild, 15:19 around a closet power event), so
      nas01 runs `nut-driver-watchdog` (every minute; restarts `upsdrv` after 30 s stale, logs as
      `nut-watchdog`); tested by stopping the driver, recovered in 40 s.
- [~] Confirm "on battery" / low-battery signal reaches Home Assistant and triggers a
      graceful nas01 shutdown on extended outage. **Power-down test 2026-12-03** (UPS unplugged
      09:03 CST, left to run down): every host saw on battery, and HA pushed it. nas01's driver hit
      a USB I/O error at 09:14:59, and upsmon treated on battery plus lost contact as critical,
      forcing a shutdown at 09:15:36 at **39% charge, about 18 min of runtime left**. Low battery
      was never reached. log01, vm01 and sands-bak01 shut down cleanly. OPNsense restarted too
      (up 09:19); its shutdown wasn't checked. nas01 synced ZFS and sent `shutdown.return`
      (off after 60 s, on 120 s after mains returns). Outlets were cut about 09:18:10, and
      the outlets came back on (iDRAC: PSU input back 09:21:03). The hosts did **not** all boot by
      themselves: Scott pressed the power buttons on nas01 (up 09:22:43), sands-bak01 and the
      others, since the battery hadn't run flat.
      HA wasn't a NUT client and lost power without shutting down. Fixed on the HA side the same
      day (automation shuts the HA host down on FSD or on losing NUT while on battery; details in
      the private homeassist repo). Then the NUT server moved back to vm01 (items below).
      Still open: a retest with vm01 as server that runs down to low battery.
- [x] Stop a stale driver from shutting the closet
      down early. upsmon's `DEADTIME` is the default 15 s, but `nut-driver-watchdog` only restarts
      `upsdrv` after 30 s stale, checked once a minute. On battery, upsmon declares the UPS dead and
      forces a shutdown before the watchdog can recover the driver (2026-12-03: stale 09:15:17,
      FSD 09:15:36). Options: raise `DEADTIME` (e.g. 120 s) on nas01 and the secondaries, or make
      the watchdog fast enough to beat it (every 10 s, restart after 15 s). The USB I/O errors are
      recurring (2026-11-30 ×2, 2026-12-03 09:14:59, and HA lost NUT again from 11:14 to 11:17 the
      same day), so also try another USB cable or port. A network card isn't an option: the
      CP1500PFCLCD has no card slot. Getting one means a different UPS (e.g. CyberPower PR/OL
      series + RMCARD, or APC SMT + network card), which isn't worth it before fixing the timing.
      **Done 2026-12-03** (nixos `bd87610`). `DEADTIME 90` on the server, the NixOS clients and
      sands-bak01 (OPNsense keeps its default of 15 s). The watchdog now checks every 15 s and
      restarts the driver after 15 s stale. The USB cable and NUT server moved back to vm01, which
      had no USB errors in its three days as server. Clients repointed to vm01
      (`100.84.68.105`): nas01 and log01 via `nut-client.nix`, sands-bak01's `upsmon.conf` by
      hand (`setup.sh` updated to match), OPNsense's os-nut `netclient` address in config.xml
      (backup `config.xml.bak-20261203-nut`, then `configctl template reload OPNsense/Nut` and
      `configctl nut restart`), and HA's NUT entry.
- [x] Set nas01's BIOS AC power recovery to **On**
      (`racadm set BIOS.SysSecurity.AcPwrRcvry On`, applied by a BIOS job at the next reboot).
      It's `Last` (read 2026-12-03). After the test nas01 stayed off until its power button was
      pressed, because the OS had powered it off before the outlets were cut. With `On`, a
      kill-power cycle brings it back by itself. Check the same BIOS setting ("restore on AC
      power loss") on vm01, log01 and sands-bak01. A host that stays off after an outage
      needs someone at the closet. The iDRAC can't watch an outage (it's on the
      same UPS outlets and goes dark with nas01), but its Lifecycle log records when nas01
      turned off (`SYS1001`) and when PSU input returned (`PSU0800`). PSU input returns
      about 2 min after mains (`load.on.delay` 120 s), which dates the outage afterwards.
      Whether the battery ran flat shows in NUT's first `battery.charge` after boot
      (42% on 2026-12-03). **Done 2026-12-03:** set through racadm, BIOS job
      `JID_963418889138`, applies at nas01's next reboot. vm01 boots on AC (set by Scott).
      Still to check: vm02 (ex-log01) and sands-bak01.
- [~] <!-- todo: UPS retest with vm01 as NUT server --> Power-down test with vm01 as the NUT
      server. **Test 2, 2026-12-03** (unplugged 12:20 CST): at 12:31:36 vm01's driver hit
      the same `nut_libusb_get_report: Input/Output Error` as nas01 had, at 28% while
      discharging, so the fault follows the UPS, not the host. The watchdog restarted
      the driver at 12:32:15, but the stuck driver ignored SIGTERM, so systemd waited out
      the 90 s stop timeout before killing it. The new driver read the UPS fine at
      12:33:46, but upsmon's 90 s DEADTIME had already expired at 12:33:25 and set FSD.
      nas01, log01 and sands-bak01 shut down cleanly at 12:33, and OPNsense earlier (its
      DEADTIME is still 15 s). `ups-endgame` saw nas01 go quiet at 12:34:09, but
      `upsdrvctl shutdown` failed at 12:35:09 ("Can't open .../nut-2.8.4/etc/ups.conf":
      the unit lacked `NUT_CONFPATH`), so the outlets stayed on. The UPS ran flat at about
      13:04 and HA lost power. vm01 lasted on its own battery until upower powered it off
      at 13:54. Mains came back at 14:52 (iDRAC AC reboot), went off again from about
      14:56 to 15:12, and the hosts on UPS outlets booted twice. vm01 didn't wake on
      AC either time, and nas01 stayed off (AC recovery was still Last until that boot).
      Both were started by hand at 16:36, and nas01's BIOS job applied (AcPwrRcvry=On).
      Fixes (nixos repo): `NUT_CONFPATH`/`NUT_STATEPATH` for `ups-endgame` (dry run of
      `upsdrvctl -t shutdown` now finds the config) and `TimeoutStopSec=5s` on upsdrv,
      so the watchdog's restart lands about 40 s after the error, well inside DEADTIME.
      OPNsense taken out of NUT the same day (os-nut disabled, config backup
      `config-manual-prenutdisable-*` in `/conf/backup` and in the parent repo's `configs/`).
      Later the same day: HA no longer shuts itself down, its "on battery" push now survives an HA
      restart, and FSD clears 15 s after mains returns (was 180 s, longer than the 120 s outlet
      delay). Expected for test 3: on-battery push, then the low-battery push at 10% / 5 min. On
      FSD, nas01, log01 and sands-bak01 shut down (OPNsense and HA stay up); vm01 stays up and logs
      `ups-endgame` (journal tag), the UPS cuts its outlets, and they come back when mains
      returns. Then nas01 and vm01 boot on their own (nas01 AC recovery On, applied 2026-12-03;
      vm01 Wake on AC to check), HA boots, and a "Closet power restored" push arrives.
      **Test 3, 2026-12-04** (unplugged 08:17:52 CST): mostly passed. All three pushes arrived
      (on battery 08:18:29, under 10 min, low battery), and there was no USB error. LB at
      08:42:35 (11%, 279 s), FSD 08:42:37. log01 and sands-bak01 shut down at once, nas01 by
      08:44:16. `ups-endgame` saw nas01 quiet at 08:44:45, and the outlet cut worked
      (`shutdown.return` accepted 08:45:47). Mains was plugged back in at 08:44:50, before the
      cut, which showed the outlets cycle anyway; that's what boots the hosts that powered
      off. Outlets off about 08:46:47, back about 08:47:50. log01 booted 08:48:31,
      sands-bak01 08:48:19, nas01 by itself at 08:52:22 (AC recovery On works). HA and
      OPNsense came back, and "Closet power restored" arrived at 09:02:36. It was late
      because vm01 was rebooted by hand at 08:55 (looking for Wake on AC, not found yet) and
      HA reads NUT from it. Two problems:
      1. The endgame restarted upsmon at 08:47:43 while the outlets were off. The UPS reported
         OB, then its USB device vanished ("No matching HID UPS found"). 90 s later upsmon set
         FSD again (08:49:39) and re-ran the endgame, whose outlet cut then failed for lack of a
         driver. No host acted on the second FSD, but only because of timing. Fixed the same
         day: upsmon stays stopped from the cut until the UPS has read OL for 2 min, and upsd is
         restarted (clearing FSD) once the outlets are off.
      2. sands-bak01 powered off at 08:42:40 and turned itself back on 44 s later, still on
         battery, then shut down again on FSD at 08:45:58. Its BIOS power-on settings
         (wake-on-LAN, power-on after shutdown) need checking.
      Also added 2026-12-04, as a fallback for when the outlets don't cycle (test 2, and the
      failed second cut in test 3): after 2 min steady on mains, `ups-endgame` sends three rounds
      of Wake-on-LAN magic packets from vm01 to log01 and sands-bak01 (nixos `wakeAfter`). log01
      has WoL on in NixOS (takes effect at its next boot); sands-bak01's OS already had
      `Wake-on: g`. Both still need WoL enabled in the BIOS (vm02, ex-log01: Wake on LAN/PME, ErP off;
      sands-bak01: S5 Wake on LAN on, S5 Maximum Power Savings off). nas01 doesn't need it:
      it boots on AC and has the iDRAC.
      **sands-bak01 BIOS set 2026-12-04** (HP ProDesk 600 G4 DM, Q22 02.06.03): After Power
      Loss = Power On, S5 Maximum Power Savings off, S5 Wake on LAN = Boot to Hard Drive.
      Tested the same day: a clean poweroff stayed off for 60 s (no repeat of the self
      power-on above). One subnet-broadcast packet to port 9 didn't wake it; a batch of subnet
      and 255.255.255.255 broadcasts on ports 9 and 7 did, booting it within 30 s. Which variant
      it needs wasn't isolated, so `ups-endgame` now sends all four every round. The
      After Power Loss setting is untested until the next UPS test.
