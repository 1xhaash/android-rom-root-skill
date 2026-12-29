# Backup & restore

## Before unlock / wipe (mandatory)
1. **Internal storage → PC** (MTP copy or `adb pull /sdcard`). Verify counts/sizes per folder; open a few random files.
2. **Per-app:**
   - Contacts: export `.vcf`.
   - WhatsApp: in-app chat backup, then copy the whole `Android/media/com.whatsapp/WhatsApp/` folder (Databases = encrypted `msgstore*.db.crypt14` + Media). Verify the newest `msgstore.db.crypt14` exists with size > 0.
   - SMS / call log: exporter app if the user wants them; notes/vault files; browser sync ON.
   - Authenticators: encrypted export (e.g. Aegis) or a re-enroll plan; save recovery codes first.
   - App list: `adb shell pm list packages -3 > apps.txt`.
3. **Stock / original images (before the first flash):** download the exact matching stock firmware package (OEM site; record SHA-256); if unlocked/rooted, also dump `boot` / `recovery` (`dd if=/dev/block/by-name/boot of=/sdcard/boot.img` …) and note the build. These are the rollback + unroot path.
4. **Two copies** of everything (PC + external/cloud). Backups contain personal data — don't upload them anywhere.
5. Before wiping: remember the screen PIN, the Google account (FRP appears after a reset), remove the SD card, ask the carrier about eSIM.
6. Only then say **"backup verified"** — nothing destructive happens before this.

## After flashing
- Copy storage back (MTP, or `adb push --sync` **into the right folder** — `--sync` deletes remote files missing locally).
- Install apps, sign in, import `.vcf` if needed.
- WhatsApp: install official → verify number → it offers Restore from `msgstore.db.crypt14` (uninstalling WhatsApp deletes its folder — re-push the folder then open it, app stopped).
- Gallery/media: reboot or media rescan; check calls, data, Wi-Fi, Bluetooth, camera, sensors, free space.
- Report honestly what did NOT come back (app data, SMS…).
