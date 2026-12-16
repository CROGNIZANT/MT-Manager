# MT-Manager (privacy-focused build)

This is an privacy-focused build of MT Manager 2.14.5.

## Changes from the upstream APK

- Default locale strings are in English.
- All Umeng analytics / user-tracking SDK classes and call sites removed.
- Creator attribution changed to **krish singh — Made in India**.
- Rebuilt and signed as a standalone installable APK.

## Files

- `MT-Manager_2.14.5.apk` — signed, installable APK.

## Notes

The original upstream project only published binary APK releases (no source code in its Git repository), so this build was produced by decompiling the official APK, patching resources and smali, then rebuilding and signing it.

This build is for personal use. MT Manager is a trademark of its respective owner.
