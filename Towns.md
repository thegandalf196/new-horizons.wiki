# Towns, Mage Guilds and adventure magic

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

This chapter covers all nine towns' favored schools, universal Mage Guild levels, the five adventure spell unlocks and Castle's Core/Elite construction progression. Other towns' full building prices, prerequisite graphs and unique buildings are not yet documented here.

## Mage Guilds and preferred schools

Every town can build Mage Guild I–V, including Castle, Stronghold and Fortress. Towns favor the following pairs; a preference is not a promise that every spell in that school will appear in a particular Guild.

| Town | Favored schools |
| --- | --- |
| Castle | Light, Sorcery |
| Rampart | Nature, Light |
| Academy | Sorcery, Havoc |
| Inferno | Chaos, Havoc |
| Necropolis | Shadow, Sorcery |
| Dungeon | Havoc, Shadow |
| Stronghold | Chaos, Nature |
| Fortress | Nature, Shadow |
| Conflux | Havoc, Nature |

Mage Guild scrolls show a small school emblem under each spell; a spell of two schools shows both.

## Academy town screen

Six Academy town structures are animated: the Blacksmith's drawbridge door, windmill sails, smoke and window glow; the Workshop's turning wheel at both levels; the Grail's swaying airship; and the Golem Factory's cogwheel, chain, gears and steam, with pumps on the upgraded factory. Their hover outlines and click areas follow the moving parts. Buildings, prices and requirements are unchanged.

## Castle: Core Barracks and Elite Griffin Tower

Castle's construction row places the **Barracks** before the **Griffin Tower**, with each upgraded dwelling paired with its base. Swordsmen and Crusaders are Core; Griffins and Royal Griffins are Elite. The Castle preview opened by right-clicking the town selection also lists Swordsmen before Griffins. Building identities, town-screen artwork, recruited creature lines and Griffin Bastion growth bindings are unchanged.

These are listed construction costs before hero discounts; unlisted resources cost zero.

| Building | Gold | Ore | Crystal | Requirements |
| --- | ---: | ---: | ---: | --- |
| Barracks | 1,000 | 5 | 0 | Guardhouse |
| Upgraded Barracks | 1,000 | 5 | 0 | Barracks |
| Griffin Tower | 2,000 | 5 | 0 | Barracks and Blacksmith |
| Upgraded Griffin Tower | 2,000 | 5 | 5 | Griffin Tower |

The Monastery retains its Mage Guild I, Barracks and Blacksmith requirements. The Stables retain their Barracks and Blacksmith requirements. Moving the Blacksmith gate out of the early Barracks therefore does not advance those unrelated buildings. This construction graph is an experimental progression interpretation; it grants no army-slot permission or creature-count limit.

## Governors and regional projects

Matches use governors unless **Town Development** is turned off on the New
Game **NH Options** tab. Click a town's
portrait to manage the office. The crown is yellow when the town has a
governor and red when the office is vacant. An appointed hero can travel freely.
At dawn, the hero earns administrative experience, advances eligible projects
and grants governor benefits while inside the town's jurisdiction. Enable
**Show town jurisdiction** in Adventure Options or press **Shift+J** to see
the selected town's boundary.

**Commission Project** groups offers under Terrain,
Economic, Military, Magic, Logistics and Faction. Each offer shows its effect
and, where applicable, the target and next rank. Right-click to see the full
cost and work estimate. A town can work on one project at a time. To add
a combat spell to the town's teaching list, open the Mage Guild workbench and
choose **Commission Research**. The guild retains its existing spells.

The **Steward Reminder** is enabled by default. It warns before
ending the turn when a town is vacant and an eligible hero is available. The
message says whether that hero needs to enter town to be appointed.

Towns display a **Town Level**. Higher-tier buildings can require town
development alongside their building prerequisites; hover the Town Level to see
how buildings and governor experience apply. Every town name grants a thematic
**specialization** with local benefits: hover the town's name to see it, and
click the name to open the specialization panel or rename an owned town. The
town screen's **Special Buildings** button, beside the Caravan button, opens the
town's built interactive and visiting unique buildings.

**Caravans** move recruited creatures and town garrisons between friendly
towns. A town's Caravan button opens Dwellings, Towns and In Transit.

With Town Development off, towns have no governors, Town Levels, town
specializations, jurisdictions or governor projects, and Halls earn and cost
the classic Heroes III amounts. The **Caravans** checkbox on NH Options turns
caravans off for a match in the same way. Both are on by default and stay
fixed for the whole match.

## Tavern recruitment

Each player's first paid Tavern hire costs
**1,000 Gold**, with later hires at **2,500 Gold**. This applies in town and at
adventure map Taverns. Starting heroes and free acquisitions leave the discount
available.

## Estates and town economy

These pages describe **Stable 0.94.3**. See [releases](https://github.com/thegandalf196/new-horizons/releases) for available packages, download instructions and validation limits.

While any of your active heroes has [Stewardship](Skills-Adventure#estates), every Village Hall, Town Hall, City Hall and Capitol in your kingdom produces 20% more Gold; holders do not stack. A [governor](#governors-and-regional-projects) contributes 500 Gold per day, or 1,000 with Stewardship. Right-click the town's income to see its sources, including its Hall, governor and active projects. The remote steward of 0.92.x is [retired](Graveyard-of-Discarded-Ideas#estates).

Recruitment prices, maximum-affordable counts and purchases use the same [Conscription accounting](Skills-Adventure#estates): direct recruitment into a qualifying hero's army shares the kingdom's cumulative 10% discount remainder for each resource. Town upper-army recruitment uses its garrison hero; a visitor does not discount a town army without one. War Machine artifact purchases do not qualify. Transfers and generated dwelling stock do not receive a recruitment discount.

Architect requires a qualifying hero physically visiting or garrisoned when construction is bought; governing the town from elsewhere is not enough. Gold, Wood and Ore cost **ceil(normal × 0.80)**, with precious resources unchanged. Multiple holders do not stack, and normal prerequisites and daily construction limits apply. Construction previews and payment use the same quote.

Merchant Prince counts two additional Marketplaces for ordinary kingdom exchange rates regardless of hero location. Multiple holders do not stack; normal trade access, rate caps and fixed-rate exceptions remain. Decentralization raises the kingdom's Capitol allowance from **one to two**, preserving all other construction requirements. Losing qualification leaves existing Capitols intact and restricts further construction to the current allowance. No perk grants a free building.

Conflux’s House of Wisdom remains a spell-scroll shop. The [University teaching rules](Progression#skills-and-perk-tiers) describe ordinary University objects.

## Adventure spells

Build the required Mage Guild level, then buy a permanent adventure-spell unlock for that town. Visiting eligible heroes with spellbooks learn its unlocked spells.

The [Adventure Magic reference](Adventure-Magic) contains the single current table of all five unlock prices, Mana costs, spell effects and daily-cast restrictions.

Combat spell effects belong in the [six-school spell reference](Spells). The [creature chapter](Creatures) describes the documented Academy and Conflux roster changes.
