# Faction Skills

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Each faction shares its Skill between its two hero classes.

These are the faction Skill rules for **Stable 0.94.3**. See [Save compatibility](Home#save-compatibility) for the saves this version loads, and the [Graveyard of Discarded Ideas](Graveyard-of-Discarded-Ideas) for the faction Skills and perks that these rules replaced.

## Consecrated Arms

**Availability:** Castle heroes only. This replaces Divine Mandate.

Each committed Order grants **one prayer you choose to one stack you choose**, without an extra Hero Action or Mana payment. Choosing is optional: an Order issued without a prayer still takes effect. Rejected or canceled Orders grant nothing. This Skill casts no Light spell, consults no known-spell list, has no invocation-charge pool and adds no attribute-derived Order bonus. See [Choosing a prayer](#choosing-a-prayer) for the steps and the eligible stacks.

**Faith = current Spell Power + current Knowledge.** Prayer duration is **min(4, 2 + floor(Faith / 150)) rounds**. Basic / Advanced / Expert adds **0 / 50 / 100 flat potency Faith**, affecting strength but not duration. Different prayers coexist; repeating a prayer refreshes it without duplicate strength or shield refill. The numerical values remain provisional.

Castle heroes have a **Prayers** bookmark beside the spellbook’s school bookmarks. Its main page shows all six prayers and a single Faith value in the spellbook’s regular typography. Left-click an entry for its hero-adjusted strength and duration, or right-click for a popup. Outside an Order, opening an entry does not cast anything. A granted prayer's icon appears on the recipient’s creature-information card, labelled **Hero**. Dispel leaves these Order-granted effects in place.

Let **P** denote potency Faith:

| Prayer | Effect |
| --- | --- |
| **Divine Purpose** | Morale, Luck and Speed each gain min(3, 1 + floor(P / 150)); ordinary caps and creature eligibility remain. |
| **Dauntless Assault** | Retaliation provoked by the recipient's melee attack deals min(60%, 20% + 0.10 percentage points × P) less damage. This is not general protection. |
| **Steadfast Soul** | Adds min(25%, 10% + 0.05 percentage points × P) [Magic Resistance](Creatures). It reduces magical damage and weakens or shortens hostile effects; it never rejects a spell. |
| **Vicarious Redemption** | After damage resolves, actual creature deaths in the blessed stack create shield equal to min(50%, 10% + 0.10 percentage points × P) of their maximum HP. Stored shield is capped at 20% of combat-start maximum HP. It absorbs later physical and magical damage and expires with the prayer. It cannot save an eliminated stack, absorb the triggering hit, heal or resurrect; shield absorption creates no new shield. |
| **Unbroken Vow** | One attack or damaging spell can kill at most max(40%, 70% − 0.05 percentage points × P) of current creatures, rounding the permitted casualty count upward. A single creature can still die. |
| **Heaven's Judgment** | Attacks and retaliations add magical damage equal to min(25%, 5% + 0.05 percentage points × P) of actual damage dealt, subject to target magical defenses. It does not invoke Holy Wrath or recursively trigger itself. |

Choose **one Basic, one Advanced and one Expert perk**, separately and in order. The two Expert alternatives cannot be combined.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Enduring Prayer** | Prayers last one additional round after the normal four-round duration cap. Duration uses actual Spell Power plus Knowledge, without rank or Fervent potency bonuses. |
| Basic | **Joyful Devotion** | Divine Purpose grants +1 additional Morale and Luck after its own three-point cap. Adds no Speed; ordinary attribute caps and creature eligibility remain. |
| Basic | **Fearless Advance** | Under Dauntless Assault, melee attacks have a 20% chance to provoke no retaliation. Otherwise the prayer applies its ordinary retaliation-damage reduction. |
| Basic | **Unshakable Faith** | Each Steadfast Soul prayer wards off the first hostile Creature Ability affliction on the stack, such as Poison, Stun, Petrification or Treant Bind. The ward negates one logical affliction, not one component, and is spent by it; a new Steadfast Soul prayer restores it. Nothing is rolled. Explicitly irresistible effects remain irresistible; Force Lance's hero-spell pin is unchanged. |
| Advanced | **Communion of Saints** | Vicarious Redemption also creates shield from casualties in other friendly stacks at half its ordinary conversion rate. Each recipient retains its own shield cap. Its own casualties use the full rate, never full plus half. |
| Advanced | **Righteous Sentence** | Heaven's Judgment deals 50% more bonus magical damage against enemies that have already acted this round. Completing an action or Defending qualifies. Waiting alone does not. Target magical defenses still apply. |
| Advanced | **Fervent Invocation** | Calculate prayer potency with 100 additional Faith. Duration still uses actual Spell Power plus Knowledge. Ordinary potency caps remain. |
| Advanced | **Sacred Accord** | Each other distinct active prayer increases a prayer's potency by 10%, up to 30%. One/two/three/four-to-six prayers grant 0/10/20/30%. Count each distinct prayer once, without recursive amplification or extra duration; ordinary potency caps remain. |
| Expert | **Antiphonal Prayer** | Each Order grants two different chosen prayers to the chosen stack instead of one. Both prayers go to the same chosen recipient; repeating one prayer is not allowed. |
| Expert | **Living Liturgy** | Each Order also refreshes all existing Consecrated Arms prayers on its recipients to their full current duration. Preserve existing Redemption shield without refill. Other schools' spells and the Order itself are not refreshed; refresh does not replay cast procs. |

At Basic rank and Faith 200, prayer duration is three rounds, Divine Purpose grants +2 to each attribute, Dauntless Assault reduces retaliation damage by 40%, Steadfast Soul gives 20% Magic Resistance, Redemption converts 30%, Unbroken Vow permits at most 60% casualties and Judgment adds 15% magical damage. These are prototype values, without balance-playtest acceptance.

### Choosing a prayer

- **Choosing.** After you pick an Order (and its target, if it has one), the spellbook opens on its **Prayers** bookmark. Click a prayer, then click the stack that receives it on the battlefield: only the Order's eligible recipients are outlined. The prayer is optional: closing the book (or pressing Escape or Enter), or right-clicking or pressing Escape on the battlefield, issues the Order **without a prayer**. An Order with no eligible recipient is issued at once.
- **Who can receive it.** The stack must be one of the Order's own recipients: any stack an army-wide Order such as Charge! or Hold the Line! covers, the target of Second Wind!, or one of the shooters Focus Fire! covers. It must be a living creature stack you control; war machines and turrets cannot hold prayers. An Order with no such recipient is issued without a prayer.
- **One stack only.** Exactly one stack receives the prayer, however many stacks the Order itself affects.
- **Antiphonal Prayer** (Expert): choose **two different prayers**; both go to the chosen stack. In the spellbook, click a chosen prayer again to take it back.
- **Living Liturgy** (Expert): the Order still refreshes the existing prayers on **all** of its recipients, not only on the chosen stack, so prayers built up on several stacks over several rounds can be kept going.
- Right-click a prayer for its current effect. The battle log names the granted prayer, its potency Faith, its duration and the stack.
- Two Castle specialties grant further chosen prayers: [Loynis's Sermon and Adela's Anointed Ranks](Heroes#castle-specialties). Sermon's prayer is picked the same way after the Light spell, and can be skipped too.
- Computer opponents choose prayers and recipients too.
- Until 0.92.8 an Order granted a random prayer to all of its recipients; see [Random Prayers](Graveyard-of-Discarded-Ideas#random-prayers-consecrated-arms-3).

## Sylvan Tactics

**Availability:** Rampart heroes only.

**Ranks:** Friendly ordinary creatures gain **+1 / +2 / +3 Initiative**, and **one / two / three** friendly stacks per round become Concealed when they Wait; see [Ambush](#ambush).
This does not increase Luck or Lucky Strike damage.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Hunting Pack** | Friendly Rampart creatures deal +15% damage to an enemy marked by a friendly Ambush strike for the rest of this round and the next round. The bonus applies to their melee and ranged attacks and retaliations. Its duration follows rounds, regardless of how many actions the enemy takes. |
| Basic | **Fleetfoot** | Friendly creatures gain +1 Speed after each Wait. The bonus lasts through the end of the activation the creature resumes in that round; if the round ends first, the bonus ends with it. Every Wait renews the bonus; it does not stack. |
| Basic | **Patient Hunter** | The first physical attack after Waiting deals +15% damage. An Ambush strike deals +30% instead. Only the first shot of a multi-shot attack receives it, including Grand Elves. |
| Basic | **Dappled Cover** | A Waiting creature that is not Concealed gains +20% Ranged Resistance until its delayed activation. It does not protect against melee attacks or spell damage. |
| Advanced | **Evergreen Blessings** | Your beneficial temporary hero spells last two additional combat rounds on friendly Rampart creatures. Instantaneous, permanent and other duration types are unchanged. |
| Advanced | **Forest Cover** | One extra Concealment per round, usable only by a stack that Waits next to a battlefield obstacle or wall. It is used only when no rank Concealment is free. |
| Advanced | **Disruptive Strike** | Melee hits reduce the target's Initiative by 15% until its next activation. |
| Advanced | **Startle** | The victim of an Ambush strike deals 50% damage when it retaliates against that strike. Later retaliations deal full damage. |
| Expert | **Perfect Moment** | Creature Lucky Strikes deal 3.5× damage. This does not grant Luck, guarantee a trigger or affect hero spell Luck. |
| Expert | **Apex Predator** | Ambush strikes deal +25% damage. This adds to Patient Hunter. |

None of these perks grants an additional action. Disruptive Strike refreshes rather than stacks and ends at the target's next activation.

### Ambush

Sylvan Tactics has been Ambush since 0.94.0. Its earlier perk pools are in the [Graveyard](Graveyard-of-Discarded-Ideas#rampart-sylvan-luck-and-sylvan-tactics).

- A friendly stack that **Waits** hides in ambush when a hiding place is free: one per round at Basic, two at Advanced, three at Expert. Ranged attacks, Overwatch and hostile single-target spells cannot pick a hidden stack. Melee can still attack it, and area spells still hit it.
- A stack cannot hide two rounds in a row, or after it was attacked or damaged that round. Hiding ends when the stack acts, attacks, is attacked, damaged or moved, and at the end of the round.
- When the hidden stack acts, its first attack is an **Ambush strike** if the target's own movement this round ended closer to it.
- Enemies marked by **Hunting Pack** show a PACK badge.
- Ivor's Elves keep Forest Ambush and use no hiding place; they can make an Ambush strike every other round.
- The Wait button shows an ambush version when Waiting would hide the stack, and says how many hiding places are left. The creature window shows Concealed and Ambush strike ready. A hidden stack looks faded under a green veil.
- Computer opponents use Ambush, and never shoot or cast single-target spells at a hidden stack.

## Metamagic

**Availability:** Academy Wizards and Battle Mages only.

- **Double cast.** After the hero casts a spell with the Hero Action, the hero may immediately cast one more combat spell at its normal Mana cost. The follow-up must be a **different** spell, uses ordinary targeting and legality, cannot issue an Order and cannot start another double cast.
- **Uses per combat:** **1 / 2 / 3** at Basic / Advanced / Expert. A use is spent only when the follow-up spell resolves. Any other action, the next creature's turn or the end of the round forfeits the offer at no cost.
- The spellbook and quick-spell panel show when a follow-up is ready and how many uses remain; the hero status shows the remaining follow-up casts.
- Computer opponents use double casts.

Choose **one Basic, one Advanced and one Expert perk**, separately and in order.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Arcane Ward** | After each double cast, every friendly stack gains a shield absorbing Spell Power × 5 damage until this hero's next round. A later double cast refreshes the shield instead of adding to it. |
| Basic | **Mana Siphon** | Each double cast drains 4 Mana from the enemy hero to this hero, limited to the Mana the enemy hero has. |
| Basic | **Deep Reserves** | +1 Metamagic use per combat. |
| Basic | **Formula Reserve** | Restore 3 Mana after each double cast, never above maximum Mana. |
| Advanced | **Arcane Cycle** | At the start of every third round, regain one spent Metamagic use, never above the combat maximum. |
| Advanced | **Afterglow** | Spells cast as part of a double cast last one additional round. Only spells with a duration are affected. |
| Advanced | **Crescendo** | Each spent Metamagic use grants +5 Spell Power for the rest of the combat. |
| Advanced | **Cleansing Weave** | Each double cast removes one negative magical effect from every friendly stack. |
| Expert | **Grand Weaving** | +2 Metamagic uses per combat. |
| Expert | **Spellstorm** | After the third double cast in a combat, this hero's spells cost 25% less Mana for the rest of that combat. Ordinary Mana rounding applies. |

Fresh Halon starts with Basic Metamagic, Basic [Spell-Forge](Skills-Magic#spell-forge), **Formula Reserve** and Dispel; fresh Theodorus starts with **Mana Siphon**. Halon's specialty is [Nullifying Shot](Heroes#academy-specialties); his earlier Spellweaver and Unraveler are [retired](Graveyard-of-Discarded-Ideas#halon-academy). Until 0.92.8 Metamagic was a passive Skill built on overkill transfer; see [Overkill](Graveyard-of-Discarded-Ideas#overkill-metamagic-5). Numbers are provisional.

## Shroud of Nighon

**Availability:** Dungeon heroes only.

**Ranks:** Ghost Walk lets friendly stacks pass through occupied creature hexes, but not finish on them. Flanking melee damage gains **+25% / +40% / +60%**; at Expert, flanking melee attacks also prevent normal retaliation.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Veiled Movement** | Moves that pass through an occupied hex do not provoke [attacks of opportunity](Combat) or Overwatch. |
| Basic | **Backstab** | A melee attack from the target's rear-facing side gains an additional +15% damage. |
| Basic | **Shadow Hex** | Your hero deals +15% spell damage to flanked enemies. |
| Basic | **Shadow Assault** | The first flanking attack against each enemy stack ignores 25% Creature Defense. |
| Advanced | **No Escape** | After suffering a flanking melee attack, the target loses 2 Speed until its next activation. |
| Advanced | **Evasive Shroud** | After making a flanking attack, the attacker gains +15% Melee and Ranged Resistance until its next activation. |
| Advanced | **Deep Flank** | Friendly ranged attacks against a target currently attacked from at least two distinct melee sides gain half the Shroud's current flanking damage bonus. |
| Advanced | **Exposed Weakness** | Flanking melee hits make enemies take +20% damage from your hero’s spells until their next activation; this adds to Shadow Hex. |
| Expert | **Encircled Doom** | Flanking attacks deal +10% damage for each further side of the target that your melee creatures are touching. Count the sides of the target that have one of your melee creatures next to them, including the attacker. Two sides give +10%, three +20%, up to +50% when the target is surrounded on all six. Several creatures on the same side count once. The bonus adds to the Shroud's flanking bonus. |
| Expert | **Permanent Shadow** | Your Dungeon creatures ignore enemy zones of control: moving away from an enemy never provokes an attack of opportunity, so Dendroid roots never stop them either. Overwatch and the rule that a shooter next to an enemy cannot shoot are unchanged. |

Permanent Shadow replaced **Vanish** in 0.94.2; see the [Graveyard](Graveyard-of-Discarded-Ideas#vanish). A game saved in 0.94.0 or 0.94.1 turns Vanish into Permanent Shadow when it loads.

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
| Basic | **Boneward** | Skeletons and Skeleton Warriors commanded by this hero gain +30% Magic Resistance. It reduces magical damage and weakens or shortens hostile effects; it never rejects a spell. |
| Basic | **Soul Drinker** | After victory, recover 1 Mana for each new Skeleton or Skeleton Warrior raised by Necromancy, up to 30 Mana per battle. Zombies and Grave Knowledge recovery do not count. |
| Basic | **Death March** | Skeletons and Skeleton Warriors commanded by this hero gain +2 Speed. Initiative is unchanged. |
| Advanced | **Bone and Steel** | Skeletons raised by Necromancy are raised as their upgraded form when the appropriate Necropolis upgrade is available to the player. |
| Advanced | **Bone Collector** | Necromancy raises 25% more new Skeletons and Skeleton Warriors, rounded down. Grave Knowledge recovery is unchanged. |
| Advanced | **Graveplate** | Skeletons and Skeleton Warriors commanded by this hero gain +20% Melee and Ranged Resistance. |
| Advanced | **Dead Man's Luck** | Skeletons and Skeleton Warriors commanded by this hero gain +3 Luck, subject to the normal Luck limit. |
| Expert | **Tomb Guard** | Skeletons and Skeleton Warriors commanded by this hero strike twice when making a normal melee attack. Retaliations are unchanged. Multiple Double Strike effects do not add more strikes. |
| Expert | **Lord of the Dead** | Skeletons and Skeleton Warriors receive a 90% total Leadership Requirement reduction, replacing the rank discount. Round upward, minimum one; no maximum-HP bonus. |

Grave Knowledge returns the original Skeleton or Skeleton Warrior form; Bone and Steel does not upgrade recovered Skeletons. Its recovery is separate from fresh raising and grants no Soul Drinker Mana.

These perks no longer raise Zombies, Wights or Bone Dragons; the [Graveyard](Graveyard-of-Discarded-Ideas#necropolis-necromancy) lists the earlier roster.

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

## Handling of Hazardous Beasts

**Availability:** Fortress heroes only. This replaced [Bulwark of the Mire](Graveyard-of-Discarded-Ideas#bulwark-of-the-mire) in 0.94.2.

**Ranks:** Each rank teaches Fortress creatures abilities of their own, shown on their creature cards. A higher rank keeps the abilities of the ranks below it, and upgraded creatures have the same abilities as their base forms.

| Rank | Creatures | Ability | Effect |
| --- | --- | --- | --- |
| Basic | Gnolls | **Cannibalism** | An action. On their turn the Gnolls can **Devour** the corpse of an organic stack, friend or foe, next to them or after walking next to it; the move provokes attacks of opportunity as usual. They regain 30% of the dead stack's Health: first the top Gnoll's wounds, then fallen Gnolls, never above their starting number. The corpse is consumed, so it cannot be devoured, raised or resurrected again, in or after the battle. Hovering a corpse shows what devouring it restores, and the card shows how much Health the Gnolls can still regain. |
| Basic | Lizardmen | **Caudal Autotomy** | Once per battle, the stack's first move that would provoke attacks of opportunity provokes none: the stack sheds its tail. In battle the card says whether the tail is ready or used. |
| Basic | Serpent and Dragon Flies | **Parasitism** | A melee hit that damages an organic enemy infests it for the battle; at most three fly stacks infest one host, and Cure removes the infestation. When infested creatures die, 30% of their Health per infesting stack becomes flies that hatch beside them at the next activation, into one brood stack per side; the creatures the infesting hit itself kills count. The brood leaves after the battle and does not infest. An infested stack shows an **Infested** row on its creature card: which flies infest it, how many stacks of three, how much of the next fly has gathered and Leeching Parasites' bleed. Flies brooding in a corpse still hatch when the corpse is devoured. |
| Advanced | Basilisks | **Living Stone** | When the stack's petrification takes hold, part of the petrified stack dies at once: 8 Health per Basilisk, in whole creatures, at most a fifth of the stack and never all of it. |
| Advanced | Gorgons | **Death Incarnate** | Each creature the stack's death stare kills gives it +2% damage for the rest of the battle, up to +40%. |
| Advanced | Wyverns | **Oviposition** | When the Wyverns Hold, a tenth of the stack (at least one) hatches beside them at their next activation, up to half their starting number per battle. The hatchlings stay for the battle only and do not lay. The card shows a clutch about to hatch and how many Wyverns have hatched of the battle's limit. |
| Expert | Hydras | **Immortal Flesh** | After each instance of damage, the topmost surviving Hydra heals to full Health, regaining at most what that damage took. Fallen Hydras stay dead, so only damage that kills makes progress. A dark-green glow shows it. |

Organic means a living body: not undead, non-living or mechanical, not a war machine, and neither summoned nor a clone. [Holding](Combat) is Defending without having moved.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Domestication** | Fortress creatures cost 10% less Gold when recruited into this hero's army. The saving is counted over all such purchases in the kingdom, so buying creatures one at a time costs the same as buying them together. It adds to Conscription; town discounts apply afterwards. Upgrades cost the same. |
| Basic | **Healthy Specimens** | Fortress creatures gain +10% Health, rounded up: Gnolls +1, Lizardmen +2, Serpent and Dragon Flies +2, Basilisks +4, Gorgons and Wyverns +7, Hydras +18, Chaos Hydras +25. |
| Basic | **Animal Instinct** | Fortress creatures gain +2 Initiative. |
| Basic | **Natural Venom** | Poison inflicted by your creatures deals 25% more damage, and Wyvern venom is 25% stronger (10 / 30 becomes 12 / 37). |
| Advanced | **Frenzied Appetite** | Cannibalism recovers 50% more Gnolls: devouring a corpse regains 45% of the dead stack's Health instead of 30%. |
| Advanced | **Leeching Parasites** | At each of its activations an infested stack takes 1 physical damage for each fly that infests it (counted at the flies' latest hit), at most 10% of its current Health. |
| Advanced | **Lethal Secretions** | Living Stone kills 25% more creatures before its limit of 20% of the target stack applies. |
| Advanced | **Prolific Brood** | Oviposition hatches 15% of the Wyvern stack instead of 10%, up to three quarters of its starting number per battle. |
| Expert | **Patient Stalkers** | When a Fortress creature Defends after moving, it Holds instead: hold-your-ground effects, such as Oviposition, apply as if it had not moved. |
| Expert | **Survival of the Fittest** | After a victory, 20% of this hero's fallen Fortress creatures return, rounded down separately for each creature type, to the stacks that lost them. Summoned and hatched creatures do not count. Creatures whose corpse was devoured still count. |

Immortal Flesh heals only the Hydra on top of the stack and never brings a fallen Hydra back. [Merist](Heroes#fortress-specialties)'s Hydras have Immortal Flesh from Advanced rank, and Hydra Keeper's healing goes into bringing fallen Hydras back. Fortress's First Aid Tent, the Mire Coven Lodge (called the Witch's Hut before 0.94.3), treats Immortal Flesh as Regeneration and does not grant that spell to such Hydras; a hero can still cast Regeneration on them. Fresh Bron starts with Healthy Specimens and fresh Broghild with Natural Venom.

The ability cards open with a short line that fits the card; right-click shows the whole text. Until 0.94.2 Cannibalism was passive: organic creatures that died next to the Gnolls fed them 15% of their Health (22.5% with Frenzied Appetite) at the Gnolls' next activation, and Parasitism gave 10% of the dead creatures' Health per infesting stack.

A game saved in 0.94.0 or 0.94.1 takes this Skill when it loads: Bulwark of the Mire perks are refunded, so their tiers are offered again.

## Elemental Tides

**Availability:** Conflux heroes only. This replaced [Elemental Attunement](Graveyard-of-Discarded-Ideas#elemental-attunement).

Each combat round brings one tide, in the order **Fire, Air, Water, Earth**, starting with Fire in round 1. Your Elementals of that element gain the tide's bonuses for the round. The families are Fire/Plasma, Air/Storm, Water/Ice and Earth/Magma. No spell or Mana is needed. A tide orb in the battlefield sky shows the current tide; hover it for the next tide and right-click it for the effects. Stacks in the tide show its emblem in the turn queue.

| Tide | Basic | Advanced | Expert |
| --- | --- | --- | --- |
| **Fire** | +25% damage | +35% damage | +50% damage |
| **Air** | +25% Initiative, +3 Attack, +1 Speed | +35% Initiative, +5 Attack, +2 Speed | +50% Initiative, +7 Attack, +3 Speed |
| **Water** | +3 Defense; attacks slow the target's Speed and Initiative by 15% until it next acts | +5 Defense; 20% slowing attacks | +7 Defense; 25% slowing attacks |
| **Earth** | +10% Melee and Ranged Resistance, +2 Defense, +1 retaliation | +15% Melee and Ranged Resistance, +4 Defense, +1 retaliation | +20% Melee and Ranged Resistance, +6 Defense, +1 retaliation |

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Ember Wake** | During the Fire tide, matching Elementals' attacks lower the target's Defense by 20% until its next activation. |
| Basic | **Gale Strike** | During the Air tide, Air and Storm Elementals shoot without any distance or range penalty. |
| Basic | **Riptide** | During the Water tide, an enemy that melee-attacks a matching Elemental is slowed by the tide's Water percentage: it loses that share of Speed and Initiative until its next activation. Retaliations do not trigger Riptide. |
| Basic | **Bedrock** | During the Earth tide, friendly stacks next to a matching Elemental gain +10% Melee and Ranged Resistance. |
| Advanced | **Spirit Current** | Pixies, Sprites, Faeries and Wisps gain half of the current tide's bonuses. |
| Advanced | **Confluence** | When a tide ends, its Elementals gain +3% damage for the rest of the combat, up to +12%. |
| Advanced | **Ebb** | Elementals outside the current tide gain +10% to all three Resistances: Melee, Ranged and Magic. |
| Advanced | **Swell** | When a tide begins, its matching Elementals gain a shield of 10% of the stack's total HP for that round. The shield absorbs damage before hit points, is not healing and expires at the end of the round. |
| Expert | **Phoenix Tide** | Firebirds and Phoenixes ride every tide. |
| Expert | **Lingering Tide** | The previous tide's bonuses last one more round at half strength, rounded down. The extra retaliation and shooting without a range penalty do not linger. |

Air Elementals are shooters with 12 shots. Several Conflux heroes start with one of the Basic perks above; see the [hero roster](Hero-Roster#conflux).

[All Skills](Skills) · [Progression and offering rules](Progression#skills-and-perk-tiers)
