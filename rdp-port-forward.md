# LAN PCs reach the VM's RDP at 192.168.1.189:3389

- **Date:** 2026-11-23
- **Machine:** nagato (Debian 13 host)

## Design

The win11 VM sits behind libvirt NAT at 192.168.122.44 (pinned via a static
DHCP lease). LAN PCs reach its RDP through a port forward on nagato's LAN
IP. The rules live in a libvirt network hook so they survive network
restarts: added when the `default` network starts, removed when it stops.

## The hook

`/etc/libvirt/hooks/network`:

```bash
#!/bin/bash
# Port forward to win11 VM 192.168.122.44: RDP 3389
# + allow the VM to reach the host's Samba (libvirt blocks guest->host
# INPUT except DNS/DHCP by default).
# Managed by libvirt network hook: added on 'default' start, removed on stop.
if [ "$1" = "default" ]; then
  if [ "$2" = "started" ]; then
    /usr/sbin/iptables -t nat -C PREROUTING -p tcp --dport 3389 -j DNAT --to-destination 192.168.122.44:3389 2>/dev/null || /usr/sbin/iptables -t nat -A PREROUTING -p tcp --dport 3389 -j DNAT --to-destination 192.168.122.44:3389
    /usr/sbin/iptables -t nat -C OUTPUT -p tcp -d 192.168.1.189 --dport 3389 -j DNAT --to-destination 192.168.122.44:3389 2>/dev/null || /usr/sbin/iptables -t nat -A OUTPUT -p tcp -d 192.168.1.189 --dport 3389 -j DNAT --to-destination 192.168.122.44:3389
    /usr/sbin/iptables -C FORWARD -d 192.168.122.44 -p tcp --dport 3389 -j ACCEPT 2>/dev/null || /usr/sbin/iptables -I FORWARD -d 192.168.122.44 -p tcp --dport 3389 -j ACCEPT
    /usr/sbin/iptables -C INPUT -i virbr0 -p tcp --dport 445 -j ACCEPT 2>/dev/null || /usr/sbin/iptables -I INPUT -i virbr0 -p tcp --dport 445 -j ACCEPT
    /usr/sbin/iptables -C INPUT -i virbr0 -p tcp --dport 139 -j ACCEPT 2>/dev/null || /usr/sbin/iptables -I INPUT -i virbr0 -p tcp --dport 139 -j ACCEPT
  elif [ "$2" = "stopped" ]; then
    /usr/sbin/iptables -t nat -D PREROUTING -p tcp --dport 3389 -j DNAT --to-destination 192.168.122.44:3389 2>/dev/null || true
    /usr/sbin/iptables -t nat -D OUTPUT -p tcp -d 192.168.1.189 --dport 3389 -j DNAT --to-destination 192.168.122.44:3389 2>/dev/null || true
    /usr/sbin/iptables -D FORWARD -d 192.168.122.44 -p tcp --dport 3389 -j ACCEPT 2>/dev/null || true
    /usr/sbin/iptables -D INPUT -i virbr0 -p tcp --dport 445 -j ACCEPT 2>/dev/null || true
    /usr/sbin/iptables -D INPUT -i virbr0 -p tcp --dport 139 -j ACCEPT 2>/dev/null || true
  fi
fi
```

What it does: DNAT host :3389 to the VM, an OUTPUT DNAT so the forward
works from the host itself, a FORWARD accept, and INPUT accepts so the VM
can reach the host's Samba on 445/139.

## Verify

From the LAN: RDP to 192.168.1.189:3389 reaches the VM. Port 3389 on the VM
(192.168.122.44) answers from the host too. RDP was enabled inside the
guest by Benson (PowerShell, as admin).

## Notes

- Network discovery browsing does NOT cross the NAT — direct UNC paths
  only for shares.
- xrdp for nagato's own desktop is on :3390, not :3389.
- History: a host :445 → VM :445 SMB forward existed briefly. It timed out
  via the host LAN IP because Windows Firewall only allows SMB from the
  local subnet; a POSTROUTING MASQUERADE rule fixed that. Both were removed
  2026-11-24 when the Samba-on-host design (see
  `samba-storage-share.md`) replaced forwarding SMB into the VM.
