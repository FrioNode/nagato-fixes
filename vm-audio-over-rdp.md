# VM audio silent over RDP

- **Date:** 2026-11-24
- **Machine:** magenta (Win11 VM) + nagato host

## Symptom

VM audio (browser notifications, YouTube) was audible on the host when using
the VM console, but silent in the RDP session, even with RDP audio set to
"play on remote". YouTube never played sound; notifications sometimes did.

## Cause

The VM's sound card used the SPICE audio backend. SPICE audio only reaches a
connected SPICE viewer. During RDP use there is no SPICE viewer attached, so
"play on remote" had nowhere to go. The console worked because using it
attaches a viewer.

Wrong turn: the fix was first aimed at Remmina on nagato (`sound=local` in
the Remmina profile). Wrong machine — the actual RDP client is minicube's
built-in Remote Desktop Connection (mstsc) to 192.168.1.189:3389. The
Remmina setting is harmless and still in place, but it was never the fix.
Remmina itself was shut down the same day; the profile is kept for future use.

## Fix

Switch the VM audio backend from SPICE to PulseAudio, so the VM's sound card
outputs straight to nagato's speakers no matter how the VM is used.

1. Persistent VM config — replace the audio element:

```xml
<audio id='1' type='pulseaudio' serverName='/run/user/1000/pulse/native'/>
```

(Applied via `virsh dumpxml --inactive`, edit, `virsh define`. The
`serverName` attribute is supported by the libvirt schema.)

2. QEMU must run as the desktop user to reach his PulseAudio socket
(`/run/user/1000` is mode 700). In `/etc/libvirt/qemu.conf`:

```
user = "frio"
group = "frio"
```

Then `sudo systemctl restart libvirtd` (running VMs are not affected).
libvirt's dynamic ownership re-chowns the disk/NVRAM at VM start, so the
mode-600 libvirt-qemu-owned files are not a problem.

3. AppArmor: the stock `libvirt-qemu` abstraction only allows the old
`~/.pulse-cookie` path. The modern cookie needs a rule, via the
abstraction's drop-in directory,
`/etc/apparmor.d/abstractions/libvirt-qemu.d/pulse-cookie`:

```
owner @{HOME}/.config/pulse/cookie rwk,
owner @{HOME}/.config/pulse/client.conf r,
```

Then `sudo systemctl reload apparmor`. The socket connect itself needs no
rule (no unix-socket rules in the profile means connects are allowed), and
PulseAudio shared memory is already covered.

4. Full shutdown + start of the VM. A guest reboot (`virsh reboot`) is NOT
enough — it keeps the old QEMU process and the old config. See
`virsh-shutdown-ignored.md`: the ACPI shutdown doesn't work on this VM, so
shut down from inside Windows.

## Verify

- `ps` shows QEMU running as `frio`, cmdline contains
  `-audiodev {"id":"audio1","driver":"pa","server":"/run/user/1000/pulse/native"}`.
- `pactl list clients short` on the host shows `qemu-system-x86_64`.
- In the VM, `Get-CimInstance Win32_SoundDevice` shows
  "High Definition Audio Device", Status OK.
- Benson confirmed 2026-11-24 18:32: YouTube plays on nagato's speakers.

## Rollback

- Pre-change XML: `/tmp/win11-before.xml` on nagato (also
  `~/workspace/win11.xml.bak` in the sandbox). `virsh define` it back.
- qemu.conf user/group back to `libvirt-qemu`, restart libvirtd.
- Remove the AppArmor drop-in file, reload AppArmor.
