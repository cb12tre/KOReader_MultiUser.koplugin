# Changelog

## Unreleased
- Plugins: when the same `.koplugin` folder exists in both the shared `plugins/` directory and the current profile, only the profile copy is loaded and the shared copy is skipped. Previously both were loaded, which duplicated menu entries and event handlers. The log line naming the copy that is kept can be disabled with `LOG_DUPLICATE_PLUGINS` in `1-multiuser.lua`.

## 2029-03-29
- Android: show the unlock user picker from `onResume` (in addition to `onOutOfScreenSaver`), because the screensaver unlock event does not fire on Android (e.g. Boox/ONYX). Thanks to [dawo-sensei](https://github.com/dawo-sensei) for spotting the bug and the fix idea.