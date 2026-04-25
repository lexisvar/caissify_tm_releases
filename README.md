# Caissify Tournament Manager — public downloads

This repository hosts the **public download artifacts** (`.dmg`, `.exe`,
`.AppImage`, `.deb`) for [Caissify Tournament Manager][app]. The
application source code lives in a separate, private repository; only
the compiled installers are published here so anonymous users can
download them without a GitHub account.

> Looking for the app itself? Visit **[caissify.com][site]**.

[app]: https://caissify.com
[site]: https://caissify.com

## Latest release

The most recent release is always available at:

- **macOS (Apple Silicon)** &nbsp; <https://github.com/lexisvar/caissify_tm_releases/releases/latest>
- **macOS (Intel)** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <https://github.com/lexisvar/caissify_tm_releases/releases/latest>
- **Windows (x64)** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <https://github.com/lexisvar/caissify_tm_releases/releases/latest>
- **Linux (AppImage / .deb)** &nbsp; <https://github.com/lexisvar/caissify_tm_releases/releases/latest>

Stable per-asset URLs (always resolve to the latest release):

```
https://github.com/lexisvar/caissify_tm_releases/releases/latest/download/<asset-name>
```

## What is Caissify Tournament Manager?

A FIDE-compliant desktop application for organising chess tournaments:

- Swiss / round-robin pairings (powered by `caissify-pairings`,
  cross-checked against `bbpPairings` for FIDE A.7 conformance)
- TRF-16 import/export
- Live standings and tiebreaks
- Cloud sync with [caissify.com][site] for public broadcasts
- Offline-first — works without internet

## Installation notes

### macOS

Releases for v0.1.x are **unsigned** while we work on Apple Developer ID
notarisation. On first launch, you may see Gatekeeper warning:
*"Caissify Tournament Manager can't be opened because Apple cannot
check it for malicious software."*

To open:

1. **Right-click** (or Ctrl+click) the app in `/Applications`.
2. Choose **Open** from the menu.
3. Click **Open** in the confirmation dialog.

You only need to do this once. Future launches work normally.

#### "I clicked Cancel and now the app won't open at all"

If you clicked **Cancel** instead of **Open** the first time, macOS marks
the app as quarantine-denied and silently refuses to launch it
afterwards (no prompt, no error, double-click does nothing). To
recover:

1. **System Settings → Privacy & Security**, scroll to the bottom.
2. Look for a yellow banner: *"Caissify Tournament Manager was
   blocked from use because it is not from an identified developer."*
3. Click **Open Anyway** → confirm in the dialog.

If the banner isn't there, run this in Terminal as a one-liner:

```sh
xattr -dr com.apple.quarantine "/Applications/Caissify Tournament Manager.app"
```

then double-click the app normally.

Signed and notarised macOS builds are planned for v0.2.0 — these
workarounds will no longer be necessary.

### Windows

The installer is currently unsigned; SmartScreen may show
*"Windows protected your PC"* on first run. Click **More info →
Run anyway**.

### Linux

The `.AppImage` is portable: `chmod +x` and run.
The `.deb` package installs into `/opt/caissify-tournament-manager`.

## Reporting issues

Bugs and feature requests live in the (currently private) source repository.
Until that opens, please email **[support@caissify.com][mail]** or
report via the in-app feedback form.

[mail]: mailto:support@caissify.com

## Why the split?

This `*_releases` repo is public so anonymous users can download the
installers without a GitHub account. The source repository remains
private. Each tagged release of the source repo automatically uploads
its installers here via GitHub Actions.

## License

The Caissify Tournament Manager binaries are distributed for personal
and tournament-organisational use under the terms displayed on first
launch. The compiled artifacts here do **not** confer a licence to the
underlying source code.
