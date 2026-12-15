# USB passthrough — any stick, no VM config change

## Symptom

- 2026-11-26: Benson plugged a USB stick into nagato and asked how the VM
  sees it. The first attach worked, but it was the wrong setup: the device
  was written into the VM's saved config, tied to that one stick
  (vendor:product 0105:1234). His call: a cyber takes a different stick
  every customer, so the VM must take any stick, and nothing about a stick
  belongs in the VM config.

## Cause

- libvirt USB passthrough is a per-device hostdev entry. Attached with
  `--live --config`, that entry is saved in the domain XML and is specific
  to one vendor:product pair. If the stick is unplugged when the VM starts,
  the start can fail on the missing device, and every new stick needs a new
  entry.
- Plain `virsh` as `frio` connects to `qemu:///session`, which is empty —
  the VM lives on `qemu:///system`. That is why the first attach attempt
  failed with `error: failed to get domain 'win11'`. VM management needs
  `sudo virsh` or `virsh -c qemu:///system` (`frio` is in the libvirt
  group, so the `-c` form needs no sudo).

## Fix

A helper script, `/usr/local/bin/usb-to-vm` on nagato, attaches whatever
USB storage is currently plugged in — live only, never `--config`:

```
usb-to-vm           # attach every USB stick currently plugged in
usb-to-vm detach    # detach every USB device currently passed to the VM
```

How it works:

- Finds USB disks with `lsblk` (`TRAN=usb`), reads each one's
  vendor:product with `udevadm`, unmounts anything the host automounted
  from it, and runs `virsh -c qemu:///system attach-device win11 <xml>
  --live` with a generated hostdev XML (`managed=yes`).
- It **never** attaches the main drive: the SanDisk Portable SSD
  (0781:55bb) is excluded by vendor:product. Root (`/`), `/boot/efi` and
  STORAGE all live on that one physical drive — passing it through would
  kill the host.
- The generated XML is kept at `/tmp/usb-<vid>_<pid>.xml` so `detach` can
  reuse it. Shutting the VM down also returns every device to the host.
- The VM already has a USB 3 controller (`qemu-xhci`), so no hardware
  has to be added to the domain.

The bad first setup was undone before the helper went in:

```
sudo virsh detach-device win11 /tmp/usb-stick.xml --live --config
```

After that, both the live XML and the saved XML contain zero `hostdev`
entries. The stick from that first test was a 59 GB Trust stick
(0105:1234, `/dev/sdb`).

## Verify

- `usb-to-vm` with no stick plugged in prints `skip /dev/sda
  (0781:55bb) — main drive, never attached` and `no USB sticks to attach`.
- `usb-to-vm detach` with nothing passed through prints `nothing passed
  through right now`.
- With a stick plugged in: `usb-to-vm` attaches it, and the VM shows it
  as a USB drive (checked with `Get-Disk` on the VM — a passed stick
  appears as a `Generic Mass Storage` disk, Online). Windows mounts it
  on its own; no manual mounting in the VM.
- Live attach verified end to end 2026-11-26 ~11:11 EAT: Benson plugged
  a stick in, ran `usb-to-vm`, and it showed up in the VM.
- The attach itself is the same `virsh attach-device --live` call that
  was verified working earlier the same day (the Trust stick showed up in
  the VM as Disk 1, 63,333,990,400 bytes, Online).

## Notes

- If a stick doesn't come back to the host after a detach (it kept
  re-enumerating in `dmesg` after the first detach: device numbers 7–10
  in a few seconds, then gone), unplug it and plug it back in.
- SPICE USB redirection was not used: it needs a SPICE viewer, and Benson
  reaches the VM over RDP from minicube, not a SPICE client.
- Whole-controller passthrough (VFIO) was not used either: it would hand
  the host's USB ports to the VM permanently, needs IOMMU work, and the
  host would lose those ports.
