# New Horizons player wiki

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Rules, reference tables and practical explanations for players coming from **Heroes III Complete**.

**0.88.2 Early Access.** [Release notes and installation instructions](https://github.com/thegandalf196/new-horizons/releases/tag/v0.88.2). [SHA-256 checksums](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/SHA256SUMS.txt). **A new game is required:** saves from 0.88.1 and older development builds cannot be loaded. Keep backups and the matching older version for those games.

**Linux x64:** [download the archive](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/New-Horizons-0.88.2-Linux-x64.tar.gz), built from [6d22271d](https://github.com/thegandalf196/new-horizons/tree/6d22271d78b076dbd0039ee1411de1dd05a58348). Its [exact engine/packaging sources](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/New-Horizons-source-6d22271d78b076dbd0039ee1411de1dd05a58348.tar.gz) and [dependency sources](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/New-Horizons-Linux-declared-provider-sources.tar.gz) accompany the package.

**Windows x64:** [download the complete ZIP](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/New-Horizons-Windows-x64-e779bf9837cd.zip), built from [e779bf98](https://github.com/thegandalf196/new-horizons/tree/e779bf9837cdc0d46ef24e0e46a076fd6af700e0). Use its matching [engine/packaging sources](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/New-Horizons-Windows-x64-e779bf9837cd-source.tar.gz) and [dependency sources](https://github.com/thegandalf196/new-horizons/releases/download/v0.88.2/New-Horizons-Windows-x64-e779bf9837cd-dependency-sources.tar.gz). Keep each platform package paired with its own source archives.

Linux gameplay checks cover selected scenarios and interface flows; its archive uses Ubuntu 26.04 system libraries. The Windows full-client build, five CPU helper checks and final package audits passed. Native Windows startup, gameplay, audio and save/reload have not been tested interactively. Some battles and AI turns remain slow. Balance and selected artwork remain provisional.

Current changes include the [Wisdom, Warcasting, Learning and Estates reworks](Skills), [round-point Metamagic and revised faction Skills](Skills-Faction), [affected hero starts and specialties](Heroes#affected-starts-and-specialties-in-0882), and [Leadership-calibrated neutral armies](Progression#development-after-0871). Neutral size defaults to 100% of calibrated counts, while independent recruitment growth remains 50%.

Read the [short gameplay and artwork overview](https://github.com/thegandalf196/new-horizons/blob/main/docs/NEW_HORIZONS_CHANGELOG.md) for the broad comparison. [Downloads and installation instructions](https://github.com/thegandalf196/new-horizons/releases) are supplied with the releases. Your own Heroes III Complete installation is required; original game assets are not included.

## Browse the wiki

| Topic | What you will find |
| --- | --- |
| [Hero progression](Progression) | Attributes, independent per-stack Leadership, Skill ranks, one-per-tier perks and offering probabilities. |
| [Combat rules](Combat) | Hero actions, creature activations, Speed/Initiative, damage reduction, Frozen and Shatter. |
| [Orders](Orders) | All eight Orders, formulas, targets and restrictions. |
| [Town creature roster](Creature-Roster) | All 126 town recruits: combat statistics, costs, growth and Leadership. |
| [Creature abilities and changes](Creatures) | Selected changes to Cabirs, Wisps, Elementals, Griffins and Genies. |
| [Standard hero roster](Hero-Roster) | All 144 authored hero profiles: current classes, starting Skill ranks and perks. |
| [Classes and attributes](Classes) | All 18 classes' starting attributes and fixed per-level growth. |
| [Hero specialties](Heroes) | Selected individual specialty effects and formulas. |
| [Towns and adventure magic](Towns) | Mage Guild I–V, preferred schools, adventure spell prices and daily limits. |
| [Skills and perks](Skills) | All 31 Skills, rank bonuses and all 310 perk alternatives. |
| [Combat spells](Spells) | All 68 ordinary combat spells, with Mana costs, effects, formulas and targeting. |

## Coverage

The Skill/perk and ordinary combat spell rosters are covered in full. Starting Skills and perks are listed for all 144 authored hero profiles, alongside all 18 classes' base attributes and growth. Individual specialty descriptions still cover selected heroes. All 126 ordinary town recruits have statistics and recruitment entries; individual ability notes currently focus on selected changed lines. Town coverage explains Guilds and adventure magic, rather than every building and prerequisite.

Still to add: hero armies, spellbooks/equipment, biographies and the remaining individual specialties; further creature ability descriptions and dwelling construction costs; town-building tables; artifacts; and dedicated siege/war-machine and adventure-control guides. Future systems such as Governors and Caravans are distinguished below.

## Spellbook, reporting and updates

The spellbook shows spell names, Mana costs and hero-adjusted effect summaries;
right-click descriptions explain requirements and formulas. Dedicated quick-save
and quick-load controls complement the existing shortcuts.

Skill, perk, spell, Order and specialty help begins with a plain-language effect summary. An **i** control in persistent help opens formulas and interactions. The hero screen’s hourglass opens **Temporary Effects**, showing active temporary bonuses, their sources and expiry. Spell readouts remain adjusted for the hero; spell help includes the level and schools.

The Adventure Map beetle button and settings **Report a bug** action prepare an
editable GitHub issue draft. Optional sanitized logs and unexpected-exit reports
require review and consent; the game does not submit an issue for you. Read the
[bug-reporting guide](https://github.com/thegandalf196/new-horizons/blob/main/docs/players/Bug_Reporting_Guidelines.md)
before sharing files. Optional release notifications link to newer Windows or
Linux player downloads; downloading and installing remain your choice.

## Save compatibility

**0.88.2 requires a new game.** Saves from 0.88.1 and older development builds cannot be loaded. Keep backups and the matching older version for those games.

## Known issues

Some battles and AI turns remain slow. Updated AI handling covers the revised Skills, payments, recipients and effects; calculation reuse establishes no measured speedup or whole-game decision-quality guarantee.

## Artwork and future systems

Academy's desert setting, Cabirs, turbaned Magi and Wisps accompany the gameplay changes. The interface adds Order controls, six-school spellbook presentation, perk choices and specialty icons. Selected new artwork remains provisional; the [short changelog](https://github.com/thegandalf196/new-horizons/blob/main/docs/NEW_HORIZONS_CHANGELOG.md) summarizes the visual changes.

Governors, regional administration and Caravans are future systems. They are not active mechanics described by this guide.

Thanks to Matrix4767 for feedback on Leadership, Necromancy and perks.
