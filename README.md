# Sweep for Mac

A menu bar app that keeps Macs running coding agents from filling their disks.
It shows free space, and cleans what builds and agents leave behind: Xcode
DerivedData, Rust, SwiftPM and Rails build caches, Docker build cache, and dead
session scratch.

## Download

**[Download Sweep.dmg](https://github.com/devjah/sweep-releases/releases/latest/download/Sweep.dmg)**:
the latest stable release, for macOS 15 or later on Apple silicon and Intel.

## Install

1. Open `Sweep.dmg` and drag Sweep to Applications.
2. Open Sweep from Applications. macOS asks once whether to open an app
   downloaded from the internet. Sweep is signed and notarized by Apple.
3. Sweep appears in the menu bar, with no Dock icon, and shows what it cleans
   and what it never touches. Nothing is deleted until you choose
   **Turn On Cleaning**.

Once on, it runs every hour at :05 and :35 and takes only what nothing has used
for a while. Settings has a switch for each target. Repos are looked for in
`~/projects`. macOS may ask to let Sweep read your Downloads folder: it lists
old disk images there, and deletes one only when you clean them from the menu.

Updates install on their own.
[Release notes](https://github.com/devjah/sweep-releases/releases/latest) are on
each stable release. Builds marked *Pre-release* are nightlies, which a normal
install skips.

## Uninstall

```sh
/Applications/Sweep.app/Contents/Helpers/sweep auto uninstall
```

Then quit Sweep and move it to the Trash. Its settings are in `~/.config/sweep`.
The limits it set for Xcode's and Gradle's caches, and git maintenance for your
repos, stay as they are.

---

This repository holds the builds only; Sweep's source is private.
