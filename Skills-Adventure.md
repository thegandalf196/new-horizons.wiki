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

**Availability:** All heroes.

**Ranks:** Each active hero grants **125 / 250 / 500 Gold daily**. Lord Haart's existing specialty still improves only that core income. Independent resource specialties remain.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Tax Collector** | Gain 100 Gold daily per owned town, up to 500 Gold. |
| Basic | **Land Surveyor** | The first mine captured by this hero each week immediately produces three days of normal output. |
| Basic | **Prosperity** | While active, this hero grants 1 Wood and 1 Ore daily. |
| Basic | **Merchant Prince** | A town where this hero resides trades as though you owned two extra Marketplaces. |
| Advanced | **Stewardship** | While stationed in an owned town, this hero grants 250 extra Gold daily. |
| Advanced | **Conscription** | Creatures recruited directly into this hero’s army cost 10% fewer resources. |
| Advanced | **Architect** | Buildings in owned towns where this hero resides cost 20% less Gold, Wood and Ore. |
| Advanced | **Mercenary Company** | Each week, every owned mine gains Rogues equal to this hero’s current level. |
| Expert | **Banking** | Each week, gain 1% of your Gold treasury, up to 1,000 Gold. |
| Expert | **Alchemist** | While active, this hero grants 1 Mercury, Sulfur, Crystal and Gems daily. |

Active economic holders are owned map heroes, including garrisoned heroes; tavern, pool, dead and non-owned heroes do not count. Tax Collector's 500-Gold daily cap is per holder. Merchant Prince adds two virtual Marketplaces once per owned town, even with two holders; Stewardship adds 250 Gold per qualifying visiting or garrison hero separately.

**Conscription** follows the hero who actually receives the recruits, including field dwellings and War Machine purchases. Town upper-army recruitment uses its garrison hero; a visitor cannot discount an army with no garrison hero. Charge **ceil(unit price × count × 0.90)** for each resource. Ten creatures priced at 1 Gold each cost 9 Gold, rather than rounding every unit separately.

**Architect** requires a qualifying visiting or garrison holder in an owned town. Charge **ceil(ordinary cost × 0.80)** for Gold, Wood and Ore only, preserving zero costs and all precious-resource costs. Two holders do not double the discount. Ordinary building requirements and daily limits remain.

At week start, **Mercenary Company** grants each owned mine Rogues equal to its active holders' current levels, adding their contributions. Merge with Rogues or use a free garrison slot; when all seven slots are occupied without Rogues, undelivered guards wait in reserve instead of replacing troops. Native mine-garrison collection and hero Command-slot permissions remain. Pending entitlement clears on ownership loss; recapture does not create a second grant for that mine in the same week.

**Banking** pays each holder from the same pre-income Gold treasury snapshot: **floor(treasury / 100)**, capped at 1,000 Gold per holder, without compounding the holders' awards. Prosperity and Alchemist add daily resources independently of retained hero specialties. Saurug, Sephinroth, Rissa, Calid and Grindan start with **Prosperity** in place of Prospector; their existing resource specialties and other starting choices remain.

## Learning

**Availability:** All heroes.

**Ranks:** Gain **+10% / +20% / +30% Experience**. Philosopher adds 25 percentage points, producing **+35% / +45% / +55%** before other independent modifiers.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Scholar** | Meeting allied heroes teach each other all eligible unknown spells. |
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

Mentor remains the first lower-level allied hero met each week, for **250 × mentor level** raw Experience before the recipient's normal XP modifiers. Oris keeps his Mentor award bonus. Philosopher does not increase Mentor's award or number of recipients. Historian applies to primary-XP adventure objects; Field Study covers all combat XP without a stronger-opponent requirement.

Seasoned Adventurer improves only permanent primary Attribute rewards from training locations. Apply **floor(reward × 1.25)** to each positive reward; temporary bonuses, resources and XP do not qualify. **Connoisseur** lets you replace one offered secondary Skill once at every normal level-up, when a legal replacement exists. The other Skill and perk choices stay unchanged; there is no whole-offer or every-third-level reroll.

**Duel Lessons:** After defeating an enemy hero, gain **floor(10% of that hero's total accumulated XP)**. An enemy hero with **20,000 XP grants 2,000 bonus XP**. Snapshot that total before defeat cleanup or removal. Add the raw bonus after ordinary combat XP calculation, without multiplying it again. Your own level cost or remaining gap is irrelevant.

**Prodigy** grants three ordinary level-ups once on acquisition, subject to the normal level cap. Normal stats, choices and level-triggered specialties apply; XP multipliers do not enlarge the grant. Thane's Sage of the Ages therefore keeps its normal Spell Power and Knowledge gains. Sanya and Geon retain their Learning XP scaling; their extra-spell-count bonuses are removed now that Scholar and Eagle Eye learn all eligible spells. Seth replaces Nimbus's personal XP specialty with [Ancient Oaths](Heroes), preserving his starting Learning and its ordinary XP bonus.

## Luck

**Availability:** All heroes.

**Ranks:** Your army gains **+1 / +2 / +3 Luck** in total.

Hero Luck checks the original action once. Mirrors and reflections follow that result rather than earning fresh rolls or Mana refunds; later damage from the same spell keeps its original result. Nonpositive hero Luck cannot trigger these hero perks. Heroic Spirit uses positive Morale instead, as described under [Discipline](Skills-Martial#discipline).

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Opportunist** | After an attack triggers positive Luck, the stack may move up to 2 hexes using its remaining movement. It receives no additional attack. |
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
