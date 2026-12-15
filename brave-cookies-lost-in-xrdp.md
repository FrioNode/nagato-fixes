# Brave in an xrdp session wiped GitHub/Google logins

- **Date:** 2026-11-24
- **Machine:** nagato (Debian 13 host)

## Symptom

After the xrdp fix, GitHub and Google were logged out everywhere — local
Brave included. Sites that store login differently (Muse AI, kilimal)
survived.

## Cause

The remote xrdp session runs on a private D-Bus (`dbus-run-session`, see
`xrdp-second-session-dies.md`), so Brave there cannot reach the login
keyring holding the cookie encryption key. Its GitHub/Google cookies were
unreadable, so it discarded them — and because the Brave profile is shared
with the local session, the local browser lost them too.

## Fix

Remote sessions use a separate Brave profile. Wrapper script
`~/.local/bin/brave-remote`:

```bash
#!/bin/bash
exec brave-browser-stable --user-data-dir=$HOME/.config/BraveSoftware-xrdp "$@"
```

Plus a "Brave Remote" desktop file in `~/.local/share/applications/` and
`~/Desktop/`, and `~/.xsession` exports the wrapper as the browser:

```
export BROWSER=/home/frio/.local/bin/brave-remote
dbus-run-session startxfce4
```

## Verify

In an xrdp session, launch "Brave Remote" and sign in to a site. The local
Brave session's logins must be untouched.

## Notes

- NEVER open regular Brave inside an xrdp session. It will delete the
  shared profile's keyring-encrypted cookies again.
- The fix cost one re-login to GitHub and Google on the day.
