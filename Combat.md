# Combat rules

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

These are the combat rules of **Stable 0.94.3**.

## Hero actions and creature activations

A hero normally has **one Hero Action each combat round**, spent on either a Spell or an Order. Orders cost no Mana. Persistent army Command is retired; Warfare and Heroic Spirit grant no extra Hero Action. Academy's [Metamagic](Skills-Faction#metamagic) lets its hero follow a spell with a second, different spell a few times per combat. See the [Order reference](Orders), [spellcasting rules](Spells#learning-and-casting) and [faction Skills](Skills-Faction).

### Activation and Holding

- **Wait** is available only before the unit has moved.
- Otherwise a unit may move up to its full Speed and then take **one closing action**: attack, shoot, use an activated ability, or Defend. After a move, only the actions that remain legal are shaded and clickable; a second move or a walk-and-attack is not offered.
- A move with no other closing action ends automatically in **basic Defend**: +20% Defense, at least +1.
- Defending **without moving** is **Holding**. Holding activates hold-your-ground Skills, perks and specialties, such as Battlecraft's Defend bonus, Pavise, Bastion, Unyielding, Hold Fast, Pre-emptive Strike, Holdout, Stone Sentinel and the Wyverns' Oviposition. The Defend button shows the Holding icon and the stack gets a Holding badge in the turn queue.
- Good Morale still rolls after a move that ends in basic Defend. It does not roll after Holding or Wait.
- Marksmen and Grand Elves fire their second shot only if they did not move that activation.

## Quick combat AI

The New Horizons AI plays every computer side: Quick Combat, auto-fight, enemy and allied heroes and neutral armies, on the adventure map and in battle. The **Fast / Full** quick-combat selector and the Battle AI choice of earlier versions are gone from the settings, and the launcher offers no AI choices. **Since 0.96.0 Beta 2**, a computer hero who holds all the parts of a combined artifact, or meets a hero with the rest, assembles it and wears it. Pressing **Q** during a battle's intro ends that battle with autocombat.

## Leadership Efficiency

[Leadership](Progression#leadership-and-unrestricted-army-slots) independently
reduces ordinary direct creature-attack damage above each stack's full-efficiency
capacity. Melee, ranged and retaliations include the same modifier, including
magical creature attacks. HP and unrelated stats remain intact. Hero spells,
war machines, independent spell abilities, reflection, healing and damage-over-time
are excluded. Damage previews use the same calculation. The battlefield setting
changes badge visibility only; right-click detail remains available.

This describes **Soft** Leadership (**Restrained** in Stable 0.95.0). New games default to **Hard** (**Capped** in Stable 0.95.0): each stack is limited to Leadership ÷ Leadership Requirement creatures and every creature fights at full strength, so no efficiency loss applies. Since 0.96.0 Beta 1, creatures over that limit wait outside the battle. With Leadership **Off** (**Unlimited** up to 0.96.0 Beta 1), every stack attacks at full strength regardless of its size. The mode is chosen on the NH Options tab; see [Leadership modes](Progression#leadership-modes).

## Range and shooting

Every shooter has a hard numeric **Range** in hexes, from 5 to 14 for most shooters; Priestesses and Archpriestesses have Range 3 and Wisps and Greater Wisps Range 6. Arrow towers still cover the whole battlefield. A target beyond Range cannot be shot.

- Shots deal **full damage within `ceil(Range / 2)` hexes** and **half damage** from there out to Range. Magic Shots follow the same rule.
- Intact castle walls halve shots from outside. The wall penalty never stacks with distance below half damage.
- Effects that remove the distance penalty give full damage out to full Range.
- The creature window and the [creature roster](Creature-Roster) show this as the **Range** row: `8/4` means up to 8 hexes, full strength up to 4; a single number means no distance penalty within Range; `-` means no ranged attack. In battle the row includes hero, perk and spell effects.
- Every creature has a **Melee Attack** and a **Ranged Attack**. A shooter uses Ranged Attack when it shoots and Melee Attack in melee; no shooter loses half its damage in melee.
- A **Magic Shot** (Monks, Zealots, Magi, Arch Magi, Liches, Archliches, Priestesses and Archpriestesses) treats every target's Defense as 12, and only Magic Resistance reduces it.

**Firing marks.** Each hex the active shooter could shoot at is outlined in colour: **green** for a full-strength shot, **yellow** for a reduced one, **grey** where no shot is possible. The marks come from the shot rules themselves, so Range, the distance penalty, walls, an adjacent target, engagement and perks such as Point-Blank Shot all count. Pointing at a hex the shooter can move to shows the marks from there, since it may still shoot after the move. Pointing at another shooter, yours or the enemy's, shows what it can shoot from where it stands. The marks are hidden while a spell, ability, Order or tactics target is chosen.

Two Battle Options control the overlays: **Show firing range** turns the firing marks on or off, and **Show attacks of opportunity** the dashed red outlines described below. Both are on by default and change no rule.

## Attacks of opportunity

Any living unit able to fight in melee, including a shooter using its Melee Attack, threatens the hexes next to it. A unit that **leaves a threatened hex** while travelling takes one automatic melee strike from each threatening enemy. Stepping around the same enemy and a flyer's take-off count as leaving.

- Travel means voluntary moves, Force Arrow pushes, Implosion pulls (your own units included), Confusion's wandering and Berserk.
- Each unit makes **one attack of opportunity per round**. It is separate from its retaliations. Griffins make 2, Cerberi 3, and Royal Griffins, Hydras and Chaos Hydras any number.
- Dendroids root the unit they strike this way and stop its move.
- Effects that make a unit vanish and reappear do not provoke: Teleport, Blink, Forced Recall, Devil movement, the Shadow Apothecary's relocation and automatic returns.
- **These creatures never provoke:** Wisps and Greater Wisps, Devils and Arch Devils, Harpy Hags, Dragon Flies (not Serpent Flies), Wraiths and Ghosts.
- **Skirmisher** (Archery) exempts your shooters. **Veiled Movement** (Shroud of Nighon) exempts moves that pass through an occupied hex, from Overwatch too. **Permanent Shadow** (Shroud of Nighon) exempts every Dungeon creature in the hero's army. With Fortress's **Caudal Autotomy**, a Lizardman stack's first provoking move each battle provokes none. See [faction Skills](Skills-Faction).
- Hexes where leaving draws an attack of opportunity are outlined in **dashed red** for the active unit.
- The combat AI counts every attack of opportunity along its path: it subtracts each blow it would draw, stops an advance before a costly step, and a shooter held in melee steps away when it can reach a hex no enemy can close on again and still fire next turn.

## Speed and Initiative

**Speed** determines battlefield movement. **Initiative** determines activation order. Creatures with a separately defined Initiative use it independently of Speed. Some creatures retain a legacy fallback to their effective Speed; Speed effects can also change their activation order. The [creature roster](Creature-Roster) marks these entries with †. Movement-only bonuses do not change Initiative. Adventure movement belongs to the hero; its progression rules are described under [Hero progression](Progression#adventure-movement).

## Resistances and damage reduction

Three **Resistances** reduce damage by a percentage: **Melee Resistance** against melee attacks, **Ranged Resistance** against ranged attacks and **Magic Resistance** against magical damage. The creature window has a row for each.

- All sources of one Resistance add together, and the total is capped at **50%**.
- **Penetration** then removes percentage points from the capped value, up to 25 points per hit.
- A protection against one element (Water, Fire, Air or Earth) is Magic Resistance against that element's damage alone. When more than one resistance applies to a hit, only the highest counts. An immunity still blocks all of the damage and a weakness still adds damage.
- **No spell is rejected.** Magic Resistance reduces spell damage and weakens hostile effects: a penalty such as Slow or Weakness keeps the share Magic Resistance lets through, and an effect such as Blind or Stone Gaze loses that share of its duration, never below 1 round. Spell previews state their figures before Magic Resistance.
- **Spell Grounding N** means no damage from hero spells of level N or lower; their other effects still apply.

See [creature statistics](Creatures#combat-statistics-and-resistances) for the creatures that carry Resistances.

## Frozen and Shatter

- Each successful Ice Elemental melee attack **or retaliation** has a **20% chance** to Freeze its surviving target. Roll once for the stack's resolved attack, not once per creature. Normal damage happens first; Freeze then applies before the defender could retaliate.
- A Frozen stack cannot move, attack, retaliate, Wait, Defend or use creature abilities. It forfeits its next **normal activation**, then thaws. Extra activations do not thaw it.
- The first subsequent ordinary physical creature attack receives **+25% final damage** and Shatters the ice after dealing damage. The victim cannot retaliate against that hit. War machines and indirect damage do not receive the Shatter bonus.
- Direct magical damage also breaks the ice after dealing damage, with **no Shatter bonus**.
- **Cure can remove Frozen; ordinary Dispel cannot.** Freeing a stack before its normal activation lets it act normally when that activation arrives. Freeing it afterward does not recover a forfeited activation.
- Freeze cannot stack or refresh, and the same target can become Frozen **at most once per combat round**, even if it was freed in between.

The choice is tactical: leave the target Frozen to deny an activation, or Shatter it for extra damage while freeing it to act later.

## Field healing and faction equipment

Values remain provisional balance.

### Healing restores fallen creatures

**Cure**, **Life Drain** and the **First Aid Tent** spend one healing pool on a surviving stack: first on the wounds of its surviving creatures, then on bringing back its fallen creatures. Creatures brought back this way are permanent and stay in the army after the battle. The stack cannot exceed its battle-start count, a fully destroyed stack cannot be healed, and summoned, cloned and phantom creatures never become permanent. The preview and the combat log show the HP healed and the creatures restored. Resurrection and Re-animate keep their own rules.

- **Cure** removes one random eligible physical affliction, such as Poison or Disease, then heals. Every eligible affliction has the same chance; you do not pick one. A stack that only needs an affliction removed is a legal target.
- **Life Drain** heals from the HP the enemy actually lost, at its usual rate.
- **Regeneration** and **Mass Regeneration** mark a share of all the health a stack loses, including the health of creatures that die. At the stack's next activation the marked health heals wounds first and then permanently restores fallen creatures, up to the stack's size at the start of combat. Summoned stacks only heal wounds, and a stack that is wiped out keeps nothing.

### Faction Ammo Carts and First Aid Tents

Each town's Blacksmith sells the faction's own Ammo Cart and First Aid Tent beside the Ballista. A hero can carry one of each. A traded item keeps its faction, and its effects use the **Supply** of the hero who carries it (see [Quartermaster](Skills-Martial#quartermaster)). Tooltips in the hero window and the town show that hero's values.

Both machines stand on the battlefield and have **hit markers** instead of Health: **4, plus 2 for every 20 Supply**. The markers show below the machine.

- Each landed melee strike removes 2 markers. A ranged strike or a direct damaging spell removes 1. Counter-Battery removes 2. Poison, burning and other periodic damage remove none.
- A machine with no markers left is destroyed. Its effect ends at once, and it is lost after the battle, whether the hero wins or not, unless the hero has the Recovery Teams perk.
- Right-click a Cart or Tent in battle for its faction name and effect; a Tent's window also shows its action's current value.

The **Ammo Cart** keeps your shooters supplied with ammunition while it stands and adds its faction's effect. It has no activation. A Cart costs **3,000 Gold**; Academy, Inferno and Stronghold Blacksmiths sell their own Cart for 2,250. Ammo Cart Stores are gone: a Cart uses nothing up from battle to battle.

| Faction | Ammo Cart | Effect while it stands (S = Supply) |
| --- | --- | --- |
| Castle | **Royal Supply Wagon** | Friendly creatures gain 1 + floor(S / 60) Speed and the same amount of Initiative; Initiative that derives from Speed gains it once. |
| Rampart | **Enchanted Quiver** | Wood Elves and Grand Elves gain Force Arrow: their shots ignore 50% of Creature Defense, and after the full volley one roll of 10% + 0.25 percentage points × S pushes the surviving target up to 3 hexes away and stuns it, costing its next creature activation, including one from Morale or Second Wind!. |
| Academy | **Arcane Capacitor** | Each landed Mage or Arch Mage shot lets later magical hits ignore 5 + 0.10 × S percentage points of the target's Magic Resistance, up to 15 points in total. The charges stack and last until combat ends, even after the Capacitor is destroyed. |
| Inferno | **Hellforge** | Gog and Magog shots ignite the primary target's hex. If that stack ends its next activation on the burning hex, it takes Fire damage equal to 15% + 0.15 percentage points × S of the HP the shot removed. |
| Necropolis | **Soul Reliquary** | Each enemy creature killed while it stands adds one soul; copied, phantom and machine stacks give none. The hero gains floor(souls × (1 + S / 60)) Spell Power, up to floor(battle-start Spell Power × (0.50 + S / 120)). The whole bonus is lost when the Reliquary is destroyed. |
| Dungeon | **Umbral Obelisk** | Medusae and Medusa Queens replace their shot with a ranged gaze that uses no ammunition, ignores the distance penalty, still takes the obstacle penalty, and can petrify at range (20% + 0.20 percentage points × S). |
| Stronghold | **Muster Drum** | Each round, friendly creatures gain round + floor(round × S / 100) Creature Attack, replacing the previous round's bonus: round 5 gives +5 at 0 Supply or +8 at 60 Supply. |
| Fortress | **Venom Cauldron** | Lizardman and Lizard Warrior shots Poison a susceptible target for two of its activations, each tick dealing 5% + 0.05 percentage points × S of the HP the shot removed. Equal or stronger Poison replaces the existing schedule; weaker Poison does not. |
| Conflux | **Elemental Prism** | Friendly Air, Earth, Fire and Water Elementals and their upgrades take 25% + 0.50 percentage points × S less (up to 80% less) of the extra damage from their spell vulnerabilities and from the opposing Elemental family's attacks. |

The **First Aid Tent** has **Initiative 5** and one normal activation each round, in which it performs its faction's action. HP it restores heals surviving wounds first, then restores fallen creatures as above. Basic Quartermaster gives you direct control of the Tent; otherwise it chooses its own patient.

| Faction | First Aid Tent | Action (S = Supply) |
| --- | --- | --- |
| Castle | **Hospitaller Pavilion** | Treats one surviving friendly living stack for 60 + 2 × S HP. |
| Rampart | **Grove Sanctuary** | Treats friendly stacks within one hex from a shared pool of 75 + 2.5 × S HP, at most 25 + 0.9 × S HP each; unused shares are redistributed up to that limit. |
| Academy | **Arcane Ward Tent** | Removes the oldest harmful spell effect from one ally and returns 1 Mana, plus 1 per 20 Supply, to its hero, up to maximum Mana. It can act only on an ally with an effect to remove. |
| Inferno | **Pain Altar** | Sacrifices HP from one original friendly living stack to restore another friendly stack for up to 80 + 2.5 × S HP. The donor loses 2 HP per 3 HP actually restored, rounded up, and always keeps at least 1 HP. |
| Necropolis | **Embalmer's Pavilion** | Releases toxic fumes in a radius of one hex, on both sides. Undead stacks are restored for 20 + 0.75 × S HP; living stacks take the same amount as damage, less their own Magic Resistance. Constructs, Elementals and machines are unaffected. |
| Dungeon | **Shadow Apothecary** | Treats one friendly stack for 25 + 0.9 × S HP and may relocate it up to 1 + floor(S / 30) hexes to a free legal hex, not across siege walls. |
| Stronghold | **Shaman's Yurt** | Gives one ally a tonic: its first melee attack on its next turn restores 35% + 0.25 percentage points × S of the HP it removes, up to 65 + 2.25 × S HP. The tonic is used up after that turn. |
| Fortress | **Mire Coven Lodge** | Treats one ally for 30 + S HP, then casts one random Regeneration, Hydra's Vitality or Vampirism that the ally lacks, at Basic mastery with Spell Power equal to Supply. A Hydra stack with [Immortal Flesh](Skills-Faction#handling-of-hazardous-beasts) counts as already having Regeneration. |
| Conflux | **Elemental Sanctuary** | Treats one chosen friendly Elemental stack for 40 + 1.5 × S HP and divides a further 30 + 1.25 × S HP among all other injured friendly Elemental stacks except those of the opposing family (Fire/Plasma oppose Water/Ice; Air/Storm oppose Earth/Magma). |

Under the Umbral Obelisk a Medusa's ranged gaze draws no pale line to its target.

## Battle round limit

A battle in which no stack falls and neither army loses at least 1% more of its health than its lowest point so far ends after **30 such rounds in a row**: the attacker retreats as if it had chosen to. From the 25th such round the combat log counts down the rounds that remain. Two stacks whose Tents heal every blow can no longer fight forever. A battle saved by an earlier build starts counting at its next round.

## Terms used in this wiki

A **Hero Action** is an opportunity to cast a Spell or issue an Order. A **creature activation** is one stack's opportunity to act; gaining one does not give the hero another Spell or Order. An Order-only opportunity cannot be spent on a Spell.

**Total HP** or **aggregate HP** means the entire stack's health rather than one creature. Current HP is what remains alive; maximum HP is the stack's full reference health. Healing survivors does not restore casualties unless the effect explicitly says it can.

**Army Value** is the game's relative army-strength rating, not creature headcount. A **percentage point** is added directly to a percentage: +10 points changes 20% to 30%, rather than to 22%.
