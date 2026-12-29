# Root & root hiding

## Root-only requirements (check before promising)
- Bootloader already unlocked, or unlockable for this exact model/region.
- A root solution that supports this device + Android version.
- Matching stock `boot.img` / firmware obtainable, and a way back.
- PC + adb/fastboot + drivers; phone charged.
If any is missing (e.g. Huawei/Honor), say root isn't feasible and stop.

## Magisk (most common)
1. Official Magisk app from GitHub (topjohnwu/Magisk releases).
2. Get the ROM's `boot.img` (inside the ROM zip; for `payload.bin` use payload-dumper-go).
3. Magisk → Install → "Select and Patch a File" → pick `boot.img` → `magisk_patched-*.img`.
4. `fastboot flash boot magisk_patched-*.img` → reboot → verify `su -v`.
5. Keep the stock `boot.img` (unroot/rollback). After ROM updates, re-patch and re-flash.

## Alternatives
KernelSU / APatch — only if a compatible kernel/boot image exists for this device+ROM.

## Hide root from chosen apps (Mode E)
1. **Magisk DenyList:** Zygisk ON → Settings → Configure DenyList → tick each target app and expand every sub-process. Do **NOT** add `com.google.android.gms` or `com.android.vending` (breaks Play Integrity modules). Keep **Enforce DenyList OFF** when a Zygisk hide module is used.
2. **Zygisk hide module** (Shamiko reports "Unsupported environment" on Magisk 31.x — prefer Zygisk Assistant, NoHello, or Treat Wheel; check their latest release for support before flashing).
3. **Test immediately after hiding:** if a target app hangs (`start timeout` / "failed to attach") or crashes (SIGBUS/SIGSEGV) and it worked before hiding, remove it from DenyList and re-test — the problem may be the hide module, not the root.
4. **HMA-OSS** (Zygisk module, no LSPosed needed since oss-164): hides app list — app → Manage apps → target app → Enable hide → app presets (Detector apps / root managers / Shizuku / Suspicious / LSPosed) + settings presets (Accessibility, Developer options) → force-stop the target.
5. **Vector** (LSPosed fork) only for old Xposed modules; not needed by HMA-OSS.
6. Extras: after setup you may uninstall the Magisk app (root keeps working; reinstall from GitHub when needed); keep USB debugging off when unused.
7. Play Integrity is a separate, server-side fight (PIF + Tricky Store + keybox) — local hiding never fixes it.
