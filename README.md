# SLATE-TV

Slate is a clean-grid, no-ads launcher for the Fire TV Stick 4K Max.

## Updates

Slate checks `update.json` in this repository for new versions. When a newer version is available, it downloads `slate.apk` from the latest GitHub Release and offers to install it on the TV.

To publish a new version:

1. Create a new Release in this repository.
2. Attach the new APK with the exact name `slate.apk`.
3. Update `update.json` with the new version name, version code, and notes.
