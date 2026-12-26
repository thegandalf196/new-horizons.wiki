# Heroes and specialties

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

These are the current new-game specialties. These pages describe **Stable 0.94.3**. Each faction's specialties are listed in its own section below; the [creature-specialty table](#creature-specialties) and the tables after it describe heroes whose rules were not revised with their faction, or add detail. Saved games keep the specialties they were started with; see [Save compatibility](Home#save-compatibility).

Jump to [Castle](#castle-specialties) · [Rampart](#rampart-specialties) · [Academy](#academy-specialties) · [Inferno](#inferno-specialties) · [Necropolis](#necropolis-specialties) · [Dungeon](#dungeon-specialties) · [Stronghold](#stronghold-specialties) · [Fortress](#fortress-specialties) · [Conflux](#conflux-specialties). See [releases](https://github.com/thegandalf196/new-horizons/releases) for available packages and download instructions.

Fresh defaults, including campaign and special heroes, have **two Basic Skills, one authored Basic perk and a spellbook**, with no initial perk prompt (Cuthbert is the exception: three Basic Skills and no perk). Valid progressed heroes retain earned choices and captured starting behavior. Fresh initialization never resets them. Starting Estates perks are listed in the roster; resource specialties remain independent.

Find every standard hero's starting Skills and authored Basic perk in the [144-hero roster](Hero-Roster), and compare all 18 classes' base attributes and growth in [Classes](Classes). Selected individual specialties are described below.

## Classes

**Halon is a Battle Mage; Thane is a Wizard.** Class progression and individual specialties are distinct from the [faction Skill](Skills-Faction) shared by the town's heroes.

## Conflux identities and portraits

**Veyra** is the new default display name for Pasis, and **Orun** for Monere.
They remain the same existing heroes, retaining their classes, starting armies,
Skills and creature specialties. Their selected Wisp portraits and biographies
change; this adds no hero slots or new gameplay effects. Custom scenario names,
portraits and biographies keep their ordinary precedence over defaults.

Fiur, Lacus and Kalt also receive their selected new large and small portraits.
Their names, biographies and gameplay remain unchanged.

**Elandris** is the display name of the Conflux hero Gelare, with a new biography, portrait and [specialty](#conflux-specialties).

### Veyra

For years, travelers crossing the borderlands followed a pale light that passed unhindered through fallen towers and sealed gates. That light was Veyra, a Wisp drawn to the stubborn courage of mortal explorers. She joined the Conflux after guiding a lost elemental host home, and now leads her kind along paths no living scout can follow.

### Orun

Orun spent ages beside a shattered elemental gateway, gathering Wisps scattered by its collapse. He taught them to hold formation and strike together rather than drift alone. When the Conflux called, he brought his silent host, determined that these wandering sparks would never again be left without a guardian.

## Castle specialties

Introduced in 0.93.1. Values are listed at hero level 1 and grow with each further level up to the maximum; the specialty help in the hero window shows the hero's current value. Numbers are provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Orrin** | **Volley Command** | When he issues Focus Fire!, every friendly shooter that has not acted this round, including Waiting shooters, immediately fires one reduced-strength shot at the marked target. Each shot uses ammunition and gets Focus Fire!'s bonus; Crossfire and Relentless Barrage apply, and the target's ordinary ranged retaliation still applies. Volley shots cannot trigger Overwatch, Counterfire or another volley, war machines do not join, and the shooters keep their normal turn. | Shot damage 30%, +1% per level; max 50% |
| **Edric** | **Aerial Supremacy** | Griffins and Royal Griffins answer every ranged attack against them, at any range, by flying to the shooter, striking it in melee and returning. Each counter uses one retaliation, so Royal Griffins counter every shot. A counter fails only when no free hex is next to the shooter. | Counter damage +0%, +2% per level; max +40% |
| **Adela** | **Anointed Ranks** | After she casts Bless on one friendly stack, her next Order with a [chosen prayer](Skills-Faction#consecrated-arms) also gives that prayer to the Blessed stack, as a second recipient and with boosted potency. Mass Bless does not mark a stack, and a new Bless moves the mark. Her next Order uses up the mark even when it grants no prayer. If the Blessed stack is also the chosen recipient, it just gets the boosted potency. | Prayer potency +0%, +3% per level; max +60% |
| **Cuthbert** | **Pariah** | His whole army has −2 Morale. The Spell Power part of his Shadow spells is multiplied; fixed spell bases do not grow. Whenever he learns a Light spell, he also learns a random Shadow spell of the same level that he does not know yet; casting it still needs the Shadow rank. | Shadow Spell Power part ×1.05, +5% per level; max ×2 at level 20 |
| **Adelaide** | **Frost Mantle** | Frost Ring centred on a friendly stack cloaks it for 2 rounds: every enemy melee hit against it, retaliations included, returns part of the damage as cold damage, and the attacker loses 20% Initiative for 1 round. Centred on an enemy, the ring only chills it (−20% Initiative for 1 round); an enemy immune to Frost Ring is not chilled. She may centre the ring on a stack even when the ring hits nobody else. | Returned damage 10%, +1% per level; max 40% |
| **Sanya** | **Quick Study** | After any hero, friend or foe, casts a spell in the combat, she may cast that spell once in this combat at its normal Mana cost, even if it is not in her spellbook or schools. She casts it at her own school rank. Twice per combat from level 10. | Copied spells use 50% of her Spell Power, +2.5% per level; max 100% |
| **Loynis** | **Sermon** | Each Light spell he casts as his Hero Action also grants one [chosen Consecrated Arms prayer](Skills-Faction#consecrated-arms) to any friendly stack, with the same Faith as an Order and boosted potency. After the spell's targeting, the spellbook's Prayers bookmark opens; closing it casts the spell without a prayer. Always one prayer, even with Antiphonal Prayer. Automatic casts grant none. | Prayer potency +0%, +3% per level; max +60% |
| **Sylvia** | **Fresh Horses** | On the first day of each week her maximum land and sea Movement increases; her army then has −1 Morale in its next combat. The penalty lasts until that combat ends and does not stack. | Movement +20%, +2% per level; max +60% |
| **Lord Haart** | **Well Connected** | Creatures recruited into his own army, in towns and at external dwellings, cost less Gold and resources, rounded down for each resource. It adds to Estates' Conscription; together they discount at most 25%. War machines are not discounted. | 5%, +0.5% per level; max 15% |
| **Caitlin** | **Alms of the Faithful** | When she takes the Experience at a treasure chest, the faithful donate Gold equal to a share of the Gold option she declined, rounded down. The Gold option is measured after Tax Collector; Experience modifiers such as Historian apply as usual. | 20%, +2% per level; max 60% |

"Boosted potency" multiplies the prayer's potency Faith by the specialty's percentage; duration still uses actual Faith. Valeska, Sorsha, Christian and Rion have the specialties listed [further down](#creature-specialties); Tyris and Ingham have the creature specialties [below](#other-creature-specialties). Specialties with a flat value grow by 3% of their level-1 value per further level, within their caps; the specialty help shows the growth.

**Starts:** fresh **Cuthbert** starts with Basic Consecrated Arms, Basic Light Magic and Basic Shadow Magic, no starting perk, and Holy Armor, which through Pariah also teaches him a random Level 2 Shadow spell. Fresh **Loynis** starts with Sanctuary. The computer opponent uses Volley Command, Frost Mantle, Anointed Ranks, Sermon and Quick Study.

### Lady Hortenilla

**Since 0.96.0 Beta 2**, Lady Hortenilla takes the place of Sir Mullich. She appears wherever he did, and in an older save she replaces him too. She is a special hero, outside the [standard roster](Hero-Roster).

| Hero | Class | Starting Skills | Starting perk | Specialty | Effect |
| --- | --- | --- | --- | --- | --- |
| **Lady Hortenilla** | Knight | Basic [Consecrated Arms](Skills-Faction#consecrated-arms); Basic [Discipline](Skills-Martial#discipline) | Inspirational Leader | **Always in a hurry** | All creatures in her army have +1 Speed, and +1 more at every 8th hero level: +2 from level 8, +3 from level 16 |

### Other creature specialties

Introduced in 0.93.1. Values are at hero level 1; the faction sections below give their growth.

| Hero | Specialty | Effect |
| --- | --- | --- |
| **Tyris** | **Lance Formation** | A completed Cavalier or Champion charge gives the attacker +1 Creature Defense per hex actually charged, up to +5, until its next activation. Separate from the Charge! Order; no extra attack or movement. |
| **Ingham** | **Consecrated Target** | Monk and Zealot shots mark a surviving enemy until the round ends. The next friendly melee strike against it, retaliation included, ignores 25% of its Creature Defense and uses up the mark. |
| **Shiva** | **Storm Wings** | Rocs and Thunderbirds ignore 25% of the target's Creature Defense on their first melee blow after a voluntary flight of at least 4 hexes. |
| **Marius** | **Demonic Solidarity** | When combat damage destroys another stack of this army, surviving Demons and Horned Demons gain Melee and Ranged Resistance equal to 8% plus half the hero's level, up to 20%, until their next activation. Repeated grants refresh rather than stack. |
| **Calh** | **Scorching Impact** | Gog and Magog shots reduce the victim's ordinary attack damage by 20% until it next acts, Waiting included. Splash is unchanged; Cure and Dispel do not remove it. |
| **Nymus** | **Cruel Overseer** | Pit Fiend and Pit Lord melee strikes, ordinary retaliation included, reduce the victim's Defense by 3 until it next acts. Cure and Dispel do not remove it. |
| **Synca** | **Toxic Sting** | Manticore and Scorpicore melee hits that deal damage have a 20% chance to Poison the victim: the poison starts at a quarter of the Health lost and grows over three activations. Native paralysis is unchanged. |
| **Drakon** | **Gnoll Harriers** | Gnolls and Gnoll Marauders deal +20% melee damage against a stack that moved by itself during its latest activation. Ordinary retaliation qualifies. |
| **Rashka** | **Cinder Reprisal** | Efreet and Efreet Sultan retaliations leave a delayed Fire damage tick on the attacker, worth 20% of the creature Health it lost, resolved at its next activation. The strongest pending burn is kept; burns do not add up. |
| **Ignissa** | **Emberbrand** | Fire and Plasma Elemental melee hits, retaliation included, leave a delayed Fire damage tick worth 20% of the creature Health lost, resolved at the victim's next activation. The strongest pending burn is kept. |
| **Moandor** | **Grave Dust** | Lich and Archlich shots halve the healing the victim receives until it completes an action, Waiting included. The death cloud is unchanged. |
| **Orun** | **Prismatic Vanguard** | Wisps and Greater Wisps deal +20% physical attack damage during their first real activation of the combat. Waiting or Defending uses it up. |

Lorelei has [Feathered Feint](#dungeon-specialties), Alkin [Baleful Eye](#fortress-specialties) and Clavius [Grave Profiteer](#necropolis-specialties).

## Rampart specialties

Introduced in 0.94.0 Beta 1. Values are listed at hero level 1 and grow with each further level up to the maximum. Numbers are provisional balance.

New Horizons ranks creatures as **Core**, **Elite** and **Champion**. A *step* is one rank: Core to Elite, or Elite to Champion. Creatures without a town rank count by level: 1–3 Core, 4–6 Elite, 7 and above Champion; war machines have no rank.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Jenova** | **Patroness** | The first time each week she arrives in each of her player's towns, including the arrival that captures it, she collects that share of the town's current daily income, each resource rounded down. Her own Stewardship Gold is not shared. Staying in a town is not a new arrival, and hiring her in a tavern does not collect. A message shows what she collected. | 25%, +2.5% per level; 100% at level 31 |
| **Mephala** | **Use the Ground** | Her side's stacks standing next to a blocking obstacle (including a Force Field), a standing wall section, an indestructible wall hex or a closed gate gain Melee and Ranged Resistance. It is checked at each blow. | +5%, +0.5% per level; max +15% |
| **Kyrre** | **Elusive** | She can move onto tiles next to neutral creature guards without being attacked. Stepping onto a guard's own tile still starts the fight. | Core guards from level 1, Elite from level 10, Champion from level 20 |
| **Coronius** | **Giant-Slayer** | Every attack by stacks his side controls, including retaliation and magical creature attacks, deals more damage for each step the target's rank is above the attacker's. His Holy Wrath counts the target's steps above Core (Core 0, Elite 1, Champion 2). | +10% per step, +0.5% per level; max +20% per step |
| **Uland** | **Living Remedy** | His Cure also gives each friendly stack it reaches Regeneration for 2 rounds. At the start of each of the stack's activations it heals the top creature's wounds; it never restores lost creatures. The amount is a share of the stack's full Health when it was cured. A new Cure replaces it, and Dispel does not remove it. | 2% of full Health per round, +0.25% per level; max 7% |
| **Gem** | **Sorceress of Enroth** | Her first spell each combat costs no Mana when its spell level is at most 1 + her level ÷ 5 (rounded down). A higher-level first spell costs Mana normally and uses up the chance. It combines with Arcane Focus. | Level 1 spells from level 1, level 2 from level 5, up to level 5 spells from level 20 |
| **Alagar** | **Brittle** | Enemy stacks that his Ice Bolt or Frost Ring damages lose their Defend stance. Until their next activation they cannot Defend and take more physical damage. A stack that skips its turn (Frozen, Blind, Paralyzed) stays Brittle until it actually acts. A new hit refreshes the effect rather than adding a second one. | 5%, +0.5% per level; max 15% |
| **Melodia** | **Against the Odds** | When a combat starts and the enemy army's total creature value is higher than hers, each of her stacks gains Luck for that combat. Stacks summoned later do not gain it. | +1 Luck; +2 from level 10, +3 from level 20 |
| **Aeris** | **Perfect Mount** | Priestesses and Archpriestesses (the former Pegasi and Silver Pegasi) gain Magic Resistance. From hero level 5, 10 and 15 they gain Spell Grounding 1, 2 and 3; from hero level 20 they are immune to magical damage. Other effects of spells still apply. | +21%, +1% per level; max +40% |
| **Ryland** | **Treantmoot** | Friendly stacks next to his Dendroids cannot be deliberately targeted by enemy creature attacks (see the [creature-specialty table](#creature-specialties)), and Dendroid Guards and Dendroid Soldiers also gain Melee and Ranged Resistance. | +10%, +0.5% per level; max +20% |
| **Ivor** | **Forest Ambush** | His Elves hide when they Wait and their first delayed shot gains +5 Luck (see the [table below](#selected-bespoke-creature-specialties)). That shot also deals more damage. | +2% per level; max +100% |

Clancy and Ufretin have the creature specialties listed [further down](#creature-specialties); Thorgrim, Elleshar and Malcom were not revised with the faction. Fresh **Aeris** starts with Fleetfoot and fresh **Clancy** with Hunting Pack (both [Sylvan Tactics](Skills-Faction#sylvan-tactics)), so no two Rampart heroes share the same starting Skills and perk. The computer opponent uses all of these specialties.

## Academy specialties

Introduced in 0.94.0 Beta 4, with Astral's Spell Sculptor from Beta 12. Values are listed with how they grow with hero level; the specialty help in the hero window shows the hero's current value. Numbers are provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Neela** | **Hardened** | Each time a creature attack hits one of her stacks, that stack gains +5% Melee and Ranged Resistance against later creature attacks until it next acts, up to a total. | Total 10%, +0.5% per level; max 20% |
| **Rissa** | **Spoils of Alchemy** | After each combat she wins, she gains Mercury for the enemy creatures destroyed, measured by their Gold value, at most 10 Mercury per combat. Summoned creatures and war machines do not count. | 1 Mercury per 2000 − 50 × level Gold destroyed; at least 1000 |
| **Astral** | **Spell Sculptor** | When his single-target damage spell destroys its target, part of the excess damage strikes the nearest other enemy stack, which applies its normal magic defenses. It happens once per cast and the spilled damage never spills again; each cast of a Double Cast spills separately. His own area, chain and global damage spells deal less damage to his creatures. | Both effects 10% at level 1, +2% per further level, capped at 50% |
| **Aine** | **Wellspring of Wealth** | Each morning she gains Gold for the Mana she still holds, so Mana spent in battle is income lost. | Mana × (1.5 + 0.075 × level) Gold; max ×3 at level 20 |
| **Solmyr** | **Storm Lord** | Lightning Bolt and Chain Lightning deal more Spell Power damage. He starts with Lightning Bolt and learns Chain Lightning at level 10. | +3% per level; max +60% |
| **Fafner** | **Serpent's Embrace** | Nagas and Naga Queens bind the enemies they strike (see the [table below](#selected-bespoke-creature-specialties)), and a Naga or Naga Queen stack also deals more damage to a target it holds. | +2% per level; max +40% |
| **Josephine** | **Gold Standard** | She can upgrade Iron Golems into Gold Golems through the ordinary paid upgrade, and that upgrade costs her less, rounded down for each resource. | 10% less, +1% per level; max 30% |
| **Halon** | **Nullifying Shot** | Each successful ranged attack by Magi may dispel every positive temporary magical effect from its target. His extra Double Cast use (Spellweaver) is [retired](Graveyard-of-Discarded-Ideas#halon-academy). | Magi 20%, Arch Magi 40%; grows by 3% of that value per further level |
| **Theodorus** | **Inexhaustible Knowledge** | From the second round of each combat, at the start of every round he regains part of his maximum Mana, at least 1 Mana and never above his maximum. The battle log announces it. | 4% of maximum Mana, +0.2 points per level; max 20% |
| **Cyra** | **Arcane Aim** | Focus Magic's extra ranged damage grows with her level, rounded down to whole points. | +10 points, +0.5 per level; max +20 |
| **Thane** | **Sage of the Ages** | Starts with Historian and gains +2 Spell Power and +2 Knowledge each time he gains a level, in addition to ordinary growth. | +2 / +2 per level |

**Starts:** fresh **Halon** starts with Formula Reserve and fresh **Theodorus** with Mana Siphon (both [Metamagic](Skills-Faction#metamagic) perks), so no two Academy heroes share the same start. Fresh **Solmyr** starts with Lightning Bolt and fresh **Astral** with Magic Arrow. The computer opponent uses all of these specialties.

**Theodorus** has a new biography: *"Theodorus is easily one of the best spellcasters around. Some say it is time for him to retire, but his mind is still as calculating as ever. A veritable walking library, Theodorus has read virtually every magical tome known to scholars, and few can rival his encyclopedic knowledge of the arcane arts."*

## Inferno specialties

Introduced in 0.94.0 Beta 6. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Octavia** | **Cutpurse** | Defeating an enemy hero steals part of that player’s Gold treasury. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Calid** | **Sulfur Sense** | Every resource pile she picks up grants extra Sulfur. | 1 Sulfur, +1 at levels 10, 20, 30 and so on |
| **Xyron** | **Kindling** | Consecutive chosen Fire spells build a cumulative bonus to the next Fire spell’s Spell Power effects. Casting another spell resets the chain. Fixed spell values keep their ordinary values. | +10% per preceding consecutive Fire cast, capped at 2.5% × hero level and +50% overall |
| **Olema** | **Marked for the Kill** | Casts Frailty free at combat start on the strongest legal enemy stacks, using her Spell Power. Strength is total Army Value. | 1 target, +1 at levels 10, 20, 30 and so on |
| **Ash** | **Baptism of Fire** | Friendly stacks throughout her Fireball area take no Fireball damage and gain Creature Attack for two rounds. | +2 Attack, +1 at levels 5, 10, 15 and 20, capped at +6 |
| **Xarfax** | **Burn Away** | Fireball removes the most recent beneficial spell effects from each enemy stack it hits. | 1 effect, 2 from level 10 and 3 from level 20 |
| **Pyre** | **Hellfire Battery** | Part of a Ballista shot becomes Fire magical damage. One shot retains one damage budget, split before the target’s physical and Fire defenses. | 20% Fire share, +1.5 percentage points per further level, capped at 50% |
| **Fiona** | **Pack Pursuit** | Hell Hounds and Cerberi gain Speed. | +5 Speed, +1 at levels 10, 20, 30 and so on |
| **Rashka** | **Cinder Reprisal** | Efreet retaliations leave a delayed burn (see [above](#other-creature-specialties)). | Flat damage coefficient follows the +3% rule |
| **Marius** | **Demonic Solidarity** | Demons and Horned Demons gain Melee and Ranged Resistance after another friendly ordinary creature stack is destroyed. | 8% plus half the hero's level, up to 20% |
| **Calh** | **Scorching Impact** | Gog and Magog primary shots lower the victim's attack damage (see [above](#other-creature-specialties)). | Reduction coefficient follows the +3% rule |
| **Nymus** | **Cruel Overseer** | Pit Fiend and Pit Lord primary melee strikes lower the victim's Defense (see [above](#other-creature-specialties)). | Defense-reduction coefficient follows the +3% rule |
| **Ignatius** | **Mana Leeches** | Imp and Familiar damaging primary melee sequences steal enemy hero Mana. Familiars also restore the amount stolen to their hero’s Normal Mana within capacity. | 1 Mana per qualifying sequence, +1 at levels 10, 20, 30 and so on |

Ayden, Axsis and Zydar were not revised with the faction.

Xarfax starts with Hellfire Arrival in Demonic Gating. His starting Skills stay Demonic Gating and Havoc. Xyron keeps Pyromancer and his Inferno opening spell.

## Necropolis specialties

Introduced in 0.94.0 Beta 7. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Nagash** | **Hoarded Power** | Fixed Mana recovery that would overflow his maximum becomes Buffer. Daily recovery, Mysticism, Soul Drinker and fixed after-victory recovery qualify. Refills to maximum grant no extra Buffer. Magic Spring and Arcane Reservoir keep their own grants within his total cap. A new game grants no Buffer on the opening day; it grows from day 2. | Buffer cap 10% of maximum Mana, +1 percentage point per further level, capped at 50% |
| **Clavius** | **Grave Profiteer** | After each battle he earns Gold equal to a share of the normal recruit Gold cost of the creatures his Necromancy added to his army, rounded down. The Gold goes to his kingdom when the raised creatures join him. | 25%, +1 percentage point per level, up to 50% |
| **Septienna** | **Residual Life** | Spell damage grants Buffer, within a budget for that combat. [Vulnavia](#vulnavia-and-other-hero-changes) takes her place in the default roster; maps and campaigns that name Septienna keep her. | 1 Buffer per max(25, 50 − hero level) HP dealt, capped at 20 per combat |
| **Aislinn** | **Earthbound Drain** | Life Drain deals more damage. Its ordinary healing ratio uses that increased damage, so both grow once. | +5% per hero level, capped at +100% |
| **Thant** | **Eternal Servitude** | A share of surviving temporary creatures restored by his Re-animate becomes permanent after combat if their stack survives. Round down the resulting permanent count. | 20%, +2 percentage points per further level, capped at 60% |
| **Xsi** | **Iron Marrow** | Her army gains Melee and Ranged Resistance, adding to Armorer. | +5%, +0.5 percentage points per further level, capped at +15% |
| **Straker** | **Undying** | Walking Dead and Zombies heal at the start of each round (see the [creature-specialty table](#creature-specialties)). | 100 HP per round, +5 HP per further hero level |
| **Vokial** | **Predator's Thirst** | Vampires and Vampire Lords gain a primary-melee damage bonus equal to a living target’s casualty percentage, measured against its battle-start native creature count, within the level-scaled cap. Restoring those creatures reduces the bonus; wounds alone do not count. | Cap +50%, +2.5 percentage points per further level, capped at +100% |
| **Vidomina** | **Soul Harvest** | Exclusive Wraith-to-Ghost upgrade. Qualifying Ghost kills yield temporary Ghosts for that battle. Growth applies to the attack’s total qualifying casualties, with the final count rounded down. | 1 Ghost per casualty at level 1, +3% of that yield per further level |
| **Seth** | **Ancient Oaths** | While he visits or garrisons an owned Necropolis with an upgraded Tomb of Souls, Royal Mummies share its Wraith recruitment stock, and the upgraded Tomb can also upgrade Mummies to Royal Mummies. Royal Mummies he recruits cost less. | 10% discount, +1 percentage point per further level, capped at 30% |

Isra and Sandro were not revised with the faction. Moandor, Charna, Tamika and Galthran have the effects listed in the other tables, with the +3% rule on their flat coefficients and bracket Defense.

Nagash starts with Basic Necromancy, Basic Sorcery Magic and Soul Drinker, Seth with Historian, Vidomina with Death March and Aislinn with Concentration and Life Drain.

## Dungeon specialties

Introduced in 0.94.0 Beta 8. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Lorelei** | **Feathered Feint** | After a Harpy or Harpy Hag completes an attack-and-return, the next attacks against that victim this round by other friendly stacks receive no ordinary retaliation. | 1 attack, 2 from level 10 and 3 from level 20 |
| **Arlach** | **Siege Sapper** | Ballista shots ignore Creature Defense, adding to Piercing Bolts up to a combined 75%. Catapult structural damage also increases. | Both 25%, +1 percentage point per further level, capped at 50% |
| **Ajit** | **Mutated Brood** | Beholders and Evil Eyes gain Flying and shoot at Range 2 instead of their usual Range. Paralyzing Gaze still suppresses the victim's next ordinary retaliation. | +3 Attack and Defense, +1 per five hero levels, capped at +9 |
| **Damacon** | **Gold Sniffer** | Weekly Water Wheel, Mystical Garden and Windmill payouts grant extra of the resource paid. The extra uses the original payout separately from Estates. Gold rounds down to a multiple of ten. | Gold +25%, +1.25 percentage points per further level, capped at +50%. Other resources +1, plus 1 per ten levels |
| **Gunnar** | **Running Start** | At combat entry, every full quarter of his daily land Movement still remaining grants his army +1 Speed and an Initiative bonus for round 1. The snapshot precedes combat-start effects. | Initiative +5% per step, +0.5 percentage points per further level, capped at +15% per step |
| **Synca** | **Toxic Sting** | Manticore and Scorpicore primary physical melee hits can apply physical Poison after positive body Health loss. Ordinary retaliation qualifies and native paralysis keeps its ordinary effect. | Chance 20%, +1 percentage point per further level, capped at 40% |
| **Alamar** | **Plague Warden** | His Plague excludes his own stacks when spreading and deals more damage. | +3% per hero level, capped at +60% |
| **Jeddite** | **Chain of Souls** | Soul Chain links extra secondary victims and deals stronger echo damage. | +1 victim per five levels. Echo +3% per hero level, capped at +60% |
| **Geon** | **Mindtap** | When an enemy hero casts a spell Geon knows, he recovers a share of its Mana cost within his normal capacity. | 25%, +2.5 percentage points per further level, capped at 75% |
| **Deemer** | **Stonefall** | Land Mine and Meteor Shower deal more Spell Power damage. He starts with Land Mine and learns Meteor Shower at level 10. | +3% per hero level, capped at +60% |
| **Sephinroth** | **Crystallized Mana** | After a completed combat, win or lose, she gains Crystal from net Mana actually spent, including Double Cast and refunds. | 1 Crystal per 20 Mana, threshold −0.5 per further level to a minimum of 10, capped at 5 Crystal per combat |
| **Darkstorn** | **Iron and Shadow** | An enemy stack he targets with a Shadow spell takes extra physical damage from his creatures until the round ends. | 10%, +1 percentage point per further level, capped at 30% |

Dace and Shakti have the effects in the [creature-specialty table](#creature-specialties), with the +3% rule. Jaegar and Malekith have their own scaling. Campaign Mutare and Mutare Drake were not revised.

Alamar starts with Plague, Jeddite with Soul Chain and Deemer with Land Mine. Jaegar starts with Mysticism, Darkstorn with Intelligence and Lorelei with Scouting.

## Stronghold specialties

Introduced in 0.94.0 Beta 9. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Yog** | **Staffbreaker** | Successful enemy hero combat spells grant stacks. His next Order consumes them, adding Command Efficiency to its attribute-derived effects. Double Cast qualifies. Stacks last between rounds and clear after combat. | Up to 3 stacks, each worth 10 + hero level percentage points |
| **Jabarkas** | **Fury of the Horde** | Orcs and Chieftains become melee fighters with Orc Rage and flat Attack, Defense and damage bonuses. | Starts at +2 Attack, +2 Defense and +1 damage. Each flat coefficient follows the +3% rule |
| **Shiva** | **Storm Wings** | After at least four hexes of voluntary flight, a Roc or Thunderbird ignores part of the target’s Creature Defense. | 25%, +1 percentage point per further level, capped at 50% |
| **Krellion** | **Prizefighter’s Roar** | Each accepted Ogre or Ogre Magus primary strike, including ordinary retaliation, casts Bloodlust on a random legal friendly stack. | Advanced Bloodlust, Expert from level 10 |
| **Crag Hack** | **Battle Hungry** | Starts combat with earned Bloodrage charges within its ordinary cap. They count only as charges, with other destroyed-stack effects triggered by actual combat events. | 1 charge, 2 from level 10 and 3 from level 20 |
| **Vey** | **Archshaman** | Ogre Magi cast Berserk and Misfortune at Advanced with shared charges. | 3 charges, +1 per ten hero levels |
| **Dessa** | **Vendetta** | An enemy stack that kills creatures in her army takes extra damage from her whole army for the rest of the combat. | 10%, +1 percentage point per further level, capped at 30% |
| **Terek** | **Mens Sana in Corpore Sano** | He gains Spell Power from his Attack and Knowledge from his Defense. Introduced in 0.94.0 Beta 21. | +1 Spell Power per 3 Attack and +1 Knowledge per 3 Defense |
| **Zubin** | **Fireball** | His Fireball’s Spell Power damage grows separately from Pyromancer. | +15%, +1.5 percentage points per further level, capped at +45% |
| **Gundula** | **Victor’s Momentum** | A won combat gives her army a damage bonus for its next combat. A new win refreshes it. Defeat or retreat clears the pending benefit. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Oris** | **Spirit Teacher** | Increases Mentor’s experience award to other heroes under the ordinary eligibility and weekly limits. | +25%, +2.5 percentage points per further level, capped at +75% |
| **Saurug** | **Spoils of Rage** | After victory he gains 1 Gem per enemy deployment stack his army destroyed. Summoned and fleeing stacks are excluded. | At most 2 Gems per combat, +1 per five hero levels |

Gird has Primal Formula. Gurnisson, Gretchin and Tyraxor have the effects in the [creature-specialty table](#creature-specialties), with the +3% rule. Campaign Kilgor and Boragus were not revised.

Jabarkas starts with Bloodrage, Offense and Spearhead. Dessa starts with Bloodrage, Offense and Pursuit. Vey takes Rally, Terek takes Tactics and Confusion, and Zubin takes Pyromancer. Dessa’s biography uses her authored female identity.

Yog’s Staffbreaker uses the owner-supplied axe-and-staff icon.

## Fortress specialties

Introduced in 0.94.0 Beta 10. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Bron** | **Petrifying Blood** | Once per round per Basilisk stack, the first enemy physical melee hit that deals damage triggers a petrification attempt on the attacker. | Native chance +1 percentage point per hero level, capped at +20 |
| **Drakon** | **Gnoll Harriers** | Gnolls and Gnoll Marauders deal extra melee damage to a target that moved voluntarily this round. | 20%, with the +3% rule |
| **Wystan** | **Marsh Sharpshooter** | Lizardmen and Lizard Warriors ignore the long-range penalty and deal extra ranged damage. | +10%, with the +3% rule |
| **Tazar** | **Holdout** | His Holding stacks (stacks that Defend without moving) gain Melee and Ranged Resistance. | +5%, +1% per 4 hero levels, up to +10% |
| **Alkin** | **Baleful Eye** | Improves his Gorgon family’s native Death Stare chance. | +5 percentage points, +0.5 per further level, capped at +15 |
| **Korbac** | **Evasive Flight** | The ordinary retaliation to a Serpent Fly or Dragon Fly strike deals less damage for each hex the attacker voluntarily flew immediately before the strike, up to 30%. Only the strongest weakening of a retaliation applies. Pre-emptive and collateral damage are unchanged. | 3% per hex, with the +3% rule |
| **Gerwulf** | **Trapping Shot** | Damaging Ballista hits apply physical Cripple for three rounds. Reapplication refreshes one strongest effect. | −3 Speed, −4 from level 10 and −5 from level 20 |
| **Broghild** | **Wyvern’s Prey** | Wyverns gain native Poison and Wyvern Monarchs have doubled potency. | Initial potency and per-activation increase follow the +3% rule |
| **Mirlanda** | **Withering Hex** | Frailty removes more Creature Defense and also reaches adjacent enemy stacks at half strength. | Strip +3% per hero level, capped at +60% |
| **Voy** | **Wind Witch** | Her creatures gain combat Speed and her sea Movement increases by 20%. War machines keep their ordinary Speed. | +1 Speed, +2 from level 15 |
| **Verdish** | **Mending** | After victory, restores a share of each eligible living stack’s losses, rounded down per stack, using the surviving army or held original slot. Undead, summons and war machines are excluded. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Merist** | **Hydra Keeper** | At the start of each round, Hydra and Chaos Hydra stacks recover HP based on their battle-start total HP. This can restore creatures up to the battle-start count. Her Hydras have [Immortal Flesh](Skills-Faction#handling-of-hazardous-beasts) one rank early, at Advanced Handling of Hazardous Beasts, so every heal then goes to restoring fallen Hydras. | 5%, +0.25 percentage points per further level, capped at 10% |
| **Tiva** | **Diligent Student** | Gains extra permanent Knowledge on each level-up. | +2 Knowledge per level-up, +3 from level 10 |

Rosic, Styg and Andra were not revised with the faction, nor were campaign heroes. Since 0.94.2 the Fortress Skill is [Handling of Hazardous Beasts](Skills-Faction#handling-of-hazardous-beasts): Holdout no longer strengthens Bulwark of the Mire, and Merist's Hydras gain Immortal Flesh early.

Rosic starts with Mysticism, Bron with Healthy Specimens and Broghild with Natural Venom. Voy starts with Heavenly Gale, and Merist with Regeneration.

## Conflux specialties

Introduced in 0.94.0 Beta 11. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Veyra** | **Prismatic Screen** | Friendly ordinary creature stacks adjacent to same-army Wisps or Greater Wisps gain Magic Resistance. Screens do not stack. | 15%, with the +3% rule |
| **Thunar** | **Stonecaller** | Earth and Magma Elementals become shooters with 12 shots; their Ranged Attack equals their Melee Attack. Their ranged damage grows. | Ranged damage +1% per hero level, capped at +30% |
| **Ignissa** | **Emberbrand** | Fire and Plasma Elementals apply Emberbrand on primary melee hits, including retaliation. | 20% burn coefficient, with the +3% rule |
| **Lacus** | **Undertow** | Water and Ice Elementals gain Creature Defense each time an ordinary strike hits them, uncapped for that combat. | +1 per hit, +2 from level 15 |
| **Orun** | **Prismatic Vanguard** | Wisps and Greater Wisps deal extra physical damage during their first real activation. Waiting or Defending uses up the bonus. | 20%, with the +3% rule |
| **Erdamon** | **Earthshaper** | Earth and Magma Elementals gain maximum HP and Creature Defense, including legally summoned stacks. HP adds to Greater Essence. | Starts at +20% HP and +2 Defense. Both follow the +3% rule |
| **Fiur** | **Living Inferno** | Voluntary movement by Fire and Plasma Elementals leaves their ordinary Fire trails. | Trail damage follows the +3% rule |
| **Kalt** | **Rising Tide** | Each native Water or Ice Elemental stack gains temporary creatures at round start. Borrowed forms pause growth without backpay. | 1 per round, +1 per ten hero levels |
| **Luna** | **Wall of Flame** | Fire Wall lasts one more round and deals more Spell Power damage. | Damage +3% per hero level, capped at +60% |
| **Brissa** | **Battle-Tested** | Victories grant permanent Spell Power recorded on her hero. Defeat, retreat and surrender grant none. | +1 per victory, total capped at 2 × hero level |
| **Ciele** | **Avlee’s Gift** | Pixies and Sprites gain Melee, Ranged and Magic Resistance, extra retaliations, +1 Speed and extra physical damage. | Resistance 10%, +0.5% per hero level, at most 20%. Extra retaliations 1, 2 from level 10 and 3 from level 20. Damage 15%, with the +3% rule |
| **Labetha** | **Earthsinger** | Earthquake and Quicksand gain stronger Spell Power effects. Her own Quicksand holds trapped stacks longer while they can still attack adjacent enemies, shoot or cast. Quicksand holds a stack when it enters the Quicksand, not again while it stays there. | Potency +3% per hero level, capped at +60%. Extra hold 1 round, 2 from level 10 and 3 from level 20 |
| **Inteus** | **Child of Flame** | Firebirds gain one native 20% Rebirth. Phoenixes retain their native Rebirth with a larger share. | Phoenix bonus +1 percentage point per hero level, capped at +20 |
| **Aenain** | **Storm Herald** | Ranged hits by Air or Storm Elementals chain to the nearest enemy not yet hit, keeping the shot’s full damage roll. Jumps spend no extra ammunition and trigger no retaliation. Air Elementals are shooters with 12 shots for every hero. | 1 jump, 2 from level 10 and 3 from level 20 |
| **Elandris** | **Connoisseur of Ancient Tomes** | He buys spell scrolls at the House of Wisdom at a discount. It does not add to Hoarder: the cheaper price applies. | 30%, +2 percentage points per hero level, up to 90% |
| **Grindan** | **Gold Nose** | Gold piles yield extra Gold based on the original pile, separately from other reward multipliers. | 50%, +2.5 percentage points per further level, capped at 100% |

The displayed names remain Veyra for Pasis and Orun for Monere; Elandris is the former Gelare. Plasma Elementals retain the renamed Energy Elemental identity.

Conflux heroes share [Elemental Tides](Skills-Faction#elemental-tides). Kalt starts with Riptide, Fiur with Pursuit, Inteus with Ember Wake, Ciele with Cryomancer, Brissa with Stormcaller, Elandris with Scholar and Grindan with Supervisor. Brissa starts with Elemental Tides and Havoc Magic, Elandris with Elemental Tides and Learning. Starting spells are Lightning Bolt for Brissa, Ice Bolt for Ciele, Earthquake for Labetha, Fireball for Inteus and Regeneration for Aenain.

## Vulnavia and other hero changes

Introduced in 0.94.0 Beta 12. Values remain provisional balance.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Vulnavia** | **Embalmer** | New Necromancer who replaces Septienna in the Necropolis roster of new games; maps and campaigns that name Septienna keep her. While she carries an [Embalmer's Pavilion](Combat#field-healing-and-faction-equipment), its treatment is stronger. Other Tents do not benefit. | 10% at level 1, +2% per further level, capped at 50% |
| **Nagash** | **Hoarded Power** | A new game grants no Buffer on the opening day: a fresh Nagash shows 25/25 Mana on day 1, and the Buffer grows from day 2 up to its cap. The hero window explains the nightly recovery and shows the current cap. | As in the [Necropolis table](#necropolis-specialties) |

Astral's [Spell Sculptor](#academy-specialties) is listed with Academy. Vulnavia starts with Basic Necromancy, Basic [Quartermaster](Skills-Martial#quartermaster), the Swift Orderlies perk and Plague. Gem also starts with Basic Quartermaster and Swift Orderlies; Rion and Verdish start with Basic Quartermaster and Reinforced Pavilion.

Every fresh default hero lists the Faction Skill first among the starting Skills; Nagash, for example, shows Necromancy before Sorcery. Vokial, Ignatius, Pyre, Fafner, Lorelei, Arlach, Synca, Bron and Oris show the icon made for their current specialty in the hero window.

## Creature specialties

These ordinary creature-specialist entries are distinct from the bespoke specialties below. Heroes whose creature specialty is described in a faction section above are not repeated here. All seven ordinary army slots accept any legal creature type and count. Retired specialist placement exceptions are unnecessary; creature tiers and other specialty effects remain unchanged. Selected artwork remains provisional.

| Hero | Specialty | Effect |
| --- | --- | --- |
| **Valeska** | **Relentless Barrage** | Archers and Marksmen repeat their normal ranged attack sequence at 50% damage if that sequence kills at least one enemy creature. The repeat uses the same legal target and normal ammunition, never retargets, and cannot trigger another repeat. |
| **Dace** | **Unbroken Challenge** | Minotaurs and Minotaur Kings deal +25% final damage with ordinary physical melee retaliation. This grants no additional retaliation and does not strengthen pre-emptive or collateral attacks. |
| **Clancy** | **Unicorn Sanctuary** | Unicorns and War Unicorns add 10 percentage points of Magic Resistance to their Aura of Resistance, on top of its native 15%. A stack takes only its strongest aura; each Resistance is capped at 50%. |
| **Shakti** | **Massed Spears** | Troglodytes and Infernal Troglodytes deal +20% final primary melee damage when their current creature count exceeds the victim's. No bonus is granted at equal counts. |
| **Ryland** | **Treantmoot** | Friendly stacks other than Dendroid Guards and Dendroid Soldiers cannot be deliberately targeted by enemy creature attacks while adjacent to a same-army Dendroid. Multiple sources do not stack; mind control does not transfer this aura's army affiliation. Ordinary retaliation and collateral still apply; this does not protect against hero spells. |
| **Charna** | **Chilling Presence** | Stacks adjacent to opposing-army Wights or Wraiths deal 10% less melee attack damage and suffer -1 Morale and -1 Luck. Multiple sources do not stack; mind control does not transfer this aura's army affiliation. |
| **Galthran** | **Bone Formation** | Skeletons and Skeleton Warriors gain +1 physical Defense per complete 10 creatures up to 100, +1 per complete additional 20 up to 300, then +1 per complete additional 50. This uses their current stack count. The physical bonus appears in the [creature information](Creatures#creature-information) Defense readout. |
| **Piquedram** | **Stone Sentinel** | Gargoyles and Obsidian Gargoyles gain Ranged Resistance equal to 5% plus half the hero's level, up to 15%, while Holding (Defending without moving), until their next activation. This passive Resistance follows their original army. |
| **Broghild** | **Wyvern's Prey** | Wyverns gain native Wyvern Monarch Poison (its growth is in the [Fortress table](#fortress-specialties)). Monarchs use twice the ordinary poison potency: initial 20%, +20 percentage points per activation, capped at 60%, with the normal duration, 30% chance and minimum 1 HP. Monarch poison is shown in red. |
| **Gretchin** | **Goblin Frenzy** | Each Goblin and Hobgoblin stack deals +50% final damage with its first ordinary attack or retaliation strike in combat. This bonus is consumed once and does not rearm after resurrection. |
| **Tyraxor** | **Rider's Exploit** | Wolf Riders and Wolf Raiders deal +20% final primary ordinary melee damage against targets with no remaining ordinary retaliation allowance. Attack-side retaliation blocking and temporary inability alone do not qualify; no extra strike or retaliation is granted. |
| **Christian** | **Heavy Bolts** | His Ballista gains +100% damage to its ordinary physical shot component, doubling it. Ordinary 10-hex distance and wall penalties remain; no range extension or extra proc is granted. The attack cue uses two arrows. |
| **Torosar** | **Fiery Shot** | Each accepted ordinary primary Ballista shot automatically casts Fireball at the saved impact hex using actual hero Spell Power and Havoc mastery. It requires no Mana, knowledge, book or additional Hero Action. |
| **Gurnisson** | **Heavy Battery** | Ballista and Catapult Siege-derived damage terms increase by 25%. Fixed base damage, accuracy, shot count and action budgets are unchanged. |
| **Sorsha** | **Sword and Shield** | After completing an offensive melee attack sequence, Swordsmen and Crusaders gain Melee and Ranged Resistance equal to 10% plus half the hero's level, up to 25%, until their next Creature Activation. The Resistance begins after all strikes and retaliations. |
| **Straker** | **Undying** | At the beginning of each combat round, surviving Zombie and Plague Zombie stacks restore up to 100 aggregate HP, healing survivors before restoring casualties. They cannot exceed their battle-start creature count; destroyed stacks do not regenerate. Positive restoration uses the existing Hydra regeneration visual. |
| **Ufretin** | **Grudgestone** | Dwarves and Battle Dwarves return the hostile spell damage their Magic Resistance keeps out to the nearest enemy stack as magical damage, which that stack's Magic Resistance reduces. A returned hit is never returned again. |

### Selected bespoke creature specialties

| Hero | Specialty | Effect |
| --- | --- | --- |
| **Ivor** | **Forest Ambush** | Wood Elves and Grand Elves that Wait before receiving an attack that round become concealed until their delayed activation. Deliberate hostile attacks and single-target spells cannot select them; area effects remain possible. Incoming attacks and outgoing physical creature attacks reveal them. Their first qualifying primary ranged strike gains +5 Luck within ordinary limits and the [damage bonus above](#rampart-specialties). |
| **Fafner** | **Serpent’s Embrace** | Damaging primary Naga and Naga Queen melee attacks, including retaliation, bind the victim against voluntary movement and Teleport until that source’s next activation or death. Different sources’ holds are independent. Cure and Dispel do not remove the physical restraint. A Naga stack deals [more damage](#academy-specialties) to a target it holds. |
| **Ignatius** | **Mana Leeches** | Direct physical melee attacks by Imps and Familiars steal enemy hero Mana (**1 Mana** at level 1; see the [Inferno table](#inferno-specialties)), draining Mana Buffer first. A multi-strike attack triggers this once; ordinary retaliation counts. Familiars also restore the Mana actually stolen to their hero’s Normal Mana, up to capacity. An empty enemy pool yields nothing. Pre-emptive strikes, collateral damage and spell damage do not count. Familiar spell channeling is unchanged. |
| **Tamika** | **Dread Cavalry** | Once per creature activation, Black and Dread Knights that destroy an enemy during their own melee attack may attack a different enemy at **50% damage**, using remaining movement. Normal attacks, Luck, Death Blow and enemy retaliation apply. It grants no new activation, movement refill, Hero Action or Mana, and may be declined. |
| **Vidomina** | **Ghost upgrade / Soul Harvest** | Exclusive Wraith-to-Ghost upgrade. Each actual Ghost stack gains **one temporary Ghost per enemy creature it kills**, including casualties in a surviving enemy stack. Growth lasts only for the combat; the yield grows with her level (see the [Necropolis table](#necropolis-specialties)). The selected white-Wraith visual direction preserves poses and ground shadow; artwork remains provisional. |
| **Ajit** | **Mutated Brood: Paralyzing Gaze** | Part of [Mutated Brood](#dungeon-specialties). Damaging primary Beholder and Evil Eye ranged attacks suppress the victim’s next otherwise eligible ordinary retaliation. Repeated hits leave one pending cancellation. Defiant can ignore this physical effect; Cure and Dispel do not remove it. |
| **Bron** | **Petrifying Blood** | The first qualifying enemy physical melee damage against each Basilisk or Greater Basilisk stack each round attempts the native Basilisk petrification effect on its attacker. It uses the native resistance and eligibility rules rather than guaranteeing petrification; the chance rises above the native chance by 1 percentage point per hero level, up to +20. |
| **Fiur** | **Living Inferno** | Fire and Plasma Elementals leave burning hexes along voluntary movement, including flight. Damage is **1 Fire damage per creature present when movement begins**; the trail lasts **one round including that round**. Fire Wall immunities and reductions apply, allies can be burned, and existing Fire Wall hexes do not stack. Teleportation, forced movement, deployment and return-after-attack movement leave no trail. |

**Intrinsic Soul Harvest counts enemy creatures killed by every actual Ghost.** Vidomina’s exclusive upgrade depends on her captured profile. Ordinary starting classes, Skills and spellbooks are separate from these effects.

## Focus Magic starts, Zubin and Seth

Default Haste starting spells become **Focus Magic**, including Fafner and Cyra. Haste is excluded from current hero spell access; explicit map-authored spellbooks remain authored inventories. **Cyra** specializes in Focus Magic with [Arcane Aim](#academy-specialties); Brissa and Terek, who once shared that specialty, now have [Battle-Tested](#conflux-specialties) and [Mens Sana in Corpore Sano](#stronghold-specialties). **Zubin** specializes in Havoc Fireball and starts with Fireball, Basic Havoc Magic and Basic Bloodrage, with **Pyromancer**.

**Seth** replaces Nimbus's default identity and personal specialty with **Ancient Oaths**. While locally visiting or garrisoned in an owned Necropolis with an upgraded Tomb of Souls, he offers Royal Mummies alongside Wraiths using their existing shared stock and ordinary growth. An unupgraded Tomb grants no special Mummy offer. Existing Mummies, ordinary Wight/Wraith recruitment and existing upgrade paths remain unchanged. He starts with Basic Necromancy and Basic Learning, with **Historian** as his starting Basic perk; ordinary Learning XP applies without the former personal XP specialty. Royal Mummies he recruits cost less (see the [Necropolis table](#necropolis-specialties)). Map-authored names, portraits and biographies remain intact. **Thane’s Sage of the Ages** remains distinct from [Wisdom’s Sage](Skills-Magic#wisdom), and applies normally to Prodigy level-ups. The one-perk starting profiles appear in the [hero roster](Hero-Roster); their [resource specialties](Skills-Adventure#estates) remain.

## Documented specialty examples

Individual specialties are separate from the faction Skill shared by a town's heroes. These examples show how heroes now develop distinct strengths. A specialty that improves a Skill or perk does not automatically grant it unless explicitly stated.

| Hero | Specialty | Current effect |
| --- | --- | --- |
| **Iona** | **Wheel of Fortune** | Her Genies and Master Genies can Bestow Luck (+3 friendly Luck); Master Genies can also use Turn of Fate (−3 enemy Luck). These choices share the stack's three Wishes charges. |
| **Thane** | **Sage of the Ages** | Starts with Historian and gains an additional +2 Spell Power and +2 Knowledge on each hero level gained; see [Academy specialties](#academy-specialties). |
| **Daremyth** | **Fortune's Child** | +1 Luck for every five hero levels: +1 at level 5, +2 at level 10, and so on, subject to ordinary Luck limits. |
| **Serena** | **Arcane Preparation** | With Intelligence active, begins combat with temporary Mana Buffer equal to **25% + 5% per level**, capped at 100%, of Intelligence's extra maximum Mana. Round down, with a minimum of one when positive. Unused Buffer expires after combat; it does not raise Normal Mana capacity. |
| **Rion** | **Field Physician** | Improves **Cure healing, including its fixed healing, and First Aid Tent creature healing by 5% per level**, capped at +100%. Does not add repair, resurrection or extra affliction removal. With default equipment, starts with a First Aid Tent. |
| **Malekith** | **Warlock's Formula** | Improves **Spellcraft's Spell Power bonus to direct magical damage by 5% per level**, capped at +100% of that bonus. It does not double the whole spell or improve fixed damage, healing or duration. |

Percentage increases to a Skill's contribution are not the same as percentage increases to the final result. If Learning normally adds 10 XP, a +50% specialty improvement makes that contribution 15 XP; it does not increase the whole experience award by 50%.

Maps can specify different starting armies, Skills and equipment.
