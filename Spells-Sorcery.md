# Sorcery — timing, precision and battlefield manipulation

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

**Development after 0.87.1:** Focus Magic is Level I, Slow is Level III and reduces both Speed and Initiative, and Level I Summon Living Armor replaces Haste in ordinary acquisition. These numerical values remain provisional. The earlier profiles below are historical reference; older saves require their matching version.

| Spell | Level; Mana | What it does |
| --- | --- | --- |
| **Magic Arrow** | I; 4 before ordinary discounts | Deals `20 + (1 + q) × P` before school/Spellcraft and target defenses; `q` is the selected Overcharge level. See the cost table below. |
| **Focus Magic** | I; 4 | For 3 rounds, damaging ranged attacks by the enchanted friendly stack place Arcane Breach marks on their victims. Up to three marks; each gives subsequent friendly ranged attacks `min(12%, 5% + 0.03% × P)` Creature Defense penetration. A new mark refreshes existing marks to 2 rounds. The marking hit gains no benefit from its new mark; melee attacks do not benefit. |
| **Summon Living Armor** | I; 5 | Choose a legal empty hex to summon a non-living construct stack with the current HP pool shown in the spellbook, leaving its final creature wounded if necessary. Each cast creates a separate stack for 3 rounds, including the casting round. It disappears on expiry or after combat and cannot become permanent troops. |
| **Dispel** | I; 4 | Removes temporary magical buffs and debuffs from one friendly or enemy stack. It does not remove Orders, innate states, physical Poison, Frozen, terrain or summoned creatures. Expert proficiency does not make it army-wide. |
| **Storm of Daggers** | II; 8 | Select **one to five distinct enemy stacks**. Start with a `45 + 1.5 × P` damage pool, increase the pool by **15% per additional selected stack**, then divide it equally among the targets. Friendly stacks cannot be selected. Selecting more targets broadens coverage rather than granting full damage to every target. |
| **Transfigure Matter** | II; 8 | Converts an ordinary physical obstacle into temporary Diamond Golems with `80 + 2 × P + 50 × occupied hexes` total HP. Walls, gates, moats, corpses, magical obstacles and artifacts are not valid material. |
| **Slow** | III; 11 | Reduces one enemy's **Speed and Initiative** by `min(50%, 20% + floor(P / 5))` for 2 rounds. Expert proficiency alone does not make it a mass spell. |
| **Teleport** | III; 12 | Relocates a friendly stack to a legal empty destination. It ignores intervening terrain, obstacles, walls and Zones of Control, but still needs room for the complete creature footprint. It does not grant a new activation. |
| **Implosion** | IV; 16 / 13 | Deals `min(30%, 12% + 0.10% × P)` of the target's **current aggregate HP** before magical defenses. After damage, other living stacks within 3 hexes are pulled one legal hex closer. The primary target stays in place; the pull does not trigger retaliation. |
| **Phantom Army** | IV; 15 | Copies one friendly stack's current creature count for 2 rounds. The phantom attacks with the copied body's normal damage, but has a separate Integrity pool equal to source current HP × `min(40%, 20% + 0.15% × P)`. It takes **25% physical damage** and **200% magical damage**, leaves no remains and cannot supply permanent troops or resources. |
| **Spell Lock** | V; 22 | Seals one stack against all magic for `min(3, 1 + floor(P / 80))` rounds. On a friendly target it removes hostile magical effects and preserves beneficial ones; on an enemy it does the reverse. Preserved timed effects continue working while their duration counters pause. Orders are unaffected. |
| **Time Stop** | V; 23 | Places a selected area outside time until the beginning of the caster's next Hero Action. Radius is `min(2, 1 + floor(P / 100))`. Creatures inside cannot act, take damage, heal, teleport or receive new effects; existing effect durations do not count down during stasis. |

## Magic Arrow Overcharge

Choose an enemy target, then select an affordable Overcharge level. **Level 0 is ordinary Magic Arrow.** The ordinary maximum is `min(5, 2 + floor(P / 50))`, using the hero's actual Spell Power before school/Spellcraft damage scaling. [Overcharger](Skills-Magic#sorcery-magic) adds exactly one maximum level and has no separate damage multiplier.

| Spell Power | Ordinary maximum | With Overcharger |
| --- | ---: | ---: |
| 0–49 | 2 | 3 |
| 50–99 | 3 | 4 |
| 100–149 | 4 | 5 |
| 150+ | 5 | 6 |

| Overcharge q | Additional Mana | Total if ordinary cost is 4 | Total if ordinary cost is 3 |
| --- | ---: | ---: | ---: |
| 0 | 0 | 4 | 3 |
| 1 | 8 | 12 | 11 |
| 2 | 26 | 30 | 29 |
| 3 | 46 | 50 | 49 |
| 4 | 71 | 75 | 74 |
| 5 | 101 | 105 | 104 |
| 6 | 136 | 140 | 139 |

Apply the ordinary Mana discount to the ordinary cost, then add the listed surcharge. At 200 Spell Power, raw damage at levels 0–6 is **220 / 420 / 620 / 820 / 1,020 / 1,220 / 1,420**. School, Spellcraft and eligible component bonuses scale the Spell Power term once; the fixed 20 is unchanged. Normal defenses and final rounding still apply. The confirmation window shows the selected level, total cost and target-adjusted estimate. Canceling spends neither Mana nor the Hero Action; a rejected or unaffordable selection cannot cast.

## Additional spell notes

**Living Armor:** Each creature has **10 HP, Attack 5, Defense 5, damage 1–3, Speed 4 and Initiative 4**. It takes **75% less physical damage** and **double magical damage**, including magical creature attacks and abilities. Its blue Skeleton Warrior appearance does not apply Frozen. With no school rank or other bonuses, the current HP pool is `40 + floor(P / 10)`; 21 displayed Spell Power gives 42 HP. School rank and eligible casting bonuses scale the Spell Power contribution, not the fixed 40 HP. Applicable duration extensions still work, and Time Stop pauses the remaining lifetime.

**Earlier profiles:** In published 0.87.1, Haste was an ordinary Level I spell, Slow was Level I at 4 / 3 Mana and affected Initiative only, Focus Magic was Level III at 11 Mana with `min(20%, 10% + 0.05% × P)` penetration per mark, and Mass Slow cost 12 / 9 Mana. Living Armor was absent. Historical Haste profiles used 4 / 3 Mana and +3 Speed without a rank/at Basic, +5 at Advanced/Expert. Current 0.88.2 default starts and specialties instead use [Focus Magic](Heroes#affected-starts-and-specialties-in-0882); explicit map spellbooks remain authored inventories. Existing starting Slow remains usable without Sorcery proficiency.

**Sorcery perk examples:** Temporal Field now grants **Mass Slow** for **33 Mana**. It affects all eligible enemies at **60% of ordinary Slow's final Speed and Initiative penalties**, with the same duration. Overcharger adds one maximum Magic Arrow Overcharge level. Chronomancer raises Time Stop's radius cap to 3 without granting a free radius increase. These are separate effects from ordinary school-rank improvements.

[Spellcasting and notation](Spells#learning-and-casting) · [All schools](Spells) · [Magic Skills](Skills-Magic)
