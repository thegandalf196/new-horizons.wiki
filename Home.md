# New Horizons player wiki

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Rules, reference tables and practical explanations for players coming from **Heroes III Complete**.

Questions, feedback and bug reports are welcome on the [New Horizons Discord server](https://discord.gg/SqYw5DEvsf).

## Stable and Beta

New Horizons has two release tracks. Choose one as the launcher's **Version track**.

| Track | Current version | What it is |
| --- | --- | --- |
| **Stable** | [**0.95.0**](https://github.com/thegandalf196/new-horizons/releases/tag/v0.95.0) | The ordinary release. It contains everything from the 0.93, 0.94 and 0.95 versions listed below, and these pages describe it. 0.95.0 reworks the computer players. It writes save format **1214** and reads **1209** and later: saves from 0.94.x load, and saves from 0.92.x do not. See [Save compatibility](#save-compatibility). The previous Stable release was [0.94.3](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.3). |
| **Beta** | [**0.96.0 Beta 2**](https://github.com/thegandalf196/new-horizons/releases/tag/v0.96.0-beta.2) (`0.96.0-beta.2`) | The current prerelease. It brings a new Knight, [Lady Hortenilla](Heroes#lady-hortenilla), and computer players that assemble combined artifacts. With Beta 1 it gives every hero [two outfits](Progression#two-outfits), new rules for [Movement, vision and travel from items](Progression#movement-vision-and-travel-from-items), and leaves creatures over a [Hard Leadership](Progression#leadership-modes) limit outside the battle. Additions are marked **since 0.96.0 Beta 1** or **since 0.96.0 Beta 2** on these pages. It writes save format **1216**, the same as Beta 1, and reads **1209** and later; a game saved in it does not open in 0.95.0 or earlier. The Beta track installs beside Stable and keeps its own saves and settings. |

The earlier betas revised faction hero specialties. Later betas add regional systems.

- **0.93.0** added Metamagic’s [Double Cast](Skills-Faction#metamagic), [Consecrated Arms prayers chosen when the Order is issued](Skills-Faction#choosing-a-prayer), and Sylvan Tactics 4.1.
- **0.93.1** gave [Castle’s heroes their revised specialties and starts](Heroes#castle-specialties) and activated [twelve more creature specialties](Heroes#other-creature-specialties).
- **0.94.0 Beta 1** gives [Rampart's heroes their revised specialties](Heroes#rampart-specialties), with new starting perks for Aeris and Clancy, and [animates Academy's town screen](Towns#academy-town-screen).
- **0.94.0 Beta 2** turns [Sylvan Tactics into Ambush](Skills-Faction#ambush), reworks the [skill odds and perk windows](Progression#skills-and-perk-tiers), adds school emblems to [Mage Guild scrolls](Towns#mage-guilds-and-preferred-schools) and names a spell’s element in its [help](Spells).
- **0.94.0 Beta 3** fixes the Windows launcher of Beta 1 and Beta 2, which stopped before opening its window. The game is the same as Beta 2.
- **0.94.0 Beta 4** gives [Academy's heroes their revised specialties](Heroes#academy-specialties), adds the new [Warcasting Skill](Skills-Magic#warcasting) and renames the old one **Spell-Forge**, lets Castle heroes [pick an Order's prayer in the spellbook](Skills-Faction#choosing-a-prayer), makes the [level-up window](Progression#skills-and-perk-tiers) smaller, lets **Q** end a battle with autocombat during its intro, and makes quick combat and computer turns faster.
- **0.94.0 Beta 5** adds [Day's March](Progression#days-march): troops keep the share of the day's march they have left when they pass from hero to hero, so relaying an army through several heroes no longer carries it further in one day.

- **0.94.0 Beta 6** [revises Inferno](Heroes#inferno-specialties) and its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.6) contains the matching packages.

- **0.94.0 Beta 7** [revises Necropolis](Heroes#necropolis-specialties) and its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.7) contains the matching packages.

- **0.94.0 Beta 8** [revises Dungeon](Heroes#dungeon-specialties) and its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.8) contains the matching packages.

- **0.94.0 Beta 9** [revises Stronghold](Heroes#stronghold-specialties) and its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.9) contains the matching packages.

- **0.94.0 Beta 10** [revises Fortress](Heroes#fortress-specialties) and its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.10) contains the matching packages.

- **0.94.0 Beta 11** [revises Conflux](Heroes#conflux-specialties) and its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.11) contains the matching packages.

- **0.94.0 Beta 12** adds [field healing that restores fallen creatures and faction Ammo Carts and First Aid Tents](Combat#field-healing-and-faction-equipment), the [Quartermaster Skill](Skills-Martial#quartermaster) with its Supply rating, [Astral’s Spell Sculptor and the new hero Vulnavia](Heroes#vulnavia-and-other-hero-changes) and a [battle round limit](Combat#battle-round-limit). Its companion [prerelease](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.12) contains the matching packages.

- **0.94.0 Beta 13** adds caravans for reinforcing towns from friendly garrisons and owned dwellings. [Beta 13 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.94.0-beta.13/docs/NEW_HORIZONS_CHANGELOG.md#0940-beta13)
- **0.94.0 Beta 14** adds [governors and regional projects](Towns#governors-and-regional-projects), town spell research and daily resource income on the adventure map.
- **0.94.0 Beta 15** adds the Governor project picker, restores vacant-town reminders and lowers the [first Tavern hire](Towns#tavern-recruitment) to 1,000 Gold in fresh matches.
- **0.94.0 Beta 16** adds Town Levels, town specializations, governor XP from town development and portable Buffer Mana from Cisterns.
- **0.94.0 Beta 17** shows the next-level Leadership increase in the hero window and adds the `nhnoleadership` chat toggle.
- **0.94.0 Beta 19** adds the **NH Options** lobby tab (Leadership modes, then named Off, Soft and Hard; Town Development, March and Caravans toggles), **Elemental Tides** for Conflux (with shooting Air Elementals), the Conflux **Faerie** and **Elemental Nexus**, **Secret Tunnel** sorties, battlefield hit-marker **Ammo Carts** and **First Aid Tents** with all nine faction Cart effects and nine faction Tent actions, revised **Quartermaster** perks, casualty-restoring **Regeneration**, **Elandris** and monthly House of Wisdom restocks, expanded Governor projects and faction programs, a simplified Town Governor window, and the unpublished Beta 18 Windows launcher update fix.
- **0.94.0 Beta 20** gives every town name a thematic specialization and adds the town Special Buildings button. **0.94.0 Beta 21** introduces the New Horizons AI and Terek's **Mens Sana in Corpore Sano**.
- **0.94.0 Beta 22** loads saves from Beta 18 and earlier again (Betas 19 to 21 refused them) and writes save format **1205**. The New Horizons AI plays every computer side, and the in-game Battle AI choice is gone. Heroes always start with their full army and war machine. Ammo Carts and First Aid Tents start with 4 hit markers plus 2 per 20 Supply, and a melee strike removes 2. [**Fleetfoot**](Skills-Faction#ambush) gives +1 Speed after each Wait. Authority is hidden when Leadership is Off. The NH Options tab has a **Use as default** checkbox.
- **0.94.0 Beta 23** rebuilds combat statistics. Every creature has a **Melee Attack** and a **Ranged Attack**, and shooters no longer lose half their damage in melee. **Melee, Ranged and Magic Resistance** each reduce damage of their kind by a percentage; sources add up to a cap of 50%. No spell is rejected any more: Magic Resistance shrinks spell damage and hostile effects instead. Monks, Zealots, Magi, Liches and their upgrades fire a [**Magic Shot**](Creatures#combat-statistics-and-resistances), Golems and Wisps have **Spell Grounding**, and the Power Lich is renamed Archlich. Beta 23 writes and reads only save format **1209**, so saves from earlier betas do not load.
- **0.94.0 Beta 24** loads Beta 23 saves (format **1209**). A protection against an element is now [Magic Resistance against that element](Creatures#combat-statistics-and-resistances), and only the highest resistance counts for a hit. The creature window adds an **Elemental Resistances** panel and Melee and Ranged Attack rows. Efreets join the Fire family, Cabirs regain Fire Protection and Water Weakness, and Armageddon pierces immunities, so immune stacks take half. Forecasts and the battle log explain Mirror Scales, Spell Grounding and element immunities.
- **0.94.0 Beta 25** loads Beta 23 and Beta 24 saves (format **1209**). Hovering an attack or aiming a damaging spell shows **casualty badges** on the battlefield, and attack and volley forecasts now count every blow, Luck, First Strike, retaliation and Counterfire, after-hit chances, reactions (Fire Shield, Life Drain, Vampirism, Death Stare, breath, clouds, chain lightning, Cleave), and approach-path hazards (Overwatch, Fire Wall, moats, Land Mines, Quicksand, Skirmisher). Burn Away and Frost Mantle now require a hit, Embalmer's Pavilion fumes and the battle AI respect Magic Resistance and Mirror Scales, eleven hero specialties are renamed for clarity, and computer heroes now clear blocking guards when nothing else remains.
- **0.94.0 Beta 26** loads Beta 23, Beta 24 and Beta 25 saves (writes format **1211**, minimum **1209**). Combat uses **Unified Activation and Holding** (Wait before moving; moving with no other closing action ends in basic Defend; Defending without moving is Holding, which enables hold-your-ground skills, perks and specialties and shows the new Holding icon and queue badge). Every shooter has a hard numeric **Range** with half damage beyond `ceil(Range / 2)`, **Focus Magic** grants Ranged Attack, ordinary ammo, Range 6 if none, and Magic Shot (upgrading existing Magic Shot to **Superior Magic Shot** with +15% Magic Penetration), Pegasi become **Priestess / Archpriestess** (Range 3 Magic Shot flyers), and leaving an enemy's adjacent hex during travel (voluntary moves, Force Arrow pushes, Implosion pulls, Confusion, Berserk) provokes an **Attack of Opportunity** (with Skirmisher, Veiled Movement, creature exceptions, and Opportunist renamed **Lucky Break**).

- **Stable 0.94.0** brings all of the above to the Stable track. It loads saves from Beta 23 to Beta 26 and adds fixes made after Beta 26: red Plasma Elementals on every platform, only legal actions offered after a unit has moved, battlefield outlines for full-damage (green) and half-damage (yellow) shots and for hexes where leaving draws an Attack of Opportunity (dashed red), the sword-raise shot of Priestesses and Archpriestesses, the corrected text of Ajit's Mutated Brood, and Warden in inherited biographies. [0.94.0 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.94.0/docs/NEW_HORIZONS_CHANGELOG.md#0940--released-2026-12-20)
- **Stable 0.94.1** replaces the range outlines with coloured **firing marks** on each hex the active shooter could shoot at (green for a full-strength shot, yellow for a reduced one, grey where no shot is possible), adds two battle options, **Show firing range** and **Show attacks of opportunity**, that turn the firing marks and the dashed red attack-of-opportunity outlines on or off, and shows **Range** as a row below Shots in the creature window (`8/4` = up to 8 hexes, full strength up to 4; a single number means no distance penalty within Range; `-` means no ranged attack). Priestesses and Archpriestesses use the Monk's and the Zealot's shot sounds. It keeps save format 1211. [0.94.1 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.94.1/docs/NEW_HORIZONS_CHANGELOG.md)
- **Stable 0.94.2** replaces Fortress's Bulwark of the Mire with [Handling of Hazardous Beasts](Skills-Faction#handling-of-hazardous-beasts): each rank teaches Fortress creatures abilities of their own (Cannibalism, Caudal Autotomy and Parasitism at Basic; Living Stone, Death Incarnate and Oviposition at Advanced; Immortal Flesh at Expert), with ten new perks. Bron starts with Healthy Specimens and Broghild with Natural Venom; Merist's Hydras have Immortal Flesh from Advanced; Tazar's Holdout gives Holding stacks Melee and Ranged Resistance. In the [Shroud of Nighon](Skills-Faction#shroud-of-nighon), Permanent Shadow replaces Vanish and Encircled Doom's text says plainly how the sides around the target count. The launcher opens on the track, Stable or Beta, that you last pressed Play on, as long as that track is installed. Medusae gazing through the Umbral Obelisk no longer draw a pale line to the target. It writes save format **1212**; saves from 0.94.0 and 0.94.1 load. Bulwark of the Mire and Vanish are recorded in the [Graveyard](Graveyard-of-Discarded-Ideas). [0.94.2 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.94.2/docs/NEW_HORIZONS_CHANGELOG.md)
- **Stable 0.94.3** makes **Capped** [Leadership](Progression#leadership-modes) the default for new games (it was Restrained; saved games keep their mode), renames the modes **Unlimited**, **Restrained** and **Capped** (they were Off, Soft and Hard; the rules are unchanged) and adds a **Restore defaults** button to the NH Options tab. In [Handling of Hazardous Beasts](Skills-Faction#handling-of-hazardous-beasts), Cannibalism is an action: Gnolls devour a corpse in reach and regain 30% of the dead stack's Health (45% with Frenzied Appetite); an eaten corpse cannot be raised in or after the battle, flies brooding in it still hatch, and Survival of the Fittest still counts your own eaten creatures. An infested stack shows **Infested** on its creature card, the infested dead give 30% of their Health per infesting stack (was 10%), and the Caudal Autotomy and Oviposition cards show their state. Fortress's Tent, the Witch's Hut, is renamed **Mire Coven Lodge**; the adventure-map Witch Hut keeps its name. The combat AI counts every attack of opportunity along its path, and a shooter held in melee may step away. The battle [Orders window](Orders) is a framed dialog with Order cards; on screens of 1216×714 or larger the hero exchange window shows both heroes in full, with a column between them that swaps or moves troops and artifacts in one click. The launcher opens on the release artwork with a large Play button and has a **Discord** link beside What's new. It keeps save format **1212**. [0.94.3 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.94.3/docs/NEW_HORIZONS_CHANGELOG.md)
- **0.95.0 Beta 1** and **Stable 0.95.0** rework the computer players on the map and in battle. They write save format **1214** and read **1209** and later. [0.95.0 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.95.0/docs/NEW_HORIZONS_CHANGELOG.md)
- **0.96.0 Beta 1** adds [two outfits for each hero](Progression#two-outfits) and new rules for [Movement, vision and travel from items](Progression#movement-vision-and-travel-from-items), repairs twelve artifacts that did nothing or too little, and keeps creatures over a [Hard Leadership](Progression#leadership-modes) limit outside the battle. The Leadership modes are named Unlimited, **Soft** and **Hard** again. It writes save format **1216**. [0.96.0 Beta 1 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.96.0-beta.1/docs/NEW_HORIZONS_CHANGELOG.md)
- **0.96.0 Beta 2** puts [Lady Hortenilla](Heroes#lady-hortenilla) in the place of Sir Mullich. Computer players assemble combined artifacts and wear them, their turns are a little shorter, and a new day starts sooner. The Leadership mode Unlimited is named **Off** again. The hero window shows the frame of an empty fifth miscellaneous slot and long hero names whole; the creature window shows the Initiative of the battle and gives the elemental Orbs a card only on creatures that cast a spell of the element. It keeps save format **1216**. [0.96.0 Beta 2 changelog](https://github.com/thegandalf196/new-horizons/blob/v0.96.0-beta.2/docs/NEW_HORIZONS_CHANGELOG.md)

See the [Beta changelog](https://github.com/thegandalf196/new-horizons/blob/v0.94.0-beta.26/docs/NEW_HORIZONS_CHANGELOG.md#0940-beta26--released-2026-12-19) and [releases](https://github.com/thegandalf196/new-horizons/releases) for packages and installation instructions.

Betas are numbered like **0.94.0 Beta 1** (version `0.94.0-beta.1`, tag `v0.94.0-beta.1`); the next betas are Beta 2, Beta 3 and so on. Launchers in 0.93.1 and earlier packages cannot read these numbers, so they do not offer 0.94.0 Beta 1: [download it](https://github.com/thegandalf196/new-horizons/releases) once, and its launcher finds the next betas as usual. The 0.93.0 and 0.93.1 betas used the old numbering, and their launcher still says **Stable**. **Windows players on 0.94.0 Beta 1 or Beta 2:** that launcher does not open, so [download the newest Beta](https://github.com/thegandalf196/new-horizons/releases) once and extract it; your Beta saves stay where they are. On Linux, a Beta 1 or Beta 2 launcher offers the newest beta on the Beta track as usual. Beta 3 and later launchers offer the newest beta on the Beta track. A 0.94.0 Beta download opens on **Beta**. The first time a Beta start creates the Beta saves folder, it copies your saves into it; your Stable saves are not moved or changed. Since 0.94.2 the launcher opens on the track, Stable or Beta, that you last pressed Play on, as long as that track is installed; selecting a track without playing changes nothing, and with nothing remembered it opens on the download's own track.

## Previous Stable versions

The previous Stable release was **0.94.3**. Before it came **0.94.2**, which gave Fortress [Handling of Hazardous Beasts](Skills-Faction#handling-of-hazardous-beasts) and the Shroud of Nighon Permanent Shadow; 0.94.1 and 0.94.0 came earlier, as listed above. Before the 0.94 line, Stable was 0.92.8.

Stable 0.92.8 kept the 0.92.3 rules. Versions 0.92.4 to 0.92.8 added faster Quick Combat, interface and launcher improvements (including the Version track) and fixes. Vidomina pays the normal Wight-to-Wraith upgrade price for each Wraith she converts into a Ghost.

The 0.92.x rules that the 0.94 line replaced, such as random [Consecrated Arms](Skills-Faction#consecrated-arms) prayers, passive Metamagic and the mixed Sylvan Tactics perk pool, are recorded in the [Graveyard of Discarded Ideas](Graveyard-of-Discarded-Ideas). Stable still has [four fixed level-up offers with one advancement](Progression#skills-and-perk-tiers) and [daily Movement growth](Progression#daily-movement-growth). Fresh default heroes have [two Basic Skills, one authored Basic perk and a spellbook](Hero-Roster). Windows `Setup.exe` remains available for choosing the original Heroes III assets.

Current rules include [Leadership modes and unrestricted slots](Progression#leadership-and-unrestricted-army-slots), [Authority, Warfare and Discipline](Skills-Martial), the [hero specialties](Heroes), [Magic Arrow Overcharge](Spells-Sorcery#magic-arrow-overcharge), and [Conflux Elemental Tides](Skills-Faction#elemental-tides). Neutral size defaults to 100% of ordinary map-generated counts, with no Leadership calibration; recruitment growth defaults to 50%.

Some battles and AI turns remain slow. Balance and selected artwork remain provisional.

Read the [short gameplay and artwork overview](https://github.com/thegandalf196/new-horizons/blob/main/docs/NEW_HORIZONS_CHANGELOG.md) for the broad comparison. [Downloads and installation instructions](https://github.com/thegandalf196/new-horizons/releases) are supplied with the releases. Your own Heroes III Complete installation is required; original game assets are not included.

The historical 0.91.1 corrective update added [Veyra/Orun and the five Conflux portrait pairs](Heroes#conflux-identities-and-portraits), alongside the complete [Water/Ice graphical replacements](Creatures#the-four-elemental-lines-become-elite). That release retained the 0.91 Leadership system and save format 1159; its historical compatibility statements do not apply to current saves.

## Progression and Estates

The current rules use [four fixed level-up offers and one advancement](Progression#skills-and-perk-tiers). Choose one Skill rank or one perk from the offered parent's complete next eligible tier. Each Skill permits **one Basic, one Advanced and one Expert perk**, acquired separately in order. Fresh defaults start with one authored Basic perk and a spellbook, without an initial perk prompt. External teachers grant their supported ranks without automatic perks.

Revised [Estates](Skills-Adventure#estates) covers resource rewards, protected mine defenders, Hall income and shared economy pricing. [Sorcery](Spells-Sorcery) now includes Focus Magic's charged ranged enhancement, Forced Recall and Force Lance; [Metamagic](Skills-Faction#metamagic) lets the hero cast a second, different spell right after the first a limited number of times per combat. Castle’s [Consecrated Arms](Skills-Faction#consecrated-arms) lets you choose one of six prayers, and the one stack that receives it, when you issue an Order. The spellbook's Prayers bookmark explains them without casting them. Numerical test values remain provisional.

## Browse the wiki

| Topic | What you will find |
| --- | --- |
| [Hero progression](Progression) | Attributes, Leadership efficiency, unrestricted slots and four-offer progression and current save requirements. |
| [Combat rules](Combat) | Hero actions, creature activations, Speed/Initiative, damage reduction, Frozen and Shatter. |
| [Orders](Orders) | All eight Orders, formulas, targets and restrictions. |
| [Town creature roster](Creature-Roster) | All 127 town recruits: combat statistics, costs, growth and categories. |
| [Creature abilities and changes](Creatures) | Selected changes to Cabirs, Wisps, Elementals, Griffins and Genies. |
| [Standard hero roster](Hero-Roster) | All 144 authored hero profiles: current classes, two Basic starting Skills and one authored Basic perk. |
| [Classes and attributes](Classes) | All 18 classes' starting attributes and fixed per-level growth. |
| [Hero specialties](Heroes) | Selected individual specialty effects and formulas. |
| [Towns and adventure magic](Towns) | Mage Guild I–V, preferred schools, adventure spell prices and daily limits. |
| [Skills and perks](Skills) | All 34 Skills, rank bonuses and all 340 perk alternatives. |
| [Combat spells](Spells) | All 68 ordinary combat spells, with Mana costs, effects, formulas and targeting. |
| [Graveyard of discarded ideas](Graveyard-of-Discarded-Ideas) | Skills, perks, spells and specialties that were removed or replaced, with the versions that had them and why they left. |

## Coverage

The Skill/perk and ordinary combat spell rosters are covered in full. Starting Skills and their one-perk defaults are listed for all 144 authored hero profiles, alongside all 18 classes' base attributes and growth. Individual specialty descriptions still cover selected heroes. All 127 ordinary town recruits have statistics and recruitment entries; individual ability notes currently focus on selected changed lines. Town coverage explains Guilds and adventure magic, rather than every building and prerequisite.

Still to add: hero armies, spellbooks/equipment, most biographies and the remaining individual specialties; further creature ability descriptions and dwelling construction costs; town-building tables; artifacts; and dedicated siege/war-machine and adventure-control guides.

## Spellbook, reporting and updates

The spellbook shows spell names, Mana costs and hero-adjusted effect summaries;
right-click descriptions explain requirements and formulas. Castle heroes also have a **Prayers** bookmark listing the six Consecrated Arms prayers. Clicking an entry opens its explanation; it does not cast a spell or spend Mana or a Hero Action. Dedicated quick-save
and quick-load controls complement the existing shortcuts.

Skill, perk, spell, Order and specialty help begins with a plain-language effect summary. An **i** control in persistent help opens formulas and interactions. The hero screen’s hourglass opens **Temporary Effects**, showing active temporary bonuses, their sources and expiry. Spell readouts remain adjusted for the hero; spell help includes the level and schools.

The Adventure Map beetle button and settings **Report a bug** action prepare an
editable GitHub issue draft. Optional sanitized logs and unexpected-exit reports
require review and consent; the game does not submit an issue for you. Read the
[bug-reporting guide](https://github.com/thegandalf196/new-horizons/blob/main/docs/players/Bug_Reporting_Guidelines.md)
before sharing files. Optional release notifications link to newer Windows or
Linux player downloads; downloading and installing remain your choice.

Seth replaces Nimbus's default identity with [Ancient Oaths](Heroes), offering [Royal Mummies](Creatures#mummies-and-royal-mummies) from the shared Wraith stock while attending an owned Necropolis with an upgraded Tomb of Souls. Castle's [construction progression](Towns#castle-core-barracks-and-elite-griffin-tower) places the Core Barracks before the Elite Griffin Tower with exchanged building prices.

## Save compatibility

Stable **0.95.0** writes save format **1214** and **0.96.0 Beta 1** and **Beta 2** write **1216**. All of them load formats **1209** and later. A save in format 1216 does not open in 0.95.0 or earlier, and a save in format 1214 does not open in 0.94.3 or earlier.

Stable **0.94.3** writes save format **1212** and loads formats **1209** and later: the saves of Stable 0.94.2 (format 1212), of Stable 0.94.0 and 0.94.1 (format 1211) and of Beta 23 to Beta 26. A saved game keeps the Leadership mode it was started with. A game saved in 0.94.0 or 0.94.1 is converted when it loads: a started game takes the new Fortress Skill, Bulwark of the Mire perks are refunded so their tiers are offered again, and Vanish becomes Permanent Shadow. Saves from 0.92.x and from Beta 22 and earlier do not load: finish a game in progress before updating. Load Game leaves such saves out of its list and asks whether to delete them; choose cancel to keep the files.

The previous Stable line, 0.92.x, wrote save format **1164**, below the minimum readable format 1209, so its saves are refused without conversion. Fresh heroes in new games use the current defaults.

Formats earlier than 1209 are rejected before interpreting their payloads. Rejected files are not converted or rewritten. Keep backups and the matching older version for those campaigns. Keep Beta saves in the Beta track. The initial 0.92.0 package was withdrawn.

Within supported games, saving and loading preserves actual Skills, perks and pending choices. Ordinary saving remains at adventure-map boundaries; this is not a claim of arbitrary running-battle persistence.

## Known issues

Some battles and AI turns remain slow. Updated AI handling covers the revised Skills, payments, recipients and effects; calculation reuse establishes no measured speedup or whole-game decision-quality guarantee.

## Artwork and future systems

Academy's desert setting, Cabirs, turbaned Magi and Wisps accompany the gameplay changes. The interface adds Order controls, six-school spellbook presentation, Castle’s Prayers bookmark, perk choices and specialty icons. Focus Magic has a separate blue ranged projectile and Zealot shot sound; Force Lance shows its strike, held pin and release with a dedicated impact sound. Selected new artwork remains provisional; the [short changelog](https://github.com/thegandalf196/new-horizons/blob/main/docs/NEW_HORIZONS_CHANGELOG.md) summarizes the visual changes.

[Governors and regional administration](Towns#governors-and-regional-projects) and [Caravans](Towns#governors-and-regional-projects) are part of Stable.

Thanks to Matrix4767 for feedback on Leadership, Necromancy and perks.
