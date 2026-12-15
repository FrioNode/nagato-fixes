# Any phone works for ADB + file transfer — one generic udev rule

## Symptom

- 2026-12-11 ~12:30 EAT: an itel phone (Transsion, `lsusb` ID
  `18d1:4ee8`, Google Inc. Nexus/Pixel Device (MIDI)) plugged into
  nagato showed in `adb devices` as `no permissions (missing udev
  rules? ...)`, even though `frio` is in `plugdev` and adb
  (1.0.41 / 37.0.1 at `/usr/local/bin/adb`) is complete.
- The bigger problem: a cyber sees a different phone every customer.
  Adding one udev rule per vendor:product does not scale. Windows
  loads the drivers in the background and works with most devices
  almost always — nagato needed the same behaviour.

## Cause

- `/etc/udev/rules.d/51-android.rules` (71 bytes, from Dec 4) only
  covered one vendor, Huawei `12d1`. No rule matched the itel's
  vendor `18d1`, so the device node `/dev/bus/usb/001/008` was
  `root:root` and adb could not open it.
- The file-transfer (MTP) side was already complete and was NOT the
  problem: `libmtp` 1.1.22 + `69-libmtp.rules` (the big device
  database), `gvfs-backends` 1.57.2, `jmtpfs`, `mtp-tools`, Thunar,
  and `gvfs-mtp-volume-monitor` running in the desktop session.
  Only ADB permissions were per-vendor.

## Fix

The per-device line was the first step, and it worked for that one
phone — but it is the wrong shape for a cyber, so it was immediately
superseded by the generic line below. Both live in
`/etc/udev/rules.d/51-android.rules` now; the generic line makes the
vendor lines redundant but harmless.

```bash
# per-device step (itel only — superseded, kept for the record)
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"

# generic step — any USB device, so any customer phone works
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", MODE="0666", GROUP="plugdev"
```

Apply it:

```bash
printf '# Generic: any USB device, so any customer phone works for ADB and MTP without per-vendor rules\nSUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", MODE="0666", GROUP="plugdev"\n' | sudo tee -a /etc/udev/rules.d/51-android.rules
sudo udevadm verify /etc/udev/rules.d/51-android.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=usb
adb kill-server && adb devices
```

## Verify

- `udevadm verify` reports `Success: 1, Fail: 0`.
- After the trigger, USB device nodes are `root:plugdev` with mode
  `0666` (checked on the SanDisk SSD and the Realtek Wi-Fi stick).
- `adb devices` shows the phone as `device`, not `no permissions`.
- `gvfs-mtp-volume-monitor` is running, so a phone set to File
  Transfer shows up in Thunar for browsing and copying.
- Verified 2026-12-11 ~13:14 EAT. The itel was unplugged by then,
  so end-to-end proof on a fresh phone is still pending — the next
  customer phone plugged in is the test.

## Notes

- `MODE="0666"` on every USB device is a deliberate single-user
  choice for this machine (frio is the only user). On a shared
  machine use `MODE="0660"` instead, still with `GROUP="plugdev"`.
- A phone with a broken MTP stack on its own side can still refuse
  file transfer — that happened 2026-12-06 with a Spreadtrum
  (M-KOPA) phone: unlocked, file transfer selected, restarted, still
  refused. That is the phone, not the PC. The fallback is ADB copy,
  which the generic rule also covers for any phone:
  `adb pull <phone-path> <local-path>` and
  `adb push <local-path> <phone-path>`.
- ADB access is a prerequisite for the lock-PIN fix in
  `factory-reset-phone-lock-pin.md`.
- The Linux equivalent of "Windows loads drivers in the background"
  is exactly these three pieces: udev rules (permissions), libmtp's
  device database (`69-libmtp.rules`), and the gvfs MTP backend for
  the file manager.
