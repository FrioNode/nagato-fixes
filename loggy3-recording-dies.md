# loggy3 recordings die after ~13 seconds

- **Date:** 2026-11-24
- **Machine:** magenta (Win11 VM)

## Symptom

loggy3 (`C:\Users\FRIO\AppData\Local\Loggy3\`) starts recording, then after
about 13 seconds the capture kernel exits with "console display turned off"
and the app gets stuck on "Recovering...". The QXL driver was already
installed and the app had briefly worked.

## Cause

loggy3 captures the CONSOLE display, not the RDP session. When nobody is
looking at the console, Windows locks it and turns the display off after
60 seconds — the VIDEOCONLOCK timeout (console lock display-off). The
recording started while the console was awake, then the display died
mid-recording. A screenshot of the console proved it: pure black, and one
keystroke woke it to the lock screen. Not a driver fault.

## Fix

Set the display and sleep timeouts to never (0) on the Balanced scheme,
AC and DC, and turn the screensaver off. Run in the VM (PowerShell):

```powershell
powercfg /setacvalueindex SCHEME_CURRENT 7516b95f-f776-4464-8c53-06167f40cc99 8EC4B3A5-6868-48c2-BE75-4F3044BE88A7 0
powercfg /setdcvalueindex SCHEME_CURRENT 7516b95f-f776-4464-8c53-06167f40cc99 8EC4B3A5-6868-48c2-BE75-4F3044BE88A7 0
powercfg /setdcvalueindex SCHEME_CURRENT 7516b95f-f776-4464-8c53-06167f40cc99 3c0bc021-c8a8-4e07-a973-6b14cbcb2b7e 0
powercfg /setacvalueindex SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 29f6c1db-86da-48c5-9fdb-f2b67b1f44da 0
powercfg /setdcvalueindex SCHEME_CURRENT 238c9fa8-0aad-41ed-83f4-97be242c8f20 29f6c1db-86da-48c5-9fdb-f2b67b1f44da 0
powercfg /setactive SCHEME_CURRENT
Set-ItemProperty 'HKCU:\Control Panel\Desktop' ScreenSaveActive '0'
```

GUIDs: SUB_VIDEO `7516b95f-f776-4464-8c53-06167f40cc99`,
VIDEOCONLOCK `8EC4B3A5-6868-48c2-BE75-4F3044BE88A7`,
VIDEOIDLE `3c0bc021-c8a8-4e07-a973-6b14cbcb2b7e`,
SUB_SLEEP `238c9fa8-0aad-41ed-83f4-97be242c8f20`,
STANDBYIDLE `29f6c1db-86da-48c5-9fdb-f2b67b1f44da`.
The VIDEOCONLOCK value was also written directly to the registry as
belt-and-braces (AC/DCSettingIndex = 0 under the scheme key below).

## Verify

VIDEOCONLOCK is hidden (Attributes=1), so `powercfg /query` never shows it.
Check the registry instead:

```
HKLM\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes\381b4222-f694-41f0-9685-ff5bb260df2e\7516b95f-f776-4464-8c53-06167f40cc99\8EC4B3A5-6868-48c2-BE75-4F3044BE88A7
```

`ACSettingIndex` and `DCSettingIndex` should both be `0x0`.

Behavioural proof: wake the console, leave it 3 minutes with no input,
screenshot it — it must still be live. Benson confirmed a 5-minute and an
8-minute recording held fine. The settings are registry-backed and survive
reboot; only loggy3 itself needs relaunching after one.

## Notes

- The SPICE agent service (vdservice) stops within minutes and the guest has
  no VirtIO-serial device. Proven irrelevant: it was RUNNING during the 13s
  crash and STOPPED during the successful verification. Don't chase it.
- QXL driver: spice-guest-tools 0.141, Red Hat QXL 10.0.0.18000.
