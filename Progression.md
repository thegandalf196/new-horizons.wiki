# Hero progression

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

## Experience and levels

Experience is cumulative and currently uses the inherited level thresholds: **1,000 total XP for level 2**, **4,600 for level 5**, **14,700 for level 10** and **81,961 for level 20**.

Learning and relevant specialties modify XP awards. Scenario level caps can limit further advancement.

## Hero attributes

In Heroes III Complete, a hero's Attack and Defense are added to the army's creature statistics. In New Horizons, creature Attack and Defense remain intrinsic combat values. Hero Attack and Defense contribute through Orders and effects that explicitly use them. A high-Attack hero therefore has a reason to issue an offensive Order, rather than receiving the same passive benefit on every attack.

Class attribute growth follows a fixed class pattern. The [class table](Classes) lists all 18 starting attribute vectors and per-level gains; the [hero roster](Hero-Roster) lists every standard hero's starting Skills and perk. Spell Power and Knowledge remain important to magic, while Might and Magic heroes have different starting development and class-specific opportunities. Might heroes can develop **Command**, which strengthens Orders; Magic heroes can develop **Wisdom**, which improves spell efficiency.

## Leadership and stack capacity

Each army slot has capacity `floor(hero Leadership / creature requirement)`. A hero with 1,000 Leadership can command 20 creatures requiring 50 Leadership in **each** eligible slot. Filling one slot does not reduce the capacity of the other six.

Ordinary creature upgrades keep their base form's Leadership requirement. Upgrading a stack does not make that same stack exceed its capacity merely because its creatures became upgraded. Leadership requirements differ between creature families and are separate from recruitment Gold costs.

### Leadership by class

For new games in **0.87.1**, starting Leadership is 20% higher. Per-level gains are unchanged. At level `L`, class Leadership is `starting Leadership + (L - 1) × gain per level`; the global Leadership scale remains 100%. Equipment, specialties and scenario overrides can modify the result.

| Class | Published 0.87.1 starting Leadership | Development starting Leadership | Gain per level |
| --- | --- | --- | --- |
| Knight | 1,230 | 1,025 | +55 |
| Cleric | 870 | 725 | +35 |
| Ranger | 1,140 | 950 | +50 |
| Druid | 780 | 650 | +30 |
| Battle Mage | 1,050 | 875 | +45 |
| Wizard | 780 | 650 | +30 |
| Tyrant | 1,230 | 1,025 | +55 |
| Cultist | 870 | 725 | +35 |
| Death Knight | 1,140 | 950 | +50 |
| Necromancer | 870 | 725 | +35 |
| Overlord | 1,230 | 1,025 | +55 |
| Warlock | 870 | 725 | +35 |
| Barbarian | 1,320 | 1,100 | +60 |
| Shaman | 1,050 | 875 | +45 |
| Beastmaster | 1,320 | 1,100 | +60 |
| Witch | 870 | 725 | +35 |
| Planeswalker | 1,050 | 875 | +45 |
| Elementalist | 780 | 650 | +30 |

Existing saves retain their captured class Leadership values and Necromancy perk rules. The development starting column restores the earlier class bases; per-level gains and the global scale are unchanged.

### Development after 0.87.1

#### Current 0.88.2 calibration

New 0.88.2 scenarios capture a fixed **Leadership and recruitment reference** when the scenario is created, then apply the **1–100% neutral army size** setting, default **100%** unless overridden. It does not follow your current hero, army or later recruitment. **100% need not reproduce original map counts.** Protected, scripted and unsupported encounters retain their existing percentage policy.

Recruitment growth is a separate setting, default **50%**. Newly generated recruitment uses its configured percentage, rounded up after ordinary modifiers; existing stock retains its count. **0% disables real recruitment growth.** For neutral calibration alone, zero uses a positive 100% reference so generation remains defined; it does not restore recruitment. Independent per-slot Leadership limits remain. [Mercenary Company](Skills-Adventure#estates)'s Rogues use the provisional Leadership requirement **90**. These are functional calibration values, not evidence of final balance.

#### Historical 0.88.1 pacing

New 0.88.1 scenarios restore the earlier starting Leadership bases shown above. The new-game neutral army size slider selects neutral counts independently of recruitment growth. With the default 50% setting, newly generated neutral encounter armies use **50% counts**, rounded up separately for each positive stack, and new town/external-dwelling recruitment supply uses **50%**, rounded up once after its ordinary growth calculation. Recruitment scaling includes generated initial stock; it does not halve troops already owned or recruitment stock already stored.

For example, a newly generated neutral stack of 43 becomes 22; a one-creature stack remains one. This does not halve hero armies, creature rewards or every scripted troop creation. Ordinary wandering weekly growth operates on its adjusted population without applying the initial reduction again. Saved worlds retain their captured percentages, and loading a save does not rescale existing populations.

### Necromancy and Skeletons

[Necromancy](Skills-Faction#necromancy) is a Skeleton-family exception to ordinary Leadership requirements. Both Skeletons and Skeleton Warriors receive the same discount while commanded by the eligible hero.

| Necromancy development | Leadership reduction | Requirement per Skeleton or Skeleton Warrior |
| --- | --- | --- |
| No Necromancy | None | 45 |
| Basic | 50% | 23 |
| Advanced | 60% | 18 |
| Expert | 70% | 14 |
| Lord of the Dead perk | 90% total | 5 |

Apply the discount to the base requirement, **round up once to a whole point**, with a minimum of 1, then calculate each slot's capacity normally. Lord of the Dead **replaces** the rank discount; it does not add another discount on top. The hero's Leadership rating and other creature families are unchanged.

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

For the complete set of alternatives, browse the [Skill roster](Skills). Exact creature capacities use the requirements described in [Creatures](Creatures).
