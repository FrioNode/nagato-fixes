# libvirt default network down — VM won't start

## Symptom

- 2026-11-27 ~08:57 EAT: the win11 VM failed to start from virt-manager.
  `Error starting domain: Requested operation is not valid: network
  'default' is not active`. The VM itself was fine (Shutoff, not broken) —
  its NAT network was down.

## Cause

- The libvirt `default` network (NAT, 192.168.122.0/24, gateway
  192.168.122.1) needs its own dnsmasq listening on 192.168.122.1:53
  (DNS + DHCP for the VM). It would not start:
  `dnsmasq: failed to create listening socket for 192.168.122.1:
  Address already in use`.
- The system `dnsmasq` service (enabled at boot, default config — no
  `interface` or `listen-address` set) was already listening on
  0.0.0.0:53, which covers every address including 192.168.122.1. It
  grabbed port 53 first at boot, so libvirt's dnsmasq could not bind.
- nagato's own DNS does not use the system dnsmasq — `/etc/resolv.conf`
  is managed by Tailscale (nameserver 100.100.100.100). The system
  dnsmasq serves nothing configured (no DHCP, no custom config); it was
  most likely installed by the hotspot setup work, which will need its
  own dnsmasq config for the Wi-Fi interface (wlp2s0) when the AP card
  arrives.

## Fix

Pin the system dnsmasq to the LAN interface only, so it leaves
192.168.122.1 alone:

```
printf "interface=eno1\nbind-interfaces\n" | sudo tee /etc/dnsmasq.d/libvirt.conf
sudo systemctl restart dnsmasq
sudo virsh net-start default
sudo virsh net-autostart default   # already set; keeps it up after reboot
sudo virsh start win11
```

## Verify

- `sudo virsh net-list --all` shows `default active yes`.
- `sudo ss -tulnp | grep ":53 "` shows two dnsmasqs: the system one
  on 127.0.0.1:53 and 192.168.1.189:53 only, and libvirt's on
  192.168.122.1:53. Both coexist.
- `sudo virsh domstate win11` shows `running`; the VM boots and RDP
  works at 192.168.1.189:3389.
- Verified 2026-11-27 ~09:00 EAT: network active, VM started, Benson
  confirmed it booted fine.

## Notes

- Do not just stop/disable the system dnsmasq: the hotspot setup may
  need it later. Binding it to `eno1` keeps it running for the LAN and
  lets libvirt have its own address.
- If the hotspot later needs dnsmasq on the Wi-Fi interface, add
  `interface=wlp2s0` to a file in `/etc/dnsmasq.d/` — do not remove the
  `bind-interfaces` line, or the 0.0.0.0 bind comes back and breaks the
  VM network again.
- The same morning, `/root/.ssh/config` had vanished again after a VM
  replacement — restored with `cp /home/hatch/.ssh/config
  /root/.ssh/config` + `sed 's|~|/home/hatch|g'` before any of this
  worked. If SSH to nagato fails with `Connection reset by 198.19.0.1
  port 3128`, check that file first.
