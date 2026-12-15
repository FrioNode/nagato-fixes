# GlassWire crashed everywhere — trojanized VCRUNTIME140.dll

- **Date:** 2026-11-22
- **Machine:** nagato-1, old Windows install (wiped 2026-11-23 — historical)

## Symptom

Every executable in the GlassWire folder failed with 0xc0000005 (access
violation) on launch, including at PC startup. The GlassWire service also
failed to start (1053 timeout, process never appeared).

## Cause

A FAKE `VCRUNTIME140.dll` planted in `C:\Program Files (x86)\GlassWire\`:

- Fake: 273,351 bytes, unsigned, SHA256
  `16B695B738897040D8066073DE7111B6D32B73A6A87CDA61D9D882D0DE0AB4D7`
- Genuine (`C:\Windows\SysWOW64\`): 123,328 bytes, signed, SHA256
  `2FA6EFC053203460A23D3A25158F227D895D2DADC63ACC1A372DA97C3A4281C3`

Every GlassWire exe loads the DLL from its own folder first, so all of them
crashed, including the service. File timestamp 21/11/2026 14:17 — the same
minute as the activator run / `license.dat` write.

Code analysis (Benson's call — an unsigned file alone isn't proof): the
fake DLL exports all 81 real CRT functions (an exact drop-in replacement),
but its entry point jumps to hand-written shellcode instead of a normal
DllMain. The shellcode resolves `GetProcAddress` by walking the PEB module
list, and the DLL imports `SHGetFolderPathA` + `PathAppendA` (builds a file
path — payload lookup). Verdict: trojanized runtime.

**Source:** the GlassWire activator. Its main assembly `GW_2022.dll`
(author MR.BB2018) contains the string `\vcruntime140.dll` and embeds the
trojanized DLL as a 273,351-byte blob at offset 0x20428 (68.3%
byte-identical to the planted file). This is the cycle Benson knew from
experience: reinstall → works → run activator → fake DLL planted → fails
again after 1–2 reboots.

Wrong turns: (1) "service not registered (1060)" — wrong, it was
registered all along under the name "GlassWire"; the 1060 came from
querying the wrong name, "GlassWire Control Service". A duplicate
registration briefly created during the check was deleted again.
(2) "Themida-packed GWCtlSrv.exe times out under the SCM" — a symptom of
the crash, not the cause.

## Fix

1. Renamed the fake DLL to `VCRUNTIME140.dll.FAKE` (kept, not deleted).
   Immediately after, `sc start GlassWire` succeeded — service RUNNING.
2. The UI still crashed, so GlassWire was uninstalled
   (`uninstall.exe /S`, verified `GlassWire.exe` gone) and clean-reinstalled
   from the genuine installer in the WinDroid folder (silent `/S`). The
   fresh install has NO local `VCRUNTIME140.dll` (uses the system one).
   Benson confirmed the UI launched fine.
3. The activator was DELETED on Benson's call (it was the trojan source).
   No other copies found. The genuine `GlassWireSetup.exe` was kept for
   future reinstalls.
4. License backed up to `S:\keepassxc\glasswire-license.dat` (880 B,
   SHA256 `B1E0811C...`, hash-verified). Restore it to
   `C:\ProgramData\GlassWire\share\license.dat` on a reinstall — no
   activator needed. **But:** the licence is hardware-bound. On the new
   Win11 VM (2026-11-24) the service deletes a restored license.dat within
   ~2 minutes, and setting it read-only keeps the file but GlassWire
   ignores it. The backup only works on the machine it came from.

## Related: IObit crack DLLs, same author, same pattern

Checked the same day at Benson's ask, in
`S:\Plasma\dl\Programs_windroid (pass)\IObit Uninstaller Pro 12.2.0.7`.
All three crack DLLs were trojanized (real exports + encrypted payload,
unsigned) and were DELETED on his call; the genuine signed installer was
kept. None had been installed on the PC.

- `Activator\version.dll` — 5,563,392 B; 5.5 MB encrypted blob in a custom
  "ActVer1" section.
- `Crack\wtsapi32.dll` — 285,440 B; ~96 KB encrypted blob.
- `Crack\bb2018.dll` — 279,088 B; no export table; ~96 KB encrypted blob;
  by MR.BB2018, same author as the GlassWire activator.

## Rules from this

- NEVER run the GlassWire activator again. It plants the trojan.
- A DLL in a program's own folder loads before the system one — check the
  local folder first when every exe in it crashes the same way.
