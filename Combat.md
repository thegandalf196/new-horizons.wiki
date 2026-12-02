# Combat rules

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

## Hero actions and creature activations

A hero normally has **one Hero Action each combat round**, spent on either a Spell or an Order. Orders cost no Mana. Persistent army Command is retired; Warfare and Heroic Spirit grant no extra Hero Action. Automatic faction spells retain their own rules. See the [Order reference](Orders), [spellcasting rules](Spells#learning-and-casting) and [faction Skills](Skills-Faction).

## Quick combat AI

**Settings → Battle → Quick combat AI → Fast / Full** selects the search used for human Quick Combat and AI-versus-AI auto-resolved battles. **Fast** is the default introduced in 0.89.1; reduced search can change actions and casualties. **Full** uses the reference search and may take longer. Manual battles and visible Autofight retain their ordinary controller choices. This is not a universal speedup guarantee.

## Leadership Efficiency

[Leadership](Progression#leadership-and-unrestricted-army-slots) independently
reduces ordinary direct creature-attack damage above each stack's full-efficiency
capacity. Melee, ranged and retaliations include the same modifier, including
magical creature attacks. HP and unrelated stats remain intact. Hero spells,
war machines, independent spell abilities, reflection, healing and damage-over-time
are excluded. Damage previews use the same calculation. The battlefield setting
changes badge visibility only; right-click detail remains available.

## Reach attacks

Reach is a melee attack across a clear straight corridor. Its lance cursor and ability help show the attacker's effective maximum hex distance, not the distance to the hovered target. Wisps' five intervening hexes give a maximum distance of **6**. Ordinary attack legality and damage classification still apply; Reach is not shooting or a spell.

## Speed and Initiative

**Speed** determines battlefield movement. **Initiative** determines activation order. Creatures with a separately defined Initiative use it independently of Speed. Some creatures retain a legacy fallback to their effective Speed; Speed effects can also change their activation order. The [creature roster](Creature-Roster) marks these entries with †. Movement-only bonuses do not change Initiative. Adventure movement belongs to the hero; its progression rules are described under [Hero progression](Progression#adventure-movement).

## Damage reduction

Ordinary physical damage reductions combine multiplicatively, with an overall 80% reduction cap. Two 20% reductions therefore reduce damage by 36%, rather than 40%. Effects explicitly described as final damage modifiers are applied separately.

## Frozen and Shatter

- Each successful Ice Elemental melee attack **or retaliation** has a **20% chance** to Freeze its surviving target. Roll once for the stack's resolved attack, not once per creature. Normal damage happens first; Freeze then applies before the defender could retaliate.
- A Frozen stack cannot move, attack, retaliate, Wait, Defend or use creature abilities. It forfeits its next **normal activation**, then thaws. Extra activations do not thaw it.
- The first subsequent ordinary physical creature attack receives **+25% final damage** and Shatters the ice after dealing damage. The victim cannot retaliate against that hit. War machines and indirect damage do not receive the Shatter bonus.
- Direct magical damage also breaks the ice after dealing damage, with **no Shatter bonus**.
- **Cure can remove Frozen; ordinary Dispel cannot.** Freeing a stack before its normal activation lets it act normally when that activation arrives. Freeing it afterward does not recover a forfeited activation.
- Freeze cannot stack or refresh, and the same target can become Frozen **at most once per combat round**, even if it was freed in between.

The choice is tactical: leave the target Frozen to deny an activation, or Shatter it for extra damage while freeing it to act later.

## Field healing and faction equipment (Beta)

**0.94.0 Beta 12.** The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.12) provides the packages. Values remain provisional balance. Cure and Life Drain use the healing rules below when played on Beta 12. Start a new game for the full faction equipment and Quartermaster rules. Earlier saves retain their captured equipment and hero rules; saves from earlier Beta 12 equipment builds adopt Quartermaster through the [perk migration](Skills-Martial#quartermaster-beta).

### Healing restores fallen creatures

**Cure**, **Life Drain** and the **First Aid Tent** spend one healing pool on a surviving stack: first on the wounds of its surviving creatures, then on bringing back its fallen creatures. Creatures brought back this way are permanent and stay in the army after the battle. The stack cannot exceed its battle-start count, a fully destroyed stack cannot be healed, and summoned, cloned and phantom creatures never become permanent. The preview and the combat log show the HP healed and the creatures restored. Resurrection and Re-animate keep their own rules.

- **Cure** removes one random eligible physical affliction, such as Poison or Disease, then heals. Every eligible affliction has the same chance; you no longer pick one. A stack that only needs an affliction removed is a legal target.
- **Life Drain** heals from the HP the enemy actually lost, at its usual rate.

### Faction Ammo Carts and First Aid Tents

Each town's Blacksmith sells the faction's own Ammo Cart and First Aid Tent beside the Ballista. A hero can carry one of each. A traded item keeps its faction, and its effects use the **Supply** of the hero who carries it (see [Quartermaster](Skills-Martial#quartermaster-beta)). Tooltips in the hero window and the town show that hero's values.

The **Ammo Cart** is not a battlefield unit. It stands beside the army, cannot be attacked or targeted and has no activation. It gives your shooters unlimited ammunition. Every Cart costs **3,000 Gold**; Academy, Inferno and Stronghold Blacksmiths sell their own Cart for 2,250. A Cart holds **3 Stores** and each battle its hero fights uses one. Without Stores the faction benefit stops, while shooters keep unlimited ammunition. Buy Stores back at any friendly town's Blacksmith for **300 Gold** each. The Cart's icon, its tooltip and a right-click on it in battle show the Stores left and whether the benefit is active.

| Faction | Ammo Cart | Benefit (S = Supply) |
| --- | --- | --- |
| Castle | **Royal Supply Wagon** | Ballista damage, Catapult structural damage and Tent treatment gain 15% + 0.25 percentage points × S of the machine's base output. |
| Rampart | **Enchanted Quiver** | The army's first eligible physical shot each round gains 1 + floor(S / 60) Luck. |
| Academy | **Arcane Capacitor** | After the hero's first paid spell each round, refunds up to floor(3 + 0.05 × S) Mana, at most half the Mana spent. |
| Inferno | **Hellforge** | The first direct hit of each creature attack on its primary target adds Fire damage equal to 10% + 0.10 percentage points × S of the HP it removed. |
| Necropolis | **Soul Reliquary** | The first time each original enemy stack is destroyed, 15% + 0.25 percentage points × S of its starting HP temporarily restores a surviving friendly Undead stack. |
| Dungeon | **Obelisk of Malassa** | Direct physical shots ignore 15% + 0.25 percentage points × S of the target's remaining Creature Defense. |
| Stronghold | **Muster Drum** | Friendly creatures gain 1 + floor(S / 60) Initiative in round one. |
| Fortress | **Venom Cauldron** | Physical shots Poison their target for two activations, each tick dealing 5% + 0.05 percentage points × S of the HP the shot removed. |
| Conflux | **Elemental Prism** | Friendly creatures gain 10% + 0.10 percentage points × S Magical Damage Reduction. |

The **First Aid Tent** is a destructible war machine with **250 HP** and **Initiative 5**. Each round it treats one eligible ally with its pool, healing wounds and restoring fallen creatures as above, and adds its faction's effect. A Tent can treat a healthy stack when its effect helps. Basic Quartermaster gives you direct control of the Tent; otherwise it chooses its own patient.

| Faction | First Aid Tent | Treatment | Added effect (S = Supply) |
| --- | --- | --- | --- |
| Castle | **Hospitaller Pavilion** | 40 + 2 × S HP | Removes the oldest harmful spell effect at S 25, or two at S 75. |
| Rampart | **Grove Sanctuary** | 35 + 2.1 × S HP | Heals up to 10 + 0.3 × S HP of wounds again at the start of the patient's next turn. |
| Academy | **Arcane Ward Tent** | 32 + 2 × S HP | A ward absorbs 20 + 0.8 × S HP of hostile spell damage until the patient's next turn. |
| Inferno | **Pain Altar** | 28 + 1.8 × S HP | The next direct melee hit on the patient returns 10% + 0.15 percentage points × S of its damage as Fire. |
| Necropolis | **Embalmer's Pavilion** | 30 + 2 × S HP on Undead, half on living creatures | Undead restore fallen creatures 25% more efficiently. |
| Dungeon | **Shadow Apothecary** | 30 + 2 × S HP | The patient's next physical attack ignores 10% + 0.20 percentage points × S of the target's remaining Creature Defense. |
| Stronghold | **Shaman's Yurt** | 42 + 1.7 × S HP | The patient's first attack on its next turn deals 5% + 0.20 percentage points × S more damage. |
| Fortress | **Witch Doctors' Hut** | 38 + 2 × S HP | Cures Poison and grants 8% + 0.12 percentage points × S Physical Damage Reduction until the patient's next turn. |
| Conflux | **Elemental Sanctuary** | 34 + 2.1 × S HP | Grants 10% + 0.20 percentage points × S Magic Resistance until the patient's next turn. |

Effects that last until the patient's next turn stay after the Tent is destroyed. Global caps still apply: 75% Magic Resistance, 80% Physical Damage Reduction and 95% Magical Damage Reduction.

## Battle round limit (Beta)

**0.94.0 Beta 12.** A battle in which no stack falls and neither army loses at least 1% more of its health than its lowest point so far ends after **30 such rounds in a row**: the attacker retreats as if it had chosen to. From the 25th such round the combat log counts down the rounds that remain. Two stacks whose Tents heal every blow can no longer fight forever. A battle saved by an earlier build starts counting at its next round.

## Terms used in this wiki

A **Hero Action** is an opportunity to cast a Spell or issue an Order. A **creature activation** is one stack's opportunity to act; gaining one does not give the hero another Spell or Order. An Order-only opportunity cannot be spent on a Spell.

**Total HP** or **aggregate HP** means the entire stack's health rather than one creature. Current HP is what remains alive; maximum HP is the stack's full reference health. Healing survivors does not restore casualties unless the effect explicitly says it can.

**Army Value** is the game's relative army-strength rating, not creature headcount. A **percentage point** is added directly to a percentage: +10 points changes 20% to 30%, rather than to 22%.
