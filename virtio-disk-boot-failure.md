# SATA to virtio disk switch booted to WinRE

- **Date:** 2026-11-24
- **Machine:** magenta (Win11 VM)

## Symptom

After switching the VM's boot disk from SATA to virtio, Windows failed to
boot with INACCESSIBLE_BOOT_DEVICE — the VM sat at the WinRE
keyboard-layout screen.

## Cause

The virtio storage driver had been installed with
`pnputil /add-driver C:\Users\frio\viostor\viostor.inf /install`, which
reported success ("Published Name: oem3.inf"). But with no virtio device
present, that only STAGED the driver — it did not create the boot-start
viostor service. With no driver service, Windows couldn't see its boot
disk on virtio.

## Fix

The dummy-disk method: make a virtio device actually present so Windows
Plug-and-Play installs the staged driver for real.

1. Roll back first: re-attach the same qcow2 as SATA (sda). Windows boots
   clean in ~45s.
2. Create a small dummy disk and hot-attach it live as virtio (vdb):

```bash
qemu-img create -f qcow2 /var/lib/libvirt/images/virtio-dummy.qcow2 1G
sudo virsh attach-disk win11 /var/lib/libvirt/images/virtio-dummy.qcow2 vdb --live
```

3. With the device present, Windows PnP auto-installs the staged driver.
   Verify in the guest: `Get-Disk` shows Disk 1 "Red Hat VirtIO" 1GB, and
   `sc qc viostor` shows `START_TYPE 0 BOOT_START` (registry Start=0x0).
4. Shut the guest down cleanly, detach the dummy vdb and the SATA boot
   disk, attach the qcow2 as virtio (vda), delete the dummy file, start.

The driver itself (viostor 0.1.302) was extracted from virtio-win.iso with
7z (`viostor/w11/amd64`) — the sandbox has no loop-mount — and copied to
`C:\Users\frio\viostor` in the guest.

## Verify

After the final boot: `Get-Disk` shows Disk 0 "Red Hat VirtIO", 100GB, GPT;
`driverquery` lists viostor; RDP works on 192.168.122.44:3389 and on the LAN
forward 192.168.1.189:3389. Benson confirmed "system back online".

## Notes

- Lesson: `pnputil /add-driver` staging alone does NOT register a boot
  service. A present device is required — hence the dummy disk.
- During this switch, a shutdown hung because Windows Update (TiWorker.exe)
  was running. A watcher polling `virsh domstate` caught the eventual
  power-off; don't force it while TiWorker is active.
