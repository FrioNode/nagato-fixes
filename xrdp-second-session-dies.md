# xrdp login closes after ~1 second

- **Date:** 2026-11-24
- **Machine:** nagato (Debian 13 host)

## Symptom

xrdp is installed so minicube can open nagato's desktop over Windows RDP
(xrdp 0.10.1, port changed 3389 → 3390 in `/etc/xrdp/xrdp.ini` because 3389
is forwarded to the win11 VM). First login from minicube: the xrdp login
screen appeared, authentication succeeded, then the window closed
immediately.

## Cause

The sesman log showed the window manager exiting after ~1s, and
`~/.xsession-errors` showed the cause: the remote Xfce session collided
with the already-running local session on the shared systemd user bus. Two
Xfce sessions for the same user cannot share one bus.

## Fix

Give the remote session its own bus. `~/.xsession`:

```
dbus-run-session startxfce4
```

That was the whole fix — `dbus-run-session` wraps the session in a private
bus, and the remote login then works. It opens a separate Xfce session, not
a mirror of the local screen.

## Verify

Log in from minicube to 192.168.1.189:3390 as `frio`. The session stays up
and is usable. (A Brave process running on display `:10.0` confirmed the
session was live after the fix.)

## Notes

- Side effect of the private bus: the remote session cannot reach the login
  keyring, which broke Brave logins — see `brave-cookies-lost-in-xrdp.md`.
- xrdp listens on :3390; the VM's RDP forward is on :3389. Don't mix them up.
