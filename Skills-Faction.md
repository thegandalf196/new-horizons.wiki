# Faction Skills

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Each faction shares its Skill between its two hero classes. Academy uses the original Tower faction slot.

## Divine Mandate

**Availability:** Castle heroes only.

Orders automatically attempt a useful beneficial Light spell the hero knows, **free of Mana and additional Hero Actions**. Basic / Advanced / Expert provides **one / two / three successful triggers per combat**, plus **5 / 10 / 15 percentage points** to attribute-derived Order effects. Fixed terms, floors and caps remain.

Select randomly among useful legal known Light blessings, excluding permanent troop restoration. If a single-target spell and its mass counterpart both qualify, keep the mass version. Single-target selection favors Order recipients. If no useful spell exists, no trigger is spent. Ordinary immunity and target restrictions remain, including The Chosen's restriction.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Sacred Command** | Order recipients gain +1 Morale and +1 Luck for the Order's duration. |
| Basic | **Knightly Valor** | Order recipients deal 10% more melee damage for the Order's duration. |
| Basic | **Chaplain's Reserve** | Each successful free Divine Mandate spell restores three Mana. |
| Basic | **Shield of Faith** | Order recipients suffer 10% less damage from enemy attacks for the Order's duration. |
| Advanced | **Righteous Discipline** | Order recipients gain one additional retaliation for the Order's duration. |
| Advanced | **Unwavering Standard** | Order recipients treat negative Morale as zero for the Order's duration. |
| Advanced | **Inspiring Leadership** | Recipients of the free Divine Mandate Light spell gain +2 Speed for the issuing Order's scheduled duration. Initiative is unchanged. |
| Advanced | **Consecrated Arms** | Order recipients ignore 10% of their target's Defense in melee for the Order's duration. |
| Expert | **Mandate of Heaven** | Divine Mandate can trigger two additional free Light spells each combat, for five at Expert rank. |
| Expert | **Divine Fury** | While under an Order, attacks and retaliations have a 10% chance to cast free Holy Wrath using your hero’s current power and mastery. |

Inspiring Leadership follows the issuing Order's scheduled duration on the free spell's recipients. Divine Fury uses the hero's current power and mastery and can trigger from melee, ranged attacks or retaliations while an Order applies; it grants no discretionary action or recursive proc sequence.

## Sylvan Tactics

**Availability:** Rampart heroes only.

**Ranks:** Friendly ordinary creatures gain **+1 / +2 / +3 Initiative**.
This does not increase Luck or Lucky Strike damage. Older versions used different captured Skill and perk effects; older saves require their matching executable.

The following mixed pool remains current in the 0.92.1 development preview.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Fleetfoot** | +1 Speed during each creature's first activation of combat. |
| Basic | **Patient Hunter** | The first attack after Waiting deals +15% damage. |
| Basic | **Dappled Cover** | Waiting creatures take 20% less ranged damage. |
| Basic | **Hunting Pack** | Centaurs and Centaur Captains deal +25% attack damage against targets adjacent to another friendly Rampart creature. The attacker does not count as its own support. |
| Advanced | **Evergreen Blessings** | Your temporary beneficial hero spells last two additional combat rounds on friendly Rampart creatures. Instantaneous, permanent and other duration types are unchanged. |
| Advanced | **Kindred Flame** | Green and Gold Dragon breath attacks do not damage friendly creatures. Normal enemy damage and breath geometry remain. |
| Advanced | **Disruptive Strike** | Melee hits reduce the target's Initiative by 15% until its next activation. |
| Advanced | **Quick Redeployment** | Defending grants +2 Speed during the creature's next activation. |
| Expert | **Perfect Moment** | Positive creature Lucky Strikes deal 3.5 times total normal physical damage. This does not grant Luck, guarantee a trigger or affect hero spell Luck. |
| Expert | **Ancient Accord** | Your beneficial hero spells bypass friendly Rampart creatures' innate spell-level immunity. Artifact and blanket immunities remain effective. |

None of these perks grants an additional action. Disruptive Strike refreshes rather than stacks and ends at the target's next activation.

## Metamagic

**Availability:** Academy (Tower) Wizards and Battle Mages only; this does not include Stronghold's separate Battle Mage class.

Metamagic passively modifies ordinary hero spells across schools. After a damaging spell successfully affects an enemy, it may unravel that recipient's positive temporary magical enchantments. After a buff actually affects a surviving ally, it may cleanse enemy-applied magical curses. Each **logical spell effect** receives one independent check per original cast and recipient; multiple component bonuses are one effect. Rejected or fully resisted spells earn no attempt. Orders, innate traits, equipment, terrain and physical afflictions yield no magical energy; self-authored curses cannot fuel restoration.

| Rank | Removal chance per effect | Arcane Overflow share |
| --- | ---: | ---: |
| Basic | 20% | 25% |
| Advanced | 30% | 50% |
| Expert | 40% | 75% |

Let **M** be the sum of canonical undiscounted Mana costs of effects actually removed from a recipient. Normalize mass spells to their ordinary single-target family, rather than using paid cost or a mass premium. Offensive removal releases a separate **10 × M magical damage** hit; friendly cleansing releases **one shared 15 × M healing/resurrection HP pool**. No additional Spell Power or Spellcraft scaling applies. Restoration can restore creature bodies up to original battle-start strength using usable remains; it cannot restore destroyed remains or turn temporary summons into permanent troops. Failed or protected removal yields nothing. These numerical values are provisional.

**Arcane Overflow** is a core rank effect and uses no perk slot. When an original single-target damaging hero spell defeats its hostile primary stack, transfer 25% / 50% / 75% of the primary hit's excess damage to the nearest other living hostile stack. Measure surplus after normal primary damage processing and Health absorption, before the casualty cap. The secondary hit obeys normal magical defenses. Resolve once per original cast: no chains, repeat spills, extra casts or Hero Actions. Area, chain, mass and global spells do not qualify. Removal discharge and other secondary damage cannot supply Overflow.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Conserved Formula** | Refund the actual Mana paid for a valid single-target spell completely resisted by its sole recipient. The Hero Action remains spent. No refund for cancellation, invalid targets, partial effects, absorption or damage reduced to zero. Combined refunds never exceed actual payment. |
| Basic | **Mana Recycling** | Recover Mana from magical effects actually removed during your cast. Once per original cast, refund min(floor(total normalized removed Mana / 4), floor(actual Mana paid / 2)), respecting Mana capacity and the combined payment cap. Free casts refund zero. |
| Basic | **Disruptive Casting** | Actual spell damage removes the target's ordinary Defend bonus after the hit. Retaliation, spent actions, Wait and unrelated Orders remain unchanged. |
| Basic | **Purging Formula** | A successful buff also removes one supported physical affliction from each actual friendly recipient. Physical removal releases no Metamagic energy. No additional target or selector is introduced. |
| Advanced | **Spell Sculpting** | Your damaging hero spells deal no damage to friendly creatures. Includes area, chain and global damage and your owned spell-created hazards; unrelated terrain, enemy spells and ordinary attacks are unchanged. |
| Advanced | **Hex Weaving** | Successful non-damaging hostile hero spells also unravel temporary enemy enchantments. Uses the same rank-based chance, one attempt per logical effect and separate 10 damage per removed Mana discharge. It cannot recurse. |
| Advanced | **Widen Spell** | Eligible centrally aimed area spells affect one additional hex ring, without extra Mana cost. Excludes single-target spells, lines, cones, chains, global or mass spells, and persistent battlefield fields. Force Lance remains single-target. |
| Advanced | **Matterbreaker** | Damaging area spells destroy ordinary physical obstacles intersecting their affected area. Adds no radius, fortification damage, magical-object removal, explosion or permission to target illegal empty hexes. |
| Expert | **Magical Memory** | A spell family actually removed by Metamagic cannot be reapplied to that same recipient for the rest of combat. Applies to cleansed allied curses and stripped enemy enchantments, including their single and mass variants, regardless of later caster. Does not block unrelated damage or extend durations. |
| Expert | **Arcane Rupture** | Metamagic's separate discharge bypasses magical protection and damage reduction. The discharge remains 10 damage per removed Mana. Original spell admission, resistance and damage remain unchanged; a fully resisted spell cannot earn a discharge. |

Chain revisits, multiple damage packets, damage-over-time ticks and triggered payouts never create extra removal attempts or recursion. All combined Mana refunds are capped by the original cast's actual payment. There is no point meter, ward, extra casting action or optional modifier selector.

Halon's **Unraveler** specialty adds **five percentage points to removal chance only**: 25% / 35% / 45%. It does not improve Overflow. Arcane Rupture bypasses defenses only for the separate removal discharge, never for Overflow or the original spell. Halon starts with Basic Metamagic and Warcasting and no perks.

## Shroud of Nighon

**Availability:** Dungeon heroes only.

**Ranks:** Ghost Walk lets friendly stacks pass through occupied creature hexes, but not finish on them. Flanking melee damage gains **+25% / +40% / +60%**; at Expert, flanking melee attacks also prevent normal retaliation.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Veiled Movement** | Ghost Walk movement does not trigger explicitly movement-based reaction attacks. |
| Basic | **Backstab** | A melee attack from the target's rear-facing side gains an additional +15% damage. |
| Basic | **Shadow Hex** | Your hero deals +15% spell damage to flanked enemies. |
| Basic | **Shadow Assault** | The first flanking attack against each enemy stack ignores 25% Creature Defense. |
| Advanced | **No Escape** | After suffering a flanking melee attack, the target loses 2 Speed until its next activation. |
| Advanced | **Evasive Shroud** | After making a flanking attack, the attacker receives 15% physical damage reduction until its next activation. |
| Advanced | **Deep Flank** | Friendly ranged attacks against a target currently attacked from at least two distinct melee sides gain half the Shroud's current flanking damage bonus. |
| Advanced | **Exposed Weakness** | Flanking melee hits make enemies take +20% damage from your hero’s spells until their next activation; this adds to Shadow Hex. |
| Expert | **Encircled Doom** | Each additional distinct melee attack side beyond the first adds +10% damage to the Shroud flanking attack. |
| Expert | **Vanish** | After destroying an enemy with a flanking melee attack, the attacker may move up to half its Speed. It gains no additional attack. |

## Demonic Gating

**Availability:** Inferno heroes only.

An original eligible Inferno stack may **spend its creature activation once per combat** to open a Gate within three hexes. Basic allows Core stacks; Advanced adds Elite; Expert adds Champion. Same-type, same-upgrade reinforcements arrive at the start of the next round: **floor(30% of the original stack's current count), minimum one**. No reserve troops are consumed.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Swift Gate** | Gated reinforcements arrive at the end of the current round instead of the beginning of the next round. |
| Basic | **Wide Gate** | Gate placement range increases from three to five hexes. |
| Basic | **Hellfire Arrival** | Arriving reinforcements deal Fire damage equal to 15% of their current total HP, divided evenly among adjacent enemy stacks. |
| Basic | **Reinforced Gate** | Arriving reinforcements gain a combat-long shield worth 20% of their total HP; it cannot be healed or resurrected. |
| Advanced | **Infernal Onslaught** | Gated creatures deal 15% more damage with normal attacks and retaliations for the rest of combat. This does not increase Hellfire Arrival damage. |
| Advanced | **Infernal Beacon** | A Gate adjacent to another friendly Inferno stack grants its reinforcements +2 Initiative during their first round in which they can act. |
| Advanced | **Hellstride** | Gated creatures gain +2 Speed for the rest of combat. Initiative is unchanged. |
| Advanced | **Infernal Discipline** | Gated stacks treat negative Morale as zero throughout combat. |
| Expert | **Master Gate** | The first Gate opened each combat does not spend its originating stack's activation; that stack proceeds with its normal activation. |
| Expert | **Endless Legion** | Gated reinforcements equal 50% of their originating stack's current creatures instead of 30%, rounded down with a minimum of one. |

Choose an empty legal deployment position. Arrivals use normal control and their casualties do not reduce the originating stack. They disappear after combat, cannot Gate, and grant no permanent troops or resources. Reinforced Gate's temporary HP is consumed before creature HP; it creates no creatures and cannot be healed or resurrected.

## Necromancy

**Availability:** Necropolis heroes only.

**Ranks:** Raise permanent Skeletons from **10% / 20% / 30%** of eligible enemy casualties after victory. Commanded Skeletons and Skeleton Warriors require **50% / 60% / 70% less Leadership**; all other raising eligibility remains unchanged.

Necromancy discounts apply to every commanded Skeleton-family stack. Requirements round upward with a minimum of one; base45 becomes23/18/14 by rank, or5 with Lord of the Dead. Authority and Necromancy feed the same Leadership-efficiency formula. Raising retains the ordinary seven-slot destination rules and legitimate overflow handling.

Choose **one perk from each tier**. The pool contains **four Basic, four Advanced and two Expert alternatives**.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Grave Knowledge** | After victory, restore 35% of this hero's own eligible fallen Skeletons and Skeleton Warriors in their original forms, rounded down separately for each form. Destroyed remains, summoned creatures and clones are excluded. This recovery does not count as newly raised creatures for Soul Drinker. |
| Basic | **Boneward** | Skeletons and Skeleton Warriors commanded by this hero gain 50% Magic Resistance against eligible hostile spells. This is a chance to resist the spell, not damage reduction. |
| Basic | **Soul Drinker** | After victory, recover 1 Mana for each new Skeleton or Skeleton Warrior raised by Necromancy, up to 30 Mana per battle. Zombies and Grave Knowledge recovery do not count. |
| Basic | **Death March** | Skeletons and Skeleton Warriors commanded by this hero gain +2 Speed. Initiative is unchanged. |
| Advanced | **Bone and Steel** | Skeletons raised by Necromancy are raised as their upgraded form when the appropriate Necropolis upgrade is available to the player. |
| Advanced | **Bone Collector** | Necromancy raises 25% more new Skeletons and Skeleton Warriors, rounded down. Grave Knowledge recovery is unchanged. |
| Advanced | **Graveplate** | Skeletons and Skeleton Warriors commanded by this hero take 20% less physical damage. |
| Advanced | **Dead Man's Luck** | Skeletons and Skeleton Warriors commanded by this hero gain +3 Luck, subject to the normal Luck limit. |
| Expert | **Tomb Guard** | Skeletons and Skeleton Warriors commanded by this hero strike twice when making a normal melee attack. Retaliations are unchanged. Multiple Double Strike effects do not add more strikes. |
| Expert | **Lord of the Dead** | Skeletons and Skeleton Warriors receive a 90% total Leadership Requirement reduction, replacing the rank discount. Round upward, minimum one; no maximum-HP bonus. |

Grave Knowledge returns the original Skeleton or Skeleton Warrior form; Bone and Steel does not upgrade recovered Skeletons. Its recovery is separate from fresh raising and grants no Soul Drinker Mana.

These perks no longer raise Zombies, Wights or Bone Dragons. New Vidomina captures instead use the [exclusive Ghost upgrade](Heroes#creature-specialties); her historical Dark Reclaimer captures retain their independent Zombie conversion. Older games must be continued with their matching version; 0.89.2 does not convert them.

## Bloodrage

**Availability:** Stronghold heroes only.

**Ranks:** Each non-summoned stack destroyed adds **+5% / +8% / +12% damage** to surviving friendly stacks, up to **+20% / +40% / +60%** in total.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **First Blood** | The first qualifying stack destroyed in each combat grants three Bloodrage increments instead of one. |
| Basic | **Blood Scent** | When attacking an enemy below 50% maximum HP, treat Bloodrage as two increments higher for that attack. |
| Basic | **War Drums** | Begin each combat with one Bloodrage increment already active. |
| Basic | **Rage Through Pain** | The first time a friendly stack takes damage, that stack gains two personal Bloodrage increments for the rest of combat. |
| Advanced | **Slayer** | Destroying an Elite or Champion stack grants two Bloodrage increments. |
| Advanced | **Unrelenting** | At half of the current Bloodrage cap or higher, friendly stacks gain +1 Speed. |
| Advanced | **Berserker** | At half of the current Bloodrage cap or higher, friendly stacks gain one additional retaliation. |
| Advanced | **Fury Unbound** | While at least one Bloodrage increment is active, friendly stacks treat negative Morale as 0. |
| Expert | **Avatar of Rage** | Friendly creature attacks ignore 5% Creature Defense per Bloodrage increment, up to 25%. |
| Expert | **Endless Bloodshed** | Increase Bloodrage's maximum damage cap by 20 percentage points. |

## Bulwark of the Mire

**Availability:** Fortress heroes only.

**Ranks:** While Defending, gain physical damage reduction of **5% + 0.10% × Hero Defense / 7.5% + 0.15% × Hero Defense / 10% + 0.20% × Hero Defense** until the next activation. The first melee attacker suffers a pre-emptive hit at **50% / 75% / 100%** normal damage. At Advanced/Expert, reflect **25% / 50%** of melee physical damage actually received after reductions.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Mireborn** | On swamp or rough terrain, Bulwark grants an additional 5 percentage points of physical damage reduction. |
| Basic | **Thick Hide** | Bulwark's damage reflection also applies to ranged physical creature damage at half its normal reflection percentage. |
| Basic | **Bog Ambush** | Bulwark's pre-emptive attack gains +25 percentage points of normal damage, capped at 100%. |
| Basic | **Toxic Spines** | Once per Defending Bulwark stack per round, the first melee enemy damaged by its reflection is Poisoned. Base damage is reflected HP damage ÷ 4, rounded down, minimum 1. Its next three activations take base damage, 1.5× base rounded down, then 2× base. An equal or stronger application replaces and restarts it; weaker ones are ignored. Cure removes it; Dispel does not. |
| Advanced | **Deep Bulwark** | A stack currently benefiting from Bulwark cannot be forcibly displaced by non-magical effects. |
| Advanced | **Swamp Renewal** | At the beginning of the next activation after Defending, a surviving Bulwark stack restores 10% of physical creature damage suffered while Defending; casualties are not restored. |
| Advanced | **Mire Grip** | A melee attacker that damages a Bulwark stack loses 2 Speed until its next activation. |
| Advanced | **Shared Cover** | Adjacent friendly stacks that are also Defending receive half of this hero's Bulwark damage-reduction bonus. |
| Expert | **Immovable** | While Defending, the first physical creature attack against each Bulwark stack each round deals an additional 25% less final damage. |
| Expert | **Vengeful Mire** | Increase Bulwark's melee damage-reflection percentage by +25 percentage points, to a maximum of 75%. |

## Elemental Attunement

**Availability:** Conflux heroes only.

Successfully casting a Fire-, Water-, Air- or Earth-tagged **hero spell** Attunes the matching Elemental family for the rest of combat. The families are Fire/Energy, Water/Ice, Air/Storm and Earth/Magma. Firebirds and Phoenixes qualify after **any** element is activated, once rather than once per element. These tags are separate from the six spell schools; an untagged spell does not activate Attunement. Beneficial and control spells can qualify without dealing damage. Creature spells and automatic secondary casts do not activate it.

**Ranks:** Attuned creatures deal **+20% / +30% / +40% attack and retaliation damage**. Repeating an element does not stack the bonus or refill retaliation; eligible later arrivals inherit the active element. The Skill creates no death-replacement creatures or extra activations.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Magma Weapons** | Attuned creatures deal an additional +20 percentage points of melee attack and retaliation damage. |
| Basic | **Storm Bolts** | Attuned creatures deal an additional +20 percentage points of ranged attack damage. |
| Basic | **Elemental Conduit** | Your hero's damaging spells deal 15% more damage. |
| Basic | **Water Veil** | Attuned creatures take 20% less magical damage from spells. |
| Advanced | **Greater Essence** | Your Elementals, Firebirds and Phoenixes gain 25% maximum HP. |
| Advanced | **Stonebound Magic** | All friendly creatures take 0.25% less physical damage per point of your hero's final Spell Power, capped at 15%. |
| Advanced | **Primal Vigilance** | Attuned creatures gain one additional retaliation per round. |
| Advanced | **Elemental Cataclysm** | Your hero's elemental area-damage spells deal 25% more damage. |
| Expert | **Primordial Host** | Your Elementals, Firebirds and Phoenixes deal +15% direct creature-attack and retaliation damage. |
| Expert | **Perfect Convergence** | Increase your hero's actual Spell Power by 25%. |

Magma Weapons and Storm Bolts add to rank damage: at Expert, the matching attack type gains +60% in total. Water Veil is spell-damage protection, not a resistance chance. Greater Essence and Primordial Host work without Attunement. **Primordial Host is now +15% direct creature-attack damage**, replacing its former Leadership discount; it does not grant Assimilation to Firebirds or Phoenixes. Its qualifying families are the four Elemental lines and those two birds, not Wisps or every non-living creature.

Stonebound Magic uses final hero Spell Power: 20 gives 5% physical reduction; 60 reaches the 15% cap. It combines multiplicatively with independent protection. Primal Vigilance adds one ordinary retaliation without restoring already spent opportunities. Elemental Cataclysm requires an elemental **area-damage** spell; chains or multiple targets alone do not qualify. Conduit and Cataclysm add to +40% where both apply. Perfect Convergence raises actual Spell Power once, so ordinary Spell Power calculations, including Stonebound Magic, see the increase.

[All Skills](Skills) · [Progression and offering rules](Progression#skills-and-perk-tiers)
