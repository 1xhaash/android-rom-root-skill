---
name: Android Custom ROM & Root
description: Help a user install or update a custom ROM, root an Android phone, or hide root from chosen apps — safely. Asks a few short questions first (goal + priority), reads the phone's real state, researches the device itself, presents a plan with risks and a disclaimer for approval, backs everything up, then flashes / roots / restores. Matches requests like "custom ROM", "flash ROM", "root", "Magisk", "bootloader unlock", "hide root", and Arabic ones like "روم معدل", "روت", "فك البوت لودر", "إخفاء الروت", "نسخة خفيفة".
---

# Android Custom ROM & Root

Help the user change their phone's OS (custom ROM), root it, hide root from chosen apps, or go back to stock — on **any Android device**. Research every device from scratch; never rely on memory.

## Hard rules
1. **User's own device only.** Refuse FRP bypass, stolen-device help, carrier-lock evasion, or flashing a device whose owner is not present.
2. **Ask first, act later.** Research before downloading; the user approves the plan before anything is downloaded, unlocked, wiped or flashed.
3. **Never guess.** Codename, model variant, A/B layout, firmware, GApps arch/version, anti-rollback — verify from the phone or the user.
4. **Verified backup before anything destructive.** Save the original stock firmware + stock boot/recovery images before flashing. Keep backups on PC/external, never only on the phone.
5. **Official sources first**, SHA-256 checks when published. Skip abandoned builds and random "modded" files.
6. **Be honest.** Show risks + disclaimer and get an explicit acknowledgment. Never promise banking apps, Google Wallet or WhatsApp will keep working.
7. **One step at a time.** If a step fails, stop and use the rollback plan.

## Modes (pick ONE with the user; do not run all phases blindly)
- **A · Fresh install** — unmodified phone: custom ROM (+ optional root).
- **B · Update** — newer build of the same ROM; usually no wipe.
- **C · Switch / clean flash** — different ROM or clean re-flash; wipe + restore.
- **D · Root only** — verify requirements first (`references/root-playbook.md`).
- **E · Hide root** — keep root, hide it from chosen apps (DenyList + modules).
- **F · Back to stock** — restore stock firmware.

## Flow
1. **Language first (one question):** "Continue in **English** or **Arabic**?" — honor the choice for the whole session; speak to the user in that language (this skill stays in English, translate the banks in `references/questions.md` when Arabic is chosen).
2. **Ask (2 short rounds — `references/questions.md`).** First the goal (the mode, with options adapted to what the phone already runs). Then only the missing details, one decision per message. Never dump all questions in one message. Recommendation comes **after** the user answers — never inside the question. Always offer "not sure → I'll recommend".
3. **Read the phone's real state** (quick; skip if not connected — commands in `references/flash-and-recovery.md`). Adapt the options: an already-modified phone gets update / switch / hide-root / back-to-stock options.
4. **Research yourself** (web tools): current branch EOL or maintained? viable ROMs (version, date, official source), recovery, GApps (matching Android + arch), root method, unlock method, exact matching stock firmware, anti-rollback, known bugs.
5. **ROM choice** (only if 2+ viable): a compact comparison (ROM · Android · status · GApps · style · pros/cons → `references/questions.md#rom-choice`), then "Which one?" — the user picks.
6. **Plan + risks + disclaimer** (one scannable message): downloads (file/size/source), steps (≤10), what stays / gets erased, time, rollback; risk list from `references/risk-disclosure.md`; disclaimer + acknowledgment from `references/disclaimer.md`. End with ONE question: "Approve option X? Reply: number + YES".
7. **Backup** (`references/backup-playbook.md`). State "backup verified" before any wipe.
8. **Execute per mode** (unlock if needed → download & verify → flash → root if asked → restore & verify). The ROM's own install page always wins.
9. **Final report**: what changed, what still needs attention (e.g. re-patch boot after updates), and a flash record (files + hashes).

## Communication
- Speak in the user's chosen language (English or Arabic); short messages; one decision per message.
- Use the environment's interactive question tool when available; otherwise short numbered options with plain labels.
- If the user is unsure → pause, offer one safe default, ask yes/no. A vague "continue" only confirms an option you already proposed; otherwise re-ask the goal once.
- Never run irreversible steps unattended; confirm before each destructive action.
