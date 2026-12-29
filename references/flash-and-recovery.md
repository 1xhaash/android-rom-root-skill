# Flash & recovery (incl. device state, unlock, troubleshooting)

## 0) Read the phone's real state (skip if not connected)
| What | Command |
|---|---|
| Codename/model | `adb shell getprop ro.product.device` · `ro.product.model` |
| Android / build | `adb shell getprop ro.build.version.release` · `ro.build.display.id` |
| ROM / fork | `adb shell getprop ro.lineage.version` · `ro.modversion` |
| Root | `adb shell "su -v; which su"` · `pm list packages \| grep -Ei 'topjohnwu\|kernelsu\|apatch'` |
| A/B? | `adb shell getprop ro.boot.slot_suffix` (empty → A-only) |
| Bootloader | `fastboot getvar unlocked` (bootloader mode) |
| Space / battery | `adb shell df -h /data` · `adb shell dumpsys battery \| grep level` |
Report a 3-line summary and confirm ("تمام؟") before asking anything.

## 1) Pre-flight before flashing
Battery ≥ 50% · good cable straight into the PC (no hub) · PC sleep off · screen unlocked · `adb`/`fastboot` see the serial · backup verified · stock firmware saved · files match the codename · SHA-256 checked when published · keep the ROM's own install page open.

## 2) Unlock bootloader (per OEM — verify current info, policies change)
- **Google/Nothing/Fairphone:** `fastboot flashing unlock`.
- **Xiaomi/Redmi/POCO:** Mi Unlock app in Mi-unlock status (account binding, ~168 h wait), then the PC tool. Don't relock after flashing.
- **Samsung:** OEM unlocking → Download mode → unlock; Knox trips permanently.
- **OnePlus/OPPO/Realme:** "Deep Testing"/in-depth test app (approval may take days; newer models use tokens).
- **Motorola:** `fastboot oem get_unlock_data` → code from Motorola's site → `fastboot oem unlock <code>`.
- **Huawei/Honor:** no official unlock — say so and stop.
Unlock wipes data; remember the PIN/Google account; remove SD card.

## 3) Flash generic outline (ROM's own instructions win)
recovery (per device: `fastboot flash recovery` / `fastboot flash boot` / `fastboot boot`) → **format data** (not just wipe) → `adb sideload rom.zip` → (GApps before first boot, matching Android version + arch) → reboot → first boot can take 10–20 min.

## 4) Quick troubleshooting
| Symptom | Try |
|---|---|
| "Failed to mount /data" | Format data again |
| Sideload fails / device lost in recovery | Reinstall driver, other cable/port, re-enter sideload |
| Signature error | Wrong ROM/firmware base — flash the required firmware first |
| Bootloop > 20 min | Recovery → format data; else stock firmware |
| No signal / camera / sensors | Check the device thread; update build; report |
| Wrong codename detected | Stop — do not flash |

## 5) Rollback
Soft brick: recovery → format data / reflash. No recovery: flash the saved stock firmware (fastboot/Odin/etc.). Anti-rollback devices: never flash older stock firmware. Bootloader stays unlocked; relock only after full stock restore.
