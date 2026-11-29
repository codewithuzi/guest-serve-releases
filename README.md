# GuestServe releases

Public install/update repository for the GuestServe front-desk Android app.

The GuestServe source code remains private. This repository only contains release documentation, checksums, and GitHub Release assets.

## Install with Obtainium

1. Install Obtainium.
2. Add a new app using:
   - **App source:** GitHub
   - **URL:** `https://github.com/codewithuzi/guest-serve-releases`
   - **APK filter regex:** `guest-serve-.*-release\.apk`
   - **Expected signing certificate hash:** `73313a100ce3027c0a252e65976874ed4e4a72e5a1f5ea200425c113912a59b8`
3. Enable **Verify Latest Tag** if available.

The app also checks this repository when opened/resumed and shows an **Update**
banner that opens Obtainium. The operator still confirms the install in
Obtainium and Android.

The app is LAN-only. It connects to your own GuestServe backend at `http://<lan-host>:<port>/api/v1`; it does not use a Cloudflare hostname.

## Current release

`v1.0.1`

- APK: `guest-serve-1.0.1-release.apk`
- Version name/code: `1.0.1` / `2`
- APK SHA-256: `7695377d1ba030c735bef6feb5dbb2faa4d381b1b353fe247df98d36a12916d0`
- Checksums: `guest-serve-v1.0.1-checksums.txt`

## Publishing future updates

1. Bump the Flutter app version and version code.
2. Build the signed release APK with the same signing key.
3. Create a new GitHub Release in this repository, with tag `vX.Y.Z`.
4. Attach the APK and a matching checksums text file.

Obtainium watches this repository, so the new release will be offered as an update.
