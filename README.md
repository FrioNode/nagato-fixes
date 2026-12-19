# nagato fix docs

Small one-file-per-fix records for the nagato-1 machine and its Windows 11 VM.
Each file has the same shape: symptom, cause, fix (with the exact commands),
and how it was verified. Wrong turns are recorded too, so they don't get
repeated.

## Current setup — nagato (Debian 13) + win11 VM

| File | Fix |
| ---- | --- |
| `loggy3-recording-dies.md` | 2026-11-24 — loggy3 recordings died after ~13s; console display sleep (VIDEOCONLOCK) |
| `vm-audio-over-rdp.md` | 2026-11-24 — VM audio silent over RDP; backend switched SPICE to PulseAudio |
| `virsh-shutdown-ignored.md` | 2026-11-24 — `virsh shutdown` does nothing on this VM; shut down from inside Windows |
| `xrdp-second-session-dies.md` | 2026-11-24 — xrdp login closed after ~1s; second Xfce session needs its own D-Bus |
| `brave-cookies-lost-in-xrdp.md` | 2026-11-24 — Brave in xrdp wiped GitHub/Google logins; separate remote profile |
| `storage-drive-unmounted.md` | 2026-11-24 — STORAGE unmounted after a USB stick shifted device names; mount by UUID |
| `virtio-disk-boot-failure.md` | 2026-11-24 — SATA to virtio switch booted to WinRE; driver staging is not enough |
| `samba-storage-share.md` | 2026-11-24 — STORAGE shared from the host via Samba + wsdd |
| `rdp-port-forward.md` | 2026-11-23 — LAN PCs reach the VM at 192.168.1.189:3389 via a libvirt hook |
| `usb-passthrough-any-stick.md` | 2026-11-26 — any USB stick into the VM via the `usb-to-vm` helper, live only, nothing in the VM config |
| `libvirt-default-network-down.md` | 2026-11-27 — VM wouldn't start; system dnsmasq hogged port 53, libvirt network down |
| `any-phone-adb-and-mtp.md` | 2026-12-11 — any customer phone works for ADB + file transfer; one generic udev rule, no per-vendor rules |
| `factory-reset-phone-lock-pin.md` | 2026-12-11 — fresh factory-reset itel refused a lock PIN; mark setup complete first, then set-pin |
| `usb-eject-fake-error.md` | 2026-12-16 — Thunar "Failed to eject" on USB sticks is fake (unmount already done); `safe-eject` helper syncs, unmounts, powers off |
| `proton-authenticator-install-freeze.md` | 2026-12-19 — Proton Authenticator froze 2 min on first launch (locked GNOME keyring) and lagged in xrdp (no render group, software rendering) |

## Historical — old Windows install on nagato-1

That install was wiped on 2026-11-23 in the Debian migration. These are kept
because the lessons (never install a kernel USB filter on a USB-boot machine,
never run that activator again) still apply.

| File | Fix |
| ---- | --- |
| `usbdK-boot-failure-0x7b.md` | 2026-11-22 — UsbDk install bricked the boot (INACCESSIBLE_BOOT_DEVICE); registry fix from a live USB |
| `glasswire-trojan-runtime-dll.md` | 2026-11-22 — GlassWire crashed everywhere; the activator had planted a trojanized VCRUNTIME140.dll |

## Machines

- **nagato** — Debian 13 host, Tailscale 100.102.136.19, LAN 192.168.1.189.
  SSH as `frio`. STORAGE (exFAT) at `/media/frio/STORAGE`.
- **magenta** — Win11 25H2 VM on nagato, Tailscale 100.70.57.110, NAT
  192.168.122.44. RDP from the LAN at 192.168.1.189:3389. SSH as `frio`.
- **minicube** — 32-bit Windows LAN PC (192.168.1.178), the actual RDP client.
  No SSH. RDP to the VM with mstsc; to nagato's desktop via xrdp at
  192.168.1.189:3390.
