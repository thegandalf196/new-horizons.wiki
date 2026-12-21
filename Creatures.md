# Creatures and recruitment

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

The [town creature roster](Creature-Roster) lists combat statistics, recruitment costs, base growth and categories for all 127 ordinary town creatures. This chapter describes **Stable 0.94.3** and explains selected changes to Cabirs, Wisps, Elementals, Griffins, Genies, Priestesses and Faeries.

Creatures are grouped into **Core, Elite and Champion** categories. [Speed and Initiative](Combat#speed-and-initiative) have separate jobs. See the [town creature roster](Creature-Roster) for the current combat and recruitment values before battle modifiers.

## Creature information

The creature window shows the values the battle uses.

| Field | Meaning |
| --- | --- |
| **Melee Attack** | Used when the creature attacks or retaliates in melee. Each point above the target's Defense adds 5% damage; each point below removes 2.5%. Shown as base (current) when a bonus changes it. |
| **Ranged Attack** | Used when the creature shoots, with the same 5% / 2.5% rule. A creature that cannot shoot has no Ranged Attack row. |
| **Shots** and **Range** | Ordinary ammunition, and below it how far the creature shoots, in hexes. `8/4` means it shoots up to 8 hexes away and at full strength up to 4; beyond 4 its shots deal half damage. A single number means no distance penalty anywhere within Range. `-` means no ranged attack. Walls or an adjacent target can still reduce a shot. In battle the row includes hero, perk and spell effects. |
| **Retaliations** | Available retaliations / round allowance during battle, or the ordinary allowance outside battle. Unlimited retaliation is labelled **Unlimited**. Normal retaliation restrictions still apply. |
| **Melee Resistance** | Reduces damage from melee attacks by this percentage. |
| **Ranged Resistance** | Reduces damage from ranged attacks by this percentage. |
| **Magic Resistance** | Reduces magical damage by this percentage. It also weakens hostile effects that have a number and shortens those that do not; an effect always lasts at least 1 round. No spell is ever rejected outright. |
| **Elemental Resistances** | A panel under the morale and luck boxes showing Water, Fire, Air and Earth. |

Rows a creature does not use, such as Shots or Casts, are left out. Galthran's 60 Skeletons receive +6 Defense from Bone Formation: base Defense 4 becomes **4 (10)** before unrelated bonuses. That is a Defense-rating increase, not six percentage points of Melee Resistance.

Active Orders appear beneath the animated creature portrait with their own Order icons and duration help. Prayer cards use their matching prayer symbols in the **Hero** effects area. Creature ability cards also use symbols for their named effects, including Magic Shot, Spell Grounding, Pass Through, elemental affinity and Freezing Touch. Spell-linked abilities, such as the Unicorn's Blind, the Black Knight's Curse and the Faerie's Faerie Dust, show the spell's small icon inside the card. The Cavalier's and Champion's former Jousting Bonus card is called **Charge**, and the Pikeman's card reads **Charge Immunity**.

### Combat statistics and Resistances

- **Melee Attack and Ranged Attack.** Every creature has both. A shooter uses Ranged Attack when it shoots and Melee Attack in melee; no shooter loses half its damage in melee. Dedicated shooters such as Archers and Gogs strike at Melee Attack 0; Orcs and Cyclopes keep a smaller gap; Beholders, Medusas, Enchanters, Royal Mummies and Titans fight equally well both ways. The [roster](Creature-Roster) lists both values.
- **Range.** Every shooter has a hard numeric Range. Shots deal full damage within `ceil(Range / 2)` hexes and half damage from there out to Range; see [Range and shooting](Combat#range-and-shooting).
- **Melee, Ranged and Magic Resistance** have one row each. Each reduces damage of its kind by a percentage. All sources of one Resistance add up and the total is capped at 50%; penetration then removes up to 25 points from the capped value.
- **No spell is rejected.** Magic Resistance reduces spell damage. A hostile penalty such as Slow keeps the share Magic Resistance lets through, and an effect such as Blind loses that share of its duration, never below 1 round.
- **Magic Shot.** Monks, Zealots, Magi, Arch Magi, Liches, Archliches (formerly Power Liches), Priestesses and Archpriestesses shoot magic: the shot treats the target's Defense as 12, and only Magic Resistance reduces it. Magogs shoot like ordinary ranged creatures; their fireball area is unchanged. [Focus Magic](Spells-Sorcery) gives its recipient a Magic Shot, or a **Superior Magic Shot** with +15% Magic Penetration when it already has one.
- **Spell Grounding.** Iron Golems (1), Gold Golems and Wisps (2), Diamond Golems and Greater Wisps (3) take no damage from hero spells of that level or lower. The spell's other effects still apply.
- **Creature Resistances.** Stone Golems have 40 Magic Resistance, other Golems and Wisps 50, Dwarves 25, Battle Dwarves 35, Crystal Dragons 25, and Fire and Plasma Elementals, Firebirds, Phoenixes, Efreets and Efreet Sultans 15. Living Armor has 50 Melee and Ranged Resistance.
- **Elemental immunities.** Elementals, Firebirds, Phoenixes, Efreets and Efreet Sultans are immune to damage of their element, not to a whole school. A spell of their immune element can be cast on them and deals nothing; other hostile effects of that element, such as Curse and Blind on the Fire creatures, reach them, weakened by their Magic Resistance.
- **Elemental Resistances.** A protection against an element is Magic Resistance against that element's damage alone, up to the 50% cap. When more than one resistance applies to a hit, only the highest counts. Immunities and weaknesses are unchanged. Cabirs and Cabir Masters have Fire Protection (50% against Fire) and Water Weakness (25% more Water damage).
- **Armageddon** deals Fire damage and pierces immunities: a stack immune to it meets the 50% cap instead, so Black, Gold and Red Dragons, Golems, the Fire family and Efreets take half. Armageddon's Blade still protects its bearer's army.
- **Former chances, now certain.** A Faerie Dragon's Mirror Scales turn the first hostile single-target hero spell cast on it in each battle onto its nearest enemy stack.
- **Attacks of opportunity.** Wisps, Devils, Harpy Hags, Dragon Flies, Wraiths and Ghosts never provoke them; Griffins, Cerberi, Royal Griffins and Hydras make more than one per round. See [Attacks of opportunity](Combat#attacks-of-opportunity).
- **Fortress creatures** gain abilities of their own from the Fortress Skill, [Handling of Hazardous Beasts](Skills-Faction#handling-of-hazardous-beasts), shown on their creature cards.

## Recruitment dialogs

The ordinary recruitment dialog keeps the creature name, portrait, quantity and prices without repeating its category in the title or around the portrait, or showing a destination-slot caption. Right-click creature information still shows **Core**, **Elite** or **Champion**. Ordinary seven-slot admission and recruitment pricing are unchanged.

## Academy: Cabirs and repair

**Academy** is the desert-themed faction. Gremlins become **Cabirs** and **Cabir Masters**, with new creature artwork and projectiles. **Both forms shoot and carry eight shots**, at Range 5 and 6. Both have Fire Protection (50% Magic Resistance against Fire damage) and Water Weakness (25% more Water damage); these elemental interactions are separate from the six hero spell schools.

A Cabir Master stack can use **Repair once per battle**, without spending hero Mana. Repair heals and permanently restores eligible casualties for **10 HP per Cabir Master**, targeting one surviving friendly Stone Gargoyle, Obsidian Gargoyle, Iron Golem or Stone Golem stack. A completely destroyed stack cannot be repaired, and casualties made unavailable for restoration remain unavailable.

## Conflux: Wisps

Conflux gains the **Wisp → Greater Wisp** Core line. Both forms use updated creature portraits. Veyra and Orun's creature specialties follow Wisps rather than Psychic/Magic Elementals; these are the existing Pasis and Monere identities with [updated default names and portraits](Heroes#conflux-identities-and-portraits).

Their [recruitment and statistics](Creature-Roster#conflux) appear in the Conflux roster. They can pass through occupied creature hexes. Both are **shooters with Range 6**, carrying 12 and 16 shots, and enemies do not retaliate against their attacks. They have **50 Magic Resistance** and **Spell Grounding** (2 for Wisps, 3 for Greater Wisps): hero spells of that level or lower deal them no damage, though the spells' other effects still apply. They never provoke attacks of opportunity. Their attack uses the Magic Arrow sound.

The earlier long-reach melee attack (Reach 6) is retired.

The Conflux Fort overview fits complete creature animations inside both portrait layouts, preserving wings and other extremities previously cropped by the viewport.

## The four Elemental lines become Elite

Air, Water, Fire and Earth Elementals and their upgrades share the same base weekly growth. All seven hero army slots are now unrestricted, so retired Assimilation tier permissions are unnecessary. Each basic line has the same recruitment price, as does each upgraded line; see the [Conflux tables](Creature-Roster#conflux).

Air emphasizes movement and Initiative; Water favors durability and control; Fire emphasizes offense; Earth favors HP and Defense. Plasma Elementals fly. The other base forms and Ice/Magma Elementals move on the ground.

**Water Elementals and Ice Elementals each occupy one battlefield hex.**

The 0.91.1 graphical update gives both creatures their selected faceless, eyeless
water/ice ribbon designs, including combat and adventure animations, map attack
poses and portraits. Ice projectile artwork and alignment are also updated.
Their creature identities, names, statistics and abilities remain unchanged.

**Air Elementals are shooters with 12 shots** at Range 5. Storm Elementals remain shooters with **16 shots** at Range 6, ignoring ordinary ranged obstacle penalties while retaining ordinary distance and adjacent-enemy shooting penalties. Both strike weakly in melee (Melee Attack 2 and 3). **Ice Elementals have zero shots and fight in melee.**

Conflux's faction Skill, [Elemental Tides](Skills-Faction), strengthens the Elementals of one element each combat round.

Ice Elementals' Freezing Touch and its 20% trigger are explained in [Frozen and Shatter](Combat#frozen-and-shatter), including retaliation, Cure, Dispel and the once-per-round restriction.

## Griffins gain Elite statistics

Griffins and Royal Griffins are now **Elite**, with increased combat statistics. See their [Castle roster entries](Creature-Roster#castle) for attributes, recruitment prices, growth and categories. The [Castle construction progression](Towns#castle-core-barracks-and-elite-griffin-tower) puts the Core Barracks before the Elite Griffin Tower.

## Priestesses and Archpriestesses

Rampart's Pegasi and Silver Pegasi are renamed **Priestess** and **Archpriestess**. They remain flyers and gain a ranged attack: a **Magic Shot at Range 3**, with 12 and 16 shots and a green-yellow energy bolt. Their Melee Attack equals their Ranged Attack (9 and 10), so they also fight well in melee. They raise the sword to shoot, and use the Monk's and the Zealot's shot sounds.

## Faeries

Conflux gains the **Faerie**, a second upgrade of the Sprite. Its **Faerie Dust** gives each attack a 20% chance to Blind the target for one round. The **Faerie Garden** (2,000 Gold and 5 Mercury, after the Sprite dwelling and Mage Guild level 2) recruits Pixies, Sprites and Faeries, and Sprites upgrade to Faeries in town or at the Hill Fort. See the [Conflux tables](Creature-Roster#conflux).

## Genies grant three wishes

Ordinary Genies gain the ability to cast random beneficial spells on allies. Master Genies can **bless allies or curse enemies**, sharing the same **three wishes per battle** between those uses. Choose the target; the particular spell is chosen from the legal pool rather than selected from a spellbook.

The enemy pool contains **Curse, Weakness, Slow, Misfortune, Sorrow and Forgetfulness**, subject to the target's eligibility and existing effects. It does not include arbitrary damage spells or mind control.

Both are Elite; their attributes and recruitment values appear in the [Academy tables](Creature-Roster#academy).

Leadership never prohibits a creature count or tier from an ordinary army slot.
It affects direct-attack efficiency above each stack's capacity; see
[Leadership](Progression#leadership-and-unrestricted-army-slots). Creature-specialty
bonuses and actual categories remain unchanged. Full recruitment statistics and
prices are in the [creature roster](Creature-Roster), separately from building costs.

## Mummies and Royal Mummies

[Seth's Ancient Oaths](Heroes) offers **Royal Mummies only** in an owned
Necropolis with an upgraded Tomb of Souls while he visits or garrisons that town.
Royal Mummies share Wraith stock; recruiting either reduces the same available
count. An unupgraded Tomb grants no special Mummy offer. Existing Mummies remain
valid, and other heroes can own, trade and use both creatures normally.

Both are Core Undead with the ordinary Mummy profile: 30 HP, Attack/Defense 7,
damage 3–5, Speed/Initiative 5 and the normal 25% Curse-on-attack ability. Royal
Mummies add shooting with 12 shots at Range 6 and fight equally well in melee and
at range; ordinary blocking, distance and wall penalties remain. Mummies cost 200 Gold, Royal Mummies 230, matching
Wight/Wraith prices. Canonical growth 7 enters the ordinary 50% growth pipeline
once, for effective weekly growth 4. Their base Leadership requirement remains 50.

The ordinary Mummy-to-Royal upgrade uses the price difference. Local Seth plus an
upgraded Tomb enables town upgrading, independently of available recruitment
stock; ordinary Hill Fort upgrades remain available. No extra unit, recruitment
pool, raising conversion or action is created.
