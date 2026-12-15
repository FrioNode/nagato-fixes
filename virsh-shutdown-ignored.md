# `virsh shutdown` does nothing on the win11 VM

- **Date:** 2026-11-24
- **Machine:** magenta (Win11 VM)

## Symptom

`sudo virsh shutdown win11` reports "Domain 'win11' is being shutdown", but
the VM stays `running` — tested twice, 200 seconds each, no effect at all.

## Cause

`virsh shutdown` sends an ACPI power-button event to the guest. Two things
were wrong:

1. Windows had its power-button action set to "Do nothing"
   (`ACSettingIndex = 0x0`).
2. Even after setting it to "Shut down" (see below), the ACPI event still
   didn't land — 140+ seconds with no effect. The ACPI shutdown path itself
   appears dead on this VM, not just the setting.

## Fix

Set the power-button action to Shut down anyway (correct behaviour, may help
later), in the VM:

```cmd
powercfg /setacvalueindex 381b4222-f694-41f0-9685-ff5bb260df2e 4f971e89-eebd-4455-a8de-9e59040e7347 7648efa3-dd9c-4e3e-b566-50f929386280 2
powercfg /setdcvalueindex 381b4222-f694-41f0-9685-ff5bb260df2e 4f971e89-eebd-4455-a8de-9e59040e7347 7648efa3-dd9c-4e3e-b566-50f929386280 2
```

GUIDs: SUB_BUTTONS `4f971e89-eebd-4455-a8de-9e59040e7347`,
PowerButtonAction `7648efa3-dd9c-4e3e-b566-50f929386280`, value 2 = Shut
down. Verify in the registry:

```
HKLM\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes\381b4222-f694-41f0-9685-ff5bb260df2e\4f971e89-eebd-4455-a8de-9e59040e7347\7648efa3-dd9c-4e3e-b566-50f929386280
```

But for actually stopping the VM, **shut down from inside Windows**: Start
menu → Power → Shut down, or over SSH:

```cmd
shutdown /s /t 0
```

## Notes

- `virsh reboot` only reboots the guest inside the SAME QEMU process. It
  does not pick up config changes (audio backend, qemu.conf user). Those
  need a full shutdown + `virsh start`.
- A watcher pattern works well for the manual-shutdown case: poll
  `virsh domstate win11` until it reads `shut off`, then `virsh start`
  and verify. That's how the 2026-11-24 audio restart was done.
- If a shutdown ever hangs, check for a blocking app prompt on the RDP
  screen, or Windows Update running (TiWorker.exe) — both have held a
  shutdown before.
