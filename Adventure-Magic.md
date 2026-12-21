# Adventure Magic

[Wiki home](Home) · [Spells](Spells) · [Towns](Towns) · [Progression](Progression)

Adventure spells help your hero travel across the map. The five spells below are fixed **Mage Guild purchases**, separate from the random combat spell selection and its six schools. This page describes **Stable 0.94.3**; the costs and unlock tiers are unchanged since 0.88.1.

## How to acquire them

1. Build the matching Mage Guild level in a town you own. Every faction can build Guild I–V.
2. In that town, open the Mage Guild's **Adventure Spell unlocks** list and buy the spell. Your kingdom pays the listed Gold and resources once to unlock it permanently **in that town**.
3. Visit the town with a hero who has a spellbook. Eligible visiting heroes learn its unlocked adventure spells without another purchase.

**No Magic School rank or Wisdom is required.** An unlocked spell is shared by eligible visitors to that town, rather than being bought separately for each hero. Scenario bans still apply, and the hero must visit a town owned by their own player to learn through this Guild unlock.

## Spells and costs

Mana is paid when casting; the unlock price is a separate town purchase. “Each rare resource” means **Mercury, Sulfur, Crystal and Gems**.

| Spell | Effect | Required Guild | Mana | Town unlock price |
| --- | --- | --- | --- | --- |
| **Summon Boat** | Bring the nearest available unoccupied boat to an adjacent legal water tile; no new boat is created. | I | 20 | 2,500 Gold + 1 of each rare resource |
| **Water Walk** | Walk across water until the end of the day; finish on legal land. | II | 30 | 5,000 Gold + 2 of each rare resource |
| **Town Portal** | Return to your nearest controlled town and spend all remaining Movement; you cannot choose another destination. | III | 50 | 10,000 Gold + 4 of each rare resource |
| **Fly** | Fly across terrain and water until the end of the day; finish at a legal landing. | IV | 60 | 15,000 Gold + 6 of each rare resource |
| **Dimension Door** | Teleport to a visible legal tile within 8 tiles on the same map level and spend all remaining Movement. | V | 80 | 25,000 Gold + 10 of each rare resource |

## One adventure spell per hero each day

Each hero has **one shared daily cast across all five spells**. Casting Water Walk therefore also uses that hero's opportunity to cast Town Portal, Fly or Dimension Door that day. The opportunity returns at the start of the next day; another hero has their own allowance.

You need access to the spell and enough Mana. Town Portal and Dimension Door also require remaining Movement. The spellbook shows the hero's current Mana cost and whether the daily cast is still available.

## Details and restrictions

- **Summon Boat:** cast from land and select an adjacent visible, unblocked water tile without another visitable object. An existing unoccupied boat must be available; the spell does not create one. Its ordinary success roll still applies.
- **Water Walk and Fly:** movement still costs Movement points, and crossing difficult terrain or water can cost more. These spells do not permit ending the day stranded over water or an invalid landing. They also respect protected map barriers.
- **Town Portal:** only your own controlled towns enter the destination pool. The nearest town is selected before checking whether its visiting-hero space is occupied; an occupied nearest town prevents the cast rather than redirecting it to a farther one. The ordinary casting check requires at least 300 Movement, or 200 with Expert casting mastery granted by another effect; a completed cast spends all remaining Movement.
- **Dimension Door:** you need some remaining Movement. The destination must be visible, clear, within range and on the same surface or underground level. It cannot move between land and water or cross protected map barriers. A completed cast spends all remaining Movement.
- **Costs and artifacts:** Wisdom does not discount these fixed adventure Mana costs. Boots of Levitation grant Water Walk access at **20 Mana**, and Angel Wings grant Fly access at **40 Mana**; the daily allowance, legal destinations and scenario restrictions still apply.
- **Failed attempts:** a canceled or rejected cast does not use the daily allowance. An accepted Summon Boat attempt that fails its success roll still spends its Mana and daily cast.

The ordinary combat-school learning requirements and Spell Power formulas belong in [Magic and spells](Spells#learning-and-casting).

## Reference

Costs and unlock tiers come from the [0.88.1 adventure spell configuration](https://github.com/thegandalf196/new-horizons/blob/415c6fbdb2d7684ea07a438dfc8e1e9acfa861fd/config/newHorizonsMagic.json). Learning and artifact costs follow the [released hero spell rules](https://github.com/thegandalf196/new-horizons/blob/415c6fbdb2d7684ea07a438dfc8e1e9acfa861fd/lib/mapObjects/CGHeroInstance.cpp); the [released adventure spell implementation](https://github.com/thegandalf196/new-horizons/tree/415c6fbdb2d7684ea07a438dfc8e1e9acfa861fd/lib/spells/adventure) defines casting and destinations.
