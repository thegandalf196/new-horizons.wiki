# Faction Skills

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

Each faction shares its Skill between its two hero classes. Academy uses the original Tower faction slot.

These are the faction Skill rules for **Stable 0.92.8**, which keeps the 0.92.3 rules. Sections marked **(Beta)** describe the Beta track: from 0.93.0 it gives Consecrated Arms [Chosen Prayers](#consecrated-arms-4-chosen-prayers-beta), Metamagic [Double Cast](#metamagic-double-cast-beta) and Sylvan Tactics 4.1, and 0.94.0 Beta 2 turns Sylvan Tactics into [Ambush](#sylvan-tactics-5-ambush-beta); see the [Beta changelog](https://github.com/thegandalf196/new-horizons/blob/beta/docs/NEW_HORIZONS_CHANGELOG.md). Current games require save format 1164; earlier save formats need their matching executable.

## Consecrated Arms

**Availability:** Castle heroes only. This replaces Divine Mandate.

**Stable 0.92.8** uses the random prayers described here. The Beta lets you [choose the prayer and its stack](#consecrated-arms-4-chosen-prayers-beta) instead; Faith, the six prayers and the ten perks are shared by both.

Each committed Order grants **one uniformly random prayer** to its recipients, without an extra Hero Action, Mana payment or targeting step. All six prayers are equally likely, even when the selected prayer is unhelpful. Rejected or canceled Orders grant nothing. This Skill casts no Light spell, consults no known-spell list, has no invocation-charge pool and adds no attribute-derived Order bonus. The grant is automatic on the Order’s actual eligible recipients. The battle log names the granted prayer and recipients; the recipient effect animation and sound do not create an extra cast.

**Faith = current Spell Power + current Knowledge.** Prayer duration is **min(4, 2 + floor(Faith / 150)) rounds**. Basic / Advanced / Expert adds **0 / 50 / 100 flat potency Faith**, affecting strength but not duration. Different prayers coexist; repeating a prayer refreshes it without duplicate strength or shield refill. The numerical values remain provisional.

Castle heroes have a **Prayers** bookmark beside the spellbook’s school bookmarks. Its main page shows all six prayers and a single Faith value in the spellbook’s regular typography. Left-click an entry for its hero-adjusted strength and duration, or right-click for a popup. Prayers are granted automatically through Orders. Their matching icons appear on the recipient’s creature-information cards, labelled **Hero**. Dispel leaves these Order-granted effects in place.

Let **P** denote potency Faith:

| Prayer | Effect |
| --- | --- |
| **Divine Purpose** | Morale, Luck and Speed each gain min(3, 1 + floor(P / 150)); ordinary caps and creature eligibility remain. |
| **Dauntless Assault** | Retaliation provoked by the recipient's melee attack deals min(60%, 20% + 0.10 percentage points × P) less damage. This is not general protection. |
| **Steadfast Soul** | Adds min(40%, 10% + 0.05 percentage points × P) resistance against hostile non-damaging spells, through the normal resistance check. Damaging and explicitly irresistible spells remain outside this protection. |
| **Vicarious Redemption** | After damage resolves, actual creature deaths in the blessed stack create shield equal to min(50%, 10% + 0.10 percentage points × P) of their maximum HP. Stored shield is capped at 20% of combat-start maximum HP. It absorbs later physical and magical damage and expires with the prayer. It cannot save an eliminated stack, absorb the triggering hit, heal or resurrect; shield absorption creates no new shield. |
| **Unbroken Vow** | One attack or damaging spell can kill at most max(40%, 70% − 0.05 percentage points × P) of current creatures, rounding the permitted casualty count upward. A single creature can still die. |
| **Heaven's Judgment** | Attacks and retaliations add magical damage equal to min(25%, 5% + 0.05 percentage points × P) of actual damage dealt, subject to target magical defenses. It does not invoke Holy Wrath or recursively trigger itself. |

Choose **one Basic, one Advanced and one Expert perk**, separately and in order. The two Expert alternatives cannot be combined.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Enduring Prayer** | Prayers last one additional round after the normal four-round duration cap. Duration uses actual Spell Power plus Knowledge, without rank or Fervent potency bonuses. |
| Basic | **Joyful Devotion** | Divine Purpose grants +1 additional Morale and Luck after its own three-point cap. Adds no Speed; ordinary attribute caps and creature eligibility remain. |
| Basic | **Fearless Advance** | Under Dauntless Assault, melee attacks have a 20% chance to provoke no retaliation. Otherwise the prayer applies its ordinary retaliation-damage reduction. |
| Basic | **Unshakable Faith** | Steadfast Soul resistance also protects against hostile Creature Ability afflictions, including Poison, Stun, Petrification and Treant Bind. Check each logical affliction once, not each component. Explicitly irresistible effects remain irresistible; Force Lance's hero-spell pin is unchanged. |
| Advanced | **Communion of Saints** | Vicarious Redemption also creates shield from casualties in other friendly stacks at half its ordinary conversion rate. Each recipient retains its own shield cap. Its own casualties use the full rate, never full plus half. |
| Advanced | **Righteous Sentence** | Heaven's Judgment deals 50% more bonus magical damage against enemies that have already acted this round. Completing an action or Defending qualifies. Waiting alone does not. Target magical defenses still apply. |
| Advanced | **Fervent Invocation** | Calculate prayer potency with 100 additional Faith. Duration still uses actual Spell Power plus Knowledge. Ordinary potency caps remain. |
| Advanced | **Sacred Accord** | Each other distinct active prayer increases a prayer's potency by 10%, up to 30%. One/two/three/four-to-six prayers grant 0/10/20/30%. Count each distinct prayer once, without recursive amplification or extra duration; ordinary potency caps remain. |
| Expert | **Antiphonal Prayer** | Each Order grants two different uniformly random prayers instead of one. Sample without replacement; no usefulness filtering, reroll loop or dependency on Common Devotion. |
| Expert | **Living Liturgy** | Each Order also refreshes all existing Consecrated Arms prayers on its recipients to their full current duration. Preserve existing Redemption shield without refill. Other schools' spells and the Order itself are not refreshed; refresh does not replay cast procs. |

At Basic rank and Faith 200, prayer duration is three rounds, Divine Purpose grants +2 to each attribute, Dauntless Assault reduces retaliation damage by 40%, Steadfast Soul adds 20 percentage points of resistance, Redemption converts 30%, Unbroken Vow permits at most 60% casualties and Judgment adds 15% magical damage. These are prototype values, without balance-playtest acceptance.

### Consecrated Arms 4: Chosen Prayers (Beta)

**0.93.0 and later Betas:** an Order grants **one prayer you choose to one stack you choose**, instead of a random prayer to every recipient. This applies to new games; games saved in 0.92.x keep random prayers.

- **Choosing (from 0.94.0 Beta 4).** After you pick an Order (and its target, if it has one), the spellbook opens on its **Prayers** bookmark. Click a prayer, then click the stack that receives it on the battlefield: only the Order's eligible recipients are outlined. The prayer is optional: closing the book (or pressing Escape or Enter), or right-clicking or pressing Escape on the battlefield, issues the Order **without a prayer**. An Order with no eligible recipient is issued at once.
- **Choosing (0.93.0 to 0.94.0 Beta 3).** A separate **Consecrated Arms** window opened instead: choose a prayer and its stack, then **Confirm**; **Cancel** returned to the battle without issuing the Order.
- **Who can receive it.** The stack must be one of the Order's own recipients: any stack an army-wide Order such as Charge! or Hold the Line! covers, the target of Second Wind!, or one of the shooters Focus Fire! covers. It must be a living creature stack you control; war machines and turrets cannot hold prayers. An Order with no such recipient is issued without a prayer.
- **One stack only.** Exactly one stack receives the prayer, however many stacks the Order itself affects.
- **Unchanged:** Faith, potency Faith by rank (+0 / +50 / +100), duration, refreshing a repeated prayer and the six prayer formulas above.
- **Antiphonal Prayer** (Expert): choose **two different prayers**; both go to the chosen stack. In the spellbook, click a chosen prayer again to take it back.
- **Living Liturgy** (Expert): the Order still refreshes the existing prayers on **all** of its recipients, not only on the chosen stack, so prayers built up on several stacks over several rounds can be kept going.
- The other eight perks work as described above.
- The window shows the hero's Faith, potency Faith and how long a new prayer lasts. Right-click a prayer for its current effect. Each stack in the recipient list shows its position and how many prayers it already holds. The battle log names the granted prayer, its potency Faith, its duration and the stack.
- Two Castle specialties grant further chosen prayers: [Loynis's Sermon and Adela's Benediction of Arms](Heroes#0931-beta-castle-specialties). From 0.94.0 Beta 4, Sermon's prayer is picked the same way after the Light spell, and can be skipped too.
- Computer opponents choose prayers and recipients too.

## Sylvan Tactics

**Availability:** Rampart heroes only.

**Ranks:** Friendly ordinary creatures gain **+1 / +2 / +3 Initiative**.
This does not increase Luck or Lucky Strike damage. Older versions used different captured Skill and perk effects; older saves require their matching executable.

The following mixed pool remains current in the 0.92.3 version.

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

### Sylvan Tactics 5: Ambush (Beta)

**0.94.0 Beta 2** turns Sylvan Tactics into Ambush for new games; games already started keep their Sylvan Tactics. Games started in 0.93.0 to 0.94.0 Beta 1 keep **Sylvan Tactics 4.1**, which revised three perks of the pool above: Hunting Pack gives +15% damage against stacks that have not acted this round, Dappled Cover gives 20% ranged protection after moving at least 3 hexes, and Quick Redeployment gives +2 Initiative after a retaliation.

- A friendly stack that **Waits** hides in ambush when a hiding place is free: one per round at Basic, two at Advanced, three at Expert. Ranged attacks, Overwatch and hostile single-target spells cannot pick a hidden stack. Melee can still attack it, and area spells still hit it.
- A stack cannot hide two rounds in a row, or after it was attacked or damaged that round. Hiding ends when the stack acts, attacks, is attacked, damaged or moved, and at the end of the round.
- When the hidden stack acts, its first attack is an **Ambush strike** if the target walked closer to it this round.
- **Patient Hunter** gives +15% after Waiting and +30% on an Ambush strike. **Hunting Pack** gives Rampart creatures +15% against an enemy hit by an Ambush strike, this round and the next. **Dappled Cover** cuts ranged damage by 25% for a Waiting stack that did not hide.
- **0.94.0 Beta 22:** **Fleetfoot** gives friendly creatures +1 Speed after each Wait instead of during their first activation of combat. The bonus lasts through the end of the activation the creature resumes in that round, and every Wait renews it. Only the first shot of a multi-shot attack receives **Patient Hunter**'s bonus. Enemies marked by **Hunting Pack** show a PACK badge.
- New perks: **Forest Cover** (one more hiding place, beside an obstacle or wall), **Startle** (the victim of an Ambush strike retaliates at half damage) and **Apex Predator** (+25% on Ambush strikes). They replace Quick Redeployment, Kindred Flame and Ancient Accord.
- Ivor's Elves keep Forest Ambush and use no hiding place; they can make an Ambush strike every other round.
- The Wait button shows an ambush version when Waiting would hide the stack, and says how many hiding places are left. The creature window shows Concealed and Ambush strike ready. A hidden stack looks faded under a green veil.
- Computer opponents use Ambush, and never shoot or cast single-target spells at a hidden stack.

## Metamagic

**Availability:** Academy (Tower) Wizards and Battle Mages only; Stronghold's separate Battle Mage class does not qualify.

**Stable 0.92.8** uses the passive Metamagic described here. The Beta replaces it with [Double Cast](#metamagic-double-cast-beta).

Metamagic passively modifies ordinary hero spells across schools. It grants no additional Hero Action, discretionary cast or manual secondary target. Unraveling and reconstitution now require their respective **Basic perks**; they are no longer core effects.

| Rank | Single-target overkill transfer | Own area/chain/global friendly damage reduction | Chance to retry a resisted single-target debuff |
| --- | ---: | ---: | ---: |
| Basic | 30% | 30% | 30% |
| Advanced | 45% | 45% | 45% |
| Expert | 60% | 60% | 60% |

**Arcane Overflow:** let D be the original single-target damaging hit after primary defenses, before excess damage is clamped, and H the primary recipient's remaining aggregate HP. Transfer **floor(max(D − H, 0) × rank percentage / 100)** to the nearest other living enemy, measuring distance from the original target. Each secondary retains normal magical defenses and immunity. Area, chain, mass and global spells do not qualify. Overflow carries damage only: no pin, debuff, destroyed-remains property, additional cast, recursion or secondary unraveling attempt. Triggered damage and removal discharge cannot fuel it. For example, a 300-damage hit against 100 HP gives 120 spill at Expert, before secondary defenses. Ordinary battlefield targeting supports Overflow for Ice Bolt and other qualifying spells as well as Magic Arrow. A spell with a projectile sends its spill from the defeated primary stack to the secondary recipient; the impact follows the projectile’s arrival.

**Friendly damage:** own area, chain and global spells deal **70% / 55% / 40%** of ordinary damage to friendly creatures before other applicable defenses. Enemy spells and ordinary attacks are unchanged. Spell Sculpting replaces partial protection with zero friendly spell damage, including owned spell-created hazards.

**Debuff retry:** a valid single-target debuff actually resisted has a **30% / 45% / 60%** chance of one free retry against the same recipient. The retry makes its normal resistance check and cannot retry again. Immunity is not resistance. This remains one original cast, with no extra Mana or Hero Action and no duplicate cast rewards. At Expert against 50% resistance, success becomes 65%. An area spell hitting only one stack does not become single-target.

Choose **one Basic, one Advanced and one Expert perk**, separately and in order. In particular, Unraveling Magic and Reconstituting Magic are alternatives, as are Arcane Cascade and Empowered Spells.

| Tier | Perk | Effect |
| --- | --- | --- |
| Basic | **Conserved Formula** | Refund 100% of actual Mana paid when a valid single-target spell ultimately fails through full resistance, after any debuff retry. The Hero Action remains spent. No refund for cancellation, invalid targets, immunity rejection, absorption or ordinary damage reduced to zero. |
| Basic | **Disruptive Casting** | Destroy three shots from each enemy stack actually damaged by the original hero spell, once per stack per cast. Does not remove Defend, retaliation or Creature Activations. Multiple damage packets do not repeat the ammunition loss. |
| Basic | **Unraveling Magic** | Damaging hero spells attempt removal of each eligible enemy enchantment after original damage, at 20% / 30% / 40% by rank. Actual removal deals 10 magical damage per normalized removed Mana. |
| Basic | **Reconstituting Magic** | Successful buffs attempt removal of each hostile magical debuff on surviving friendly recipients, at 20% / 30% / 40% by rank. Actual removal releases 15 shared healing/resurrection HP per normalized removed Mana. |
| Advanced | **Spell Sculpting** | Your damaging hero spells deal no damage to friendly creatures, replacing the core friendly-fire reduction. Applies regardless of spell geometry, including owned spell-created hazards. Enemy spells, ordinary creature attacks and unrelated terrain are unchanged. |
| Advanced | **Widen Spells** | Eligible conventional aimed area spells gain one extra hex ring, without additional Mana cost. Single-target, chain, global, mass, line, cone and persistent-field spells keep their geometry. Force Lance remains single-target. |
| Advanced | **Levitation** | Your beneficial enchantments also grant Flying for their own duration. Instant healing and spells without an enchantment lifetime grant no flight. Original spell-specific target restrictions remain. |
| Advanced | **Arcane Ballistics** | Creatures carrying your enchantments can shoot while engaged by adjacent enemies. Normal ammunition and other shooting penalties remain. Includes Focus Magic converted shooters; does not grant shooting to otherwise unenchanted nonshooters, extra attacks or creature spellcasting. |
| Expert | **Arcane Cascade** | Arcane Overflow strikes the two nearest distinct other enemies simultaneously. Each receives the full spill amount before its normal magical defenses. One remaining secondary receives the spill once. Damage only: no division, revisits, further jumps, pin, debuffs, destroyed-remains propagation or secondary unraveling attempts. |
| Expert | **Empowered Spells** | Your single-target damaging hero spells cannot be resisted. Magical immunity, protection and damage reduction still apply. Debuffs, Forced Recall, area, chain and global spells retain normal resistance and applicable retry rules. Force Lance retains its separate stronger bypass and exactly one-round pin. |

**Removal accounting:** each logical temporary magical spell effect gets one independent check per original cast and recipient, rather than one check per component bonus. Sum the canonical undiscounted Mana costs of effects actually removed, normalizing mass variants to their ordinary single-target family. Unraveling causes **10 magical damage per removed Mana**; reconstitution releases **one shared 15 HP healing/resurrection pool per removed Mana**, with no additional Spell Power or Spellcraft multiplier. Orders, innate traits, equipment, terrain and physical afflictions provide no energy. Reconstitution works on Golems and Gargoyles, but cannot use destroyed remains, retarget corpses or create permanent summoned troops. Friendly-authored curses cannot fuel restoration. Rejected or fully resisted spells earn no removal attempt; secondary damage and ongoing ticks do not repeat checks.

**Arcane Cascade example:** at Expert, D = 300 and H = 100 give 120 spill to **each** of two secondary enemies before defenses, for up to 340 total HP loss. The spill is simultaneous and never divided or chained. With only one secondary, it is hit once.

Metamagic's **Arcane Ballistics** permits enchanted shooters to fire while engaged. Sorcery's **[Arcane Arsenal](Skills-Magic#sorcery-magic)** instead improves Focus Magic's ranged damage; these are separate perks.

Halon's **Unraveler** adds **five percentage points to optional removal chance only**: 25% / 35% / 45%, when the relevant removal perk is owned. It does not improve the core percentages. Fresh Halon starts with Basic Metamagic and Warcasting, **Unraveling Magic**, and **Dispel** in his spellbook. His starting perk enables Unraveler’s improved enemy-enchantment removal chance. Existing developed heroes keep their acquired Skills, perks and known spells. Retired Mana Recycling, Purging Formula, Hex Weaving, Matterbreaker, Magical Memory and Arcane Rupture are absent from the current pool. Numerical values remain prototype baselines; this page establishes no runtime, graphical or balance acceptance.

### Metamagic: Double Cast (Beta)

**0.93.0 and later Betas** replace the passive Metamagic above with **Double Cast** for new games; games saved in 0.92.x keep it.

- **Double cast.** After the hero casts a spell with the Hero Action, the hero may immediately cast one more combat spell at its normal Mana cost. The follow-up must be a **different** spell, uses ordinary targeting and legality, cannot issue an Order and cannot start another double cast.
- **Uses per combat:** **1 / 2 / 3** at Basic / Advanced / Expert. A use is spent only when the follow-up spell resolves. Any other action, the next creature's turn or the end of the round forfeits the offer at no cost.
- The spellbook and quick-spell panel show when a follow-up is ready and how many uses remain; the hero status shows the remaining follow-up casts.
- Computer opponents use double casts.

Choose **one Basic, one Advanced and one Expert perk**, separately and in order. All ten are new and replace the passive perks above.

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

From 0.93.0 to 0.94.0 Beta 3, Halon's Beta specialty was **Spellweaver**: one more Metamagic use per combat (2 / 3 / 4). From 0.94.0 Beta 4 he has [Nullifying Shot](Heroes#0940-beta-4-academy-specialties) instead, and Spellweaver is [retired](Graveyard-of-Discarded-Ideas#halon-academy); games started earlier keep it. Fresh Halon starts with Basic Metamagic, Basic Warcasting, **Formula Reserve** and Dispel; from Beta 4 fresh Theodorus starts with **Mana Siphon**. Numbers are provisional.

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
