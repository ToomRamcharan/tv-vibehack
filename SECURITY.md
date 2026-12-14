# Security Policy

## Reporting a Vulnerability

If you discover a security or safety issue in `tv-vibehack` (including Accessibility Service handling, Direct Boot safety, or Android TV debloat profiles), please report it responsibly:

1. **Do not** disclose sensitive exploit details publicly in an issue before maintainers can review and patch it.
2. Open a private security advisory via GitHub's **Security -> Advisories -> Report a vulnerability** tab, or email the maintainer listed in the git commit history (`ck528824@gmail.com`).
3. Include the TV model, Android/API level, firmware build, and clear reproduction steps.

## Safety Guidelines for Contributors

* Never recommend `pm disable-user` or `pm uninstall` for `com.google.android.apps.tv.launcherx` on Android 14+ Google TV (Direct Boot / `RescueParty` bootloop risk).
* Keep `HomeKeyService` and launcher components strictly offline with zero network permissions and zero telemetry.
