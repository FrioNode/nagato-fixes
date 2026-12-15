# Factory-reset phone refuses a lock PIN — mark setup complete first

## Symptom

- 2026-12-11 ~12:42–12:46 EAT: an itel phone (Transsion) fresh from
  a factory reset had no lock set ("Slide to Unlock",
  Fingerprint/Face Unlock unenrolled) and would not accept one.
  Tapping the "Lockscreen Passwords" row in Password & Security did
  nothing (byte-identical screenshot before and after), and the
  `android.app.action.SET_NEW_PASSWORD` intent did not open either.
- `adb shell locksettings set-pin <PIN>` failed with:
  `SecurityException: Cannot change credential in SUW while factory
  reset protection is not resolved yet`
  (`LockSettingsService.enforceFrpResolved`).

## Cause

- The phone had never completed setup after the reset:
  `user_setup_complete=0`, `device_provisioned=0`,
  `setup_wizard_has_run=null`, with `com.google.android.setupwizard`
  and `com.transsion.overlaysuw/.CheckSimActivity` in the activity
  history, and `ro.frp.pst=/dev/block/by-name/persist`.
- Android blocks credential changes until setup is resolved, so no
  lock screen can be set while the setup wizard is still pending —
  even though nothing on the screen looked greyed out or disabled.
- Ruled out first: `locksettings get-disabled` = `false`, no device
  owner (Device Owner Type: `-1`), password quality `{0=0}`.

## Fix

Mark setup complete over ADB, then set the PIN (replace `<PIN>`
with the customer's chosen PIN — the real PIN is never written in
this kit):

```bash
adb shell settings put secure user_setup_complete 1
adb shell settings put global device_provisioned 1
adb shell settings put global setup_wizard_has_run 1
adb shell locksettings set-pin <PIN>
```

As one chained command (how it was actually run):

```bash
adb shell settings put secure user_setup_complete 1; adb shell settings put global device_provisioned 1; adb shell settings put global setup_wizard_has_run 1; adb shell locksettings set-pin <PIN>
```

## Verify

- `locksettings set-pin` prints `Pin set to '<PIN>'`.
- `locksettings verify --old <PIN>` prints
  `Lock credential verified successfully`.
- The status bar shows the lock icon.
- Verified 2026-12-11 ~12:46 EAT.
- Side effect, harmless: after the setup-complete change the screen
  landed on "Display Over Other Apps" instead of the lock screen.

## Notes

- Prerequisite: ADB access to the phone. If `adb devices` shows
  `no permissions`, fix that first — see
  `any-phone-adb-and-mtp.md`.
- Settings can be opened from ADB for the on-screen checks:
  `adb shell am start -a android.settings.SETTINGS`
  (verified foreground:
  `com.android.settings/com.transsion.settings.homepage.TranSettingsHomepageActivity`).
- The phone in this case: itel, screen 720x1612, battery 31% at the
  time, serial `1208745496000461`, `lsusb` ID `18d1:4ee8`.
- The PIN itself is the customer's credential. This kit is headed
  for a public repo, so PINs and passwords never go in these files —
  use `<PIN>` and ask the customer.
