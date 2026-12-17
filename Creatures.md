# Creatures and recruitment

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

The [town creature roster](Creature-Roster) lists combat statistics, recruitment costs, base growth and categories for all 126 ordinary town creatures. This chapter explains selected changes to Cabirs, Wisps, Elementals, Griffins and Genies.

Creatures are grouped into **Core, Elite and Champion** categories. [Speed and Initiative](Combat#speed-and-initiative) have separate jobs. See the [town creature roster](Creature-Roster) for the current combat and recruitment values before battle modifiers.

## Creature information

Creature information displays **Retaliations**, **Physical Protection**, **Magical Protection** and **Magical Resistance** directly below Initiative, in that order. Physical Protection replaces the former Physical Resistance label. These are information readouts; combat effects are unchanged.

| Field | Meaning |
| --- | --- |
| **Retaliations** | Available retaliations / round allowance during battle, or the ordinary allowance outside battle. Unlimited retaliation is labelled **Unlimited**. Normal retaliation restrictions still apply. |
| **Physical Protection** | Baseline physical damage reduction. Range-, position- and attacker-specific effects or penetration can change the result. Physical Defense is a separate rating. |
| **Magical Protection** | A conservative baseline shared by normal magical creature attacks and spells. Additional protection specific to spells, abilities, schools or elements is not included. Golem protection and Water Veil are excluded; Water Veil protects only against spells. This is not a guarantee for every triggered magical ability. |
| **Magical Resistance** | The chance to reject an eligible hostile spell, separate from damage reduction and immunity. |

Physical-only Defense belongs in **Defense Skill**, with help distinguishing physical from magical creature attacks. Galthran's 60 Skeletons receive +6 physical Defense from Bone Formation: base Defense 4 becomes **4 (10)** before unrelated bonuses. That is a Defense-rating increase, not six percentage points of Physical Protection.

Active Orders appear beneath the animated creature portrait with their own Order icons and duration help. Prayer cards use their matching prayer symbols in the **Hero** effects area. Creature ability cards also use symbols for their named effects, including Reach, Pass Through, elemental affinity and Freezing Touch. Spell-linked abilities use their associated spell artwork. Retired Assimilation slot-permission text is omitted under the current unrestricted-slot rules.

### Combat statistics and Resistances (Beta)

**0.94.0 Beta 23** replaces the readouts above with the values the battle uses:

- **Melee Attack and Ranged Attack.** Every creature has both. A shooter uses Ranged Attack when it shoots and Melee Attack in melee; no shooter loses half its damage in melee. The creature window shows Attack as "melee / ranged".
- **Melee, Ranged and Magic Resistance** have one row each. Each reduces damage of its kind by a percentage. All sources of one Resistance add up and the total is capped at 50%; penetration then removes up to 25 points from the capped value. The rows do not include protection that applies only to some attacks or situations, such as Defend or terrain.
- **No spell is rejected.** Magic Resistance reduces spell damage. A hostile penalty such as Slow keeps the share Magic Resistance lets through, and an effect such as Blind loses that share of its duration, never below 1 round.
- **Magic Shot.** Monks, Zealots, Magi, Arch Magi, Liches and Archliches (formerly Power Liches) shoot magic: the shot treats the target's Defense as 12, and only Magic Resistance reduces it. Magogs shoot like ordinary ranged creatures; their fireball area is unchanged.
- **Spell Grounding.** Iron Golems (1), Gold Golems and Wisps (2), Diamond Golems and Greater Wisps (3) take no damage from hero spells of that level or lower. The spell's other effects still apply.
- **Creature Resistances.** Stone Golems have 40 Magic Resistance, other Golems and Wisps 50, Dwarves 25, Battle Dwarves 35, Crystal Dragons 25, and Fire and Energy Elementals, Firebirds and Phoenixes 15. Living Armor has 50 Melee and Ranged Resistance and twice its former Health.
- **Elemental immunities.** Elementals, Firebirds and Phoenixes are immune to damage of their element, not to a whole school. Fireball, Inferno and Armageddon still cannot target the Fire creatures; other hostile Fire spells reach them, weakened by their Magic Resistance. Efreets and Efreet Sultans keep full Fire immunity in Beta 23; from **Beta 24** they belong to the Fire family too.
- **Elemental Resistances (Beta 24).** A protection against an element is Magic Resistance against that element's damage alone, up to the 50% cap. When more than one resistance applies to a hit, only the highest counts. Immunities and weaknesses are unchanged. Cabirs and Cabir Masters have Fire Protection (50% against Fire) and Water Weakness (25% more Water damage). The creature window shows Water, Fire, Air and Earth in an **Elemental Resistances** panel.
- **Armageddon (Beta 24)** deals Fire damage and pierces immunities: a stack immune to it meets the 50% cap instead, so Black, Gold and Red Dragons, Golems, the Fire family and Efreets take half. Armageddon's Blade still protects its bearer's army.
- **Former chances, now certain.** A Faerie Dragon's Mirror Scales turn the first hostile single-target hero spell cast on it in each battle onto its nearest enemy stack.

## Recruitment dialogs

The ordinary recruitment dialog keeps the creature name, portrait, quantity and prices without repeating its category in the title or around the portrait, or showing a destination-slot caption. Right-click creature information still shows **Core**, **Elite** or **Champion**. Ordinary seven-slot admission and recruitment pricing are unchanged.

## Academy: Cabirs and repair

Tower becomes the desert-themed **Academy**. Gremlins become **Cabirs** and **Cabir Masters**, with new creature artwork and projectiles. **Both forms shoot and carry eight shots.** Both take 50% less Fire-element spell damage and 25% more Water-element spell damage; these elemental interactions are separate from the six hero spell schools.

A Cabir Master stack can use **Repair once per battle**, without spending hero Mana. Repair heals and permanently restores eligible casualties for **10 HP per Cabir Master**, targeting one surviving friendly Stone Gargoyle, Obsidian Gargoyle, Iron Golem or Stone Golem stack. A completely destroyed stack cannot be repaired, and casualties made unavailable for restoration remain unavailable.

## Conflux: Wisps

Conflux gains the **Wisp → Greater Wisp** Core line. Both forms use updated creature portraits. Veyra and Orun's creature specialties follow Wisps rather than Psychic/Magic Elementals; these are the existing Pasis and Monere identities with [updated default names and portraits](Heroes#conflux-identities-and-portraits).

Their [recruitment and statistics](Creature-Roster#conflux) appear in the Conflux roster. They can pass through occupied creature hexes and use **long-reach melee attacks without retaliation**. They are not shooters. Both have an intrinsic **95% spell-damage reduction**; this protects against damage rather than making them immune to every spell. Their attack uses the Magic Arrow sound.

**Reach 6** is their maximum melee target distance: the stored Reach bonus allows five intervening hexes. The attack needs a clear straight corridor; intermediate stacks, solid obstacles and intact walls can block it. Pass-through movement does not bypass this requirement. The lance cursor shows the effective maximum Reach, rather than the distance to the hovered target. Reach remains a melee attack; the Wisps' separate no-retaliation ability retains its normal effect.

The Conflux Fort overview fits complete creature animations inside both portrait layouts, preserving wings and other extremities previously cropped by the viewport.

## The four Elemental lines become Elite

Air, Water, Fire and Earth Elementals and their upgrades share the same base weekly growth. All seven hero army slots are now unrestricted, so retired Assimilation tier permissions are unnecessary. Each basic line has the same recruitment price, as does each upgraded line; see the [Conflux tables](Creature-Roster#conflux).

Air emphasizes movement and Initiative; Water favors durability and control; Fire emphasizes offense; Earth favors HP and Defense. Plasma Elementals fly. The other base forms and Ice/Magma Elementals move on the ground.

**Water Elementals and Ice Elementals each occupy one battlefield hex.**

The 0.91.1 graphical update gives both creatures their selected faceless, eyeless
water/ice ribbon designs, including combat and adventure animations, map attack
poses and portraits. Ice projectile artwork and alignment are also updated.
Their creature identities, names, statistics and abilities remain unchanged.

Storm Elementals remain shooters with **16 shots**, ignoring ordinary ranged obstacle penalties while retaining ordinary distance and adjacent-enemy shooting penalties. **Ice Elementals have zero shots and fight in melee.**

Ice Elementals' Freezing Touch and its 20% trigger are explained in [Frozen and Shatter](Combat#frozen-and-shatter), including retaliation, Cure, Dispel and the once-per-round restriction.

## Griffins gain Elite statistics

Griffins and Royal Griffins are now **Elite**, with increased combat statistics. See their [Castle roster entries](Creature-Roster#castle) for attributes, recruitment prices, growth and categories. The [Castle construction progression](Towns#castle-core-barracks-and-elite-griffin-tower) puts the Core Barracks before the Elite Griffin Tower.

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
Mummies add shooting, 12 shots and no melee damage penalty; ordinary blocking,
range and wall penalties remain. Mummies cost 200 Gold, Royal Mummies 230, matching
Wight/Wraith prices. Canonical growth 7 enters the ordinary 50% growth pipeline
once, for effective weekly growth 4. Their base Leadership requirement remains 50.

The ordinary Mummy-to-Royal upgrade uses the price difference. Local Seth plus an
upgraded Tomb enables town upgrading, independently of available recruitment
stock; ordinary Hill Fort upgrades remain available. No extra unit, recruitment
pool, raising conversion or action is created.
