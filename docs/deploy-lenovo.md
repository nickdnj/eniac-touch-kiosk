# Bring-up: the replacement ENIAC kiosk on Doug's Lenovo mini PC

The museum's OptiPlex 9020M died (December 2026). Doug gave Nick an old
Lenovo mini PC to wipe and reuse. This page covers what's different on the
Lenovo. Everything else is the one-stick install in
[deploy-x86.md](deploy-x86.md): the stick, the guard, the first boot, and
Steps 6–10. That page is written for the Dell. Where it says F2 or F12 at
the Dell logo, use the Lenovo keys below.

On Nick's home LAN before the wipe, the box was 192.168.86.191 (`inventory`,
Ubuntu 18.04, nobody knows the password). The wipe makes that irrelevant.

## The one honest limitation

The box can't be reached remotely before the install (unknown password), so
**one session at the box needs a monitor and a USB keyboard**. You need them
for: the BIOS settings, picking the stick at F12, reading the guard banner,
and typing `yes`. Any TV with HDMI and any USB keyboard will do. After that
the box needs neither, and everything else runs over SSH.

### Keyboard only, no monitor (blind F12)

On Doug's Lenovo, a power-on with the stick plugged in still boots the old
disk (tested 2026-12-10: the SSH banner stayed OpenSSH 7.6). So the stick
must be picked at F12. Without a monitor, that can be done blind, with the
Mac watching the network:

1. Build an **unattended** stick, which never asks a question:
   `scripts/make-install-stick.sh --unattended-wipe --reuse-offline --release dist/<tarball>`.
   You type `ERASE-ON-BOOT` to confirm. Write it with `--image ... --write-to diskN`.
2. On the Mac, watch the box by MAC address and SSH banner: ping-sweep the
   LAN, then `arp -an` for its MAC, then `nc <ip> 22`. The live installer may
   get a different DHCP address from the old OS.
3. At the box: plug in the keyboard and the stick, power on, and tap **F12**
   about twice a second for 10 s. The boot menu opens with the top entry
   highlighted. Press **↓ N times, then Enter**. Start with N = 1.
4. If the old OS comes back within about 2 minutes (banner `OpenSSH_7.6`),
   that entry was the old disk. Pull the power and repeat with N + 1. If it
   doesn't come back, the stick booted: grub starts the ENIAC entry after
   30 s and the install runs by itself. It's done when
   `ssh -i ~/.ssh/kiosk_3280 vcfed@<ip>` logs in to the new system.
5. The guard still runs. If it refuses (two internal disks, or a kiosk
   already on the disk), nothing is written, and the new system never
   appears. Overriding that needs a monitor.
6. Afterwards, re-flash the stick in confirm mode, or erase it. **An
   unattended stick erases any PC that boots it.**

"After Power Loss → Power On" can't be set blind. Set it later in F1 with a
monitor, or over SSH if the model has Lenovo's WMI BIOS interface
(`/sys/class/firmware-attributes/thinklmi/`, kernel `think-lmi`).

## Lenovo keys (ThinkCentre Tiny / M-series)

| Key, tapped at the red **Lenovo** logo | What |
|---|---|
| **F1** | BIOS setup |
| **F12** | one-time boot menu (pick the USB stick) |
| Enter | interrupt menu (on some models it offers F1/F12) |

If the logo flashes by, power off, then power on and tap the key about twice
a second straight away.

If the BIOS asks for a **supervisor password**, Doug or a former owner set
it. Ask Doug. Don't try to guess or bypass it.

## BIOS settings (F1)

Menu names vary a little between models and BIOS versions. Look for these:

| Where (typical) | Setting | Value | Why |
|---|---|---|---|
| Power | **After Power Loss** | **Power On** | The gate: the exhibit comes back by itself after a power cut. No script can set this. |
| Startup | **CSM** / Boot Mode | CSM **Disabled**, Boot Mode **UEFI Only**, if offered | UEFI lets the installer put the internal disk first in the boot order by itself. Older models without UEFI work too (see below). |
| Startup | **Primary Boot Sequence** | internal disk (SATA/M.2) **first** | A stray USB stick can't hijack a reboot. Use F12 for the one-time stick boot. |
| Startup | Boot Up Num-Lock, Quick/Diagnostic boot | leave as is | |
| Security | **Secure Boot** | leave as is | Ubuntu 24.04 boots with Secure Boot on or off. |
| Power | Enhanced Power Saving Mode / ErP | Disabled, if present | Some Lenovos stay off after AC returns with ErP on. |
| Configuration / Startup | "Keyboardless operation" / "Error on no keyboard" | allow booting without a keyboard, if present | The museum box has no keyboard. |

Save with **F10 → Yes**.

**Legacy-only BIOS (no UEFI menu):** the stick still installs. The
installer can't change the boot order, so either pull the stick out when the
screen says the install has finished and is rebooting, or rely on the disk
being first in the boot sequence (above). If it boots the stick again by
mistake, the guard refuses ("already installed by THIS stick") and nothing
is written.

## Video and touch

Lenovo Tiny models usually have **DisplayPort**, plus VGA or HDMI depending
on the model. Check the back panel. If the touch panel is HDMI-only and the
box has only DP, use a **DP→HDMI cable** (a passive one is fine). Plug in
the panel's **USB touch cable** too. Video alone gives a perfect picture and
no touch (deploy-x86.md, Step 8).

The Lenovo's power brick is round-tip, 20 V. Bring that one, not the Dell's.

## Bench install at home (the run)

1. Plug in the HDMI TV or monitor, a USB keyboard, Ethernet (optional), and the
   **ENIAC KIOSK INSTALLER** stick.
2. Power on and tap **F1**. Set the BIOS as above. Save with **F10**.
3. Power on and tap **F12**. Choose the USB stick (the "UEFI:" entry if
   there are two).
4. Grub menu: wait 30 s or press Enter. **ENIAC kiosk: ERASE internal disk + install** is the default.
5. About a minute later the guard holds a banner on screen for 15 s:
   `WILL ERASE: /dev/sda <size> <model>`. It must be the Lenovo's own disk.
   - If it says `REFUSING TO INSTALL` because the old Ubuntu looks like a
     kiosk (for example a console autologin), Doug has approved the wipe.
     Reboot to the grub menu, highlight the ENIAC entry, press `e`, add
     `eniac.overwrite-kiosk=yes` before the ` ---` on the `linux` line, then
     press Ctrl+X.
   - If it refuses because it sees **two** internal disks, add
     `eniac.disk=/dev/<the one to erase>` the same way.
6. At `Continue with autoinstall? (yes|no)`, type `yes` and press Enter. Walk away.
7. About 20–40 minutes later the ENIAC Start screen appears. It reboots twice
   on the way. Pull the stick out any time after the first reboot.
8. Checks from the Mac (the box gets a DHCP address; look for `eniac-kiosk`
   in the router's client list):
   ```bash
   ssh -i ~/.ssh/kiosk_3280 vcfed@<ip> 'eniac-touch-kiosk status; sudo eniac-touch-kiosk selftest'
   ```
   Expect the bridge active, X and Chromium running, and `selftest: ok`.
9. Set the staff PIN (the museum's PIN; see Nick's notes):
   ```bash
   ssh -i ~/.ssh/kiosk_3280 vcfed@<ip> 'echo <PIN> | sudo eniac-touch-kiosk set-pin --stdin'
   ```
10. Power-cut test at home: pull the plug, wait 10 s, plug it back in. It must
    reach the Start screen with nobody touching it. Do it three times.
11. Run Trajectory, Fire Mission and Battleship once each, all the way to
    landing. On the old box these restarted the core every ~15 s, which
    `stallMs: 30000` in this release fixes. Then:
    `ssh ... 'journalctl -u eniac-touch-kiosk-bridge --since -15min | grep -c "core restart"'`
    should print 0 or close to it.

## Museum install

1. Take: the Lenovo, its power brick, a DP→HDMI cable if needed, and a USB
   keyboard just in case. The touchscreen is already there.
2. Mount the Lenovo where the dead OptiPlex was. Plug in the panel's video
   **and USB touch cable**, wired Ethernet (optional; the kiosk needs no
   network), and power.
3. Power on, hands off. It must reach the Start screen by itself.
4. Touch test: tap all four corners and the centre. Play Squares, Trajectory and
   Fire Mission. Five taps on the ENIAC wordmark → the PIN pad → the staff PIN → S13.
5. Power-cut test once more on the floor (wall plug). **The monitor must come
   back on by itself too** (deploy-x86.md, Step 9).
6. If it's on the museum LAN, note its address (router lease
   `eniac-kiosk`) so `ssh -i ~/.ssh/kiosk_3280 vcfed@<ip>` works for future
   updates. Old notes refer to the dead box as 10.130.10.42; the new one
   gets its own DHCP address.
7. Label the box "ENIAC kiosk. Don't unplug." Keep the installer stick at
   home, labelled "ERASES DISK".

## If it goes wrong

| Symptom | Do |
|---|---|
| F12 menu doesn't list the stick | BIOS → Startup: enable USB boot. With CSM disabled, a legacy-only stick won't show; this stick is UEFI-bootable, so try the other USB port, or re-flash it. |
| Installer stops at a `root@ubuntu-server:/var/snap/subiquity/…#` shell (repeated `subiquity/Network/_send_update` lines above it); stick stays busy, never reboots | The installer crashed scanning the disk: `/var/log/installer/subiquity-traceback.txt` says `block probing crashed with TimeoutError`, then `Invalid dep_id (lvm-partition-…)`. Old Ubuntu LVM on a slow disk. Happened on Doug's Lenovo (HGST 500 GB, Ubuntu 18.04 LVM), 2026-12-10. Nothing has been written yet. Fix, at that shell, only once you are sure it is the right box (the guard's `WILL ERASE` line in `journalctl -t subiquity_echo.*` names the disk): `vgchange -an <vg>; wipefs -a /dev/sdX3 /dev/sdX2 /dev/sdX1; wipefs -a /dev/sdX; reboot`. The empty disk can't boot, so the box boots the stick on its own and the install goes through. |
| Black screen after the install, box pingable | Video on the other port; or `ssh ... eniac-touch-kiosk logs` |
| Login prompt instead of the exhibit | The first-boot kiosk install failed: `ssh ... sudo cat /var/log/eniac-kiosk-firstboot.log`. It retries every boot. |
| Doesn't power on after a power cut | BIOS → Power → After Power Loss → Power On (and ErP off) |
| Everything else | Troubleshooting in [deploy-x86.md](deploy-x86.md#troubleshooting) |
