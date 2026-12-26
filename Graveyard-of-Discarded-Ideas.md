# Graveyard of Discarded Ideas

New Horizons changes quickly. Skills, perks, spells and hero specialties have
been rewritten many times since the first Early Access release, and some ideas
disappeared completely. This page keeps a record of them: what they did, which
versions had them, why they were replaced, and what (if anything) took their
place.

It covers mechanics that players could actually meet in a release. A short
section at the end lists designs that were accepted but replaced before any
release.

## How to read this page

- **In versions** gives the first and last public release that had the
  mechanic. 0.89.0 and 0.92.0 were withdrawn before download, so they are not
  used as start or end points. 0.93.x and the 0.94.0 Betas were the Beta
  track; Stable 0.94.0 brought all of their changes to Stable. "Stable
  (0.92.x)" means the 0.92.x line, the last Stable before 0.94.0.
- Nothing on this page is current: an entry that ends at 0.92.8 left the Beta
  track in the Beta named and left Stable with 0.94.0.
- **Why it left** uses the reasons recorded when the change was made. When no
  reason was recorded, the entry says "Reason not recorded" and describes only
  what changed.
- All numbers were provisional when they were in the game. They are listed so
  you can compare versions, not as balanced values.
- Several releases needed a new game. The current version loads only recent
  saves; see [Save compatibility](Home#save-compatibility).
- Anything marked **(unverified)** could not be confirmed from the release data.

## Renamed, not removed

These kept their mechanics (at least at first) under a new name.

| Old name | New name | Changed in |
| --- | --- | --- |
| Tower | Academy | before 0.85 |
| Shroud of Malassa | Shroud of Nighon | 0.88.1 |
| Sylvan Luck | Sylvan Tactics (new mechanics too, see Rampart) | 0.88.1 |
| Soul Harvester (Necromancy) | Soul Drinker | 0.88.1 |
| Elemental Rebirth | Elemental Attunement (new mechanics too, see Conflux) | 0.89 |
| Command (Skill) | Warfare | 0.90 |
| Divine Mandate | Consecrated Arms (new mechanics too, see Castle) | 0.92.1 |
| Energy Elemental | Plasma Elemental | 0.91 |
| Master of Bones (Necromancy) | Bone and Steel | 0.87 |
| Warcasting (Arcane Inspiration) | Spell-Forge; a new Skill took the name Warcasting | 0.94.0 Beta 4 |
| Elemental Attunement | Elemental Tides (new mechanics, see Conflux) | 0.94.0 Beta 19 |
| Ranger (Rampart class) | Warden | 0.94.0 Beta 23 |
| Power Lich | Archlich | 0.94.0 Beta 23 |
| Pegasus, Silver Pegasus | Priestess, Archpriestess (new abilities too) | 0.94.0 Beta 26 |
| Opportunist (Luck) | Lucky Break | 0.94.0 Beta 26 |
| Bulwark of the Mire | Handling of Hazardous Beasts (new mechanics, see Fortress) | 0.94.2 |
| Leadership modes Off, Soft, Hard | Unlimited, Restrained, Capped (Capped became the default) | 0.94.3 |
| Leadership modes Restrained, Capped | Soft, Hard (their earlier names) | 0.96.0 Beta 1 |
| Leadership mode Unlimited | Off (its earlier name) | 0.96.0 Beta 2 |
| Sir Mullich (special Knight) | Lady Hortenilla (new specialty too, see [Heroes](Heroes#lady-hortenilla)) | 0.96.0 Beta 2 |
| Witch's Hut (Fortress First Aid Tent) | Mire Coven Lodge | 0.94.3 |
| Ogre Bulwark (Krellion) | Prizefighter's Roar | 0.94.0 Beta 9 |
| Gelare (Conflux hero) | Elandris (new specialty too, see Hero specialties) | 0.94.0 Beta 19 |

0.94.0 Beta 25 renamed eleven hero specialties whose names matched or echoed a
perk, a spell or a creature ability. What they do did not change.

| Hero | Old name | New name |
| --- | --- | --- |
| Sylvia | Forced March | Fresh Horses |
| Christian | Point-Blank Shot | Heavy Bolts |
| Vokial | Blood Scent | Predator's Thirst |
| Alamar | Plaguebearer | Plague Warden |
| Jeddite | Soul Binder | Chain of Souls |
| Adela | Benediction of Arms | Anointed Ranks |
| Xsi | Unyielding Bones | Iron Marrow |
| Ufretin | Runic Endurance | Grudgestone |
| Ash | Bloodfire | Baptism of Fire |
| Alkin | Stone Gaze | Baleful Eye |
| Cyra | Focus Magic | Arcane Aim |

---

## Castle: Divine Mandate and Consecrated Arms

Castle's faction Skill has had four designs. All of them link Orders with
holy magic.

### Paired Mandate (Divine Mandate 1)

- **What it did:** After the Hero Action cast a Light spell, the hero got one
  extra Order-only action usable until the end of the round. After an Order,
  the hero got one extra Light-spell-only action instead. Basic, Advanced and
  Expert allowed 1, 2 and 3 completed pairs per combat.
- **In versions:** 0.85 – 0.88.1
- **Why it left:** The follow-up could be held until the round ended, which is
  the same structure that removed Metamagic's Multicast. 0.88.2 made the faction
  Skills automatic, so the pairing no longer needed a separate decision.
- **Where it lives now:** The spell-and-Order link continues in every later
  version. Loynis's Sermon (0.93.1) grants a prayer when he casts a Light
  spell, which is the closest current form of "spell feeds the Order".

Its ten perks all worked on the pair:

| Perk | Tier | What it did |
| --- | --- | --- |
| Sacred Command | Basic | A Mandate Order gained +10 percentage points of efficiency. |
| Consecrated Casting | Basic | A Mandate Light spell gained +10% to its Spell Power part. |
| Shared Purpose | Basic | A stack hit by both the paired spell and the Order gained +1 Morale until its next activation. |
| Chaplain's Reserve | Basic | Recover 3 Mana after the first pair each combat. |
| Divine Discipline | Advanced | A Mandate Order that normally ended at round end lasted through each recipient's next real activation. |
| Purifying Mandate | Advanced | A Mandate Light spell that removed a magical debuff also removed one physical affliction. |
| Knightly Sequence | Advanced | Order first: the paired spell cost 2 less Mana. Spell first: the paired Order gained +5 percentage points. |
| Royal Standard | Advanced | Stacks under a Mandate Order treated negative Morale as 0. |
| Mandate of Heaven | Expert | The first pair each combat did not count against the per-combat limit. |
| Crown and Altar | Expert | The second action of a pair gained +20% on stacks the first action also affected. |

### Automatic Light (Divine Mandate 2)

- **What it did:** Issuing an Order automatically cast one useful beneficial
  Light spell the hero knew, free of Mana and without another action. If a mass
  version was known it was preferred, so this often blessed the whole army.
  Basic, Advanced and Expert gave 1, 2 and 3 free casts per combat and made
  Order effects 5, 10 and 15 percentage points stronger.
- **In versions:** 0.88.2 – 0.91.2
- **Why it left:** Reason not recorded. Its successor was written to need no
  spellbook, no Light Magic and no "find a useful spell" check.
- **Where it lives now:** The idea of an Order granting a blessing became the
  prayers of Consecrated Arms.

| Perk | Tier | What it did |
| --- | --- | --- |
| Sacred Command | Basic | Order recipients gained +1 Morale and +1 Luck for the Order's duration. |
| Knightly Valor | Basic | Order recipients dealt +10% melee damage. |
| Chaplain's Reserve | Basic | Each free Mandate spell restored 3 Mana. |
| Shield of Faith | Basic | Order recipients took 10% less damage from enemy attacks. |
| Righteous Discipline | Advanced | Order recipients gained one extra retaliation. |
| Unwavering Standard | Advanced | Order recipients treated negative Morale as 0. |
| Inspiring Leadership | Advanced | Recipients of the free Light spell gained +2 Speed. |
| Consecrated Arms | Advanced | Order recipients ignored 10% of their target's Defense in melee. (The Skill later took this perk's name.) |
| Mandate of Heaven | Expert | Two more free Light spells per combat, five in total at Expert. |
| Divine Fury | Expert | While under an Order, attacks and retaliations had a 10% chance to cast a free Holy Wrath. |

### Random Prayers (Consecrated Arms 3)

- **What it did:** Each Order granted one of six prayers at random to **every**
  recipient of that Order. Prayer strength used Faith (Spell Power plus
  Knowledge), plus 0, 50 or 100 Faith by rank. The prayers are Divine Purpose,
  Dauntless Assault, Steadfast Soul, Vicarious Redemption, Unbroken Vow and
  Heaven's Judgment. Antiphonal Prayer gave two different random prayers.
- **In versions:** 0.92.1 – 0.92.8. Replaced on the Beta track in 0.93.0.
- **Why it left:** Player feedback. A random prayer could not be planned around
  and was often useless. Because the prayer reached every recipient, army-wide
  Orders such as Charge!, Riposte! and Hold the Line! were the only sensible
  carriers, and they became too strong.
- **Where it lives now:** [Consecrated Arms](Skills-Faction#consecrated-arms)
  keeps the six prayers, their Faith formulas and all ten perks. You now choose one prayer and one recipient
  when you issue the Order.

---

## Rampart: Sylvan Luck and Sylvan Tactics

Rampart's Skill started as a Luck Skill, then became an Initiative Skill whose
perks were rebuilt three times.

### Sylvan Luck

- **What it did:** Basic, Advanced and Expert gave +1, +2 and +3 Luck, and
  raised the Lucky Strike multiplier to 2.25x, 2.60x and 3.00x.
- **In versions:** 0.85 – 0.87.1
- **Why it left:** gandalf196 moved Rampart toward initiative and battlefield
  tactics. No further reason was recorded.
- **Where it lives now:** Sylvan Tactics keeps the Expert perk Perfect Moment
  as the Luck payoff. Iona's Wheel of Fortune and Ivor's Forest Ambush keep
  Luck themes in Rampart and Conflux specialties.

| Perk | Tier | What it did |
| --- | --- | --- |
| Elven Precision | Basic | Lucky ranged attacks ignored 25% Creature Defense. |
| Forest's Favor | Basic | A stack's first positive Luck trigger each combat gave +2 Speed for that activation. |
| Serendipity | Basic | Until a stack triggered positive Luck once, it counted +1 Luck for the trigger chance. |
| Lucky Recovery | Basic | A melee Lucky Strike healed the attacker for 10% of the damage dealt. |
| Shared Fortune | Advanced | After a Lucky Strike, adjacent friendly stacks gained +1 Luck until their next activation. |
| Nature's Providence | Advanced | The first negative Luck trigger against your army each round was ignored. |
| Fortunate Aim | Advanced | Shooters gained +1 Luck against the Focus Fire! target. |
| Wild Chance | Advanced | Creatures summoned by Nature spells inherited the hero's Sylvan Luck bonuses. |
| Perfect Moment | Expert | The first eligible attack each combat by a stack with +5 Luck or more was automatically lucky. (The name lives on with a new effect: Lucky Strikes deal 3.5x damage.) |
| Cascading Fortune | Expert | A Lucky Strike that destroyed a stack gave the next friendly stack to act +3 Luck. |

### Sylvan Tactics, first roster: Waiting and movement

- **What it did:** Ranks gave +1, +2 and +3 Initiative (this part is still
  current). The perks were built around Waiting, Defending, moving and
  shooting together: an ambush-and-patience identity.
- **In versions:** 0.88.1 – 0.91
- **Why it left:** Several perks overlapped other Skills. Crossfire was a copy
  of Archery's Advanced perk of the same name, and the Wait and Defend perks
  crowded Battlecraft's space. 0.91.1 replaced the roster with perks for
  Rampart's own creatures.
- **Where it lives now:** Fleetfoot, Patient Hunter, Dappled Cover, Disruptive
  Strike and Quick Redeployment came back in the mixed roster (0.92.1). The four
  below never returned.

| Perk | Tier | What it did |
| --- | --- | --- |
| Measured Advance | Basic | +10% melee damage after moving at least 1 hex and at most half the stack's Speed. |
| Covering Fire | Advanced | A damaging ranged hit gave adjacent friendly stacks 15% ranged damage reduction until their next activation. |
| Crossfire | Advanced | +15% ranged damage against an enemy another friendly shooter had already hit this round. |
| Wild Hunt | Expert | The first enemy stack destroyed by a friendly creature attack each round gave all friendly creatures +2 Speed for the rest of the round. |

### Sylvan Tactics, second roster: Rampart creature alliance

- **What it did:** Most perks strengthened one Rampart creature family.
- **In versions:** 0.91.1 – 0.91.2
- **Why it left:** Reason not recorded. The design notes had already flagged the
  cost of this approach: each perk only works if you field that one creature.
- **Where it lives now:** Hunting Pack, Evergreen Blessings, Kindred Flame and
  Ancient Accord stayed in the mixed roster. The five below were dropped.

| Perk | Tier | What it did |
| --- | --- | --- |
| Dwarven Hardiness | Basic | Negative temporary spells on your Dwarves lasted at most one round. |
| Disarming Shot | Basic | Damaging hits by your Elves removed one of the target's remaining retaliations. |
| Briar Grip | Basic | Enemies bound by your Dendroids dealt 20% less attack and retaliation damage. |
| Silver Wings | Advanced | Your Pegasi raised the enemy hero's spell-cost penalty by 2 more Mana. |
| Sacred Grove | Advanced | Your Unicorns' aura protected friendly beneficial spells from enemy Dispel. |

### Sylvan Tactics 3: earlier versions of three perks

- **In versions:** 0.92.1 – 0.92.8. Changed on the Beta track in 0.93.0
  (Sylvan Tactics 4.1).
- **Why it changed:** Player feedback. These perks rewarded playing against
  Rampart's nature. Its melee creatures want to close distance fast, but Dappled
  Cover rewarded Waiting, Quick Redeployment cost a whole turn of Defending, and
  Hunting Pack only helped Centaurs in one situation.

| Perk | Stable (0.92.x) | 0.93.0 – 0.94.0 Beta 1 |
| --- | --- | --- |
| Hunting Pack | Centaurs deal +25% damage to targets adjacent to another friendly Rampart creature. | Rampart creatures deal +15% damage to enemies that have not acted this round. |
| Dappled Cover | Waiting creatures take 20% less ranged damage. | A creature that moved at least 3 hexes takes 20% less ranged damage until its next activation. |
| Quick Redeployment | Defending gives +2 Speed next activation. | Retaliating gives +2 Initiative until the next activation. |

### Sylvan Tactics 4.1: the perks Ambush replaced

- **What it did:** Sylvan Tactics had no Concealment or Ambush strikes. Its
  pool was the mixed roster of 0.92.1 with the three revised perks above.
- **In versions:** 0.93.0 – 0.94.0 Beta 1
- **Why it left:** Reason not recorded. 0.94.0 Beta 2 turned the Skill into
  Ambush.
- **Where it lives now:** [Sylvan Tactics](Skills-Faction#sylvan-tactics).
  Forest Cover, Startle and Apex Predator took the places of the three perks
  below, and Hunting Pack, Patient Hunter, Dappled Cover and (in 0.94.0 Beta
  22) Fleetfoot were rewritten around Waiting and Ambush strikes.

| Perk | Tier | What it did |
| --- | --- | --- |
| Kindred Flame | Advanced | Green and Gold Dragon breath attacks did not damage friendly creatures. |
| Quick Redeployment | Advanced | See the table above. |
| Ancient Accord | Expert | Your beneficial hero spells bypassed friendly Rampart creatures' innate spell-level immunity. |
| Fleetfoot (old) | Basic | +1 Speed during each creature's first activation of combat. Since 0.94.0 Beta 22: +1 Speed after each Wait. |

---

## Academy: Metamagic

Metamagic has had four released designs. The newest, Double Cast,
deliberately brings back the first one.

### Multicast (Metamagic 1)

- **What it did:** After casting with the Hero Action, the hero got an optional
  extra Spell Action usable until the end of the round. Basic, Advanced and
  Expert allowed 1, 2 and 3 extra spells per combat. The extra spell paid
  normal Mana and could not chain.
- **In versions:** 0.85 – 0.88.1
- **Why it left:** The extra spell could be held until the round ended, so the
  computer opponent had to plan spell pairs across a whole round.
- **Where it lives now:** Double Cast (Metamagic 6, 0.93.0) brings it back:
  the second spell must be cast **immediately** and must be a different spell.
  Formula Reserve returned as a Double Cast perk.

| Perk | Tier | What it did |
| --- | --- | --- |
| Spell Sequencing | Basic | The extra spell gained +15% if it was from a different school than the first. |
| Arcane Economy | Basic | Extra spells cost 2 less Mana (minimum 1). |
| Focused Pairing | Basic | A hostile extra spell on the same target ignored 20% of its Magical Damage Reduction. |
| Arcane Acquisition | Basic | Focus Magic cast as the extra spell applied 2 Arcane Breach marks to unmarked targets. |
| Echoed Duration | Advanced | Effects from the extra spell lasted 1 more round. (Similar now: Afterglow.) |
| Split Focus | Advanced | The extra spell gained +10% on a different target from the first. |
| Formula Reserve | Advanced | Restore 3 Mana after each completed sequence. (Returned in Double Cast as a Basic perk.) |
| Spell Buffer | Advanced | Once per combat, an unused extra spell gave 6 temporary Mana when it expired. |
| Grand Metamagic | Expert | The third sequence allowed two extra spells instead of one. |
| Perfect Sequence | Expert | Each extra spell different from earlier spells in the sequence gained +20%. |

### Points (Metamagic 3)

- **What it did:** The hero started combat with 1 Metamagic point, gained 1
  each later round and could hold up to 12. Each point gave +1%, +2% or +3% spell
  effectiveness and Magic Penetration by rank.
- **In versions:** 0.88.2 – 0.91.2
- **Why it left:** Reason not recorded. It was replaced together with the
  Sorcery revision in 0.92.1.
- **Where it lives now:** Several ideas reappear in Double Cast: Arcane Shield
  resembles Arcane Ward, Lingering Magic resembles Afterglow, and Arcane
  Singularity resembles Spellstorm.

| Perk | Tier | What it did |
| --- | --- | --- |
| Arcane Catalyst | Basic | +1 point after each spell you cast manually. |
| Arcane Shield | Basic | Each round, friendly stacks got a shield of 1% of their total HP per point. |
| Mana Conduit | Basic | Restore 1 Mana per 3 points at the start of each round. |
| Lingering Magic | Basic | Your enchantments lasted 1 extra round per 3 points. |
| Arcane Feedback | Advanced | +1 point after each spell the enemy hero cast manually. |
| Spell Fracture | Advanced | Your damaging spells shortened beneficial effects on hit enemies by 1 round. |
| Arcane Wellspring | Advanced | Start combat with 3 points instead of 1. |
| Arcane Attunement | Advanced | Friendly stacks gained +1 Initiative per 4 points. |
| Arcane Echo | Expert | Your first damaging spell each round repeated 25% of its damage for free. |
| Arcane Singularity | Expert | After reaching 10 points, spells cost 25% less Mana for the rest of combat. |

### Overkill (Metamagic 5)

- **What it did:** Three rank effects at once:
  - a single-target damage spell that killed its target spilled 30%, 45% or 60%
    of the excess damage to the nearest other enemy (Arcane Overflow);
  - your area, chain and global spells dealt only 70%, 55% or 40% damage to your
    own creatures;
  - a resisted single-target debuff had a 30%, 45% or 60% chance to try again.
- **In versions:** 0.92.1 – 0.92.8. Replaced on the Beta track in 0.93.0.
- **Why it left:** Player feedback. Its core changed all of magic at once, which
  made combinations too large to balance, and players asked for the original
  multicast back.
- **Where it lives now:** [Double Cast](Skills-Faction#metamagic). None of the
  ten perks below carried over.

| Perk | Tier | What it did |
| --- | --- | --- |
| Unraveling Magic | Basic | Damaging spells had a 20/30/40% chance per effect to strip enemy enchantments; each removed Mana dealt 10 damage. |
| Reconstituting Magic | Basic | Buffs had a 20/30/40% chance to strip debuffs from allies; each removed Mana gave 15 healing/resurrection HP. |
| Conserved Formula | Basic | Refund the Mana of a single-target spell that was fully resisted. |
| Disruptive Casting | Basic | Each enemy stack damaged by your spell lost three shots. |
| Spell Sculpting | Advanced | Your damaging spells dealt no damage to your own creatures. |
| Widen Spells | Advanced | Aimed area spells gained one extra hex ring at no extra cost. |
| Levitation | Advanced | Your beneficial enchantments also granted Flying. |
| Arcane Ballistics | Advanced | Creatures carrying your enchantments could shoot while enemies stood next to them. |
| Arcane Cascade | Expert | Arcane Overflow hit the two nearest other enemies, each for the full spill. |
| Empowered Spells | Expert | Single-target damaging spells could not be resisted (immunity still applied). |

---

## Inferno: Demonic Gating

### Demonic Reserve gating

- **What it did:** Inferno heroes kept a Demonic Reserve of owned Inferno
  creatures outside the seven army slots. A stack could spend its activation to
  open a Gate within 3 hexes, and a reserve stack arrived there next round
  (Core only at Basic; Elite at Advanced; Champion at Expert). Losses among gated
  troops were permanent, and survivors returned to the reserve.
- **In versions:** 0.85 – 0.88.1
- **Why it left:** 0.88.2 replaced reserve transfers with temporary
  reinforcements, for a simpler decision model. Existing reserve troops in old
  saves were kept.
- **Where it lives now:** Current Gating summons temporary copies (30% of the
  opening stack's creatures) that vanish after combat. Most perks kept their
  names.

| Perk | Tier | What it did | Now |
| --- | --- | --- | --- |
| Mobile Gate | Advanced | Move up to half Speed and open a Gate as one activation. | Replaced by Infernal Onslaught |
| Chain Gate | Advanced | After a gated stack destroyed an enemy, the next Gate arrived one step sooner. | Replaced by Hellstride |
| Reserve Discipline | Advanced | Gated stacks ignored negative Morale in their arrival round. | Became Infernal Discipline, for the whole combat |
| Endless Legion | Expert | After a win, 50% of gated Core and Elite casualties returned to the reserve. | Same name: reinforcements are 50% instead of 30% |

---

## Necropolis: Necromancy

### Alternative raised creatures (original roster)

- **What it did:** The first Necromancy roster raised other creatures besides
  Skeletons and widened which casualties counted.
- **In versions:** 0.85 – 0.86 (Ossuary until 0.87)
- **Why it left:** 0.87 refocused Necromancy on growing a Skeleton army within
  Leadership limits. Perks that raised other creatures were replaced by
  Skeleton benefits, and magical-damage casualties began to count without a perk.
- **Where it lives now:** Skeleton protection, retaliation, recovery and Speed
  perks (Graveplate, Tomb Guard, Grave Knowledge, Death March).

| Perk | Tier | What it did |
| --- | --- | --- |
| Corpse Preservation | Basic | Casualties from magical damage counted for Necromancy. |
| Dark Conversion | Basic | Every 3 Skeletons from Core casualties became 1 Zombie instead. |
| Black Harvest | Basic | After raising 10+ creatures, recover 1 Mana per 10, up to 10. |
| Bone Collector (old) | Basic | Raise 5 more percentage points of casualties. |
| Soul Harvester (old) | Advanced | Every 6 Skeletons from Elite casualties became 1 Wight. |
| Death Lord | Advanced | Construct and Elemental casualties counted at 25%. |
| Grave Knowledge (old) | Advanced | 20% of defeated Undead enemies could be raised as Skeletons. |
| Ossuary | Advanced | Raised creatures that did not fit the army went to the nearest owned Necropolis. Replaced by Dead Man's Luck in 0.87.1. |
| Lord of the Dead (old) | Expert | After beating an army with a Champion, 12 raised Skeletons became 1 Bone Dragon. |

### Earlier values of current Necromancy perks

| Perk | Earlier versions | Now (since 0.88.1) |
| --- | --- | --- |
| Grave Knowledge | 0.87: recover 20% of your own fallen Skeletons. 0.87.1: 50%. | 35% |
| Bone Collector | 0.87.1: +50% raised Skeletons. | +25% |
| Soul Drinker (Soul Harvester) | 0.87: 1 Mana per 10 raised, up to 10. 0.87.1: 1 Mana per Skeleton, up to 50. | 1 Mana per Skeleton, up to 30 |
| Boneward | 0.87: 30% less magical damage. 0.88.1 – 0.94.0 Beta 22: 50% chance to resist hostile spells. | +30% Magic Resistance |
| Tomb Guard | 0.87: Advanced, +1 retaliation per round. | Expert, Double Strike |
| Death March | 0.87: Expert. | Basic |

The 0.88.1 cuts followed playtest feedback that recovering your own losses on
top of fresh raising made losses too easy to replace.

Necromancy's Skeleton Leadership discount (50/60/70%) was absent in 0.90,
while army Command replaced Leadership, and returned in 0.91.

---

## Dungeon: Shroud of Nighon

| Perk | Tier | What it did | In versions | Now |
| --- | --- | --- | --- | --- |
| Ambusher | Basic | Each stack's first flanking attack in a combat dealt +20% damage. | 0.85 – 0.88.1 | Replaced by Shadow Hex (+15% hero spell damage to flanked enemies) |
| Night Prowler | Advanced | Passing through an enemy's hexes gave +10% damage on the next attack that activation. | 0.85 – 0.88.1 | Replaced by Exposed Weakness |

**Why they left:** Reason not recorded. Both replacements tie flanking to the
hero's spells, giving Dungeon's spellcasters a reason to take the Skill.
(unverified: intent)

### Vanish

- **What it did:** Expert perk. After destroying an enemy with a flanking melee
  attack, the attacker could move up to half its Speed. It gained no additional
  attack.
- **In versions:** 0.85 **(unverified: first version)** – 0.94.1
- **Why it left:** Reason not recorded. Its replacement works with attacks of
  opportunity, which arrived in 0.94.0 Beta 26.
- **Where it lives now:** [Permanent Shadow](Skills-Faction#shroud-of-nighon):
  Dungeon creatures in the hero's army never provoke attacks of opportunity. A
  game saved in 0.94.0 or 0.94.1 turns Vanish into Permanent Shadow on load.

Three other Shroud perks changed without leaving: Veiled Movement covered
"movement-based reaction attacks" until 0.94.0 Beta 26 and now covers attacks
of opportunity and Overwatch on moves through an occupied hex; Evasive Shroud
gave 15% physical damage reduction on Stable 0.92.x and now gives +15% Melee
and Ranged Resistance; Encircled Doom's rule is unchanged, but its text was
rewritten in 0.94.2 to say how the sides around the target count.

---

## Stronghold: Bloodrage (earlier values)

No Bloodrage perk was removed. Four changed in 0.88.2:

| Perk | 0.85 – 0.88.1 | Since 0.88.2 |
| --- | --- | --- |
| First Blood | First destroyed stack gives 2 increments. | 3 increments |
| Blood Scent | +1 increment against enemies below 50% HP. | +2 increments |
| Rage Through Pain | 1 personal increment the first time a stack falls below 50% HP. | 2 increments the first time it takes damage |
| Avatar of Rage | At maximum Bloodrage, ignore 25% Creature Defense. | Ignore 5% per increment, up to 25% |

---

## Fortress: Bulwark of the Mire

### Bulwark of the Mire

- **What it did:** Stacks that held their ground used the hero's Defense. While
  Defending (from 0.94.0 Beta 26: Holding, that is Defending without having
  moved), a stack gained protection of 5% + 0.10% × Hero Defense / 7.5% +
  0.15% × Hero Defense / 10% + 0.20% × Hero Defense by rank until its next
  activation: physical damage reduction at first; in its last versions, Melee
  and Ranged Resistance capped at 10% / 15% / 20%. The first melee attacker
  suffered a pre-emptive hit at 50% / 75% / 100% normal damage. At Advanced and
  Expert the stack reflected 25% / 50% of the melee physical damage it actually
  received.
- **In versions:** 0.85 **(unverified: first version)** – 0.94.1
- **Why it left:** Reason not recorded. 0.94.2 replaced the whole Skill.
- **Where it lives now:**
  [Handling of Hazardous Beasts](Skills-Faction#handling-of-hazardous-beasts)
  gives each Fortress creature an ability of its own instead. None of the ten
  perks below carried over. A game saved in 0.94.0 or 0.94.1 takes the new
  Skill on load and refunds its Bulwark perks, so their tiers are offered
  again. Tazar's Holdout, which strengthened Bulwark, now gives his Holding
  stacks Melee and Ranged Resistance of its own.

| Perk | Tier | What it did |
| --- | --- | --- |
| Mireborn | Basic | On swamp or rough terrain, Bulwark granted 5 more percentage points of protection. |
| Thick Hide | Basic | Bulwark's reflection also applied to ranged physical creature damage at half its percentage. |
| Bog Ambush | Basic | Bulwark's pre-emptive attack gained +25 percentage points of normal damage, capped at 100%. |
| Toxic Spines | Basic | Once per Defending stack per round, the first melee enemy damaged by its reflection was Poisoned for its next three activations: reflected damage ÷ 4 (minimum 1), then 1.5×, then 2× that. Cure removed it; Dispel did not. |
| Deep Bulwark | Advanced | A stack benefiting from Bulwark could not be forcibly displaced by non-magical effects. |
| Swamp Renewal | Advanced | At its next activation after Defending, a surviving stack restored 10% of the physical creature damage it suffered while Defending; casualties were not restored. |
| Mire Grip | Advanced | A melee attacker that damaged a Bulwark stack lost 2 Speed until its next activation. |
| Shared Cover | Advanced | Adjacent friendly stacks that were also Defending received half of the hero's Bulwark protection. |
| Immovable | Expert | While Defending, the first creature attack against each Bulwark stack each round was weakened: 25% less final physical damage at first, +10% Melee and Ranged Resistance in its last versions. |
| Vengeful Mire | Expert | Bulwark's melee reflection rose by 25 percentage points, to a maximum of 75%. |

---

## Conflux: Elemental Rebirth and Elemental Attunement

### Elemental Rebirth

- **What it did:** When a non-summoned friendly stack died, a random Elite
  Elemental appeared in its place with 25%, 40% or 50% of the lost stack's
  maximum HP by rank.
- **In versions:** 0.85 – 0.88.2
- **Why it left:** Reason not recorded. Its replacement, Elemental Attunement,
  swapped random summons on death for fixed bonuses to Elementals already on
  the battlefield.
- **Where it went:** Elemental Attunement (below). Greater Essence and Perfect
  Convergence kept their names with new effects.

| Perk | Tier | What it did |
| --- | --- | --- |
| Elemental Attunement (perk) | Basic | A reborn Elemental matching the terrain had +20% HP. |
| Swift Rebirth | Basic | A reborn Elemental acted right after the current activation. |
| Elemental Memory | Basic | A reborn Elemental inherited the dead stack's positive Morale and Luck for the round. (Removed in 0.88.2.) |
| Primal Burst | Basic | A reborn Elemental dealt 10% of its HP as damage to adjacent enemies. |
| Greater Essence (old) | Advanced | Rebirth created 15 more percentage points of HP. |
| Elemental Ward | Advanced | Reborn Elementals took 20% less magical damage. (Removed in 0.88.2.) |
| Adaptive Element | Advanced | Rebirth chose Elementals suited to the terrain. |
| Rebirth Chain | Advanced | Once per combat, a dying reborn Elemental created another at 25% HP. |
| Perfect Convergence (old) | Expert | Rebirth always created the terrain's own Elemental. |
| Phoenix Spark | Expert | Once per combat, your first fallen Champion became a temporary Phoenix. |
| Elemental Conduit (old, 0.88.2 only) | Basic | +15% hero spell damage per living reborn stack. |
| Elemental Cataclysm (old, 0.88.2 only) | Advanced | A destroyed reborn stack dealt 20% of its HP as magical damage to adjacent enemies. |

**Primordial Host** (Expert, Elemental Attunement) had a different effect in
0.89.1: your Elementals, Firebirds and Phoenixes needed 20% less Leadership.
From 0.90 it gave them +15% attack and retaliation damage.

### Elemental Attunement

- **What it did:** Successfully casting a Fire-, Water-, Air- or Earth-tagged
  hero spell Attuned the matching Elemental family (Fire/Plasma, Water/Ice,
  Air/Storm, Earth/Magma) for the rest of the combat. Firebirds and Phoenixes
  qualified after any element. Attuned creatures dealt +20%, +30% or +40%
  attack and retaliation damage by rank.
- **In versions:** 0.89.1 – 0.94.0 Beta 18. (0.94.0 Beta 18 was not published,
  so Beta 17 was the last release that had it.)
- **Why it left:** Reason not recorded. Its replacement needs no spell or
  Mana.
- **Where it lives now:** [Elemental Tides](Skills-Faction#elemental-tides):
  each combat round brings one tide, and the matching Elementals gain its
  bonuses. None of the ten perks below carried over.

| Perk | Tier | What it did |
| --- | --- | --- |
| Magma Weapons | Basic | Attuned creatures dealt 20 more percentage points of melee attack and retaliation damage. |
| Storm Bolts | Basic | Attuned creatures dealt 20 more percentage points of ranged attack damage. |
| Elemental Conduit | Basic | Your hero's damaging spells dealt 15% more damage. |
| Water Veil | Basic | Attuned creatures took 20% less magical damage from spells. |
| Greater Essence | Advanced | Your Elementals, Firebirds and Phoenixes gained 25% maximum HP. |
| Stonebound Magic | Advanced | All friendly creatures took 0.25% less physical damage per point of your hero's final Spell Power, capped at 15%. |
| Primal Vigilance | Advanced | Attuned creatures gained one additional retaliation per round. |
| Elemental Cataclysm | Advanced | Your hero's elemental area-damage spells dealt 25% more damage. |
| Primordial Host | Expert | Your Elementals, Firebirds and Phoenixes dealt +15% direct creature-attack and retaliation damage. |
| Perfect Convergence | Expert | Your hero's actual Spell Power rose by 25%. |

### Vault of Ashes

- **What it did:** A Conflux building that added 2 weekly Fire (later Plasma)
  Elemental growth.
- **In versions:** 0.85 – 0.91.2
- **Why it left:** Reason not recorded. It was removed in 0.92.1 without a
  replacement.

---

## Warcasting

### Spell and Order alternation

- **What it did:** After casting a spell with the Hero Action, your next Order
  before the end of the next round gained +10, +20 or +30 percentage points of
  efficiency. After issuing an Order, your next spell gained +10%, +20% or +30%
  on its Spell Power part. The bonus only paid off if you alternated.
- **In versions:** 0.85 – 0.88.1
- **Why it left:** Alternating just to earn the bonus felt forced, and it was
  expected to slow down computer turns. The 0.88.2 replacement drops
  the alternation completely and rewards every hero combat spell.
- **Where it lives now:** Arcane Inspiration: a hero combat spell gives friendly
  stacks +5%, +10% or +15% attack and retaliation damage until the next round.
  Spellward, the one perk that did not depend on alternation, stayed.

| Perk | Tier | What it did |
| --- | --- | --- |
| Martial Channeling | Basic | The Spell-to-Order bonus gained another +10 percentage points. |
| Arcane Channeling | Basic | The Order-to-Spell bonus gained another +10%. |
| Battle Meditation | Basic | Once per round, recover 3 Mana after using an Order-to-Spell bonus. |
| Enchanted Command | Advanced | Stacks affected by an empowered Order gained +1 Morale. |
| Combat Casting | Advanced | An empowered hostile spell ignored 15% of Magical Damage Reduction. |
| Tactical Weaving | Advanced | An armed bonus lasted two rounds instead of one. |
| Reactive Weave | Advanced | After an enemy hero's spell hit your army, your next Order got half the Spell-to-Order bonus. |
| Perfect Rhythm | Expert | Spell/Order/Spell (or the reverse) doubled the third action's bonus. |
| Master Synthesis | Expert | The first bonus each combat was +50% (or +50 percentage points). |

---

## Orders, Warfare and Command

### Protect! and Flank!

- **What they did:**
  - **Protect!** chose a protector and a ward; the protector intercepted the
    first melee attack against the ward each round with extra damage
    reduction (5% + 0.15% x Defense).
  - **Flank!** marked an enemy stack; your melee attacks against it dealt
    8% + 0.12% x Attack more damage, plus 4% per additional side it was
    attacked from.
- **In versions:** 0.85 – 0.86
- **Why they left:** Reason not recorded. Their replacements, Feint! and
  Vanguard!, are army-wide and need no target or coordinated positioning.
- **Where they live now:** Feint! (less retaliation damage) and Vanguard!
  (temporary Attack, Defense, Morale and Initiative). Dungeon's flanking is a
  separate system and was not affected.

Perks tied to these Orders changed with them in 0.87:

| Perk | Skill | 0.85 – 0.86 | Since 0.87 |
| --- | --- | --- | --- |
| Encirclement | Offense | Flank! +7% per extra side instead of +4%. | Spearhead: Charge! +5 percentage points |
| Shield Master | Armorer | Protect! intercepts the first two attacks. | Hold the Line! +5 percentage points |
| Combined Arms | Warfare | Flank! also helped shooters at 50%. | Feint! +5 percentage points (Focus Fire part kept) |

### Extra-Order perks (old Command Skill)

- **What they did:** These perks gave extra Orders or changed turn order.
- **In versions:** 0.85 – 0.88.2
- **Why they left:** 0.89 rewrote them to give passive bonuses instead of
  extra Order decisions or special activations.

| Perk | Tier | What it did | Now |
| --- | --- | --- | --- |
| Crisis Command | Advanced | Once per combat, when a friendly stack was destroyed, issue a free Order. | Unbroken Ranks |
| Double Command | Expert | Your first Order each combat also issued a different second Order. | Master Commander |
| Seize Initiative | Expert | Your first Order moved your latest-acting stack to act next. | Removed (see Grand Marshal) |
| Heroic Spirit (Discipline) | Expert | After an Order, positive hero Morale could grant an extra Order-only action. | Same name: Morale adds Order efficiency |
| Veteran Commander (old) | Advanced | Leadership-based parts of Orders gained +25 percentage points (until 0.89.1). | Same name: +2 Attack and Defense under your Orders |
| Battle Plan (old) | Basic | +1 maximum Command (until 0.89.1). | Same name: your first Order each combat is stronger |
| Grand Marshal | Expert | 0.89.1 only: +20% actual Leadership. | Removed from Warfare in 0.90 |

### Finite Command

- **What it did:** Every fighting hero had a limited number of Command points
  per battle. Each Order cost one point plus the normal Hero Action. Ranks of the
  Command Skill raised the maximum.
- **In versions:** 0.89.1
- **Why it left:** Reason not recorded. 0.90 removed the per-battle payment.
- **Where it lives now:** Orders cost only the Hero Action, and Warfare
  improves them.

---

## War Machines, Quartermaster and other Martial perks

### First Aid Tent and Ammo Cart perks

- **What they did:** Until 0.92.8 War Machines also governed the First Aid Tent
  and the Ammo Cart. 0.94.0 Beta 12 moved those perks to the new Quartermaster
  Skill and added four more, built on First Aid Tent healing and on Ammo Cart
  **Stores**.
- **In versions:** see the table.
- **Why they left:** Reason not recorded. 0.94.0 Beta 19 put the Cart and the
  Tent on the battlefield with hit markers, removed Stores and revised the
  Quartermaster perks.
- **Where they live now:** [Quartermaster](Skills-Martial#quartermaster).
  Swift Orderlies stayed; Reinforced Pavilion and Well-Stocked kept their names
  and now add hit markers.

| Perk | Tier | What it did | In versions |
| --- | --- | --- | --- |
| Surgeon | Basic | First Aid Tent healing also removed one physical affliction, prioritizing Poison, Disease and Bleeding. | until 0.94.0 Beta 17 |
| Quartermaster (perk), later Ready Reserves | Basic, later Advanced | Once per combat, while the Ammo Cart survived (later: had a Store), the first allied war machine to finish an activation acted again at 50%. | until 0.94.0 Beta 17 |
| Battlefield Medic | Advanced | The First Aid Tent also restored casualties: at first up to 50% of its healing, later 50% more casualty restoration from the treatment left after healing wounds. | until 0.94.0 Beta 17 |
| Field Workshop | Advanced | The First Aid Tent could repair surviving friendly war machines and town fortifications with its normal healing. | until 0.94.0 Beta 17 |
| Fortification Engineer | Expert | When defending a fortified town, defensive towers used 125% of the hero's Siege rating and could be manually targeted. | until 0.94.0 Beta 11 |
| Forager | Advanced | Refilling Cart Stores cost half. After a won battle, an empty Cart regained 1 Store for free. | 0.94.0 Beta 12 – Beta 17 |
| Triage | Expert | After treating its patient, the Tent treated the most injured other eligible friendly stack at 50% effectiveness. | 0.94.0 Beta 12 – Beta 17 |
| Supply Line | Expert | Cart benefits limited to the first use each round applied to the first two; standing Cart benefits gained 25%. | 0.94.0 Beta 12 – Beta 17 |
| Reinforced Pavilion (old) | Basic | The First Aid Tent had 50% more maximum HP. | 0.94.0 Beta 12 – Beta 17 |
| Well-Stocked (old) | Basic | The Ammo Cart held 4 Stores instead of 3. | 0.94.0 Beta 12 – Beta 17 |

### Earlier effects of current Martial perks

| Perk | Skill | Earlier effect | Now |
| --- | --- | --- | --- |
| Skirmisher | Archery | Until 0.94.0 Beta 25: a shooter could move up to half its Speed and then shoot at 75% normal damage in the same activation. | Your shooters do not provoke attacks of opportunity when moving away from enemies. |
| Battlefield Mastery | Battlecraft | On Stable 0.92.x: each round, the first eligible friendly stack to Wait or Defend received double the Skill-rank bonus for that action. | That stack gains +4 Defense until its next activation. |

---

## Armies and Leadership

### Hard stack limit from Leadership

- **What it did:** A stack could hold at most Leadership divided by the
  creature's Leadership requirement. Each of the seven slots had that capacity.
- **In versions:** 0.85 – 0.89.1
- **Why it left:** Reason not recorded. The 0.91 replacement lets extra
  creatures always add some damage.
- **Where it lives now:** Leadership efficiency (0.91): stacks can exceed
  capacity, every creature keeps full HP, and only the creatures above
  capacity add reduced damage (square-root efficiency).

### Army Command and slot enhancements

- **What it did:** A persistent army Command attribute unlocked and upgraded
  the seven army slots, with repeating slot enhancements. Authority granted
  Command.
- **In versions:** 0.90
- **Why it left:** Reason not recorded. 0.91 retired it and restored numerical
  Leadership.
- **Where it lives now:** Authority now adds 15%, 30% or 45% effective
  Leadership. The details of the 0.90 slot enhancements are **(unverified)**.

### Starting Leadership +20%

- **What it did:** Every class started with 20% more Leadership.
- **In versions:** 0.87.1
- **Why it left:** Reversed in 0.88.1. Reason not recorded.

### Neutral army calibration

- **What it did:** 0.88.1 defaulted neutral armies to 50% size. 0.88.2 to
  0.89.1 sized them by Leadership and available troops, at 100% of that
  calibrated count.
- **In versions:** 0.88.1 – 0.89.1
- **Why it left:** Reason not recorded.
- **Where it lives now:** Since 0.90, fresh games use the original stock
  neutral counts. Recruitment growth stays at 50% on its own setting.

---

## Magic

### Time Stop (Sorcery, Level 5)

- **What it did:** Put an area outside time until your next Hero Action
  (radius 1, or 2 at 100+ Spell Power). Creatures inside could not act, be
  damaged, be healed or receive effects, and their timers paused.
- **In versions:** 0.85 – 0.91.2
- **Why it left:** Retired with the 0.92.1 Sorcery revision, together with all
  time-stasis rules. Reason not recorded.
- **Where it lives now:** Forced Recall and Force Lance took the Level 5 slots.
  The perk Chronomancer (Time Stop radius cap 3) now strengthens Slow and Mass
  Slow by 20%.

### Spell Lock (Sorcery, Level 5)

- **What it did:** Sealed one stack against all magic for 1 to 3 rounds. On
  an ally it removed curses and froze its buffs' timers; on an enemy it removed
  buffs and froze its curses' timers. Frozen effects kept working.
- **In versions:** 0.85 – 0.91.2
- **Why it left:** Retired with the 0.92.1 Sorcery revision. Reason not recorded.
- **Where it lives now:** The perk Spellbinder (Spell Lock +1 round) now makes
  temporary Sorcery enchantments last 2 more rounds.

### Focus Magic with Arcane Breach marks

- **What it did:** Enchanted a friendly shooter for 3 rounds. Each damaging shot
  marked the enemy (up to 3 marks); each mark made all friendly shooters ignore
  5–12% of that enemy's Defense. It started at Level 3 and moved to Level 1 in
  0.88.1.
- **In versions:** 0.85 – 0.91.2
- **Why it left:** Rewritten in the 0.92.1 Sorcery revision. Reason not recorded.
- **Where it lives now:** Focus Magic now gives three hard ranged shots to a
  non-shooter, or extra damage to a shooter. The Sorcery perk Arcane Ballistics
  (ranged attacks ignore 25% Physical Damage Reduction against a 3-mark target)
  became Arcane Arsenal.

### Haste for heroes

- **What it did:** The classic Level 1 Haste.
- **In versions:** 0.85 – 0.88.1 for heroes
- **Why it left:** Focus Magic took Haste's Level 1 Sorcery slot in 0.88.1;
  0.88.2 removed Haste from hero spellbooks for consistency.
- **Where it lives now:** Haste still exists for creature and other non-hero
  effects. Haste starting spells became Focus Magic (Fafner, Cyra).

### Crusade! (Light, Level 5)

- **What it did:** For 3 rounds the whole army gained +3 to +6 Attack and
  Defense, +1 to +3 Initiative, 12–25% Magical Damage Reduction, and no negative
  Morale (values grew with Spell Power).
- **In versions:** 0.85 – 0.86
- **Why it left:** Reason not recorded. It was replaced together with Protect!
  and Flank! in the 0.87 Orders revision.
- **Where it lives now:** The Chosen: one stack gains Double Strike, unlimited
  retaliations, Flying and Charge. The Light perk Crusader (+1 round, no
  negative Morale) became Exalted Champion (+1 round of The Chosen).

### Magic Arrow Overcharger (earlier effect)

Until 0.88.2, Sorcery's Overcharger gave +1 maximum Overcharge and made each
Overcharge point add 17.5% base damage instead of 15%. Since 0.89 it only adds
one Overcharge level, as Overcharge itself was redesigned.

---

## Wisdom

The whole Wisdom roster except Intelligence, Mysticism and Mana Conservation
was replaced in 0.88.2.

- **In versions:** 0.85 – 0.88.1
- **Why it left:** gandalf196 replaced the roster as a whole. No reason was
  recorded for individual perks.

| Perk | Tier | What it did | Replaced by |
| --- | --- | --- | --- |
| Arcane Memory | Basic | After casting a spell from a scroll, learn it permanently if allowed. | Spell Familiarity |
| Prepared Caster | Basic | The first spell each combat cost 2 more Mana less. | Arcane Momentum |
| Sage (old) | Advanced | On first visiting a Mage Guild, reveal one hidden eligible spell. | Spell Scholar; the name Sage now means +50 Knowledge (Expert) |
| Meditation | Advanced | End the day with 25%+ Movement left: recover 15% more Mana. | Mana Fasting |
| Deep Knowledge | Advanced | +10 percentage points chance of +1 Knowledge at level-up. | Arcane Insight |
| Archmage (old) | Expert | The first Level 4–5 spell each combat cost 3 Mana less. | Same name: Level 4–5 spells +20% effectiveness and 10% penetration |
| Arcane Reservoir | Expert | +25 maximum Mana. | Sage (+50 Knowledge) |

---

## Learning

The Learning roster was rebuilt in 0.88.2.

- **In versions:** 0.85 – 0.88.1
- **Why it left:** gandalf196 rebuilt the roster around full spell learning and
  experience. Scholar and Eagle Eye now teach every eligible spell, so the
  one-spell limits below became pointless.

| Perk | Tier | What it did | Now |
| --- | --- | --- | --- |
| Scholar (old) | Basic | Meeting heroes taught each other only their highest eligible spell. | Teaches all eligible spells |
| Eagle Eye (old) | Basic | Learn only the highest Level 1–3 enemy spell after combat. | Learns all eligible enemy spells |
| Academic Study | Advanced | First visit to each town: 250 XP per Mage Guild level built. | Removed |
| Quick Study | Advanced | Every fifth level, the first level-up offer was rerolled automatically. | Removed; Connoisseur rerolls one Skill each level |
| Archivist | Advanced | Learn a scroll's spell when you pick the scroll up. | Removed |
| Field Study (old) | Advanced | +25% XP only against stronger armies. | +25% XP from all combats |
| Sage | Expert | First visit to each Mage Guild: learn its highest eligible unknown spell. | Removed (Prodigy, Philosopher) |
| Master Teacher | Expert | Mentor worked on two heroes a week for 500 XP per mentor level. | Removed |

---

## Estates

Estates kept its 125/250/500 daily Gold but its perks were rewritten twice,
in 0.88.2 and again in 0.92.1.

- **Why they left:** Each rewrite replaced the whole roster. No reason was
  recorded for individual perks.

| Perk | Tier | What it did | In versions |
| --- | --- | --- | --- |
| Prospector | Basic | The first owned mine visited each week gave +2 common or +1 rare resource. | 0.85 – 0.88.1 |
| Steward (old) | Advanced | Ending the day in an owned town gave that town +250 Gold the next day. | 0.85 – 0.88.1 |
| Investor | Advanced | +50 daily Estates Gold per 5,000 Gold in the treasury, up to +250. | 0.85 – 0.88.1 |
| Resource Broker | Advanced | Wood/Ore-to-rare Marketplace trades 20% better in the hero's town. | 0.85 – 0.88.1 |
| Estate Network | Advanced | Weekly +1 Wood and +1 Ore per three owned towns. | 0.85 – 0.88.1 |
| Financier / Banking | Expert | Weekly interest of 1% of your Gold, up to 1,000. | 0.85 – 0.91.2 (Financier until 0.88.1; the same effect returned as Banking in 0.88.2) |
| Magnate | Expert | The last town visited last week produced +500 Gold a day for a week. | 0.85 – 0.88.1 |
| Land Surveyor | Basic | The first mine captured each week produced three days of output at once. | 0.85 – 0.91.2 |
| Prosperity | Basic | The hero produced 1 Wood and 1 Ore daily. | 0.88.2 – 0.91.2 |

Earlier versions of current Estates perks:

| Perk | Earlier versions | Now |
| --- | --- | --- |
| Tax Collector | 0.85 – 0.88.1: +50 Gold daily per town, up to 500. 0.88.2 – 0.91.2: +100 per town, up to 500. | Map-location rewards visited by the hero give 50% more |
| Stewardship | 0.88.2 – 0.91.2: +250 Gold daily while stationed in a town. 0.92.1 – 0.92.8: remote steward of one owned town for +1,000 Gold a day. 0.93.1 – 0.94.0 Beta 13: any owned hero could be steward of a town for +500 Gold a day, and the perk made it 1,000. | Your kingdom's Halls produce 20% more Gold; as a governor, the hero contributes 1,000 Gold a day instead of 500 |
| Mercenary Company | 0.88.2 – 0.91.2: Advanced; weekly Rogues equal to the hero's level at every mine. | Basic; highest hero level, capped at three times that level |
| Alchemist | 0.88.2 – 0.91.2: 1 of each rare resource daily. | 3 of each rare resource weekly |

---

## Hero specialties

Only specialties that New Horizons itself created and later replaced are listed
here. Original Heroes III specialties that were converted in the first release
are not.

### Halon (Academy)

| Version | Specialty | Effect |
| --- | --- | --- |
| 0.85 – 0.88.1 | Metamagic Adept | One extra Multicast use per combat. |
| 0.88.2 – 0.91.2 | Metamagic Adept | +1 Metamagic point after each spell he cast manually. |
| 0.92.1 – 0.92.8 (Stable) | Unraveler | +5 percentage points to Unraveling chance. |
| 0.93.0 – 0.94.0 Beta 3 | Spellweaver | One extra Double Cast use per combat. |
| Since 0.94.0 Beta 4 | Nullifying Shot | Current; see below. |

The first three changes followed a Metamagic redesign: the old specialty had
nothing left to modify. His starting perk also changed: Battle Meditation
(Warcasting) became Arcane Valor in 0.88.2, Unraveling Magic in 0.92.3, and
Formula Reserve in 0.93.0.

**Spellweaver**

- **Rule:** Halon had additional [Double Cast](Skills-Faction#metamagic)
  uses per combat. The released Betas gave one extra use (2 / 3 / 4 at Basic /
  Advanced / Expert). Its final design scaled the extra uses with his hero
  level (+1 use, +2 from level 15); it was built for the Academy specialty
  table but never released.
- **Who had it:** Halon only.
- **In versions:** 0.93.0 – 0.94.0 Beta 3. Retired on 2026-11-25, in
  0.94.0 Beta 4.
- **Now:** Halon has [Nullifying Shot](Heroes),
  his Magi's chance to dispel the target's positive magic (Magi 20%, Arch Magi
  40%, growing with his level).
- **Why it left:** gandalf196 gave Halon Theodorus's Nullifying Shot, and
  Theodorus received a new specialty, Inexhaustible Knowledge (Mana regained
  every combat round).
- **Kept:** both versions stay in the game's code and data as retired content,
  so Spellweaver can be brought back.

### Vidomina (Necropolis)

- **Old specialty:** Turned leftover Necromancy value into Zombies once their
  dwelling was built.
- **In versions:** 0.85 – 0.87.1
- **Now:** Since 0.88.1, an exclusive Wraith-to-Ghost upgrade. Ghosts grow by
  one temporary Ghost per enemy creature they kill (Soul Harvest).
- **Why:** gandalf196 gave her a creature identity. No further reason recorded.

In [0.94.0 Beta 7](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.7), Soul Harvest gained level scaling, and Dark Reclaimer and Grave Archivist were retired. Seth’s current specialty is Ancient Oaths.

### Nimbus, Sanya and Geon: extra-spell riders

- **Old effect:** Nimbus learned one extra spell with Eagle Eye; Sanya taught,
  and Geon received, one extra spell through Scholar. Their Learning XP bonus
  was separate.
- **In versions:** 0.85 – 0.88.1
- **Why it left:** From 0.88.2 Eagle Eye and Scholar teach every eligible spell,
  so "one extra spell" did nothing. The XP part stayed.

### Nimbus replaced by Seth (Necropolis)

- **Change:** Seth took over Nimbus's default hero slot in 0.91, with the same
  army, Skills and spell.
- **Seth's first version (0.91 – 0.91.1):** In an owned Necropolis with a Tomb of
  Souls, Mummies shared the Wight stock, and an upgraded Tomb also offered Royal
  Mummies.
- **Now (since 0.91.2):** Only Royal Mummies, only with an upgraded Tomb, sharing
  the Wraith stock.

### Cyra, Brissa and Terek: Focus Magic

- **0.88.2 – 0.91.2:** Their old Haste specialty became Focus Magic's Arcane
  Breach: +20% to the Spell Power part of each mark's Defense penetration.
- **Since 0.92.1:** Focus Magic grants 10 percentage points more ranged damage.
- **Why:** Focus Magic itself was redesigned, so the specialty followed.

In [0.94.0 Beta 11](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.11), Brissa’s specialty became Battle-Tested. Terek changed to Strongman in Beta 9 and to Mens Sana in Corpore Sano in Beta 21. Cyra keeps a Focus Magic specialty.

### Zubin

- **Old specialty:** Focus Magic: +20% to its Spell Power parts (Focus Magic
  replaced his original Precision).
- **In versions:** 0.85 – 0.88.1
- **Now:** Since 0.88.2 he is a Havoc Fireball specialist (+15% to Fireball's
  Spell Power damage) and starts with Fireball, Havoc Magic and Bloodrage.
- **Why:** gandalf196 identified Zubin as a Shaman and asked for a Havoc or
  Chaos specialty to match.

### Inteus and Loynis: Crusade! riders

- **0.85 – 0.86:** Both started with Crusade!, and their specialties added 20% to
  its Spell Power parts.
- **0.87 – 0.92.8:** Inteus adds 1 round to The Chosen; Loynis starts with The
  Chosen and casts it for 20% less Mana (Anointed Champions).
- **Loynis since 0.93.1:** Sermon. Each Light spell he casts also grants a
  Consecrated Arms prayer, and he starts with Sanctuary instead of The Chosen.
  Starting with a Level 5 spell was judged too strong.

### Castle specialties replaced in 0.93.1

The old specialties were on Stable until 0.92.8. The new ones also scale with
hero level.

| Hero | Stable (0.92.x) specialty | Specialty since 0.93.1 | Recorded reason |
| --- | --- | --- | --- |
| Orrin | Archery: +20% to Archery's rank bonus | Volley Command | New identity |
| Edric | Aerial Supremacy: Griffins counter shooters within their movement range, once per round (Royal Griffins unlimited) | Aerial Supremacy: counter at any range, one retaliation per counter | Revised |
| Sylvia | Logistics: +20% to Logistics' rank bonus | Forced March | New identity |
| Lord Haart | Estates: +20% to Estates' Gold income | Well Connected | New identity |
| Adela | Bless damage bonus | Benediction of Arms | New identity |
| Cuthbert | Frailty bonus | Pariah | New identity |
| Adelaide | Frost Ring damage bonus | Frost Mantle | New identity |
| Caitlin | +350 Gold per day | Alms of the Faithful | Heroes are no longer plain resource generators |
| Sanya | Learning XP bonus | Quick Study | Several heroes shared the same Learning XP specialty |
| Loynis | Anointed Champions (see above) | Sermon | Level 5 starting spell too strong |

### Creature specialists revised in 0.89

0.88.1 gave 34 heroes new creature specialties; 0.89 rewrote 25 of them with
native creature mechanics. Some earlier versions (values from that release's
design notes, not re-checked in its code):

| Hero | 0.88.1 – 0.88.2 | Since 0.89 |
| --- | --- | --- |
| Valeska | Archers fought in melee at full strength | Relentless Barrage: repeat a killing volley at 50% |
| Thunar | Earth Elementals +3 Defense while Defending | Stonecaller: Earth Elementals shoot (12 shots) |
| Ryland | Dendroids gave adjacent allies +3 Defense | Treantmoot: allies next to Dendroids cannot be targeted |
| Galthran | Skeletons +3 Defense beside another undead stack | Bone Formation: Defense by stack size |
| Fiona | Hell Hounds +20% melee damage when an ally stood next to the target | Pack Pursuit: +5 Speed |
| Vokial | Vampires +20% damage against a wounded target | Blood Scent: +1% damage per 1% of the target's losses |

The other 0.88.1 forms are **(unverified)**.

---

### Geon’s Occult Scholar

In [0.94.0 Beta 8](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.8), Mindtap replaced Geon’s Learning-core XP specialty. When an enemy hero casts a spell he knows, Geon gains a level-scaled share of its Mana cost. The new identity gives him a distinct combat role.

### Yog’s Concussive Shot

In [0.94.0 Beta 9](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.9), Staffbreaker replaced Yog’s Cyclops Stun specialty. Enemy hero casts strengthen his next Order. The selected Staffbreaker icon is the owner-supplied axe-and-staff artwork.

### Oris’s Learning rider

Since 0.94.0 Beta 9, Spirit Teacher increases Mentor’s experience award to other heroes with level scaling, in place of the earlier Learning-core XP bonus. The change gives her specialty an individual teaching focus.

### Fortress specialties retired in 0.94.0 Beta 10

[0.94.0 Beta 10](https://github.com/thegandalf196/new-horizons/releases/tag/v0.94.0-beta.10) gave Tiva Diligent Student, Verdish Mending and Alkin Stone Gaze. Tiva’s Swamp Seer granted Learning-core XP and XP from selected permanent primary-stat rewards. Verdish’s Herbal Surgeon strengthened First Aid Tent creature healing and Regeneration. Alkin’s inactive Iron Hide direction protected against the first qualifying physical melee hit each round.

The new identities provide permanent Knowledge growth, post-victory living-creature restoration and stronger native Death Stare.

In the same Beta, Tazar's Holdout strengthened [Bulwark of the Mire](#bulwark-of-the-mire) protection for Defending stacks. Since 0.94.2 it gives his Holding stacks 5% Melee and Ranged Resistance, +1% per 4 hero levels, up to 10%.

### Specialties replaced during the 0.94.0 Betas

| Hero | Old specialty | What it did | In versions | Now |
| --- | --- | --- | --- | --- |
| Astral | Practice Makes Perfect | Each spell he cast in combat became 1% stronger for him for good, up to 2% per hero level for each spell. | 0.94.0 Beta 4 – Beta 11 | Spell Sculptor |
| Clavius | Lord of the Crypts | While he was steward of a Necropolis town, its Skeleton dwelling grew by 1 more creature per week for each of his levels. | 0.94.0 Beta 7 – Beta 17 | Grave Profiteer |
| Gelare | Wise Benefactor | Newly learned spells granted 250 Gold × spell level, +5% of that per further hero level. | 0.94.0 Beta 11 – Beta 17 | The hero is now Elandris, with Connoisseur of Ancient Tomes |
| Terek | Strongman | Behemoths and Ancient Behemoths dealt 15% more physical damage, growing with his level. | 0.94.0 Beta 9 – Beta 20 | Mens Sana in Corpore Sano |

**Why they left:** Reason not recorded. See [Hero specialties](Heroes) for the
current rules.

## Designed but never released

These were accepted designs that were replaced before any public build had
them.

| Idea | Skill | What it would have done | Replaced by |
| --- | --- | --- | --- |
| Arcane Marks (Metamagic 2) | Metamagic | Each spell on a stack added a mark (up to 5); each mark gave +5/10/15% to your later spells on it. | Points, the same day |
| Unraveling (Metamagic 4) | Metamagic | Ranks gave a 20/30/40% chance for spells to strip effects and turn the removed Mana into damage or healing. Perks included Mana Recycling, Hex Weaving, Matterbreaker (area spells destroy obstacles) and Magical Memory (a removed spell cannot return on that stack). | Overkill (Metamagic 5), before 0.92.1 shipped |
| Slot drills | Authority | Core-slot creatures gained +2 Attack or Defense, +10% HP or +1 Initiative; other perks covered every slot. | Leadership-based Authority perks in 0.90 |
| Lord of the Dead +25% HP | Necromancy | Skeletons gained +25% maximum HP instead of a Leadership discount. | The 90% Leadership discount, kept in 0.90 and later |
| Optional Quick Study reroll | Learning | Every third level, optionally reroll the whole level-up offer once. (unverified: whether any build had it) | Connoisseur |
| Counterspell | Sorcery | A ward that paid twice an enemy spell's Mana cost to cancel it. It was in the data but disabled in every release. (unverified: whether it was ever obtainable) | Retired in 0.92.1 |
