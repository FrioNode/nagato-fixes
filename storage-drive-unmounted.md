# STORAGE drive unmounted after a USB stick was plugged in

- **Date:** 2026-11-24
- **Machine:** nagato (Debian 13 host)

## Symptom

The STORAGE drive (exFAT, old S:) stopped mounting at boot, and the Samba
share went dead until someone logged in on the desktop.

## Cause

Two separate things:

1. STORAGE used to mount only at desktop login via udisks — no fstab entry,
   so at boot (before login) it wasn't there and Samba shared nothing.
2. Disk device names SHIFT when a USB drive is attached. A Ventoy stick
   took `sda`, and the internal disk moved `sda` → `sdb` (STORAGE is now
   `sdb3`). Any fix that addresses the disk by `sdX` name is pointing at
   whatever happens to be plugged in.

Wrong turn: the first fstab fix queried `/dev/sda3`, got an EMPTY UUID, and
wrote an empty-UUID line into fstab — which briefly unmounted STORAGE and
broke the share. Always verify the UUID is non-empty before writing it.

## Fix

Mount by UUID in `/etc/fstab`:

```
UUID=F84A-93BB /media/frio/STORAGE exfat defaults,uid=1000,gid=1000,fmask=0022,dmask=0022,nofail 0 0
```

Then:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

## Verify

`findmnt /media/frio/STORAGE` shows `/dev/sdb3` exFAT mounted there, files
list intact, `smbd` active, and `smbclient` lists STORAGE. STORAGE now
mounts at boot, before any login.

## Notes

- Rule: always identify disks by UUID, never by `sdX` name, and verify the
  UUID is non-empty before writing it into fstab.
- The other surviving drive, NAGATO (sda4), is unmounted.
