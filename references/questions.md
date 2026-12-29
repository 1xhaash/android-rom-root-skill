# Questions & answer handling

Two short rounds. One decision per message. Use the interactive question tool when available; otherwise short numbered options.

## Language — always the first message
> "Would you like me to continue in **English** or **Arabic**? (عربي ولا إنجليزي؟)"
Honor the choice for the whole session: speak to the user in that language. This file stays in English; when the user picks Arabic, translate the questions below (same options, same order).

## Rules
- **Recommendation AFTER the answer, never inside the question.** Don't mark options with ⭐.
- Always end with the escape: "Not sure — recommend one".
- Don't re-ask what the phone state or the conversation already told you.
- No conditional questions upfront: ask the priority only after a ROM path is chosen; ask about data only when both paths exist.
- Plain words, one short line of context before each question.

## Round 1 — the goal
Before anything technical, make sure a PC + USB cable are nearby if flashing will be involved:
> "Alright — before we start: do you have a PC and a USB cable near you? (We'll need them if we're going to flash.)"

Then, adapted to the phone:

**Unmodified phone:**
> "What would you like to do with your phone?"
> 1. Install a custom ROM (replaces the whole system)
> 2. Root only (keep the current system)
> 3. Both (ROM + root)
> 4. I don't get the difference — explain it briefly

**Already on a custom ROM:**
> "Your phone runs <ROM / Android>, and that branch is <still updated / discontinued>. What do you want?"
> 1. Update to the newest build — usually keeps your data
> 2. Switch to a different ROM (needs wipe + restore)
> 3. Hide root from specific apps (bank / game / …)
> 4. Go back to stock
> 5. Not sure — recommend one

## Round 2 — one question at a time, only what's still missing
- **Priority (ROM modes only) — rank, don't single-pick:**
> "Rank these from most to least important (1-3): (a) lighter/faster/stable · (b) newest Android · (c) most features & customization."
- **Data (only if both keep and wipe paths exist):**
> "Keep your data (upgrade without wiping), or is a clean wipe + restore from backup fine?"
- **Root reason (only if root wanted & not rooted):**
> "What do you want root for? (ad-blocking / full backups / call recording / automation / learning)"
- **Hide from which apps (Mode E):**
> "Tell me which apps refuse to run or look for root (bank, InstaPay, game…) — I'll set the hiding up for them."
- **Closing details (one short message, once):**
  - What data matters most (WhatsApp? photos? contacts?) and where backups should go (PC / external drive / cloud)
  - Have you used ADB/fastboot before? Is this your daily phone?
  - Any ROM you already have in mind? (optional)

## Answer normalization
| User says | Do this |
|---|---|
| "do it / go on / ok" | Confirm the option you already proposed and move on. If nothing was proposed, re-ask the goal once. |
| "not sure / you decide" | Give ONE recommendation + one line why, then yes/no. |
| A number + extra text | Use the number; keep the extra text as constraints. |
| Skips a question twice | Rephrase simpler: "What matters more to you: this or that?" |
| Free text in any language | Normalize to the closest option and confirm: "So what I understood is: X — right?" |

## ROM choice (after research)
If 2+ ROMs are viable:
| # | ROM | Android | Last build | Status | GApps | Style | Pros | Cons / known bugs |
|---|---|---|---|---|---|---|---|---|
1. One line of context: "These are the ROMs still being built for your phone:"
2. Ask: **"Which one do you want? Reply with its number (or tell me to explain one)."**
3. Details request → short answer (features, wipe needed? install overview), then ask again.
4. Unsure → recommend one + yes/no.
5. Only after they pick → build the plan for that ROM.
