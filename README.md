# KREATOR POCKET COMMANDER — Android releases

This repository contains **public, signed APK release downloads only** for the KREATOR POCKET COMMANDER Android app.

- Private source code: https://github.com/KREATOR931/kreator-pocket-commander
- Releases: https://github.com/KREATOR931/kreator-pocket-commander-releases/releases
- Package ID: `com.kreator.pocketcommander`

## Installation and updates

Download the APK attached to a versioned GitHub Release. The in-app updater checks this repository's latest release, verifies the APK package, requires a strictly higher version code, checks the release SHA-256 digest when provided, and compares the APK signing certificate with the installed app before opening Android's installer.

Android always asks the device owner to confirm installation. The app does not silently install updates.

## Release requirements

Every APK release must:
1. Be built from the private source repository.
2. Be signed with the exact same Android signing key as the installed app.
3. Have a version code higher than the previously released APK.
4. Be attached to a GitHub Release here, with a version tag such as `v0.2.2`.
5. Include the APK as a release asset (not committed into this repository's Git history).

**Never upload keystores, passwords, tokens, source archives, or private configuration here.**

This repository intentionally does not contain application source code.
