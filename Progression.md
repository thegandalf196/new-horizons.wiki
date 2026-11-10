# Hero progression

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

## Experience and levels

Experience is cumulative and currently uses the inherited level thresholds: **1,000 total XP for level 2**, **4,600 for level 5**, **14,700 for level 10** and **81,961 for level 20**.

Learning and relevant specialties modify XP awards. Scenario level caps can limit further advancement.

## Hero attributes

In Heroes III Complete, a hero's Attack and Defense are added to the army's creature statistics. In New Horizons, creature Attack and Defense remain intrinsic combat values. Hero Attack and Defense contribute through Orders and effects that explicitly use them. A high-Attack hero therefore has a reason to issue an offensive Order, rather than receiving the same passive benefit on every attack.

Class attribute growth follows a fixed class pattern. The [class table](Classes) lists all 18 starting attribute vectors and per-level gains; the [hero roster](Hero-Roster) lists every standard hero's starting Skills and perk. Spell Power and Knowledge remain important to magic, while Might and Magic heroes have different starting development and class-specific opportunities. Might heroes can develop **Warfare**, which strengthens Orders; Magic heroes can develop **Wisdom**, which improves spell efficiency. **Authority** is available to both and increases the separate Command attribute.

## Command and army slots

**Command is a persistent, unspent hero attribute.** It unlocks army slots and their enhancements; it is not an Order payment or a creature-count budget. Leadership is now the Morale/cohesion [Skill](Skills-Martial#leadership).

All standard heroes begin with **1 base Command**. At level `L`, base Command is `1 + floor((L - 1) / interval)`: the interval is **3 for Might classes** and **4 for Magic classes**. Thus Might classes gain points at levels 4, 7, 10… and Magic classes at 5, 9, 13…. [Authority](Skills-Martial#authority) adds +1 / +2 / +3 in total. The [class table](Classes) identifies each class's kind.

| Command | Newly available slot | Permitted ordinary tiers |
| --- | --- | --- |
| 1 | Slots 1–3: Core | Core |
| 2 | Slot 4: first Elite | Core or Elite |
| 3 | Slot 5: second Elite | Core or Elite |
| 4 | Slot 6: third Elite | Core or Elite |
| 5 | Slot 7: Champion | Core, Elite or Champion |

The seven slot positions persist. An unlocked slot can hold any ordinary count of a permitted creature; filling one does not spend Command. Recruitment, transfers, upgrades and rewards must still fit a legal slot. Garrison and neutral containers do not acquire hero unlock restrictions.

**Assimilation** lets a creature occupy any unlocked slot. The four Elite Elemental families and their upgrades have it; Firebirds and Phoenixes do not gain it from Primordial Host. A hero's resolved creature-specialty family and its upgrades also have a placement exception for that hero. Neither exception changes the creature's actual tier. Enhancements and Authority perks use the occupied slot's grade, rather than reclassifying the creature.

### Command enhancements

At each newly reached Command point from **6 onward**, choose one of nine enhancements for the designated recipient. The five-point cycle is:

| First milestone | Recipient | Repeats at |
| --- | --- | --- |
| 6 | All three Core slots together | 11, 16, 21… |
| 7 | Slot 4 | 12, 17, 22… |
| 8 | Slot 5 | 13, 18, 23… |
| 9 | Slot 6 | 14, 19, 24… |
| 10 | Slot 7 | 15, 20, 25… |

The choice belongs to the **slot**, not the current creatures. Repeated choices add their captured contributions. If several milestones are reached together, resolve each in order. Values use the hero level **when the milestone was earned**, even if the choice is resolved later; later levels do not rescale earlier awards.

Let `n10 = 1 + floor((acquisition level - 1) / 10)` and `n20 = 1 + floor((acquisition level - 1) / 20)`.

| Enhancement | Contribution for that award |
| --- | --- |
| Readiness | +n20 Initiative |
| Mobility | +n20 battlefield Speed |
| Counterattack | +n20 ordinary retaliations per round |
| Weapon Drill | +n10 Creature Attack |
| Guard Drill | +n10 Creature Defense |
| Fortune | +n10 Luck |
| Courage | +n10 creature Morale |
| Endurance | +(5 × n10)% maximum HP |
| Warding | (5 × n10)% magical damage reduction |

Normal immunities, stat limits and retaliation restrictions remain. Mobility does not change adventure Movement; Courage does not increase actual hero Morale for Heroic Spirit. Authority's ten standing perks are separate from these nine milestone choices.

### Neutral strength and recruitment stock

Fresh Command worlds use **ordinary map-generated neutral counts**, without the retired Leadership/recruitment calibration curve. The independent **neutral army size** setting then applies: **1–100%, default 100%**, rounded up separately for each positive stack. At 100% it leaves ordinary generated counts unchanged; at 50%, 43 becomes 22 and a singleton stays one. It does not scale hero armies, creature rewards or every scripted troop creation. Ordinary weekly wandering growth uses the existing population rather than applying the initial factor again.

**Recruitment growth remains separate, default 50%.** Apply its percentage once to newly generated town/external-dwelling supply after ordinary modifiers, rounding up. This includes generated initial stock. Existing stock is not rebased by capture or load; ordinary weekly replacement and calendar events retain their own rules. At 0%, new recruitment growth stops; existing stock and its separate event updates are not erased. Saved percentages remain captured and loading does not rescale existing populations. Lower recruitment growth does not lower neutral counts through a replacement calibration curve.

### Necromancy and Skeletons

Necromancy still raises Skeleton-family troops, but no longer provides numerical Leadership discounts. [Lord of the Dead](Skills-Faction#necromancy) now grants +25% maximum HP to both Skeleton forms. Ordinary Command placement remains in force.

## Skills and perk tiers

A hero normally has room for **eight Skills**. Each Skill has Basic, Advanced and Expert ranks and **ten alternative perks: four Basic, four Advanced and two Expert**. You choose at most **one perk from each tier**, for three perks in a fully developed Skill. Choosing a perk permanently closes the other choices from that tier for that hero.

Ordinary progression alternates:

**Basic Skill → Basic perk → Advanced Skill → Advanced perk → Expert Skill → Expert perk.**

An external teacher or reward may advance a Skill rank when its rules permit it, but does not grant perks or skip their order. For example, a hero exceptionally taught Expert Offense without any Offense perks must still choose a Basic perk first, then Advanced, then Expert. Class, faction and other learning restrictions still apply.

A level-up offers **up to two Skill choices and two perk choices**. Choose **one** option overall. A Skill with an occupied perk tier cannot offer another perk until it reaches the next needed rank. An exhausted or otherwise illegal Skill does not occupy a perk slot merely to fill the screen.

With [Connoisseur](Skills-Adventure#learning), one offered secondary Skill can be rerolled once before choosing, when a legal replacement exists.

### How perk offers are weighted

Ordinary Skill offers keep the full class preference weights. Perk offers soften those preferences: the most favored eligible parent Skill has at most **twice** the weight of the least favored one. The reference range comes from the class's complete positive Skill-weight table, not just the Skills currently eligible for perks. Learning another Skill or finishing one does not rescale the remaining Skills against each other.

The game first picks an eligible **parent Skill**, then picks one of that Skill's legal unlearned perks with equal chances. Having more available perks does not increase a Skill's chance to be picked. The second perk offer uses a different parent. With exactly two eligible parents, both appear when there are two offer slots; with only one eligible parent, only **one** perk is offered. No eligible parent means no perk offer.

A legitimately learned zero-weight Skill receives the minimum perk weight once it is eligible; this does not make a normally forbidden Skill available for ordinary acquisition. For a class whose positive weights range from 1 to 10, illustrative perk weights are:

| Ordinary Skill weight | Perk-parent weight |
| --- | --- |
| 1 | 1.000 |
| 2 | 1.232 |
| 5 | 1.623 |
| 10 | 2.000 |

These are relative weights, not fixed percentages of level-ups or guaranteed appearances.

### Skill-based attribute growth

Alongside normal class growth, these learned Skills each independently have a **10% / 20% / 30%** chance at Basic/Advanced/Expert to add one associated primary-attribute point at level-up:

| Skill | Additional attribute |
| --- | --- |
| Offense | +1 Attack |
| Archery | +1 Attack |
| Armorer | +1 Defense |
| Spellcraft | +1 Spell Power |
| Wisdom | +1 Knowledge |

Offense and Archery roll independently. Hero Attack and Defense still do not become passive additions to every creature's Attack and Defense.

## Adventure movement

Adventure movement belongs to the hero and no longer falls simply because the army contains a slow creature. Terrain, roads and movement abilities still matter.

[Adventure Magic](Adventure-Magic) explains the five travel spells, how to unlock them at Mage Guilds, their costs and the shared limit of one adventure spell per hero each day.

For the complete set of alternatives, browse the [Skill roster](Skills). Creature categories and placement exceptions are summarized in [Creatures](Creatures).
