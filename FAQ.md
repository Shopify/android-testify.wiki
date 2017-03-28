# Testify FAQ

### `screenshotPull` refuses to pull any screenshots. What can I do?

By default, newer emulators don't run `adb` commands as the root user.
Run `adb root` to restart the adb daemon with root permissions.

### How can I prevent my screenshot tests from failing because of the red "spell checker" underline?

You should disable spell checker on your emulator with:
`adb shell settings put secure spell_checker_enabled 0`




