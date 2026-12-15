# STORAGE shared from the host via Samba + wsdd

- **Date:** 2026-11-24
- **Machine:** nagato (Debian 13 host)

## Design

The VM and the LAN PCs both see the STORAGE drive as shared storage via
nagato, with no need for the VM and LAN PCs to see each other directly.
This replaced an earlier design that forwarded host :445 to the VM's SMB
(the forward and its MASQUERADE rule were removed the same day).

## Setup

Samba 4.22.11 on the host, sharing `/media/frio/STORAGE` as `[STORAGE]`:

```
[STORAGE]
   path = /media/frio/STORAGE
   browsable = yes
   read only = no
   guest ok = no
   force user = frio
   valid users = frio
```

Samba user password set with `sudo smbpasswd -a frio`. `smbd` listens on
445/139. Windows 11 25H2 refuses guest logons, so the share is
authenticated, not guest.

wsdd (Web Services Dynamic Discovery, advertises nagato under Network in
Windows Explorer) is NOT in Debian 13 apt repos. Installed from source
(christgau/wsdd) to `/usr/local/sbin/wsdd` with a systemd unit,
`WSDD_PARAMS="-4"`, enabled and active, listening on UDP 3702.

## Access paths

- From the VM: `\\192.168.122.1\STORAGE` (192.168.122.1 is the host gateway,
  not the VM — the VM is .44).
- From LAN PCs: `\\192.168.1.189\STORAGE`.
- Also proven from the VM over Tailscale: `\\100.102.136.19\STORAGE`.
- Map as a network drive (e.g. S:) with "Reconnect at sign-in" to make it
  auto-mount at Windows sign-in; the bare UNC path works without mapping.

## Verify

`smbclient` lists STORAGE via both the VM gateway address and the LAN
address. Benson confirmed from inside the VM that the storage was
discovered under Network and files were visible.

## Notes

- The drive mapping once failed for a trivial reason: a single leading
  backslash in the UNC path (`\192.168.122.1\STORAGE`). The
  double-backslash form (`\\192.168.122.1\STORAGE`) maps fine.
- UNC paths collapse in chat display (`\\server\share` arrives as
  `\server\share`) — always send them in code blocks.
- The libvirt hook also allows VM-to-host INPUT on TCP 445/139 over virbr0
  (see `rdp-port-forward.md`).
- STORAGE must be mounted at boot for the share to work — see
  `storage-drive-unmounted.md`.
