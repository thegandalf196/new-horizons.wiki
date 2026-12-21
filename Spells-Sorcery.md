# Sorcery — timing, precision and battlefield manipulation

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

The twelve ordinary Sorcery spells below describe **Stable 0.94.2**. Numerical values remain provisional. Counterspell, Spell Lock, Time Stop and Focus Magic marks are retired. See [Save compatibility](Home#save-compatibility) for which saves load.

| Spell | Level; Mana | What it does |
| --- | --- | --- |
| **Magic Arrow** | I; 4 before ordinary discounts | Deals `20 + (1 + q) × P` before school/Spellcraft and target defenses; `q` is the selected Overcharge level. See the cost table below. |
| **Focus Magic** | I; 6 | Enchants one friendly stack for the rest of combat. It gains **+6 / +8 / +10 Ranged Attack** and **3 / 4 / 5 ordinary ammo** (without a rank or at Basic / Advanced / Expert), **Range 6** if it has no Range of its own, and a **Magic Shot**. A stack that already has a Magic Shot gets a **Superior Magic Shot** instead, with +15% Magic Penetration. See details below. |
| **Summon Living Armor** | I; 5 | Choose a legal empty hex to summon a non-living construct stack with the current HP pool shown in the spellbook, leaving its final creature wounded if necessary. Each cast creates a separate stack for 3 rounds, including the casting round. It disappears on expiry or after combat and cannot become permanent troops. |
| **Dispel** | I; 4 | Removes temporary magical buffs and debuffs from one friendly or enemy stack. It does not remove Orders, innate states, physical Poison, Frozen, terrain or summoned creatures. Expert proficiency does not make it army-wide. |
| **Storm of Daggers** | II; 8 | Select **one to five distinct enemy stacks**. Start with a `45 + 1.5 × P` damage pool, increase the pool by **15% per additional selected stack**, then divide it equally among the targets. Friendly stacks cannot be selected. Selecting more targets broadens coverage rather than granting full damage to every target. |
| **Transfigure Matter** | II; 8 | Converts an ordinary physical obstacle into temporary Diamond Golems with `80 + 2 × P + 50 × occupied hexes` total HP. Walls, gates, moats, corpses, magical obstacles and artifacts are not valid material. |
| **Slow** | III; 11 | Reduces one enemy's **Speed and Initiative** by `min(50%, 20% + floor(P / 5))` for 2 rounds. Expert proficiency alone does not make it a mass spell. |
| **Teleport** | III; 12 | Relocates a friendly stack to a legal empty destination. It ignores intervening terrain, obstacles and walls and provokes no attacks of opportunity, but still needs room for the complete creature footprint. It does not grant a new activation. |
| **Implosion** | IV; 16 / 13 | Deals `min(30%, 12% + 0.10% × P)` of the target's **current aggregate HP** before magical defenses. After damage, other living stacks within 3 hexes are pulled one legal hex closer. The primary target stays in place; the pull does not trigger retaliation, but a pulled stack that leaves a hex next to an enemy provokes its attack of opportunity, your own stacks included. |
| **Phantom Army** | IV; 15 | Copies one friendly stack's current creature count for 2 rounds. The phantom attacks with the copied body's normal damage, but has a separate Integrity pool equal to twice the source's current HP × `min(40%, 20% + 0.15% × P)`. It has **+50% Melee and Ranged Resistance** and takes **200% magical damage**, leaves no remains and cannot supply permanent troops or resources. |
| **Forced Recall** | V; 25 | Returns one enemy to its battle-start anchor, or the nearest legal placement for its complete footprint if blocked, with deterministic ties. Preserves HP, effects, allegiance, retaliation and spent movement/action state. No damage or new activation. Already-home and no-space casts are rejected without payment. |
| **Force Lance** | V; 30 | Deals **100 + 2 × P** before school/Spellcraft scaling of the Spell Power term to one enemy in one guaranteed primary hit that ignores Magic Resistance and Spell Grounding, as well as immunity and absorption. Surviving targets cannot move voluntarily until the next ordinary round boundary; attacks, shooting, retaliation and normal timers continue. No perk extends the pin. |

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

**Living Armor:** The creature's listed values are **10 HP, Attack 5, Defense 5, damage 1–3, Speed 4 and Initiative 4**; a summoned Living Armor has twice its listed Health. It has **+50% Melee and Ranged Resistance** and takes **double magical damage**. It appears as blue bones that rise into its blue Skeleton Warrior form, and its animated portrait uses a blue-violet aetheric background. This appearance does not apply Frozen. With no school rank or other bonuses, the current HP pool is `40 + floor(P / 10)`; 21 displayed Spell Power gives 42 HP. School rank and eligible casting bonuses scale the Spell Power contribution, not the fixed 40 HP. Applicable duration extensions still work; no retired time-stasis mechanic pauses its lifetime.

**Focus Magic details:** The enchantment lasts for the rest of combat. A creature that could not shoot becomes a shooter at Range 6 with the granted ammo; a native shooter keeps its own Range and adds the ammo to its own. An Ammo Cart refills the ammo. The granted shot is a [Magic Shot](Creatures#combat-statistics-and-resistances): it treats the target's Defense as 12 and only Magic Resistance reduces it, and it follows the ordinary [Range rule](Combat#range-and-shooting). On a stack that already fires a Magic Shot, such as Monks, Magi, Liches or Priestesses, it becomes a Superior Magic Shot with +15% Magic Penetration. Focus Magic creates no marks, splash, breath or extra attacks. Enchanted ranged attacks use a separate blue orb projectile and the Zealot shot sound.

**Forced Recall details:** The anchor is captured after ordinary deployment/Tactics; later summons use their spawn anchor. The legal-placement search considers the battlefield, ignores the recipient's own occupied cells and preserves its side/orientation and full footprint. Existing roots/bindings remain. Recall does not cleanse the recipient or restore an action, and ordinary hostile spell defenses still apply.

**Force Lance details:** The primary hit is single-target, with no area, chain, knockback, obstacle destruction or reflected second lance. Ordinary casualties leave normal remains. The pin is movement-only, not stasis; it ends at the next ordinary round boundary regardless of Spell Power or duration bonuses. A dedicated strike and impact sound accompany the hit. A held spear indicates the surviving target’s pin, followed by a release effect when the pin ends. These visuals grant no additional damage or duration.

**Sorcery perk examples:** Temporal Field grants **Mass Slow** for **33 Mana**, affecting all eligible enemies at **60% of ordinary Slow's final Speed and Initiative penalties**, with the same duration. Chronomancer strengthens reductions by 20%, capped at 60% for ordinary Slow; Mass Slow retains its variant factor. Overcharger adds one maximum Magic Arrow Overcharge level. Spellbinder adds two rounds to supported temporary Sorcery effects, excluding Focus Magic and Force Lance's pin.

**Historical profiles:** Earlier Sorcery versions used Focus Magic marks, Spell Lock and Time Stop. They are not current spells or effects; see the [Graveyard of Discarded Ideas](Graveyard-of-Discarded-Ideas#magic). Haste remains outside current hero access; default Haste replacements continue to use Focus Magic where authored. Living Armor occupies its ordinary acquisition slot.

[Spellcasting and notation](Spells#learning-and-casting) · [All schools](Spells) · [Magic Skills](Skills-Magic)
