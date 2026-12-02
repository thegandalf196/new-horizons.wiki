# Heroes and specialties

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

These are the current new-game specialties. The 32-entry revision introduced in 0.89 includes 25 mechanical changes, six reaffirmed effects and Erdamon's rename; the table below also retains Wystan and Dace. Stable **0.92.8 uses save format 1164**. Supported existing saves retain their captured behavior; new starting defaults apply only to fresh heroes. Earlier formats need their matching release and are rejected without conversion or modification. Historical descriptions below are reference notes.

These pages describe **Stable 0.92.8**, which keeps the 0.92.3 specialties. On the [Beta track](Home#stable-and-beta), 0.93.1 revises the [Castle specialties](#0931-beta-castle-specialties), 0.94.0 Beta 1 the [Rampart specialties](#0940-beta-1-rampart-specialties) and 0.94.0 Beta 4 the [Academy specialties](#0940-beta-4-academy-specialties). See [releases](https://github.com/thegandalf196/new-horizons/releases) for available packages, download instructions and validation limits.

Fresh defaults, including campaign and special heroes, have **two Basic Skills, one authored Basic perk and a spellbook**, with no initial perk prompt. Valid progressed heroes retain earned choices and captured starting behavior. Fresh initialization never resets them. Starting Estates perks are listed in the roster; resource specialties remain independent.

Find every standard hero's starting Skills and authored Basic perk in the [144-hero roster](Hero-Roster), and compare all 18 classes' base attributes and growth in [Classes](Classes). Selected individual specialties are described below.

## Classes

**Halon is a Battle Mage; Thane is a Wizard.** Academy uses the original Tower faction slot. Class progression and individual specialties are distinct from the [faction Skill](Skills-Faction) shared by the town's heroes.

## Conflux identities and portraits

**Veyra** is the new default display name for Pasis, and **Orun** for Monere.
They remain the same existing heroes, retaining their classes, starting armies,
Skills and creature specialties. Their selected Wisp portraits and biographies
change; this adds no hero slots or new gameplay effects. Custom scenario names,
portraits and biographies keep their ordinary precedence over defaults.

Fiur, Lacus and Kalt also receive their selected new large and small portraits.
Their names, biographies and gameplay remain unchanged.

### Veyra

For years, travelers crossing the borderlands followed a pale light that passed unhindered through fallen towers and sealed gates. That light was Veyra, a Wisp drawn to the stubborn courage of mortal explorers. She joined the Conflux after guiding a lost elemental host home, and now leads her kind along paths no living scout can follow.

### Orun

Orun spent ages beside a shattered elemental gateway, gathering Wisps scattered by its collapse. He taught them to hold formation and strike together rather than drift alone. When the Conflux called, he brought his silent host, determined that these wandering sparks would never again be left without a guardian.

## 0.93.1 Beta: Castle specialties

**Beta only.** From 0.93.1 these Castle specialties replace or extend the Stable ones. They apply to new games: heroes in games saved in 0.92.x or 0.93.0 keep their old specialties. Values are listed at hero level 1 and grow with each further level up to the maximum; the specialty help in the hero window shows the hero's current value. Numbers are provisional balance.

| Hero | Specialty | 0.93.1 Beta effect | Value by level |
| --- | --- | --- | --- |
| **Orrin** | **Volley Command** | When he issues Focus Fire!, every friendly shooter that has not acted this round, including Waiting shooters, immediately fires one reduced-strength shot at the marked target. Each shot uses ammunition and gets Focus Fire!'s bonus; Crossfire and Relentless Barrage apply, and the target's ordinary ranged retaliation still applies. Volley shots cannot trigger Overwatch, Counterfire or another volley, war machines do not join, and the shooters keep their normal turn. Replaces his Archery specialty. | Shot damage 30%, +1% per level; max 50% |
| **Edric** | **Aerial Supremacy** | Griffins and Royal Griffins answer every ranged attack against them, at any range, by flying to the shooter, striking it in melee and returning. Each counter uses one retaliation, so Royal Griffins counter every shot. A counter fails only when no free hex is next to the shooter. Replaces the Stable movement-range rule. | Counter damage +0%, +2% per level; max +40% |
| **Adela** | **Benediction of Arms** | After she casts Bless on one friendly stack, her next Order with a [chosen prayer](Skills-Faction#consecrated-arms-4-chosen-prayers-beta) also gives that prayer to the Blessed stack, as a second recipient and with boosted potency. Mass Bless does not mark a stack, and a new Bless moves the mark. Her next Order uses up the mark even when it grants no prayer. If the Blessed stack is also the chosen recipient, it just gets the boosted potency. Replaces her Bless damage specialty. | Prayer potency +0%, +3% per level; max +60% |
| **Cuthbert** | **Pariah** | His whole army has −2 Morale. The Spell Power part of his Shadow spells is multiplied; fixed spell bases do not grow. Whenever he learns a Light spell, he also learns a random Shadow spell of the same level that he does not know yet; the in-game help says casting it still needs the Shadow rank. Replaces his Frailty specialty. | Shadow Spell Power part ×1.05, +5% per level; max ×2 at level 20 |
| **Adelaide** | **Frost Mantle** | Frost Ring centred on a friendly stack cloaks it for 2 rounds: every enemy melee hit against it, retaliations included, returns part of the damage as cold damage, and the attacker loses 20% Initiative for 1 round. Centred on an enemy, the ring only chills it (−20% Initiative for 1 round); an enemy immune to Frost Ring is not chilled. She may centre the ring on a stack even when the ring hits nobody else. Replaces her Frost Ring damage specialty. | Returned damage 10%, +1% per level; max 40% |
| **Sanya** | **Quick Study** | After any hero, friend or foe, casts a spell in the combat, she may cast that spell once in this combat at its normal Mana cost, even if it is not in her spellbook or schools. She casts it at her own school rank. Twice per combat from level 10. Replaces Ecumenical Scholar. | Copied spells use 50% of her Spell Power, +2.5% per level; max 100% |
| **Loynis** | **Sermon** | Each Light spell he casts as his Hero Action also grants one [chosen Consecrated Arms prayer](Skills-Faction#consecrated-arms-4-chosen-prayers-beta) to any friendly stack, with the same Faith as an Order and boosted potency. After the spell's targeting, the prayer window opens; Cancel cancels the spell too (from 0.94.0 Beta 4 the spellbook's Prayers bookmark opens instead, and closing it casts the spell without a prayer). Always one prayer, even with Antiphonal Prayer. Automatic casts grant none. Replaces Anointed Champions. | Prayer potency +0%, +3% per level; max +60% |
| **Sylvia** | **Forced March** | On the first day of each week her maximum land and sea Movement increases; her army then has −1 Morale in its next combat. The penalty lasts until that combat ends and does not stack. Replaces her Logistics specialty. | Movement +20%, +2% per level; max +60% |
| **Lord Haart** | **Well Connected** | Creatures recruited into his own army, in towns and at external dwellings, cost less Gold and resources, rounded down for each resource. It adds to Estates' Conscription; together they discount at most 25%. War machines are not discounted. Replaces his Estates specialty. | 5%, +0.5% per level; max 15% |
| **Caitlin** | **Alms of the Faithful** | When she takes the Experience at a treasure chest, the faithful donate Gold equal to a share of the Gold option she declined, rounded down. The Gold option is measured after Tax Collector; Experience modifiers such as Historian apply as usual. Replaces her daily Gold. | 20%, +2% per level; max 60% |

"Boosted potency" multiplies the prayer's potency Faith by the specialty's percentage; duration still uses actual Faith. Valeska, Sorsha, Christian and Rion keep their Stable specialties; Tyris and Ingham receive the creature specialties [below](#other-0931-beta-specialties). In new Beta games, specialties with a flat value grow by 3% of their level-1 value per further level, within their caps; the specialty help shows the growth.

**Starts:** fresh **Cuthbert** starts with Basic Consecrated Arms, Basic Light Magic and Basic Shadow Magic, no starting perk, and Holy Armor, which through Pariah also teaches him a random Level 2 Shadow spell. Fresh **Loynis** starts with Sanctuary instead of The Chosen. The computer opponent uses Volley Command, Frost Mantle, Benediction of Arms, Sermon and Quick Study.

### Other 0.93.1 Beta specialties

**Beta only, new games.** Twelve creature specialties that Stable replaces with the generic creature-line bonus take effect, and Clavius gets a stewardship specialty. Values are at hero level 1.

| Hero | Specialty | 0.93.1 Beta effect |
| --- | --- | --- |
| **Tyris** | **Lance Formation** | A completed Cavalier or Champion charge gives the attacker +1 Creature Defense per hex actually charged, up to +5, until its next activation. Separate from the Charge! Order; no extra attack or movement. |
| **Ingham** | **Consecrated Target** | Monk and Zealot shots mark a surviving enemy until the round ends. The next friendly melee strike against it, retaliation included, ignores 25% of its Creature Defense and uses up the mark. |
| **Shiva** | **Storm Wings** | Rocs and Thunderbirds ignore 25% of the target's Creature Defense on their first melee blow after a voluntary flight of at least 4 hexes. |
| **Marius** | **Demonic Solidarity** | When combat damage destroys another stack of this army, surviving Demons and Horned Demons gain 20% physical protection until their next activation. Repeated grants refresh rather than stack. |
| **Calh** | **Scorching Impact** | Gog and Magog shots reduce the victim's ordinary attack damage by 20% until it next acts, Waiting included. Splash is unchanged; Cure and Dispel do not remove it. |
| **Nymus** | **Cruel Overseer** | Pit Fiend and Pit Lord melee strikes, ordinary retaliation included, reduce the victim's Defense by 3 until it next acts. Cure and Dispel do not remove it. |
| **Synca** | **Toxic Sting** | Manticore and Scorpicore melee hits that deal damage have a 20% chance to Poison the victim: the poison starts at a quarter of the Health lost and grows over three activations. Native paralysis is unchanged. |
| **Drakon** | **Gnoll Harriers** | Gnolls and Gnoll Marauders deal +20% melee damage against a stack that moved by itself during its latest activation. Ordinary retaliation qualifies. |
| **Rashka** | **Cinder Reprisal** | Efreet and Efreet Sultan retaliations leave a delayed Fire damage tick on the attacker, worth 20% of the creature Health it lost, resolved at its next activation. The strongest pending burn is kept; burns do not add up. |
| **Ignissa** | **Emberbrand** | Fire and Plasma Elemental melee hits, retaliation included, leave a delayed Fire damage tick worth 20% of the creature Health lost, resolved at the victim's next activation. The strongest pending burn is kept. |
| **Moandor** | **Grave Dust** | Lich and Power Lich shots halve the healing the victim receives until it completes an action, Waiting included. The death cloud is unchanged. |
| **Orun** | **Prismatic Vanguard** | Wisps and Greater Wisps deal +20% physical attack damage during their first real activation of the combat. Waiting or Defending uses it up. |
| **Clavius** | **Lord of the Crypts** | While he is [steward](Skills-Adventure#estates) of a Necropolis town, its Skeleton dwelling grows by 1 more creature per week for each of his levels. Skeletons and Skeleton Warriors share this growth at their normal price. Replaces his daily Gold. |

Lorelei receives the revised [Feathered Feint in Beta 8](#0940-beta-8-dungeon-specialties). Alkin receives [Stone Gaze in Beta 10](#0940-beta-10-fortress-specialties).

## 0.94.0 Beta 1: Rampart specialties

**Beta only.** In 0.94.0 Beta 1 these Rampart specialties replace or extend the Stable ones. They apply to new games: heroes in games saved in 0.92.x, 0.93.0 or 0.93.1 keep their old specialties. Values are listed at hero level 1 and grow with each further level up to the maximum. Numbers are provisional balance.

New Horizons ranks creatures as **Core**, **Elite** and **Champion**. A *step* is one rank: Core to Elite, or Elite to Champion. Creatures without a town rank count by level: 1–3 Core, 4–6 Elite, 7 and above Champion; war machines have no rank.

| Hero | Specialty | 0.94.0 Beta 1 effect | Value by level |
| --- | --- | --- | --- |
| **Jenova** | **Patroness** | The first time each week she arrives in each of her player's towns, including the arrival that captures it, she collects that share of the town's current daily income, each resource rounded down. Her own Stewardship Gold is not shared. Staying in a town is not a new arrival, and hiring her in a tavern does not collect. A message shows what she collected. Replaces her daily Gold specialty. | 25%, +2.5% per level; 100% at level 31 |
| **Mephala** | **Use the Ground** | Her side's stacks standing next to a blocking obstacle (including a Force Field), a standing wall section, an indestructible wall hex or a closed gate take less physical damage. It is checked at each blow, and is one more physical protection within the shared cap. Replaces her Armorer specialty. | 5%, +0.5% per level; max 15% |
| **Kyrre** | **Elusive** | She can move onto tiles next to neutral creature guards without being attacked. Stepping onto a guard's own tile still starts the fight. Replaces her Logistics specialty. | Core guards from level 1, Elite from level 10, Champion from level 20 |
| **Coronius** | **Giant-Slayer** | Every attack by stacks his side controls, including retaliation and magical creature attacks, deals more damage for each step the target's rank is above the attacker's. His Holy Wrath counts the target's steps above Core (Core 0, Elite 1, Champion 2). | +10% per step, +0.5% per level; max +20% per step |
| **Uland** | **Living Remedy** | His Cure also gives each friendly stack it reaches Regeneration for 2 rounds. At the start of each of the stack's activations it heals the top creature's wounds; it never restores lost creatures. The amount is a share of the stack's full Health when it was cured. A new Cure replaces it, and Dispel does not remove it. | 2% of full Health per round, +0.25% per level; max 7% |
| **Gem** | **Sorceress of Enroth** | Her first spell each combat costs no Mana when its spell level is at most 1 + her level ÷ 5 (rounded down). A higher-level first spell costs Mana normally and uses up the chance. It combines with Arcane Focus. Replaces Restorative Sorceress. | Level 1 spells from level 1, level 2 from level 5, up to level 5 spells from level 20 |
| **Alagar** | **Brittle** | Enemy stacks that his Ice Bolt or Frost Ring damages lose their Defend stance. Until their next activation they cannot Defend and take more physical damage. A stack that skips its turn (Frozen, Blind, Paralyzed) stays Brittle until it actually acts. A new hit refreshes the effect rather than adding a second one. | 5%, +0.5% per level; max 15% |
| **Melodia** | **Against the Odds** | When a combat starts and the enemy army's total creature value is higher than hers, each of her stacks gains Luck for that combat. Stacks summoned later do not gain it. | +1 Luck; +2 from level 10, +3 from level 20 |
| **Aeris** | **Perfect Mount** | Pegasi and Silver Pegasi take less damage from spells and magical creature attacks; at 100% they are immune. Below that, the ordinary 95% magical-protection cap applies. Non-damaging magical effects still work. | 43%, +3% per level; immune from level 20 |
| **Ryland** | **Treantmoot** | The Stable aura is unchanged, and Dendroid Guards and Dendroid Soldiers also take less physical damage. | 10%, +1% per level; max 30% |
| **Ivor** | **Forest Ambush** | Concealment and the +5 Luck are unchanged. The first delayed shot from hiding also deals more damage. | +2% per level; max +100% |

The new specialties of Jenova, Mephala, Kyrre, Coronius, Uland, Gem, Alagar and Melodia replace their former ones; Aeris, Ryland and Ivor keep their Stable rule with the changes shown. Clancy, Ufretin, Thorgrim, Elleshar and Malcom keep their Stable specialties. In 0.94.0 Beta 1, fresh **Aeris** starts with Fleetfoot and fresh **Clancy** with Hunting Pack (both [Sylvan Tactics](Skills-Faction#sylvan-tactics)), so no two Rampart heroes share the same starting Skills and perk. The computer opponent uses all of these specialties.

## 0.94.0 Beta 4: Academy specialties

**Beta only.** In 0.94.0 Beta 4 these Academy specialties replace or extend the Stable ones. They apply to new games: heroes in games saved before Beta 4 keep their old specialties, including Thane's +1/+1, Theodorus's Nullifying Shot and Halon's extra Double Cast use. Values are listed with how they grow with hero level; the specialty help in the hero window shows the hero's current value. Numbers are provisional balance.

| Hero | Specialty | 0.94.0 Beta 4 effect | Value by level |
| --- | --- | --- | --- |
| **Neela** | **Hardened** | Each time a creature attack hits one of her stacks, that stack takes 5% less damage from later hits until it next acts, up to a total. One mark per stack, refreshed by each hit. Replaces her Armorer specialty. | Total 10%, +0.5% per level; max 20% |
| **Rissa** | **Spoils of Alchemy** | After each combat she wins, she gains Mercury for the enemy creatures destroyed, measured by their Gold value, at most 10 Mercury per combat. Replaces her 1 Mercury a day. | 1 Mercury per 2000 − 50 × level Gold destroyed; at least 1000 |
| **Astral** | **Practice Makes Perfect** | Each spell he casts in combat makes the Spell Power part of that spell 1% stronger for him, permanently, up to a cap for each spell. | Cap 2% × hero level per spell |
| **Aine** | **Wellspring of Wealth** | Each morning she gains Gold for the Mana she still holds, so Mana spent in battle is income lost. Replaces her 350 Gold a day. | Mana × (1.5 + 0.075 × level) Gold; max ×3 at level 20 |
| **Solmyr** | **Storm Lord** | Lightning Bolt and Chain Lightning deal more Spell Power damage. He starts with Lightning Bolt and learns Chain Lightning at level 10. Replaces Master Chain Lightning. | +3% per level; max +60% |
| **Fafner** | **Serpent's Embrace** | The Stable hold is unchanged, and a Naga or Naga Queen stack also deals more damage to a target it holds. | +2% per level; max +40% |
| **Josephine** | **Gold Standard** | The Stable Iron-to-Gold Golem upgrade costs her less. | 10% less, +1% per level; max 30% |
| **Halon** | **Nullifying Shot** | Theodorus's former specialty: each successful ranged attack by Magi may dispel every positive temporary magical effect from its target. His extra Double Cast use (Spellweaver) is [retired](Graveyard-of-Discarded-Ideas#halon-academy). | Magi 20%, Arch Magi 40%; grows by 3% of that value per further level |
| **Theodorus** | **Inexhaustible Knowledge** | From the second round of each combat, at the start of every round he regains part of his maximum Mana, at least 1 Mana and never above his maximum. The battle log announces it. Replaces Nullifying Shot. | 4% of maximum Mana, +0.2 points per level; max 20% |
| **Cyra** | **Focus Magic** | Focus Magic's extra ranged damage grows with her level, rounded down to whole points. | +10 points, +0.5 per level; max +20 |
| **Thane** | **Sage of the Ages** | Starts with Historian and gains +2 Spell Power and +2 Knowledge each time he gains a level (Stable: +1 and +1). | +2 / +2 per level |

**Starts:** fresh **Theodorus** starts with Mana Siphon ([Double Cast](Skills-Faction#metamagic-double-cast-beta)) instead of Scholar, so no two Academy heroes share the same start. Fresh **Solmyr** starts with Lightning Bolt instead of Master Chain Lightning. The computer opponent uses all of these specialties.

**Theodorus** has a new biography: *"Theodorus is easily one of the best spellcasters around. Some say it is time for him to retire, but his mind is still as calculating as ever. A veritable walking library, Theodorus has read virtually every magical tome known to scholars, and few can rival his encyclopedic knowledge of the arcane arts."*

## 0.94.0 Beta 6 Inferno specialties

**Beta only.** These rules apply to fresh games using the Inferno revision. Earlier worlds retain their captured specialties. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.6) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Octavia** | **Cutpurse** | Defeating an enemy hero steals part of that player’s Gold treasury. Replaces her daily Gold specialty. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Calid** | **Sulfur Sense** | Every resource pile she picks up grants extra Sulfur. Replaces her daily Sulfur specialty. | 1 Sulfur, +1 at levels 10, 20, 30 and so on |
| **Xyron** | **Kindling** | Consecutive chosen Fire spells build a cumulative bonus to the next Fire spell’s Spell Power effects. Casting another spell resets the chain. Fixed spell values keep their ordinary values. | +10% per preceding consecutive Fire cast, capped at 2.5% × hero level and +50% overall |
| **Olema** | **Marked for the Kill** | Casts Frailty free at combat start on the strongest legal enemy stacks, using her Spell Power. Strength is total Army Value. | 1 target, +1 at levels 10, 20, 30 and so on |
| **Ash** | **Bloodfire** | Friendly stacks throughout her Fireball area take no Fireball damage and gain Creature Attack for two rounds. | +2 Attack, +1 at levels 5, 10, 15 and 20, capped at +6 |
| **Xarfax** | **Burn Away** | Fireball removes the most recent beneficial spell effects from each enemy stack it hits. | 1 effect, 2 from level 10 and 3 from level 20 |
| **Pyre** | **Hellfire Battery** | Part of a Ballista shot becomes Fire magical damage. One shot retains one damage budget, split before the target’s physical and Fire defenses. | 20% Fire share, +1.5 percentage points per further level, capped at 50% |
| **Fiona** | **Pack Pursuit** | Hell Hounds and Cerberi gain Speed. | +5 Speed, +1 at levels 10, 20, 30 and so on |
| **Rashka** | **Cinder Reprisal** | Keeps the Efreet retaliation burn. | Flat damage coefficient follows the +3% rule |
| **Marius** | **Demonic Solidarity** | Keeps Demons’ protection after another friendly ordinary creature stack is destroyed. | Protection coefficient follows the +3% rule within ordinary protection caps |
| **Calh** | **Scorching Impact** | Keeps the primary-shot attack-damage debuff for Gogs and Magogs. | Reduction coefficient follows the +3% rule |
| **Nymus** | **Cruel Overseer** | Keeps Pit Fiend and Pit Lord primary-melee Defense reduction. | Defense-reduction coefficient follows the +3% rule |
| **Ignatius** | **Mana Leeches** | Imp and Familiar damaging primary melee sequences steal enemy hero Mana. Familiars also restore the amount stolen to their hero’s Normal Mana within capacity. | 1 Mana per qualifying sequence, +1 at levels 10, 20, 30 and so on |

Ayden, Axsis and Zydar keep their existing specialties and scaling.

Xarfax starts with Hellfire Arrival in Demonic Gating. His starting Skills stay Demonic Gating and Havoc. Xyron keeps Pyromancer and his Inferno opening spell.

## 0.94.0 Beta 7 Necropolis specialties

**Beta only.** These rules apply to fresh games using the Necropolis revision. Earlier worlds retain their captured specialties. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.7) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Nagash** | **Hoarded Power** | Fixed Mana recovery that would overflow his maximum becomes Buffer. Daily recovery, Mysticism, Soul Drinker and fixed after-victory recovery qualify. Refills to maximum grant no extra Buffer. Magic Spring and Arcane Reservoir keep their own grants within his total cap. Replaces his daily Gold specialty. | Buffer cap 10% of maximum Mana, +1 percentage point per further level, capped at 50% |
| **Clavius** | **Lord of the Crypts** | While he stewards a Necropolis town, its weekly Skeleton growth increases. Skeleton Warriors share that stock and recruitment uses its ordinary price. Replaces his daily Gold specialty. | +1 Skeleton per hero level each week |
| **Septienna** | **Residual Life** | Spell damage grants Buffer, within a budget for that combat. | 1 Buffer per max(25, 50 − hero level) HP dealt, capped at 20 per combat |
| **Aislinn** | **Earthbound Drain** | Life Drain deals more damage. Its ordinary healing ratio uses that increased damage, so both grow once. | +5% per hero level, capped at +100% |
| **Thant** | **Eternal Servitude** | A share of surviving temporary creatures restored by his Re-animate becomes permanent after combat if their stack survives. Round down the resulting permanent count. | 20%, +2 percentage points per further level, capped at 60% |
| **Xsi** | **Unyielding Bones** | Her army takes less physical damage, combining with Armorer through the ordinary protection rules. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Straker** | **Undying** | Zombies and Walking Dead retain their round-start healing. | 100 HP per round, +5 HP per further hero level |
| **Vokial** | **Blood Scent** | Vampires and Vampire Lords gain a primary-melee damage bonus equal to a living target’s casualty percentage, measured against its battle-start native creature count, within the level-scaled cap. Restoring those creatures reduces the bonus; wounds alone do not count. | Cap +50%, +2.5 percentage points per further level, capped at +100% |
| **Vidomina** | **Soul Harvest** | Keeps the Wraith-to-Ghost upgrade. Qualifying Ghost kills yield temporary Ghosts for that battle. Growth applies to the attack’s total qualifying casualties, with the final count rounded down. | 1 Ghost per casualty at level 1, +3% of that yield per further level |
| **Seth** | **Ancient Oaths** | Keeps Royal Mummies in the upgraded Tomb’s Wraith recruitment stock while he resides in the owned town. Royal Mummies he recruits cost less. | 10% discount, +1 percentage point per further level, capped at 30% |

Isra and Sandro keep their existing specialties and scaling. Moandor, Charna, Tamika and Galthran keep their effects with the +3% rule on their flat coefficients and bracket Defense.

Nagash starts with Soul Drinker, Seth with Historian, Vidomina with Death March and Aislinn with Concentration. Aislinn starts with Life Drain instead of Meteor Shower. Their other starting Skills stay as authored.

## 0.94.0 Beta 8 Dungeon specialties

**Beta only.** These rules apply to fresh games using the Dungeon revision. Earlier worlds retain their captured specialties. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.8) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Lorelei** | **Feathered Feint** | After a Harpy or Harpy Hag completes an attack-and-return, the next attacks against that victim this round by other friendly stacks receive no ordinary retaliation. | 1 attack, 2 from level 10 and 3 from level 20 |
| **Arlach** | **Siege Sapper** | Ballista shots ignore Creature Defense, adding to Piercing Bolts up to a combined 75%. Catapult structural damage also increases. | Both 25%, +1 percentage point per further level, capped at 50% |
| **Ajit** | **Mutated Brood** | Beholders and Evil Eyes become flying melee fighters. Their single-target Reach attack crosses up to two empty hexes and receives no ordinary retaliation. Their shooting and ammunition are removed, and Paralyzing Gaze keeps its ordinary effect. | +3 Attack and Defense, +1 per five hero levels, capped at +9 |
| **Damacon** | **Gold Sniffer** | Weekly Water Wheel, Mystical Garden and Windmill payouts grant extra of the resource paid. The extra uses the original payout separately from Estates. Gold rounds down to a multiple of ten. | Gold +25%, +1.25 percentage points per further level, capped at +50%. Other resources +1, plus 1 per ten levels |
| **Gunnar** | **Running Start** | At combat entry, every full quarter of his daily land Movement still remaining grants his army +1 Speed and an Initiative bonus for round 1. The snapshot precedes combat-start effects. | Initiative +5% per step, +0.5 percentage points per further level, capped at +15% per step |
| **Synca** | **Toxic Sting** | Manticore and Scorpicore primary physical melee hits can apply physical Poison after positive body Health loss. Ordinary retaliation qualifies and native paralysis keeps its ordinary effect. | Chance 20%, +1 percentage point per further level, capped at 40% |
| **Alamar** | **Plaguebearer** | His Plague excludes his own stacks when spreading and deals more damage. | +3% per hero level, capped at +60% |
| **Jeddite** | **Soul Binder** | Soul Chain links extra secondary victims and deals stronger echo damage. | +1 victim per five levels. Echo +3% per hero level, capped at +60% |
| **Geon** | **Mindtap** | When an enemy hero casts a spell Geon knows, he recovers a share of its Mana cost within his normal capacity. | 25%, +2.5 percentage points per further level, capped at 75% |
| **Deemer** | **Stonefall** | Land Mine and Meteor Shower deal more Spell Power damage. He starts with Land Mine and learns Meteor Shower at level 10. | +3% per hero level, capped at +60% |
| **Sephinroth** | **Crystallized Mana** | After a completed combat, win or lose, she gains Crystal from net Mana actually spent, including Double Cast and refunds. | 1 Crystal per 20 Mana, threshold −0.5 per further level to a minimum of 10, capped at 5 Crystal per combat |
| **Darkstorn** | **Iron and Shadow** | An enemy stack he targets with a Shadow spell takes extra physical damage from his creatures until the round ends. | 10%, +1 percentage point per further level, capped at 30% |

Dace and Shakti keep their effects with the +3% rule. Jaegar and Malekith retain their own scaling. Campaign Mutare and Mutare Drake keep their preceding rules.

Alamar starts with Plague, Jeddite with Soul Chain and Deemer with Land Mine. Jaegar starts with Mysticism, Darkstorn with Intelligence and Lorelei with Scouting. Other starting fields stay as authored.

## 0.94.0 Beta 9 Stronghold specialties

**Beta only.** These rules apply to fresh games using the Stronghold revision. Earlier worlds retain their captured specialties. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.9) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Yog** | **Staffbreaker** | Successful enemy hero combat spells grant stacks. His next Order consumes them, adding Command Efficiency to its attribute-derived effects. Double Cast qualifies. Stacks last between rounds and clear after combat. | Up to 3 stacks, each worth 10 + hero level percentage points |
| **Jabarkas** | **Fury of the Horde** | Orcs and Chieftains become melee fighters with Orc Rage and flat Attack, Defense and damage bonuses. | Starts at +2 Attack, +2 Defense and +1 damage. Each flat coefficient follows the +3% rule |
| **Shiva** | **Storm Wings** | After at least four hexes of voluntary flight, a Roc or Thunderbird ignores part of the target’s Creature Defense. | 25%, +1 percentage point per further level, capped at 50% |
| **Krellion** | **Prizefighter’s Roar** | Each accepted Ogre or Ogre Magus primary strike, including ordinary retaliation, casts Bloodlust on a random legal friendly stack. | Advanced Bloodlust, Expert from level 10 |
| **Crag Hack** | **Battle Hungry** | Starts combat with earned Bloodrage charges within its ordinary cap. They count only as charges, with other destroyed-stack effects triggered by actual combat events. | 1 charge, 2 from level 10 and 3 from level 20 |
| **Vey** | **Archshaman** | Ogre Magi cast Berserk and Misfortune at Advanced with shared charges. | 3 charges, +1 per ten hero levels |
| **Dessa** | **Vendetta** | An enemy stack that kills creatures in her army takes extra damage from her whole army for the rest of the combat. | 10%, +1 percentage point per further level, capped at 30% |
| **Terek** | **Strongman** | Behemoths and Ancient Behemoths deal extra physical damage. | 15%, growing by 3% of that level-1 bonus per further level |
| **Zubin** | **Fireball** | His Fireball’s Spell Power damage grows separately from Pyromancer. | +15%, +1.5 percentage points per further level, capped at +45% |
| **Gundula** | **Victor’s Momentum** | A won combat gives her army a damage bonus for its next combat. A new win refreshes it. Defeat or retreat clears the pending benefit. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Oris** | **Spirit Teacher** | Increases Mentor’s experience award to other heroes under the ordinary eligibility and weekly limits. | +25%, +2.5 percentage points per further level, capped at +75% |
| **Saurug** | **Spoils of Rage** | After victory he gains 1 Gem per enemy deployment stack his army destroyed. Summoned and fleeing stacks are excluded. | At most 2 Gems per combat, +1 per five hero levels |

Gird retains Primal Formula. Gurnisson, Gretchin and Tyraxor retain their effects with the +3% rule. Campaign Kilgor and Boragus keep their preceding rules.

Jabarkas starts with Bloodrage, Offense and Spearhead. Dessa starts with Bloodrage, Offense and Pursuit. Vey takes Rally, Terek takes Tactics and Confusion, and Zubin takes Pyromancer. Dessa’s biography uses her authored female identity.

Yog’s Staffbreaker uses the owner-supplied axe-and-staff icon.

## 0.94.0 Beta 10 Fortress specialties

**Beta only.** These rules apply to fresh games using the Fortress revision. Earlier worlds retain their captured specialties. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.10) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Bron** | **Petrifying Blood** | Once per round per Basilisk stack, the first enemy physical melee hit that deals damage triggers a petrification attempt on the attacker. | Native chance +1 percentage point per hero level, capped at +20 |
| **Drakon** | **Gnoll Harriers** | Gnolls and Gnoll Marauders deal extra melee damage to a target that moved voluntarily this round. | 20%, with the +3% rule |
| **Wystan** | **Marsh Sharpshooter** | Lizardmen and Lizard Warriors ignore the long-range penalty and deal extra ranged damage. | +10%, with the +3% rule |
| **Tazar** | **Holdout** | Strengthens only Bulwark of the Mire’s physical protection for Defending stacks. Its pre-emption and reflection use their ordinary formulas. | Protection term +20%, with the +3% rule and ordinary 75% total protection cap |
| **Alkin** | **Stone Gaze** | Improves his Gorgon family’s native Death Stare chance. | +5 percentage points, +0.5 per further level, capped at +15 |
| **Korbac** | **Evasive Flight** | Serpent and Dragon Flies take less damage from the ordinary retaliation to their strike for each hex voluntarily flown. | 3% per hex, with the +3% rule |
| **Gerwulf** | **Trapping Shot** | Damaging Ballista hits apply physical Cripple for three rounds. Reapplication refreshes one strongest effect. | −3 Speed, −4 from level 10 and −5 from level 20 |
| **Broghild** | **Wyvern’s Prey** | Wyverns gain native Poison and Wyvern Monarchs have doubled potency. | Initial potency and per-activation increase follow the +3% rule |
| **Mirlanda** | **Withering Hex** | Frailty removes more Creature Defense and also reaches adjacent enemy stacks at half strength. | Strip +3% per hero level, capped at +60% |
| **Voy** | **Wind Witch** | Her creatures gain combat Speed and her sea Movement increases by 20%. War machines keep their ordinary Speed. | +1 Speed, +2 from level 15 |
| **Verdish** | **Mending** | After victory, restores a share of each eligible living stack’s losses, rounded down per stack, using the surviving army or held original slot. Undead, summons and war machines are excluded. | 5%, +0.5 percentage points per further level, capped at 15% |
| **Merist** | **Hydra Keeper** | Hydra and Chaos Hydra stacks recover HP each round based on their battle-start total HP. Ordinary healing may restore creatures up to the battle-start count. | 5%, +0.25 percentage points per further level, capped at 10% |
| **Tiva** | **Diligent Student** | Gains extra permanent Knowledge on each level-up. | +2 Knowledge per level-up, +3 from level 10 |

Rosic, Styg and Andra retain their existing specialties and scaling. Campaign heroes keep their preceding rules.

Rosic starts with Mysticism. Voy starts with Heavenly Gale, and Merist with Regeneration. Other starting fields stay as authored.

## 0.94.0 Beta 11 Conflux specialties

**Beta only.** These rules apply to fresh games using the Conflux revision. Earlier worlds retain their captured specialties. Initial values are at hero level 1. Growth is per further level except explicit level thresholds and formulas. The **+3% rule** increases a flat coefficient by 3% of its level-1 value per further level, within its ordinary caps and rounding. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.11) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Veyra** | **Prismatic Screen** | Friendly ordinary creature stacks adjacent to same-army Wisps or Greater Wisps take less direct magical damage. Screens do not stack. | 15%, with the +3% rule |
| **Thunar** | **Stonecaller** | Earth and Magma Elementals become shooters with 12 shots and no melee penalty. Their ranged damage grows. | Ranged damage +1% per hero level, capped at +30% |
| **Ignissa** | **Emberbrand** | Fire and Plasma Elementals apply Emberbrand on primary melee hits, including retaliation. | 20% burn coefficient, with the +3% rule |
| **Lacus** | **Undertow** | Water and Ice Elementals gain Creature Defense each time an ordinary strike hits them, uncapped for that combat. | +1 per hit, +2 from level 15 |
| **Orun** | **Prismatic Vanguard** | Wisps and Greater Wisps deal extra physical damage during their first real activation. Waiting or Defending uses up the bonus. | 20%, with the +3% rule |
| **Erdamon** | **Earthshaper** | Earth and Magma Elementals gain maximum HP and Creature Defense, including legally summoned stacks. HP adds to Greater Essence. | Starts at +20% HP and +2 Defense. Both follow the +3% rule |
| **Fiur** | **Living Inferno** | Voluntary movement by Fire and Plasma Elementals leaves their ordinary Fire trails. | Trail damage follows the +3% rule |
| **Kalt** | **Rising Tide** | Each native Water or Ice Elemental stack gains temporary creatures at round start. Borrowed forms pause growth without backpay. | 1 per round, +1 per ten hero levels |
| **Luna** | **Wall of Flame** | Fire Wall lasts one more round and deals more Spell Power damage. | Damage +3% per hero level, capped at +60% |
| **Brissa** | **Battle-Tested** | Victories grant permanent Spell Power recorded on her hero. Defeat, retreat and surrender grant none. | +1 per victory, total capped at 2 × hero level |
| **Ciele** | **Avlee’s Gift** | Pixies and Sprites gain physical and magical protection, extra retaliations, +1 Speed and extra damage. | Protection 10%, +1 percentage point per further level, capped at 30%. Extra retaliations 1, 2 from level 10 and 3 from level 20. Damage 15%, with the +3% rule |
| **Labetha** | **Earthsinger** | Earthquake and Quicksand gain stronger Spell Power effects. Her own Quicksand holds trapped stacks longer while they can still attack adjacent enemies, shoot or cast. Quicksand holds a stack when it enters the Quicksand, not again while it stays there. | Potency +3% per hero level, capped at +60%. Extra hold 1 round, 2 from level 10 and 3 from level 20 |
| **Inteus** | **Child of Flame** | Firebirds gain one native 20% Rebirth. Phoenixes retain their native Rebirth with a larger share. | Phoenix bonus +1 percentage point per hero level, capped at +20 |
| **Aenain** | **Storm Herald** | Air Elementals become shooters with 12 shots. Ranged hits by Air or Storm Elementals chain to the nearest enemy not yet hit, keeping the shot’s full damage roll. Jumps spend no extra ammunition and trigger no retaliation. | 1 jump, 2 from level 10 and 3 from level 20 |
| **Gelare** | **Wise Benefactor** | Newly learned spells grant Gold. The reward uses the spell’s level and rounds down after the full calculation. Initial spellbook grants give no reward, while genuine day-one acquisitions qualify. | 250 Gold × spell level, +5% of the base reward per further hero level |
| **Grindan** | **Gold Nose** | Gold piles yield extra Gold based on the original pile, separately from other reward multipliers. | 50%, +2.5 percentage points per further level, capped at 100% |

The displayed names remain Veyra for Pasis and Orun for Monere. Plasma Elementals retain the renamed Energy Elemental identity.

Kalt takes Magma Weapons, Fiur Pursuit, Inteus Elemental Conduit, Ciele Cryomancer, Brissa Stormcaller, Gelare Scholar and Grindan Supervisor. Brissa starts with Elemental Attunement and Havoc, Gelare with Elemental Attunement and Learning. Starting spells are Lightning Bolt for Brissa, Ice Bolt for Ciele, Earthquake for Labetha, Fireball for Inteus and Regeneration for Aenain.

## 0.94.0 Beta 12 hero changes

**Beta only.** These rules apply to fresh games on 0.94.0 Beta 12. Saved games keep the specialties and starts they captured. Values remain provisional balance. The [companion prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.12) provides this version’s packages.

| Hero | Specialty | Effect | Value by level |
| --- | --- | --- | --- |
| **Astral** | **Spell Sculptor** | Replaces Practice Makes Perfect. When his single-target damage spell destroys its target, part of the excess damage strikes the nearest other enemy stack, which applies its normal magic defenses. His own area, chain and global damage spells deal less damage to his creatures. Each cast of a Double Cast spills separately. | Both effects 10% at level 1, +2% per further level, capped at 50% |
| **Vulnavia** | **Embalmer** | New Necromancer who replaces Septienna in the Necropolis roster of new games; maps and campaigns that name Septienna keep her. While she carries an [Embalmer's Pavilion](Combat#field-healing-and-faction-equipment-beta), its treatment is stronger. Other Tents do not benefit. | 10% at level 1, +2% per further level, capped at 50% |
| **Nagash** | **Hoarded Power** | Unchanged rules with its own specialty icon. A new game no longer grants a Buffer on the opening day: a fresh Nagash shows 25/25 Mana on day 1, and the Buffer grows from day 2 up to its cap. The hero window explains the nightly recovery and shows the current cap. | As in [Beta 7](#0940-beta-7-necropolis-specialties) |

Astral starts with Magic Arrow instead of Phantom Army. Nagash starts with Basic Sorcery instead of Estates. Vulnavia starts with Basic Necromancy, Basic [Quartermaster](Skills-Martial#quartermaster-beta), the Surgeon perk and Plague; Rion, Gem and Verdish also take Basic Quartermaster and Surgeon instead of Basic War Machines and Surgeon.

Every fresh default hero now lists the Faction Skill first among the starting Skills; Nagash, for example, shows Necromancy before Sorcery. Vokial, Ignatius, Pyre, Fafner, Lorelei, Arlach, Synca, Bron and Oris show the icon made for their current specialty in the hero window.

## Creature specialties

These 34 ordinary creature-specialist entries are distinct from the bespoke specialties below. All seven ordinary army slots accept any legal creature type and count. Retired specialist placement exceptions are unnecessary; creature tiers and other specialty effects remain unchanged. Selected artwork remains provisional.

| Hero | Specialty | New-profile effect |
| --- | --- | --- |
| **Valeska** | **Relentless Barrage** | Archers and Marksmen repeat their normal ranged attack sequence at 50% damage if that sequence kills at least one enemy creature. The repeat uses the same legal target and normal ammunition, never retargets, and cannot trigger another repeat. |
| **Wystan** | **Marsh Sharpshooter** | Lizardmen and Lizard Warriors ignore the ordinary long-range shooting penalty. Wall penalties and adjacent-enemy shooting restrictions still apply. |
| **Dace** | **Unbroken Challenge** | Minotaurs and Minotaur Kings deal +25% final damage with ordinary physical melee retaliation. This grants no additional retaliation and does not strengthen pre-emptive or collateral attacks. |
| **Thunar** | **Stonecaller** | Earth and Magma Elementals become shooters with 12 shots and no melee penalty. Ordinary distance, wall and blocked-shooting rules remain. |
| **Erdamon** | **Earthshaper** | Earth and Magma Elementals gain +20% base maximum HP, including independently and legally summoned stacks. This grants no creatures, healing or refill. |
| **Clancy** | **Unicorn Sanctuary** | Unicorns and War Unicorns add 10 percentage points to their native adjacent spell-resistance aura. Multiple aura sources still use the strongest aura; total resistance still caps at 75%. |
| **Shakti** | **Massed Spears** | Troglodytes and Infernal Troglodytes deal +20% final primary melee damage when their current creature count exceeds the victim's. No bonus is granted at equal counts. |
| **Fiona** | **Pack Pursuit** | Hell Hounds and Cerberi gain +5 Speed. |
| **Vokial** | **Blood Scent** | Vampires and Vampire Lords gain final primary melee damage equal to the living target's percentage of creatures lost from its battle-start native count, capped at +100%. Wounds alone do not qualify; restoration lowers the deficit and native life drain is unchanged. |
| **Ryland** | **Treantmoot** | Friendly stacks other than Dendroid Guards and Dendroid Soldiers cannot be deliberately targeted by enemy creature attacks while adjacent to a same-army Dendroid. Multiple sources do not stack; mind control does not transfer this aura's army affiliation. Ordinary retaliation and collateral still apply; this does not protect against hero spells. |
| **Charna** | **Chilling Presence** | Stacks adjacent to opposing-army Wights or Wraiths deal 10% less melee attack damage and suffer -1 Morale and -1 Luck. Multiple sources do not stack; mind control does not transfer this aura's army affiliation. |
| **Galthran** | **Bone Formation** | Skeletons and Skeleton Warriors gain +1 physical Defense per complete 10 creatures up to 100, +1 per complete additional 20 up to 300, then +1 per complete additional 50. This uses their current stack count. The physical bonus appears in the [creature information](Creatures#creature-information) Defense readout. |
| **Piquedram** | **Stone Sentinel** | Gargoyles and Obsidian Gargoyles gain 20% physical ranged protection during ordinary Defend, until their next activation. This passive protection follows their original army and retains ordinary protection caps and penetration. |
| **Vey** | **Archshaman** | Ogre Magi can cast Berserk and Misfortune at Advanced mastery using their existing creature power and three shared spellcasting charges. Ordinary Ogres do not gain these spells. |
| **Lacus** | **Undertow** | Water and Ice Elementals gain +1 Creature Defense whenever an ordinary creature strike hits them, including zero damage and retaliation. The bonus accumulates for this combat. |
| **Broghild** | **Wyvern's Prey** | Wyverns gain native Wyvern Monarch Poison. Monarchs use twice the ordinary poison potency: initial 20%, +20 percentage points per activation, capped at 60%, with the normal duration, 30% chance and minimum 1 HP. Monarch poison is shown in red. |
| **Gretchin** | **Goblin Frenzy** | Each Goblin and Hobgoblin stack deals +50% final damage with its first ordinary attack or retaliation strike in combat. This bonus is consumed once and does not rearm after resurrection. |
| **Aeris** | **Perfect Mount** | Pegasi and Silver Pegasi are immune to all magical damage. Non-damaging magical effects remain applicable unless another ability prevents them. |
| **Theodorus** | **Nullifying Shot** | Each successful ranged attack by Magi has a 20% chance to dispel every positive temporary magical effect from its target; Arch Magi have a 40% chance. From 0.94.0 Beta 4, Halon has it on the Beta and Theodorus has [Inexhaustible Knowledge](#0940-beta-4-academy-specialties). |
| **Veyra** | **Prismatic Screen** | Ordinary creature stacks adjacent to same-army Wisps or Greater Wisps take 15% less direct magical damage through the ordinary magical-protection rules. Multiple screens do not stack. Mind control does not transfer this passive aura's army affiliation. |
| **Korbac** | **Evasive Flight** | Serpent Flies and Dragon Flies gain 3% physical damage reduction per hex voluntarily traveled immediately before their strike, against only the ordinary melee retaliation from that strike. Pre-emptive and collateral damage are unchanged. |
| **Tyraxor** | **Rider's Exploit** | Wolf Riders and Wolf Raiders deal +20% final primary ordinary melee damage against targets with no remaining ordinary retaliation allowance. Attack-side retaliation blocking and temporary inability alone do not qualify; no extra strike or retaliation is granted. |
| **Kalt** | **Rising Tide** | Each native, unborrowed Water and Ice Elemental stack gains 1 temporary creature at the beginning of each combat round. Borrowed forms pause growth with no backpay. Temporary creatures disappear after combat; no new stack or action is created. Positive growth uses the existing First Aid Tent healing visual. |
| **Jabarkas** | **Fury of the Horde** | Orcs and Orc Chieftains become melee creatures with +2 Creature Attack, +2 Creature Defense and +1 minimum and maximum damage. Orc Rage adds final primary melee damage equal to their own casualty percentage against battle-start native count; wounds do not count and restoration lowers the deficit. |
| **Christian** | **Point-Blank Shot** | His Ballista gains +100% damage to its ordinary physical shot component, doubling it. Ordinary 10-hex distance and wall penalties remain; no range extension or extra proc is granted. The attack cue uses two arrows. |
| **Josephine** | **Gold Standard** | Can upgrade Iron Golems into Gold Golems through the ordinary paid upgrade transaction. The ordinary army-slot destination rules still apply; Leadership does not cap the upgraded stack's count. |
| **Gerwulf** | **Trapping Shot** | Ballista hits that damage an enemy apply physical Cripple: -3 Speed for three rounds. Reapplication refreshes one strongest nonstacking effect. Initiative is unchanged. |
| **Krellion** | **Ogre Bulwark** | Each accepted ordinary primary Ogre or Ogre Magus strike, including normal retaliation, automatically casts Advanced Bloodlust on a uniformly chosen legal current-friendly stack, including itself: +6 melee Creature Attack for three rounds. No charge, Mana or Hero Action is spent; collateral and pre-emptive hits do not trigger it. |
| **Torosar** | **Fiery Shot** | Each accepted ordinary primary Ballista shot automatically casts Fireball at the saved impact hex using actual hero Spell Power and Havoc mastery. It requires no Mana, knowledge, book or additional Hero Action, and does not activate Elemental Attunement. |
| **Gurnisson** | **Heavy Battery** | Ballista and Catapult Siege-derived damage terms increase by 25%. Fixed base damage, accuracy, shot count and action budgets are unchanged. |
| **Sorsha** | **Sword and Shield** | After completing an offensive melee attack sequence, Swordsmen and Crusaders gain 40% physical damage reduction until their next Creature Activation. The protection begins after all strikes and retaliations. |
| **Straker** | **Undying** | At the beginning of each combat round, surviving Zombie and Plague Zombie stacks restore up to 100 aggregate HP, healing survivors before restoring casualties. They cannot exceed their battle-start creature count; destroyed stacks do not regenerate. Positive restoration uses the existing Hydra regeneration visual. |
| **Yog** | **Concussive Shot** | Successful ranged or melee attacks by Cyclopes and Cyclops Kings have a 25% chance to Stun the target, forfeiting its next Creature Activation. |
| **Ufretin** | **Runic Endurance** | Dwarves and Battle Dwarves replace their native 20% and 40% Magic Resistance outcomes with equivalent hostile-spell reflection on the ordinary single resistance roll. Normal eligibility and caps apply. Illegal reflection is resisted instead, and reflected spells cannot reflect again. |

### Selected bespoke creature specialties

| Hero | Specialty | Current development effect |
| --- | --- | --- |
| **Edric** | **Aerial Supremacy** | Griffins answer eligible ranged attacks within movement range with a flying melee counter, then return. Each consumes ordinary retaliation availability. Ordinary Griffins have one aerial response per round; Royal Griffins have no additional aerial cap. Their original battlefield position remains occupied. The Beta revises it; see [Castle specialties](#0931-beta-castle-specialties). |
| **Ivor** | **Forest Ambush** | Wood Elves and Grand Elves that Wait before receiving an attack that round become concealed until their delayed activation. Deliberate hostile attacks and single-target spells cannot select them; area effects remain possible. Incoming attacks and outgoing physical creature attacks reveal them. Their first qualifying primary ranged strike gains +5 Luck within ordinary limits. |
| **Fafner** | **Serpent’s Embrace** | Damaging primary Naga and Naga Queen melee attacks, including retaliation, bind the victim against voluntary movement and Teleport until that source’s next activation or death. Different sources’ holds are independent. Cure and Dispel do not remove the physical restraint. |
| **Ignatius** | **Mana Leeches** | Direct physical melee attacks by Imps and Familiars steal up to **1 enemy hero Mana**, draining Mana Buffer first. A multi-strike attack triggers this once; ordinary retaliation counts. Familiars also restore the Mana actually stolen to their hero’s Normal Mana, up to capacity. An empty enemy pool yields nothing. Pre-emptive strikes, collateral damage and spell damage do not count. Familiar spell channeling is unchanged, and earlier saves retain their captured rules. |
| **Tamika** | **Dread Cavalry** | Once per creature activation, Black and Dread Knights that destroy an enemy during their own melee attack may attack a different enemy at **50% damage**, using remaining movement. Normal attacks, Luck, Death Blow and enemy retaliation apply. It grants no new activation, movement refill, Hero Action or Mana, and may be declined. |
| **Vidomina** | **Ghost upgrade / Soul Harvest** | Exclusive Wraith-to-Ghost upgrade. Each actual Ghost stack gains **one temporary Ghost per enemy creature it kills**, including casualties in a surviving enemy stack. Growth lasts only for the combat. Historical Dark Reclaimer heroes keep their Zombie conversion. The selected white-Wraith visual direction preserves poses and ground shadow; artwork remains provisional. |
| **Ajit** | **Paralyzing Gaze** | Damaging primary Beholder and Evil Eye ranged attacks suppress the victim’s next otherwise eligible ordinary retaliation. Repeated hits leave one pending cancellation. Defiant can ignore this physical effect; Cure and Dispel do not remove it. |
| **Bron** | **Petrifying Blood** | The first qualifying enemy physical melee damage against each Basilisk or Greater Basilisk stack each round attempts the native Basilisk petrification effect on its attacker. It retains the native chance, resistance and eligibility rules rather than guaranteeing petrification. |
| **Fiur** | **Living Inferno** | Fire and Plasma Elementals leave burning hexes along voluntary movement, including flight. Damage is **1 Fire damage per creature present when movement begins**; the trail lasts **one round including that round**. Fire Wall immunities and reductions apply, allies can be burned, and existing Fire Wall hexes do not stack. Teleportation, forced movement, deployment and return-after-attack movement leave no trail. |

Hero-specific replacements follow revised captured profiles; historical Dark Reclaimer heroes retain their Zombie conversion. **Intrinsic Soul Harvest counts enemy creatures killed by every actual Ghost, including Ghosts already present in an older save.** Existing saved quantities and temporary growth are not recalculated retroactively. Vidomina’s exclusive upgrade and specialty replacement still depend on her captured profile. Ordinary starting classes, Skills and spellbooks are separate from these effects.

## Affected starts and specialties in 0.88.2

Default Haste starting spells become **Focus Magic**, including Fafner and Cyra. Haste is excluded from current hero spell access; explicit map-authored spellbooks remain authored inventories. **Cyra, Brissa and Terek** specialize in Focus Magic instead of Haste’s Speed effect. **Zubin** specializes in Havoc Fireball and starts with Fireball, Basic Havoc Magic and Basic Bloodrage, with **Stormcaller**.

**Seth** replaces Nimbus's default identity and personal specialty with **Ancient Oaths**. While locally visiting or garrisoned in an owned Necropolis with an upgraded Tomb of Souls, he offers Royal Mummies alongside Wraiths using their existing shared stock and ordinary growth. An unupgraded Tomb grants no special Mummy offer. Existing Mummies, ordinary Wight/Wraith recruitment and existing upgrade paths remain unchanged. His starting Basic Learning and Basic Necromancy, army and spell remain, with **Grave Knowledge** as his starting Basic perk; ordinary Learning XP applies without the former personal XP specialty. Map-authored names, portraits and biographies remain intact. **Thane’s Sage of the Ages** remains distinct from [Wisdom’s Sage](Skills-Magic#wisdom), and applies normally to Prodigy level-ups. The one-perk starting profiles appear in the [hero roster](Hero-Roster); their [resource specialties](Skills-Adventure#estates) remain. The later 32-entry revision is covered in the creature-specialty table above.

## Documented specialty examples

Individual specialties are separate from the faction Skill shared by a town's heroes. These examples show how heroes now develop distinct strengths. A specialty that improves a Skill or perk does not automatically grant it unless explicitly stated.

| Hero | Specialty | Current effect |
| --- | --- | --- |
| **Iona** | **Wheel of Fortune** | Her Genies and Master Genies can Bestow Luck (+3 friendly Luck); Master Genies can also use Turn of Fate (−3 enemy Luck). These choices share the stack's three Wishes charges. |
| **Thane** | **Sage of the Ages** | Starts with Historian and gains an additional +1 Spell Power and +1 Knowledge on each hero level gained. From 0.94.0 Beta 4 the Beta gives +2 and +2; see [Academy specialties](#0940-beta-4-academy-specialties). |
| **Loynis** | **Anointed Champions** | Starts with The Chosen. The Chosen costs 20% less Mana after Wisdom's percentage discount. Round the remaining 80% up, to a minimum of 1 Mana. The Beta replaces it with [Sermon](#0931-beta-castle-specialties). |
| **Inteus** | **Fervor** | Starts with The Chosen. The Chosen lasts 1 additional round, added after its nominal four-round cap. Does not multiply the granted abilities. |
| **Daremyth** | **Fortune's Child** | +1 Luck for every five hero levels: +1 at level 5, +2 at level 10, and so on, subject to ordinary Luck limits. |
| **Serena** | **Arcane Preparation** | With Intelligence active, begins combat with temporary Mana Buffer equal to **25% + 5% per level**, capped at 100%, of Intelligence's extra maximum Mana. Round down, with a minimum of one when positive. Unused Buffer expires after combat; it does not raise Normal Mana capacity. |
| **Halon** | **Unraveler** | Adds 5 percentage points to [Metamagic optional removal chance](Skills-Faction#metamagic): 25% / 35% / 45%, only when the relevant removal perk is owned. Does not improve the core overkill, friendly-fire or retry percentages. Fresh Halon starts with Basic Metamagic and Basic Warcasting, **Unraveling Magic**, and **Dispel** in his spellbook. On the Beta from 0.93.0 to 0.94.0 Beta 3 his specialty was **Spellweaver**: one more Metamagic use per combat; see [Double Cast](Skills-Faction#metamagic-double-cast-beta). From 0.94.0 Beta 4 he has [Nullifying Shot](#0940-beta-4-academy-specialties). |
| **Rion** | **Field Physician** | Improves **Cure healing, including its fixed healing, and First Aid Tent creature healing by 5% per level**, capped at +100%. Does not add repair, resurrection or extra affliction removal. With default equipment, starts with a First Aid Tent. |
| **Malekith** | **Warlock's Formula** | Improves **Spellcraft's Spell Power bonus to direct magical damage by 5% per level**, capped at +100% of that bonus. It does not double the whole spell or improve fixed damage, healing or duration. |
| **Tiva** | **Swamp Seer** | Improves Learning's core XP bonus by **5% per level**, capped at +100% of that bonus. With Learning active, also gains **250 raw XP for each permanent Knowledge or Spell Power point actually received** from a Garden of Revelation, Star Axis, Library of Enlightenment or School of Magic, before ordinary Learning bonuses. Artifacts, temporary effects and level-up gains do not count. |
| **Vidomina — historical captures** | **Dark Reclaimer** | Earlier captured rules only: after ordinary Necromancy conversions, can turn **5% per level of the remaining Skeleton-equivalent value**, capped at 100%, into Zombies at **three equivalents per Zombie**. Requires an owned Necropolis with a built Walking Dead or Zombie dwelling; no dwelling stock is spent. A complete ordinary raise is retained if the enhanced batch cannot fit. |
| **Sanya / Geon** | **Ecumenical Scholar / Occult Scholar** | Both improve Learning's core XP bonus by **5% per level**, capped at +100% of that bonus. Their former extra-spell-count bonuses are removed; [Scholar and Eagle Eye](Skills-Adventure#learning) now learn all eligible spells. On the Beta, Sanya has [Quick Study](#0931-beta-castle-specialties) instead. |

Percentage increases to a Skill's contribution are not the same as percentage increases to the final result. If Learning normally adds 10 XP, a +50% specialty improvement makes that contribution 15 XP; it does not increase the whole experience award by 50%.

Maps can specify different starting armies, Skills and equipment.
