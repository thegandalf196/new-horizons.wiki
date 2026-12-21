# Adventure and fortune Skills

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

## Logistics

**Availability:** All heroes.

**Ranks:** Adventure Movement increases by **10% / 20% / 30%**.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Pathfinding** | Difficult-terrain movement penalties are reduced by 50%. |
| Basic | **Navigation** | Sea Movement increases by 25%, and embark/disembark Movement costs are halved. |
| Basic | **Scouting** | Adventure-map sight radius increases by 5 hexes. |
| Basic | **Forced March** | Once per day after exhausting normal Movement, gain additional Movement equal to 10% of maximum Movement. The army begins its next combat that day with -1 Morale during round 1. |
| Advanced | **Roadmaster** | Movement cost while travelling on roads is reduced by an additional 25% relative to the normal road cost. |
| Advanced | **Mountaineer** | Rough and Subterranean terrain impose no additional movement penalty. Impassable Rock remains impassable; other terrain penalties are unchanged. |
| Advanced | **Rapid Embarkation** | Embarking or disembarking costs only 10% of maximum daily Movement. |
| Advanced | **Pursuit March** | After winning a combat, recover 10% of maximum daily Movement. Once per day. |
| Expert | **Wayfarer** | Passable terrain can never cost more than 125% of its base clear-terrain movement cost. |
| Expert | **Master Logistician** | Up to 15% of unused Movement at the end of a day carries over to the next day. |

## Diplomacy

**Availability:** All heroes.

**Ranks:** Eligible neutral stacks may offer to join if their Army Value is no more than **25% / 50% / 75%** of your current army's value. Joining normally costs their ordinary recruitment Gold; the ordinary seven-slot army limit still applies. Leadership affects attack efficiency rather than admission.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Negotiator** | Increase the Diplomacy joining threshold by 15 percentage points. |
| Basic | **Peacemaker** | The first eligible neutral stack encountered each week that would otherwise initiate combat instead allows the hero to pass without fighting and remains on the map. The hero may still deliberately attack it through the ordinary encounter interaction. |
| Basic | **Envoy** | From up to 5 hexes away, reveal whether a visible neutral stack is willing to negotiate and the gold required if it joins. |
| Basic | **Mercenary Captain** | Creatures recruited through Diplomacy gain +1 Morale for their first three combats under this hero. |
| Advanced | **Common Cause** | Neutral creatures of the hero's faction count as half their normal Army Value when checking the Diplomacy threshold. |
| Advanced | **Tribute** | Once per week, the first eligible neutral stack that refuses to join automatically accepts Gold equal to its normal recruitment value and leaves the map if the kingdom can pay that amount. If the treasury is insufficient, normal combat rules apply. |
| Advanced | **Loyal Mercenaries** | Creatures recruited through Diplomacy do not contribute to mixed-faction Morale penalties while commanded by this hero. |
| Advanced | **Recruitment Pact** | After successfully recruiting a neutral stack, the next neutral stack contacted within 7 days is treated as 15% lower Army Value for the joining threshold. |
| Expert | **Grand Diplomat** | Increase the Diplomacy joining threshold by a further 25 percentage points, to a maximum of 100% of the hero's Army Value. |
| Expert | **Legendary Reputation** | Once per calendar month, the first eligible neutral stack that qualifies to join through Diplomacy joins without a gold payment. |

## Estates

These pages describe **Stable 0.94.2**. See [releases](https://github.com/thegandalf196/new-horizons/releases) for available packages, download instructions and validation limits.

**Availability:** All heroes.

**Ranks:** Each active hero grants **125 / 250 / 500 Gold daily**, total rather than cumulative. Independent resource specialties remain unchanged; Lord Haart's [Well Connected](Heroes) is a separate recruitment discount. A [governor](Towns#governors-and-regional-projects) with Estates adds **15% / 30% / 45%** of base work to mine development, hiring mine guards and jurisdiction expansion at each eligible dawn.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Tax Collector** | This visiting hero's immediate Gold/resource location rewards gain 50%, rounded down separately for each resource bonus. |
| Basic | **Supervisor** | Owned Sawmills and Ore Pits produce 3 Wood or Ore daily instead of 2; kingdom-wide and nonstacking. |
| Basic | **Mercenary Company** | Every owned mine gains Rogues each normal week equal to the highest qualifying active hero's level, up to three times that level in Company defenders. |
| Basic | **Merchant Prince** | The kingdom trades as though it owned two additional Marketplaces, regardless of the holder's location; nonstacking. |
| Advanced | **Stewardship** | Your kingdom's Halls (Village Hall, Town Hall, City Hall and Capitol) produce 20% more Gold, rounded down; nonstacking. A governor with Stewardship contributes 1,000 Gold per day instead of 500 during active governor service, before income modifiers. |
| Advanced | **Conscription** | Direct recruitment into this hero's army receives an exact cumulative 10% discount for every resource, with fractions carried forward across the kingdom. |
| Advanced | **Architect** | Construction in an owned town with this hero physically visiting or garrisoned costs 20% less Gold, Wood and Ore; round each final component up. |
| Advanced | **Hoarder** | This hero's first eligible successful artifact purchase each normal week costs half its Gold price, rounded up. |
| Expert | **Decentralization** | While any active qualifying hero remains, the kingdom may build up to two Capitols instead of one; nonstacking. |
| Expert | **Alchemist** | At each normal weekly production event, the kingdom gains 3 Mercury, 3 Sulfur, 3 Crystal and 3 Gems; nonstacking. |

Active economic holders are owned map heroes, including garrisoned heroes; tavern, pool, dead and non-owned heroes do not count. Supervisor, Merchant Prince, Stewardship, Decentralization and Alchemist do not stack between holders. Supervisor preserves other production modifiers. Merchant Prince changes ordinary exchange rates without creating buildings; normal access, rate caps and explicitly fixed rates remain.

**Tax Collector** adds **floor(base / 2)** to each positive immediate location reward: 3 becomes 4. On Gold/Experience choices, only chosen Gold qualifies. Mines, daily income, refunds, trades and purchases are excluded; ordinary object visit limits remain.

**Mercenary Company** uses the highest qualifying level, never the sum of holders' levels. Its Rogues are actual mine defenders in ordinary battles and cannot be collected, transferred, moved to heroes or sold. They remain when qualification ends, but growth stops. Capture removes the previous owner's surviving Company troops. A full mine without room for a Company stack gains no Rogues that week; no replacement troops or collection reserve is created.

**Stewardship** applies while any active owned hero has it. The 20% applies to the Hall income of the match before the income handicap and appears as its own line in the town income. Any owned hero can be appointed [governor](Towns#governors-and-regional-projects) of a town; the perk raises that governor's daily contribution from 500 to 1,000 Gold. With **Town Development** turned off in NH Options, towns have no governors or stewards and skill and perk descriptions drop their Governor effects.

**Conscription** applies normal recruitment prices first, then carries an independent discount remainder for each of the seven resources across all qualifying heroes in the kingdom. For an eligible base transaction B and previously accumulated eligible base cost T, the discount is **floor((T + B) / 10) − floor(T / 10)**. Only successful purchases advance this accounting. Previews, cancellations, failures, transfers, dwelling growth and free recruitment do not. With fresh accounting, a 75-Gold creature costs 68 then 67 Gold; ten cost 675 whether bought together or separately. Ten eligible creatures costing one rare resource each consume nine. Save/load preserves the accounting. Town upper-army recruitment follows its garrison hero; an unaccompanied town army receives no visitor's discount. War Machine artifact purchases do not qualify.

**Architect** checks physical presence when construction is purchased. A governor appointment alone grants no discount. Gold, Wood and Ore cost **ceil(normal × 0.80)**; zero costs and precious resources remain unchanged. Multiple present holders do not stack; normal prerequisites and daily limits remain.

**Hoarder** leaves other resource costs unchanged. Later purchases and all sales use normal prices; failed/canceled purchases and purchases with no Gold cost do not consume the benefit. It resets at the normal weekly boundary and usage survives save/load.

**Decentralization** grants no free building and preserves normal prices, prerequisites, town restrictions and daily limits. Losing qualification leaves existing Capitols intact but prevents further construction above the current allowance. Alchemist has no daily output or separate initial map-start grant.

Fresh defaults give **Supervisor** to Rissa, Calid, Saurug and Grindan; **Tax Collector** to Lord Haart, Jenova, Octavia, Clavius and Damacon; **Merchant Prince** to Sephinroth and Aine; and **Mercenary Company** to the campaign defaults Mutare and Mutare Drake.

## Learning

**Availability:** All heroes.

**Ranks:** Gain **+10% / +20% / +30% Experience**. Philosopher adds 25 percentage points, producing **+35% / +45% / +55%** before other independent modifiers. Learning's experience bonus also increases the administrative XP a [governor](Towns#governors-and-regional-projects) earns on eligible dawns.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Scholar** | Meeting allied heroes teach each other all eligible unknown spells. As governor, the holder adds 20% of base work to spell research at each eligible dawn. |
| Basic | **Historian** | Adventure-map objects whose primary reward is Experience grant 50% more Experience. |
| Basic | **Mentor** | The first lower-level allied hero met each week gains 250 Experience per mentor level. |
| Basic | **Eagle Eye** | After combat, learn all eligible unknown spells cast by the enemy hero. |
| Advanced | **Seasoned Adventurer** | Gain 25% more permanent primary Attributes from training locations. |
| Advanced | **Connoisseur** | At each level-up, reroll one offered secondary Skill once before choosing. |
| Advanced | **Field Study** | Gain 25% more Experience from all combats. |
| Advanced | **Duel Lessons** | After defeating an enemy hero, gain 10% of that hero’s total Experience. |
| Expert | **Prodigy** | Immediately gain three normal hero levels when this perk is acquired. |
| Expert | **Philosopher** | Learning grants an additional 25% Experience. |

**Spell learning:** When either allied meeting hero has Scholar, both teach all eligible permanently known spells to each other. No one-spell or weekly-pair limit remains. Eagle Eye learns all distinct eligible spells cast by the enemy hero, highest level first; its old separate Level 1–3 cap is removed. Normal School and permanent-learning restrictions still apply.

Mentor remains the first lower-level allied hero met each week, for **250 × mentor level** raw Experience before the recipient's normal XP modifiers. Oris's Spirit Teacher specialty increases the Mentor award. Philosopher does not increase Mentor's award or number of recipients. Historian applies to primary-XP adventure objects; Field Study covers all combat XP without a stronger-opponent requirement.

Seasoned Adventurer improves only permanent primary Attribute rewards from training locations. Apply **floor(reward × 1.25)** to each positive reward; temporary bonuses, resources and XP do not qualify. **Connoisseur** lets you replace one offered secondary Skill once at every normal level-up, when a legal replacement exists in that same Skill slot. Under four-offer progression, the other Skill offer and both perk-parent offers stay unchanged; inspecting a pool does not reroll it or grant another advancement. There is no whole-offer or every-third-level reroll.

**Duel Lessons:** After defeating an enemy hero, gain **floor(10% of that hero's total accumulated XP)**. An enemy hero with **20,000 XP grants 2,000 bonus XP**. Snapshot that total before defeat cleanup or removal. Add the raw bonus after ordinary combat XP calculation, without multiplying it again. Your own level cost or remaining gap is irrelevant.

**Prodigy** grants three ordinary level-ups once on acquisition, subject to the normal level cap. Normal stats, choices and level-triggered specialties apply; XP multipliers do not enlarge the grant. Thane's Sage of the Ages therefore keeps its normal Spell Power and Knowledge gains. Sanya's Quick Study and Geon's Mindtap have replaced their former Learning specialties. Seth replaces Nimbus's personal XP specialty with [Ancient Oaths](Heroes), preserving his starting Learning and its ordinary XP bonus.

## Luck

**Availability:** All heroes.

**Ranks:** Your army gains **+1 / +2 / +3 Luck** in total.

Hero Luck checks the original action once. Mirrors and reflections follow that result rather than earning fresh rolls or Mana refunds; later damage from the same spell keeps its original result. Nonpositive hero Luck cannot trigger these hero perks. Heroic Spirit uses positive Morale instead, as described under [Discipline](Skills-Martial#discipline).

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Lucky Break** | After an attack triggers positive Luck, the stack may move up to 2 hexes using its remaining movement. It receives no additional attack. This perk was called Opportunist before 0.94.0. |
| Basic | **Second Chance** | The first negative Luck trigger against the army each combat is ignored. |
| Basic | **Lucky Aim** | A ranged attack that triggers positive Luck ignores 25% of the target's Creature Defense. |
| Basic | **Fortune's Favor** | Positive Lucky Strike damage multipliers increase by +0.25x. |
| Advanced | **Serendipity** | If no friendly positive Luck trigger occurred during the previous round, the first friendly attack of the new round receives +2 Luck for that attack. |
| Advanced | **Lucky Day** | After issuing an Order, positive hero Luck may double the Order's own potency. Duration, targets, activation counts and extra effects from other perks are unchanged. Current chance: 4% per positive Luck point, up to 40%. |
| Advanced | **Erratic Mana** | After casting a paid hero spell, positive hero Luck may refund 50% of the Mana actually spent, rounded down, back to the same Mana pools. A resisted or otherwise negated spell still qualifies. Current chance: 4% per positive Luck point, up to 40%. |
| Advanced | **Chain of Fortune** | Once per round after a friendly positive Luck trigger, the next different friendly stack to attack gains +1 Luck for that attack. |
| Expert | **Druidic Luck** | Positive hero Luck may double a damaging spell's HP and structural damage, including later damage-over-time and zones from that cast. Does not double healing, creature counts or instant kills. Current chance: 4% per positive Luck point, up to 40%. |
| Expert | **Perfect Fortune** | The first eligible attack made by the hero's army each combat triggers positive Luck automatically. |

[All Skills](Skills) · [Progression and offering rules](Progression#skills-and-perk-tiers)
