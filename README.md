# Android Custom ROM & Root — Agent Skill (v2)

Clean rewrite of the OpenCode skill that walks an agent through: installing/updating a custom ROM, rooting, **hiding root from chosen apps**, backing up everything and restoring it — on any Android phone.

## Structure
```
SKILL.md                          main workflow: modes A–F + rules + communication
references/questions.md           English question bank + answer normalization
references/risk-disclosure.md     grouped risks shown before approval
references/backup-playbook.md     full backup + restore steps
references/flash-and-recovery.md  device state, pre-flight, unlock, flash, troubleshooting, rollback
references/root-playbook.md       Magisk/KernelSU + root-hiding stack (Mode E)
references/disclaimer.md          disclaimer + required acknowledgment
```

## What v2 fixes over v1
- **Modes instead of 11 phases** (fresh install / update / switch / root-only / hide-root / back to stock).
- **Questions rebuilt**: a first question asks the user to continue in **English or Arabic** (the whole session then follows that choice); one decision per message; recommendation after the answer (no ⭐ inside the option); ranked priority instead of a single pick; answer normalization table; "not sure" escape everywhere.
- Risks grouped by likelihood; plan/risks/disclaimer presented in one scannable message ending in a single question.
- Root-hiding section includes real-world lessons (module compatibility with Magisk 31.x, DenyList gotchas, app-hang symptoms).

## Install
Copy the folder to:
- OpenCode: `~/.config/opencode/skills/android-rom-root/`
- Generic agents: `~/.agents/skills/android-rom-root/`

## License
MIT
