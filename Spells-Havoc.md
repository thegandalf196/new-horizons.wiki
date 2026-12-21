# Havoc — destructive damage, mines and fortifications

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Havoc gathers much of Complete's direct elemental offense, with revised levels, costs and Spell Power scaling. Its largest spells can also damage the battlefield and siege defenses. These rules describe **Stable 0.94.3**.

| Spell | Level; Mana | Ordinary damage and important limits |
| --- | --- | --- |
| **Fireball** | I; 5 | `25 + 0.8 × P` in a small selected area. Area attacks can hit friendly troops. |
| **Ice Bolt** | I; 5 | `45 + P` to one enemy. It does not change the target's Speed or Initiative and does not apply Ice Elementals' separate Frozen status. |
| **Lightning Bolt** | I; 5 | `20 + 1.5 × P` to one enemy. |
| **Frost Ring** | II; 8 | `55 + 1.1 × P` to stacks in the ring around the selected central hex. The center is not struck. |
| **Land Mine** | II; 8 | Each triggered mine deals `60 + 1.1 × P`. Select **2 mine hexes**, increasing to **3 at effective Spell Power 100** and **4 at 200**; school and spell-efficiency bonuses can reach these thresholds earlier. Mines are concealed from the opponent until revealed. |
| **Fire Wall** | III; 12 | Creates a damaging barrier with `40 + P` damage per qualifying contact. Grounded flying creatures are not exempt merely because they possess flight. |
| **Inferno** | III; 13 | `70 + 1.2 × P` over a larger selected area. Friendly troops in the blast are also at risk. |
| **Chain Lightning** | IV; 17 | Initial damage `130 + 1.8 × P`. Up to five hits retain **100%, 70%, 50%, 35% and 25% of the first hit's strength**, rather than repeatedly halving the previous hit. Pay attention to friendly stacks along the chain. |
| **Meteor Shower** | IV; 18 | `110 + 1.5 × P` over the selected area. Also destroys eligible ordinary scenery and deals structural damage to eligible fortifications at **50% of its structural damage strength**. |
| **Armageddon** | V; 24 | `150 + 1.8 × P` Fire damage across the battlefield, including friendly troops. It **pierces immunities**: a stack immune to it by spell level, Spell Grounding or Fire immunity is treated as having the highest Magic Resistance instead, so Black, Gold and Red Dragons, Golems, the Fire family and Efreets take half. Armageddon's Blade still protects its bearer's army. Also destroys eligible ordinary scenery and damages fortifications at **100% structural strength**. |
| **Disintegrate** | V; 25 | `180 + 2.5 × P` to one enemy. Creatures killed by the spell leave no usable remains for Resurrection, rebirth or Necromancy. |

**Havoc perk examples:** Mine Layer adds another mine. Conductor improves Chain Lightning's retained damage. **Master Chain Lightning** is a specialty spell rather than another ordinary Guild spell: it uses the same initial damage, strikes up to four stacks (five at Expert), friend or foe after the first target, and retains **76% per jump at hero level 1**, improving by one percentage point per level to a **90% cap**.

[Spellcasting and notation](Spells#learning-and-casting) · [All schools](Spells) · [Magic Skills](Skills-Magic)
