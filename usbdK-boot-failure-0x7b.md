# UsbDk install bricked the boot (INACCESSIBLE_BOOT_DEVICE 0x7B)

- **Date:** 2026-11-22
- **Machine:** nagato-1, old Windows install (wiped 2026-11-23 — historical)
- **Severity:** the PC would not boot at all

## Symptom

After installing the UsbDk USB driver (UsbDk_1.0.22, a step towards
running mtkclient for the Infinix phone), the PC failed to reboot: normal
Windows logo + spinner for a few seconds, then a blue screen with
INACCESSIBLE_BOOT_DEVICE, stop code 0x7B. The drive itself was fine —
booted from an Ubuntu live USB, the Windows drive (FRIONODE) was visible
and its files readable.

## Cause

The boot drive is an external USB SSD. UsbDk registered itself as an
UPPERFILTERS driver on the USB device class, so every USB device —
including the USB SSD Windows boots from — had to load the UsbDk filter.
The filter is registered in the USB class key:

```
ControlSet001\Control\Class\{36fc9e60-c465-11cf-8056-444553540000}
```

value `UPPERFILTERS` (all-caps name) = `UsbDk`.

Wrong turns, both tried and both failed:

1. Renaming `UsbDk.sys` to `UsbDk.sys.disabled` — did NOT fix it. With the
   file renamed the filter still couldn't load, so the boot device never
   enumerated. The rename made the filter problem worse, not better.
2. A suspicious driver `mswrjcjf.sys` (57,368 bytes, dropped 2026-11-22
   09:37, Microsoft-signed but random-named, no record in setupapi.dev.log,
   registered as a boot-start service) was renamed too — also did NOT fix
   it (Startup Repair, same 0x7B). It was not the cause.

Three more random-named boot services were found in the same hunt
(`ghjxjsib`, `ilwgmqde`, `kaofjzjp`, all Start=1, Boot Bus Extender group)
— their .sys files don't exist, so they're inert orphan registry entries,
not the trigger. Their service entries still need cleanup. `aehd.sys` is a
legit Google driver, not part of this.

## Fix

From the Ubuntu live USB, editing the offline SYSTEM hive with `reged`
(backup first: `Windows/System32/config/SYSTEM.bak`):

1. Clear the USB class `UPPERFILTERS` value to an empty multi-string
   (removes the UsbDk filter from every USB device).
2. Set the USB storage/host drivers to boot-start (Start 3 → 0), so the
   USB boot device enumerates early — standard for USB-boot Windows:
   USBSTOR, UASPStor, USBXHCI, USBHUB3, usbhub, usbehci.
3. Disable the UsbDk service (Start → 4).

Tooling lesson: `reged -I` prompts "Commit changes? (y/n)" at the end —
the first import silently wrote NOTHING because the prompt defaulted to n.
Pipe `echo y |` into it to make it commit. Always verify the edited hive
afterwards before copying it back.

## Verify

Benson rebooted: "it worked! am on windows" — Windows boots normally again.

## Rules from this

- NEVER install UsbDk (or any kernel USB filter driver) on a machine whose
  boot drive is USB. Check how the boot drive is attached first.
- NEVER reinstall UsbDk on nagato-1. For mtkclient, use native Linux
  (libusb, no UsbDk) instead.
- Never name a cause as fixed until the machine actually boots.
