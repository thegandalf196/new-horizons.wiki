# Light — protection, cleansing and restoration

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

The rules below describe the current revised profiles. Older saves retain their captured rules; a historical profile can differ from a newly started game. See [Wiki home](Home) for the development baseline and release distinction.

Light gains several distinct defenses instead of relying on the old Shield, Air Shield and elemental protection spells. Its support spells distinguish ordinary healing, temporary protection, cleansing and permanent resurrection.

| Spell | Level; Mana | What it does |
| --- | --- | --- |
| **Bless** | I; 4 / 3 | One friendly stack uses its natural maximum creature damage. It no longer gains the old Advanced-rank extra damage point. Ordinary duration is `min(4, 2 + floor(P / 80))` rounds. Expert proficiency alone does not make it a mass spell. |
| **Cure** | I; 4 | On Stable, heals `25 + 1.5 × P` HP among surviving creatures and can remove one chosen eligible physical affliction, including Poison, Disease or Frozen. **Beta 12:** removes one random eligible physical affliction, then spends its healing pool on wounds and permanently restoring eligible casualties. A stack needing only affliction removal is eligible. See [field healing](Combat#field-healing-and-faction-equipment-beta). |
| **Sanctuary** | I; 5 | Protects one friendly stack from deliberate enemy creature attacks and hostile single-target spells until it next acts. Area and indirect effects still reach it. Moving, attacking or using an offensive ability ends protection; Wait and Defend preserve it. |
| **Holy Armor** | II; 8 | Gives one friendly stack `min(60%, 30% + 0.20% × P)` Magical Damage Reduction for 2 rounds. It reduces magical damage; it does not prevent non-damaging spells. |
| **Guardian Spirit** | II; 8 | Gives one friendly stack a separate `50 + 2 × P` protective HP pool for 2 rounds. Physical creature damage consumes this pool before creature HP. Spell damage bypasses it. |
| **Holy Wrath** | III; 11 | Deals `40 + 2 × P` damage to one enemy stack, increased to 150% against Undead and creatures native to Inferno. |
| **Heavenly Gale** | III; 13 | Protects the friendly army for 2 rounds against physical ranged projectiles, including siege shots. Reduction is `min(80%, 50% + 0.15% × P)`. Melee, spells, magical beams and explosions are unaffected. |
| **Divine Retribution** | IV; 16 | Protects one friendly stack for 2 rounds. Enemy creatures that damage it are Judged: at round's end each takes Holy damage equal to the smaller of **30% of damage it dealt to the protected stack that round** and `25 + 1.25 × P`. Each attacker is punished once per round; spells do not trigger it. |
| **Purify** | IV; 15 | Cleanses friendly stacks within 2 hexes of the selected point. Removes up to `min(2, 1 + floor(P / 120))` temporary negative magical effects from each. Does not heal or remove positive effects. The Purifier perk additionally removes one physical affliction per affected stack. |
| **Resurrection** | V; 22 | Uses a `100 + 4 × P` HP pool to heal the chosen friendly stack and permanently restore eligible casualties. Unlike Re-animate, restored creatures remain after combat. Unusable remains cannot be recovered; summoned creatures and phantoms are ineligible. |
| **The Chosen** | V; 25 | Empowers one friendly living, nonmechanical stack with one additional attack, unlimited retaliations, flight and native jousting at 5% per hex. Existing identical abilities are not multiplied. Nominal duration is 2–4 rounds; see below. |

**The Chosen's duration** uses raw Spell Power S and the actual Light proficiency coefficient C: `min(4, 2 + floor(S × C / 15000))` rounds. C is 100 / 115 / 130 / 145 at no / Basic / Advanced / Expert Light. At Expert Light, 104 raw Spell Power reaches 3 rounds and 207 reaches 4. These are Spell Power thresholds, not hero levels.

The nominal four-round cap is applied before exceptional extensions. Exalted Champion adds one round; Inteus adds one round. Extend Spell adds one round to the first qualifying accepted spell each round. Applicable extensions can exceed four rounds; they do not multiply the four granted abilities.

Only one stack per original army may hold The Chosen at a time. A successful cast replaces that army's previous recipient, including old effects on dead or temporarily controlled stacks. An invalid, immune or resisted replacement preserves the old recipient. Reality Warp cannot create a second recipient in an original army.

The Chosen's ordinary learning access follows its level and school requirements. Already known or inscribed spells and established casting-access exceptions retain their normal rules; Expert Light is not an extra requirement to cast an otherwise accessible spell. Loynis pays 20% less Mana for The Chosen after Wisdom's percentage discount: round the remaining 80% cost up, to a minimum of 1 Mana.

Crusade! is inactive in the current spell roster. Earlier saves retain its captured army-wide effect rather than converting it into The Chosen.

Earlier New Horizons saves may retain Holy Wrath's previous `40 + 0.2 × P` formula. Loading them does not replace their spell damage with the current default.

**Light perk examples:** Litany grants **Mass Bless**, a distinct army-wide version costing **12 / 9 Mana**. Benediction extends Bless by one round. Healer strengthens Cure's Spell Power healing; Guardian improves Guardian Spirit; Aegis improves Heavenly Gale; Miracle Worker improves Resurrection's casualty-restoration portion. These are learned benefits, not automatic rewards for reaching Expert Light.

[Spellcasting and notation](Spells#learning-and-casting) · [All schools](Spells) · [Magic Skills](Skills-Magic)
