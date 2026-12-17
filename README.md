# Sweep for Mac — releases

Signed, notarized builds of Sweep, the menu bar app that keeps agent-heavy
Macs from filling their disks, and the Sparkle appcast that points at them.
Binaries only; the source is private.

Each GitHub Release here is one build (`build-<CFBundleVersion>`), carrying
`Sweep.dmg` (drag to Applications), `Sweep-<build>.zip` (what Sparkle
installs) and `appcast.xml`. The app checks
`https://github.com/devjah/sweep-releases/releases/latest/download/appcast.xml`
for updates.
