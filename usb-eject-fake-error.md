# USB stick "Failed to eject" error after a successful transfer

- **Date:** 2026-12-16
- **Machine:** nagato (Debian 13 host)

## Symptom

After copying files to an external drive, transfer finished fine, Thunar
showed an error dialog:

```
Failed to eject "2.0 GB Volume".
Error ejecting /dev/sdb: Command-line `eject '/dev/sdb'` exited with
non-zero exit status 1: eject: unable to eject
```

Happened a lot, with different sticks.

## Cause

Ejecting is two steps: unmount, then the `eject` command. The unmount
succeeds. Then `eject` runs, expects a CD tray to pop out, a USB stick has
no tray, so it fails — and Thunar reports the whole operation as failed.
The error is fake: verified live on 2026-12-16, the stick (`sdb1`, FAT32)
was not mounted anywhere, dirty cache was ~1MB with no writeback. It was
already safe to pull.

How to tell a fake error from a genuinely busy drive:

- **Volume gone from Thunar's sidebar** — unmounted, safe to pull, ignore
  the error.
- **Volume still showing as mounted** — something really holds it: a
  Thunar window or terminal open inside the drive, or cache still flushing
  after a big copy. Slow sticks flush for minutes (a `sync` took 2m22s on
  2026-12-14). Close the windows, wait, eject again.

Trap for any eject helper on this machine: the main disk is a regular
SanDisk 2TB on a USB 3.0 port, so `lsblk` shows `TRAN=usb` for the disk
holding `/` and STORAGE. That is real, not odd. A helper that ejects "USB
drives" by transport type could target the system disk. Exclude the disk
holding `/` explicitly, whatever its transport says.

## Fix

`~/.local/bin/safe-eject` — syncs, unmounts, powers the drive off with
`udisksctl`, and notifies "Safe to remove". No fake errors. If the drive
is genuinely busy it names the programs holding it. Candidates are scanned
live every run (mounted removable partitions under `/media`, root disk
excluded); no drive names are hardcoded. Usage: `safe-eject` (menu if
several drives), or `safe-eject <label-substring>`, e.g. `safe-eject win`.
App-menu launcher: "Safe Eject USB"
(`~/.local/share/applications/safe-eject.desktop`, `Terminal=true`,
`Exec=/home/frio/.local/bin/safe-eject`, `Icon=media-eject`).

```bash
#!/usr/bin/env bash
# safe-eject: sync, unmount and power off a removable USB drive.
# Avoids the fake "unable to eject" error Thunar shows for USB sticks.
# Usage: safe-eject [device|mountpoint|label-substring]
set -u

notify() {
    echo "$1 ${2:-}"
    if command -v notify-send >/dev/null 2>&1; then
        notify-send -a "Safe Eject" "$1" "${2:-}" 2>/dev/null || true
    fi
}

# Disk that holds / is never a candidate, whatever lsblk says about it.
root_part=$(findmnt -no SOURCE / 2>/dev/null)
root_disk=$(lsblk -no PKNAME "$root_part" 2>/dev/null | head -1)

# List mounted partitions on removable disks under /media, one per line:
# part <TAB> disk <TAB> mountpoint <TAB> label <TAB> size
list_candidates() {
    lsblk -J -o NAME,PKNAME,RM,MOUNTPOINT,LABEL,SIZE,TYPE | ROOT_DISK="$root_disk" python3 -c '
import json, os, sys
root_disk = os.environ.get("ROOT_DISK", "")
data = json.load(sys.stdin)
def walk(dev, disk=None, rm=None):
    name = dev.get("name", "")
    if dev.get("type") == "disk":
        disk, rm = name, dev.get("rm")
    mount = dev.get("mountpoint") or ""
    if (dev.get("type") == "part" and rm and disk and disk != root_disk
            and mount.startswith("/media/")):
        label = dev.get("label") or mount.rsplit("/", 1)[-1]
        print("\t".join(["/dev/" + name, "/dev/" + disk, mount, label,
                         str(dev.get("size") or "")]))
    for child in dev.get("children") or []:
        walk(child, disk, rm)
for dev in data.get("blockdevices", []):
    walk(dev)
'
}

mapfile -t candidates < <(list_candidates)

if [ "${#candidates[@]}" -eq 0 ]; then
    notify "No removable drive mounted" "Nothing to eject. Safe already."
    exit 0
fi

# Pick the target: argument match, single candidate, or terminal menu.
chosen=""
if [ $# -ge 1 ]; then
    arg=$(printf '%s' "$1" | tr '[:upper:]' '[:lower:]')
    for line in "${candidates[@]}"; do
        lower=$(printf '%s' "$line" | tr '[:upper:]' '[:lower:]')
        case "$lower" in *"$arg"*) chosen="$line"; break;; esac
    done
    if [ -z "$chosen" ]; then
        notify "No mounted removable drive matches: $1" ""
        printf '%s\n' "${candidates[@]}"
        exit 1
    fi
elif [ "${#candidates[@]}" -eq 1 ]; then
    chosen="${candidates[0]}"
else
    echo "Mounted removable drives:"
    i=1
    for line in "${candidates[@]}"; do
        IFS=$'\t' read -r part disk mount label size <<< "$line"
        echo "  $i) $label ($size) at $mount [$part]"
        i=$((i + 1))
    done
    if [ -t 0 ]; then
        printf 'Eject which number? '
        read -r num
        case "$num" in
            ''|*[!0-9]*) echo "Cancelled."; exit 1;;
        esac
        if [ "$num" -lt 1 ] || [ "$num" -gt "${#candidates[@]}" ]; then
            echo "Cancelled."; exit 1
        fi
        chosen="${candidates[$((num - 1))]}"
    else
        notify "More than one removable drive mounted" "Run safe-eject from a terminal to choose."
        exit 1
    fi
fi

IFS=$'\t' read -r part disk mount label size <<< "$chosen"

notify "Syncing $label..." "Flushing cached writes. Slow sticks can take minutes."
sync

# Unmount every mounted partition of this disk, not just the chosen one.
fail=0
for line in "${candidates[@]}"; do
    IFS=$'\t' read -r p d m l s <<< "$line"
    [ "$d" = "$disk" ] || continue
    if udisksctl unmount -b "$p" >/dev/null 2>&1; then
        echo "Unmounted $p ($m)"
    else
        fail=1
        holders=$(fuser -vm "$m" 2>&1 | tail -n +2 | awk '{print $NF}' | sort -u | paste -sd' ' -)
        notify "Cannot eject $label yet" "Still in use by: ${holders:-unknown}. Close windows/terminals inside the drive, then retry."
    fi
done
[ "$fail" -eq 1 ] && exit 1

# Power off so the device disappears cleanly. Failure here is harmless:
# unmounted already means safe to pull.
if udisksctl power-off -b "$disk" >/dev/null 2>&1; then
    notify "Safe to remove: $label" "Unmounted and powered off."
else
    notify "Safe to remove: $label" "Unmounted. Power-off not supported by this stick, but pulling it is safe."
fi
exit 0
```

Install: save the script to `~/.local/bin/safe-eject`, `chmod +x` it, and
create the launcher desktop file above.

## Verify

All on 2026-12-16:

- No stick plugged in: reports "No removable drive mounted", STORAGE
  untouched.
- `safe-eject win` on WIN-10-MBR-BIOS (15G): synced, unmounted
  `/dev/sdb1`, powered off, "Safe to remove".
- Stick remounted by hand, plain `safe-eject` listed WIN-10-MBR-BIOS and
  TCB (59G) in a numbered menu.
- Wrong filter (`safe-eject united` with a different stick plugged in)
  correctly matched nothing and listed the actual candidate. Grep confirms
  no hardcoded drive names in the script.

## Notes

- Close Thunar windows and terminals inside the drive before ejecting; if
  busy, the script names the holders instead of failing silently.
- The sync step can take minutes on slow sticks; the notification says so
  up front.
- Power-off failure is harmless once unmounted — safe to pull either way.
