# Proton Authenticator install, first-launch freeze, and software-render lag

- **Date:** 2026-12-19
- **Machine:** nagato (Debian 13 host)

## Symptom

Installed Proton Authenticator from Proton's official Linux page
(https://proton.me/support/set-up-proton-authenticator-linux). First launch
froze on the load screen for ~2 minutes and the window would not close.
After it finally closed, the app felt laggy in the xrdp session.

## Install (exact commands used)

Latest stable was 1.1.7 (released 2026-12-17). Version and SHA512 come
from https://proton.me/download/authenticator/linux/version.json — check
there for newer versions instead of reusing these numbers.

```sh
cd /tmp
curl -sL -o ProtonAuthenticator_1.1.7_amd64.deb \
  https://proton.me/download/authenticator/linux/ProtonAuthenticator_1.1.7_amd64.deb
ls -lh ProtonAuthenticator_1.1.7_amd64.deb        # 19M
echo "6d4306b4c3ee09cbf567063218169266b0690b38c8e33606e3837c3a3808bbf08735d53051b6b5295312a272ca7b6048825b0d69c382fd90ae4397436bdf664a  ProtonAuthenticator_1.1.7_amd64.deb" | sha512sum --check -
# ProtonAuthenticator_1.1.7_amd64.deb: OK
sudo apt-get install -y /tmp/ProtonAuthenticator_1.1.7_amd64.deb
dpkg -l | grep -i proton                          # ii proton-authenticator 1.1.7 amd64
ls /usr/share/applications/ | grep -i proton      # Proton Authenticator.desktop
grep -E "^(Exec|Name)" "/usr/share/applications/Proton Authenticator.desktop"
# Exec=proton-authenticator
```

`apt-get install ./file.deb` instead of the page's `dpkg -i` so any
missing dependencies get pulled in automatically. Updates: download the
newer DEB and install over the top, no uninstall needed (per Proton).

## Cause 1 — freeze: locked GNOME keyring

The app is Tauri/WebKitGTK. On first launch it generates an encryption
(storage) key and saves it to the GNOME keyring via the Secret Service.
The login keyring was locked, so the save hung on the load screen until
it timed out after ~2 minutes. It was stuck waiting, not crashed — which
is also why the window would not close.

Diagnosis commands:

```sh
ps aux | grep -i proton | grep -v grep    # no process: it had exited after the timeout
find ~/.config ~/.local/share -maxdepth 2 -iname "*proton*"
# ~/.config/me.proton.authenticator
# ~/.local/share/me.proton.authenticator
ls -la ~/.local/share/me.proton.authenticator/logs/
tail -n 50 ~/.local/share/me.proton.authenticator/logs/logs.log
```

The log told the story (timestamps UTC):

```
[10:44:49][INFO] [app::init] completed
[10:46:49][INFO] [adapter::keyring] Storage key could not be saved to keyring
```

Exactly 2 minutes between init and the keyring failure = unlock
prompt/timeout. Journal also showed gnome-keyring-daemon secret-service
messages at launch time:

```sh
journalctl --user -n 30 --no-pager
ps aux | grep -E "keyring|secret" | grep -v grep
ls -la ~/.local/share/keyrings/           # login.keyring exists
grep -r keyring /etc/pam.d/xrdp-sesman    # pam_gnome_keyring present (optional)
```

Check whether the login collection is locked (needs the session bus):

```sh
export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
timeout 10 gdbus call --session --dest org.freedesktop.secrets \
  --object-path /org/freedesktop/secrets \
  --method org.freedesktop.DBus.Properties.Get org.freedesktop.Secret.Service Collections
timeout 10 gdbus introspect --session --dest org.freedesktop.secrets \
  --object-path /org/freedesktop/secrets/collection/login | grep -A2 -i locked
# readonly b Locked = false   <- unlocked by the time of checking
```

Fix: none needed beyond unlocking the keyring / logging in fresh so PAM
unlocks it. If it ever freezes on load again, it is the keyring lock —
unlock it (Seahorse, or a fresh login) instead of killing the app.

## Cause 2 — lag: no GPU access, software rendering over RDP

Relaunching from a terminal to capture stderr exposed it:

```sh
export DISPLAY=:10 XAUTHORITY=$HOME/.Xauthority \
  DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/1000/bus
nohup proton-authenticator >/tmp/proton-auth.out 2>&1 &
sleep 12
ps aux | grep -i proton | grep -v grep
tail -5 ~/.local/share/me.proton.authenticator/logs/logs.log
cat /tmp/proton-auth.out
# libEGL warning: failed to open /dev/dri/renderD128: Permission denied
```

`frio` was in `video` but not `render`, and `/dev/dri/renderD128` is
`root:render`, so WebKit fell back to drawing everything in software —
very visible over xrdp.

```sh
id
ls -l /dev/dri/
# crw-rw----+ 1 root video  226,   0 card0
# crw-rw----+ 1 root render 226, 128 renderD128
sudo usermod -aG render frio
id frio    # now includes 992(render); takes effect at next login
```

## Verified

Second launch (keyring unlocked): log shows init, `Storage secret saved`,
`key generated` all inside the same second, update check clean
(`No updates found for current version`), process running at ~211MB RSS.
The `render` group change applies from the next login session; existing
sessions keep software rendering until then.

## Notes

- App data: `~/.config/me.proton.authenticator` (window state) and
  `~/.local/share/me.proton.authenticator` (databases, logs, WebKit
  cache). Log file: `~/.local/share/me.proton.authenticator/logs/logs.log`
  — first place to look for any startup problem.
- The storage key lives in the GNOME keyring
  (service `com.proton.authenticator`). Lose/reset the keyring and the
  local database cannot be decrypted — keep the Proton account recovery
  path in mind before wiping keyrings.
- Load average at the time was ~2.7 with 7.5GB RAM available — the lag
  was not machine load, it was rendering + the keyring wait.
