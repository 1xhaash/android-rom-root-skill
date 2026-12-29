# Questions & answer handling

Two short rounds. One decision per message. Use the interactive question tool when available; otherwise short numbered options.

## Rules
- **Recommendation AFTER the answer, never inside the question.** Don't mark options with ⭐.
- Always end with the escape: "مش متأكد — رشّحلي" / "Not sure — recommend one".
- Don't re-ask what the phone state or the conversation already told you.
- No conditional questions upfront: ask priority only after a ROM path is chosen; ask data only when both paths exist.
- Plain words, one short line of context before each question.

## Round 1 — the goal
Before anything technical, make sure a PC + USB cable are nearby if flashing will be involved:
> "تمام، قبل ما نبدأ: معاك كمبيوتر وكابل USB قريبين منك؟ (هنحتاجهم لو هنفلش)"

Then, adapted to the phone:

**Unmodified phone:**
> "تحب أعمل إيه في موبايلك؟"
> 1. أركّب روم مخصص (بيغيّر النظام كله)
> 2. روّت بس (على النظام الحالي)
> 3. الاتنين (روم + روت)
> 4. مش فاهم الفرق — اشرحلي باختصار

**Already on a custom ROM:**
> "جهازك عليه <ROM / أندرويد>، وتحديثات الفرع ده <مستمرة / خلصت>. عايز إيه؟"
> 1. أحدّثه لأحدث نسخة — غالباً من غير مسح بيانات
> 2. غيّر الروم لواحد تاني (محتاج مسح واسترجاع)
> 3. أخفي الروت عن تطبيقات معينة (بنك / لعبة / …)
> 4. أرجّع النظام الأصلي (ستوك)
> 5. مش متأكد — رشّحلي

**Only if already rooted and nothing else is asked:** skip straight to Mode E or F.

## Round 2 — one question at a time, only what's still missing
- **Priority (only for ROM modes) — rank, don't single-pick:**
> "رتّبلي بالأهمية من 1 لـ 3: (أ) أخف وأسرع وثابت · (ب) أحدث أندرويد · (ج) أكتر مزايا وتخصيص."
- **Data (only if both keep and wipe paths exist):**
> "نحافظ على بياناتك (ترقية بدون مسح) ولا عادي مسح كامل واسترجاع من الباك أب؟"
- **Root reason (only if root wanted & not rooted):**
> "عايز الروت ليه؟ (منع إعلانات / باك أب كامل / تسجيل مكالمات / أتمتة / تعلم)"
- **Hide from which apps (Mode E):**
> "قولي أسماء التطبيقات اللي بترفض تشتغل أو بتشك في الروت (بنك، InstaPay، لعبة…) — وأنا أظبط الإخفاء ليها."
- **Closing details (one short message, only once):**
  - أهم حاجة في بياناتك (واتساب؟ صور؟ جهات اتصال؟) وهنحط الباك أب فين (كمبيوتر / هارد / كلاود)
  - بتعرف تستخدم ADB/fastboot أصلاً؟ الفون هو اليومي بتاعك؟
  - روم معين في دماغك؟ (اختياري)

## Answer normalization
| User says | Do this |
|---|---|
| "اعملها / كمل / تمام" | Confirm the option you already proposed and move on. If nothing was proposed, re-ask the goal once. |
| "مش عارف / براحتك / شوف إنت" | Give ONE recommendation + one line why, then yes/no. |
| A number + extra text | Use the number; keep the extra text as constraints. |
| Skips a question twice | Rephrase simpler: "المهم عندك إيه: كذا ولا كذا؟" |
| Free text in Arabic/English | Normalize to the closest option and confirm: "يعني اللي فهمته: X — صح؟" |

## ROM choice (after research)
If 2+ ROMs are viable:
| # | ROM | Android | Last build | Status | GApps | Style | Pros | Cons / known bugs |
|---|---|---|---|---|---|---|---|---|
1. One line context: "دي الرومات اللي لسه بتتحدث لجهازك:"
2. Ask: **"عايز انهي واحد؟ اديني رقمه (أو قولي اشرح واحد منهم)."**
3. Details request → short answer (features, wipe needed? install overview), then ask again.
4. Unsure → recommend one + yes/no.
5. Only after they pick → build the Phase 5 plan for that ROM.
