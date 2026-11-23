# New Horizons player wiki

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Rules, reference tables and practical explanations for players coming from **Heroes III Complete**.

These pages describe **0.92.3**, using save format **1164**. Existing supported saves retain their captured rules; the revised starting profiles apply to fresh heroes. See [releases](https://github.com/thegandalf196/new-horizons/releases) for available packages, installation instructions and validation limits.

Version 0.92.3 corrects [Arcane Overflow](Skills-Faction#metamagic) for ordinary spell targeting, updates [Halon’s starting perk and spell](Hero-Roster#academy), and improves [town administration](Towns#estates-and-town-economy), creature status icons and the Prayers catalogue. It retains [four fixed level-up offers with one advancement](Progression#skills-and-perk-tiers), revised [Estates](Skills-Adventure#estates), and the mixed [Sylvan Tactics perk pool](Skills-Faction#sylvan-tactics). Fresh default heroes have [two Basic Skills, one authored Basic perk and a spellbook](Hero-Roster); [daily Movement growth](Progression#daily-movement-growth) remains. Windows `Setup.exe` remains available for choosing the original Heroes III assets.

Current rules include [Leadership efficiency and unrestricted slots](Progression#leadership-and-unrestricted-army-slots), [Authority, Warfare and Discipline](Skills-Martial), the [32-entry hero-specialty revision](Heroes#creature-specialties), [Magic Arrow Overcharge](Spells-Sorcery#magic-arrow-overcharge), and [Conflux Elemental Attunement](Skills-Faction#elemental-attunement). Neutral size defaults to 100% of ordinary map-generated counts, with no Leadership calibration; independent recruitment growth remains 50%.

The [Fast / Full quick-combat selector](Combat#quick-combat-ai) introduced in 0.89.1 remains a search-quality/performance choice. Some battles and AI turns remain slow. Balance and selected artwork remain provisional.

Read the [short gameplay and artwork overview](https://github.com/thegandalf196/new-horizons/blob/main/docs/NEW_HORIZONS_CHANGELOG.md) for the broad comparison. [Downloads and installation instructions](https://github.com/thegandalf196/new-horizons/releases) are supplied with the releases. Your own Heroes III Complete installation is required; original game assets are not included.

The historical 0.91.1 corrective update added [Veyra/Orun and the five Conflux portrait pairs](Heroes#conflux-identities-and-portraits), alongside the complete [Water/Ice graphical replacements](Creatures#the-four-elemental-lines-become-elite). That release retained the 0.91 Leadership system and save format 1159; its historical compatibility statements do not apply to the current format-1164 rules.

## Progression and Estates

The current rules use [four fixed level-up offers and one advancement](Progression#skills-and-perk-tiers). Choose one Skill rank or one perk from the offered parent's complete next eligible tier. Each Skill permits **one Basic, one Advanced and one Expert perk**, acquired separately in order. Fresh defaults start with one authored Basic perk and a spellbook, without an initial perk prompt. External teachers grant their supported ranks without automatic perks.

Revised [Estates](Skills-Adventure#estates) covers resource rewards, protected mine defenders, remote town stewardship and shared economy pricing. [Sorcery](Spells-Sorcery) now includes Focus Magic's charged ranged enhancement, Forced Recall and Force Lance; [Metamagic](Skills-Faction#metamagic) combines overkill transfer, friendly-fire reduction and debuff retries, with optional removal perks. Castle's [Consecrated Arms](Skills-Faction#consecrated-arms) grants one of six prayers automatically to an Order's recipients. The spellbook's Prayers bookmark explains them without casting them. Numerical test values remain provisional.

## Browse the wiki

| Topic | What you will find |
| --- | --- |
| [Hero progression](Progression) | Attributes, Leadership efficiency, unrestricted slots and four-offer progression and current save requirements. |
| [Combat rules](Combat) | Hero actions, creature activations, Speed/Initiative, damage reduction, Frozen and Shatter. |
| [Orders](Orders) | All eight Orders, formulas, targets and restrictions. |
| [Town creature roster](Creature-Roster) | All 126 town recruits: combat statistics, costs, growth and categories. |
| [Creature abilities and changes](Creatures) | Selected changes to Cabirs, Wisps, Elementals, Griffins and Genies. |
| [Standard hero roster](Hero-Roster) | All 144 authored hero profiles: current classes, two Basic starting Skills and one authored Basic perk. |
| [Classes and attributes](Classes) | All 18 classes' starting attributes and fixed per-level growth. |
| [Hero specialties](Heroes) | Selected individual specialty effects and formulas. |
| [Towns and adventure magic](Towns) | Mage Guild I–V, preferred schools, adventure spell prices and daily limits. |
| [Skills and perks](Skills) | All 32 Skills, rank bonuses and all 320 perk alternatives. |
| [Combat spells](Spells) | All 68 ordinary combat spells, with Mana costs, effects, formulas and targeting. |
| [Graveyard of discarded ideas](Graveyard-of-Discarded-Ideas) | Skills, perks, spells and specialties that were removed or replaced, with the versions that had them and why they left. |

## Coverage

The Skill/perk and ordinary combat spell rosters are covered in full. Starting Skills and their one-perk defaults are listed for all 144 authored hero profiles, alongside all 18 classes' base attributes and growth. Individual specialty descriptions still cover selected heroes. All 126 ordinary town recruits have statistics and recruitment entries; individual ability notes currently focus on selected changed lines. Town coverage explains Guilds and adventure magic, rather than every building and prerequisite.

Still to add: hero armies, spellbooks/equipment, most biographies and the remaining individual specialties; further creature ability descriptions and dwelling construction costs; town-building tables; artifacts; and dedicated siege/war-machine and adventure-control guides. Future systems such as Governors and Caravans are distinguished below.

## Spellbook, reporting and updates

The spellbook shows spell names, Mana costs and hero-adjusted effect summaries;
right-click descriptions explain requirements and formulas. Castle heroes also have a **Prayers** bookmark listing the six automatic Consecrated Arms effects. Clicking an entry opens its explanation; it does not cast a spell or spend Mana or a Hero Action. Dedicated quick-save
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

Version **0.92.3** writes save format **1164** and accepts supported saves in that format. Existing saves retain their captured starting policy and earned development: loading a 0.92.1 hero does not add the new starting perk or spellbook, reset choices or change its captured rules. Fresh heroes in new games use the 0.92.3 defaults.

Formats earlier than 1164 are rejected before interpreting their payloads. Rejected files are not converted, deleted or rewritten. Keep backups and the matching older version for those campaigns. The initial 0.92.0 package was withdrawn.

Within supported games, saving and loading preserves actual Skills, perks and pending choices. Ordinary saving remains at adventure-map boundaries; this is not a claim of arbitrary running-battle persistence.

## Known issues

Some battles and AI turns remain slow. Updated AI handling covers the revised Skills, payments, recipients and effects; calculation reuse establishes no measured speedup or whole-game decision-quality guarantee.

## Artwork and future systems

Academy's desert setting, Cabirs, turbaned Magi and Wisps accompany the gameplay changes. The interface adds Order controls, six-school spellbook presentation, Castle’s Prayers bookmark, perk choices and specialty icons. Focus Magic has a separate blue ranged projectile and Zealot shot sound; Force Lance shows its strike, held pin and release with a dedicated impact sound. Selected new artwork remains provisional; the [short changelog](https://github.com/thegandalf196/new-horizons/blob/main/docs/NEW_HORIZONS_CHANGELOG.md) summarizes the visual changes.

Governors, regional administration and Caravans are future systems. They are not active mechanics described by this guide.

Thanks to Matrix4767 for feedback on Leadership, Necromancy and perks.
