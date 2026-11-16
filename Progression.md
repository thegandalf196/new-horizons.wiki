# Hero progression

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

These are the 0.91 Leadership-efficiency rules. They require a new game
in format 1159; older 0.90 Command saves are not converted.

## Experience and levels

The native Heroes III/VCMI cumulative curve is unchanged: level 2 requires
**1,000 XP**, level 5 **4,600**, level 10 **14,700**, level 15 **34,140**,
level 16 **40,567**, level 20 **81,961**, and level 30 **496,963**.
Learning, specialties and other established XP awards retain their current rules.
Prodigy's three levels are ordinary level-ups with the same Skill/perk choices.

## Hero attributes

Hero Attack and Defense act through Orders and explicitly defined effects; they
are not universally added to creature Attack and Defense. The [class table](Classes)
lists the 18 deterministic primary growth vectors and Leadership profiles.
Might heroes can develop Warfare; Magic heroes can develop Wisdom; both can learn
Authority. Discipline is the Morale Skill, distinct from the Leadership attribute.

## Leadership and unrestricted army slots

Every hero may use all seven ordinary slots with any legal creature type and
positive count within engine limits. There are no Command unlocks, tier-permitted
slots, specialist placement exceptions or repeating enhancement choices.
Core/Elite/Champion still classify creatures for their other mechanics.

Leadership is independent for each stack, never a shared army budget. With actual
Attack-plus-Defense class growth M, starting Leadership is **500 + 75M** and
per-level growth is **20 + 5M**. Level L has starting Leadership plus L−1 growth
increments, followed by applicable modifiers. Upgrades retain the same family
Requirement as base creatures.

For effective Leadership L and effective creature Requirement R, full-efficiency
capacity is **C = max(1, floor(L / R))**. Up to C creatures deal unrestricted
damage. Above C, effective damage-contributing creatures are:

`C + (N − C) × sqrt(C / N)`

Divide by actual count N to obtain Leadership Efficiency. At capacity 100:

| Actual count | Effective creatures | Efficiency |
| ---: | ---: | ---: |
| 100 | 100.0 | 100.0% |
| 150 | 140.8 | 93.9% |
| 200 | 170.7 | 85.4% |
| 300 | 215.5 | 71.8% |
| 500 | 278.9 | 55.8% |
| 1,000 | 384.6 | 38.5% |

Every added creature increases damage and retains full HP. Leadership modifies
ordinary melee, ranged and retaliation damage, including magical creature attacks.
It does not modify hero spells, war machines, healing, independent spell-like
abilities, reflection, damage-over-time, Defense, Initiative, Speed, Morale, Luck
or adventure Movement. Neutral and hero-less armies retain 100% efficiency.

Authority increases the full-efficiency threshold, not a separate damage bonus.
Its rank and applicable tier bonuses add before one final Leadership rounding.
Composition-sensitive perks use the permanent battle-start army; casualties and
temporary summons cannot switch them. Adventure army changes update eligibility.

Below 100%, small red broken-sword indicators identify reduced efficiency on
portraits and below battlefield creature counts. The default-enabled battle
setting hides only battlefield indicators. Right-click information always shows
actual count, Leadership, Requirement, capacity, efficiency and effective strength.

### Neutral strength and recruitment stock

Fresh neutrals use ordinary map-generated counts without Leadership calibration.
The independent neutral-size setting remains 1–100%, default 100%, rounded upward
per positive stack. Recruitment growth remains independently 50% and applies once
to newly generated town/external supply, including initial stock. Loading does not
rescale populations; normal wandering growth remains separate.

### Necromancy and Skeletons

[Necromancy](Skills-Faction#necromancy) reduces Skeleton and Skeleton Warrior
Requirements by **50% / 60% / 70%**. Lord of the Dead replaces that discount with
**90% total**, with no HP bonus. Requirements round upward, minimum one; base 45
becomes 23/18/14 by rank, or 5 with Lord of the Dead. Authority and Necromancy feed
the same capacity formula. Raising still obeys ordinary seven-slot destination
rules and does not silently discard overflow.

## Skills and perk tiers

Heroes retain eight Skill slots. Each Skill has four Basic, four Advanced and two
Expert alternatives, with exactly one selected perk from each acquired rank.

**Basic Skill + Basic perk → Advanced Skill + Advanced perk → Expert Skill + Expert perk.**

A level-up offers class-weighted secondary Skills. The left Skill offer upgrades a learned non-Expert Skill; the right offers a new eligible Skill. Each category uses the existing class weights. If one category has no eligible choice, fill its position from the other eligible category without duplication; restrictions and the eight-Skill limit still apply. Confirm one, then immediately
choose one perk from the complete eligible pool for its new rank in a separate
mandatory modal. Perks are not randomly narrowed to two, and there are no
independent ordinary perk-only level-ups. Connoisseur retains its optional
one-Skill reroll where a valid replacement exists.

Witch Huts, Scholars, map/quest/script rewards and other legitimate rank grants
use the same progression. Multiple ranks grant their missing tiers in order;
unchanged ranks grant nothing. All 163 registered default heroes, including campaign and special defaults, start fresh games with exactly two distinct Basic Skills and one authored Basic perk for each, including the faction Skill. Astral starts with Basic Spellcraft/Concentration and Basic Metamagic/Lingering Magic, without Advanced Arcane Wellspring. Seth starts with **Grave Knowledge** for Basic Necromancy and **Eagle Eye** for Basic Learning. This rule does not reset saved development, later rank grants or explicitly authored scenario advancement. Custom or unsupported initial configurations receive deterministic valid initial completion rather than an opening perk modal. Starting defaults never choose perks gained through later level-ups or external advancement. AI chooses
without a human modal. Pending selections survive interruptions and save/load;
mandatory choices cannot be canceled away or granted twice.

### Skill-based attribute growth

Alongside normal class growth, these learned Skills each independently have a **10% / 20% / 30%** chance at Basic/Advanced/Expert to add one associated primary-attribute point at level-up:

| Skill | Additional attribute |
| --- | --- |
| Offense | +1 Attack |
| Archery | +1 Attack |
| Armorer | +1 Defense |
| Spellcraft | +1 Spell Power |
| Wisdom | +1 Knowledge |

Offense and Archery roll independently. Hero Attack and Defense still do not become passive additions to every creature's Attack and Defense.

## Adventure movement

Adventure movement belongs to the hero and no longer falls simply because the army contains a slow creature. Terrain, roads and movement abilities still matter.

[Adventure Magic](Adventure-Magic) explains the five travel spells, how to unlock them at Mage Guilds, their costs and the shared limit of one adventure spell per hero each day.

For the complete set of alternatives, browse the [Skill roster](Skills). Creature categories and ordinary recruitment are summarized in [Creatures](Creatures).

## Daily Movement growth

Heroes gain **+1 maximum daily Movement per level gained**, added after percentage bonuses to base Movement (including Logistics) and before percentage bonuses to total Movement. With no other modifiers, level `n` has `200 + (n - 1)` maximum Movement. This applies to both land and sea; creature combat Speed remains unrelated. Historical captured rules without this growth retain their previous allowance.

In the next update, the hero screen places the captured flat per-level growth, normally a green **+1**, beside current/maximum Movement and centers the complete group. It shows growth per level, not the accumulated level bonus or another award. Captures without that growth show no green increment. The display does not refill Movement or change the land/sea calculation.
