# Hero progression

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

These pages describe **Stable 0.94.3**. See [releases](https://github.com/thegandalf196/new-horizons/releases) for available packages, download instructions and validation limits.

See [Save compatibility](Home#save-compatibility) for the save formats this version writes and loads. Fresh defaults never reset progressed heroes.

## Experience and levels

The native Heroes III/VCMI cumulative curve is unchanged: level 2 requires
**1,000 XP**, level 5 **4,600**, level 10 **14,700**, level 15 **34,140**,
level 16 **40,567**, level 20 **81,961**, and level 30 **496,963**.
Learning, specialties and other established XP awards retain their current rules.
Prodigy's three levels are ordinary level-ups with the same Skill/perk choices.

## Hero attributes

Hero Attack and Defense act through Orders and explicitly defined effects; they
are not universally added to creature Attack and Defense. The [class table](Classes)
lists the 18 deterministic primary growth vectors and Leadership profiles.
Might heroes can develop Warfare; Magic heroes can develop Wisdom; both can learn
Authority. Discipline is the Morale Skill, distinct from the Leadership attribute.

## Leadership and unrestricted army slots

New games default to **Hard** Leadership (**Capped** in Stable 0.95.0), where a stack holds at most its full-efficiency capacity C (below) and every creature fights at full strength. The efficiency formula and table in this section apply to the **Soft** mode (**Restrained** in Stable 0.95.0); see [Leadership modes](#leadership-modes).

Every hero may use all seven ordinary slots with any legal creature type and
positive count within engine limits. There are no Command unlocks, tier-permitted
slots, specialist placement exceptions or repeating enhancement choices.
Core/Elite/Champion still classify creatures for their other mechanics.

Leadership is independent for each stack, never a shared army budget. With actual
Attack-plus-Defense class growth M, starting Leadership is **500 + 75M** and
per-level growth is **20 + 5M**. Level L has starting Leadership plus L−1 growth
increments, followed by applicable modifiers. Upgrades retain the same family
Requirement as base creatures.

For effective Leadership L and effective creature Requirement R, full-efficiency
capacity is **C = max(1, floor(L / R))**. Up to C creatures deal unrestricted
damage. Above C, effective damage-contributing creatures are:

`C + (N − C) × sqrt(C / N)`

Divide by actual count N to obtain Leadership Efficiency. At capacity 100:

| Actual count | Effective creatures | Efficiency |
| ---: | ---: | ---: |
| 100 | 100.0 | 100.0% |
| 150 | 140.8 | 93.9% |
| 200 | 170.7 | 85.4% |
| 300 | 215.5 | 71.8% |
| 500 | 278.9 | 55.8% |
| 1,000 | 384.6 | 38.5% |

Every added creature increases damage and retains full HP. Leadership modifies
ordinary melee, ranged and retaliation damage, including magical creature attacks.
It does not modify hero spells, war machines, healing, independent spell-like
abilities, reflection, damage-over-time, Defense, Initiative, Speed, Morale, Luck
or adventure Movement. Neutral and hero-less armies retain 100% efficiency.

Authority increases the full-efficiency threshold, not a separate damage bonus.
Its rank and applicable tier bonuses add before one final Leadership rounding.
Composition-sensitive perks use the permanent battle-start army; casualties and
temporary summons cannot switch them. Adventure army changes update eligibility.

Below 100%, small red broken-sword indicators identify reduced efficiency on
portraits and below battlefield creature counts. The default-enabled battle
setting hides only battlefield indicators. Right-click information always shows
actual count, Leadership, Requirement, capacity, efficiency and effective strength.

### Leadership modes

The **Leadership** slider on the New Game **NH Options** tab chooses **Off**, **Soft** or **Hard** for each new match; the choice applies to every player and the AI and stays fixed for the whole match. **Hard** is the default for new games since 0.94.3 (it was Soft); saved games keep the mode they were started with. From 0.94.3 to Stable 0.95.0, Soft is named **Restrained** and Hard is named **Capped**; Off is named **Unlimited** from 0.94.3 to 0.96.0 Beta 1. The tab's **Restore defaults** button sets every NH option back to the game's default; a map that sets its own rule keeps it.

- **Off:** every stack attacks at full strength regardless of its size, and Leadership never limits troop counts. Authority is not offered at level-up, taught or given as a random reward; a map or event that grants Authority gives Discipline at the same rank instead. Lord of the Dead gives Skeletons and Skeleton Warriors +25% maximum Health in combat. The hero window omits its Leadership cell and the creature window its Leadership rows.
- **Soft:** stacks may exceed their capacity; the extra creatures keep their Health and contribute reduced attack damage, by the efficiency formula above.
- **Hard:** each hero can command at most Leadership ÷ Leadership Requirement creatures in a stack, and every creature fights at full strength. Recruitment, upgrades, transfers, joining neutrals, banks, rewards and Necromancy accept only what fits. A stack above its limit keeps every creature and is marked **Over limit**; it takes no more troops until it is back within the limit, but it can still be split or moved. Up to Stable 0.95.0 the whole stack fights.

**Since 0.96.0 Beta 1**, creatures over a stack's limit in Hard Leadership wait outside the battle. Only as many as the hero can command take the field. The others rejoin the army after a victory, are lost with a defeat or a retreat, and are kept in a surrender, whose price counts them. A gold badge on the stack shows how many fight. This happens when the limit falls below the stack's size, for example because an item with Leadership came off.

### Neutral strength and recruitment stock

Fresh neutrals use ordinary map-generated counts without Leadership calibration.
The independent neutral-size setting remains 1–100%, default 100%, rounded upward
per positive stack. Recruitment growth is 50% by default; NH Options offers 50, 75
or 100 percent for a new match, and a map's own rule applies when no choice is made.
It applies once to newly generated town/external supply, including initial stock. Loading does not
rescale populations; normal wandering growth remains separate.

### Necromancy and Skeletons

[Necromancy](Skills-Faction#necromancy) reduces Skeleton and Skeleton Warrior
Requirements by **50% / 60% / 70%**. Lord of the Dead replaces that discount with
**90% total**, with no HP bonus. Requirements round upward, minimum one; base 45
becomes 23/18/14 by rank, or 5 with Lord of the Dead. Authority and Necromancy feed
the same capacity formula. Raising still obeys ordinary seven-slot destination
rules and does not silently discard overflow.

## Skills and perk tiers

Heroes retain eight Skill slots. Each Skill has four Basic, four Advanced and two Expert alternatives, and permits **at most one Basic, one Advanced and one Expert perk**. Complete tiers in that order: Basic rank permits a Basic perk; Advanced rank plus an acquired Basic perk permits an Advanced perk; Expert rank plus an acquired Advanced perk permits an Expert perk. Once a tier has been chosen, its other alternatives cannot be acquired. Rank advancement and perk acquisition are separate choices.

Each ordinary level-up grants **one advancement** from up to four fixed positions. A Skill choice grants its rank only; a perk-group choice opens that Skill's complete next eligible tier pool and grants one selected perk.

| Offer | Eligible pool and draw |
| --- | --- |
| Skill I | Learned non-Expert Skills eligible to advance. Advanced takes priority over Basic; draw among the highest eligible current rank using class weights. Basic→Advanced requires a Basic perk; Advanced→Expert requires an Advanced perk. |
| Skill II | All eligible unlearned Skills, offered at Basic, using class weights without domain priority. Class/faction restrictions and the eight-Skill limit apply. |
| Perk I | Learned Skills with fewer than three perks and at least one legal unlearned perk. Prefer the highest actual rank: Expert, then Advanced, then Basic; draw the parent Skill by class weight. |
| Perk II | All remaining eligible learned Skills except Perk I's parent; draw by class weight without rank priority. |

Weights determine probabilities, rather than selecting the highest weight automatically. Ordinary Skill draws exclude zero-weight Skills; legally externally learned zero-weight Skills use effective weight one for perk groups only. The class tables are unchanged. Unavailable positions stay unavailable, without duplicates or replacement from another category. If no advancement remains legal, the level finishes with normal attribute growth.

The class Skill odds window lists each Skill with its share of the class weights on the leather background; left-click a Skill to open its perks. The perk window starts each column with the Skill's Basic, Advanced and Expert effect and gives learned perks a gold frame and gold name. Clicking a perk still explains it, including why it is locked. The odds themselves are unchanged.

The level-up window does not show the selected offer's description in a scrolling box; right-click an offer or a perk to read its full description. Every class can also be offered the [Warcasting](Skills-Magic#warcasting) Skill.

Offers are drawn once and retained through inspection, reopening and save/load. Perk-parent identities stay fixed while their complete eligible pools reflect actual current development; an external rank upgrade can expose more perks without redrawing the parent. An issued Skill upgrade keeps its original target rank. Inspecting or returning from a perk pool spends nothing; authoritative confirmation grants at most one advancement. Connoisseur retains one optional legal replacement within the chosen Skill slot, leaving other offers unchanged. The remaining alternatives in the selected tier are mutually exclusive; there is no additional Basic-perk choice after acquiring the Basic perk.

Witch Huts, Universities, Scholars, scripted rewards and other legitimate external teachers retain their own prices, visits and restrictions. Ordinary teaching grants Basic immediately, uses a Skill slot, costs no level advancement and grants **no automatic perk or perk prompt**. Knowing a Skill does not turn a visit into an upgrade unless the source explicitly supports it. Explicit external upgrades may bypass ordinary rank prerequisites, but never perk prerequisites: Expert with no perks still needs a Basic perk and then an Advanced perk before selecting an Expert perk. External teaching does not reroll pending level-up offers.

All **163 registered default heroes**, including campaign and special defaults, start fresh with **two distinct Basic Skills, including their faction Skill, one authored Basic perk belonging to one of those Skills, and a spellbook**. There is no initial perk prompt. The other Skill’s Basic perk remains a later advancement choice. The spellbook grants access to known spells, not unknown spells.

Astral starts with Basic Spellcraft and Metamagic plus **Concentration**; Seth with Basic Learning and Necromancy plus **Historian**; Halon with Basic Metamagic and Spell-Forge plus **Formula Reserve**; Solmyr with Basic Metamagic and Havoc Magic plus **Stormcaller**. Explicit scenario-authored development can differ. Fresh defaults never reset valid saved development, overwrite earned choices or backfill a starting perk into an existing save. See the [standard hero roster](Hero-Roster) for all 144 standard profiles.

AI resolves the same legal advancement choices automatically.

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

For the complete set of alternatives, browse the [Skill roster](Skills). Creature categories and ordinary recruitment are summarized in [Creatures](Creatures).

### Day's March

Troops remember how much of **today's march** they have left, so an army can no longer travel further in one day by being handed from hero to hero.

- **Marching uses up the day.** When a hero moves, every stack in his army keeps only the share of his daily movement he still has left. A hero with 2000 movement points who has walked 1500 leaves his troops with **25%** of today's march. Every kind of movement counts the same way: walking and sailing, boarding or leaving a ship, Town Portal, Dimension Door, Castle Gate and visits that use up movement.
- **Taking troops limits the taker.** A hero who receives troops from another hero, a town or a garrison can afterwards move at most their share of **his own** daily movement. If they have 25% of today's march left and his day is 1800 points, he keeps at most 450, or less if he already had less. His movement never goes up this way.
- **The giver is free.** The hero who hands troops over keeps his movement. A hero can also leave marched troops behind and stay unaffected.
- **Fresh troops.** Troops that have not marched today have their whole march left: newly recruited creatures, troops that waited in a town or garrison all day, and creatures that just joined. Artifacts, spells and war machines have no march. Every stack's march is full again at the start of each day.
- **Towns do not refresh troops.** Troops left in a town or a garrison keep their march left for the rest of the day, so the next hero who takes them the same day is limited too. Merging two stacks keeps the smaller march left; splitting a stack copies it to both halves. An upgrade keeps it.
- **No tricks.** A hero dismissed after marching does not come back from the tavern the same day with his movement restored. Creatures taken from the Demonic Reserve take the hero's march left, and Skeletons made in the Skeleton Transformer keep the march left of the troops they were.

**What you see.**

- In the hero exchange window, the hero screen and a town's garrison and visiting rows, a stack that has marched today shows a thin **movement bar on the left edge of its slot**, like the movement bar in the hero list, filled to the share of the march it has left. Fresh stacks show no bar.
- Pointing at such a stack adds the share to the status bar text, for example "Select Archers: 20% of today's march left".
- Before a transfer would lower a hero's movement, the game asks first, for example: "These troops have 20% of today's march left. Valeska will have 40 movement left (was 200)." **OK** makes the transfer; **Cancel** keeps everything as it was. Nothing is asked when the transfer would not lower his movement.

Computer opponents plan their exchanges with the same rule, prefer fresh troops, and never move marched troops into a main hero when that would leave him almost unable to move. The **March** checkbox on the New Game NH Options tab turns Day's March off for a match (it is on by default); armies then pass between heroes freely.

## Items on the map and outfits

Everything in this section is new **since 0.96.0 Beta 1**.

### Two outfits

Every hero has two outfits, **I** and **II**. Each is a complete set of worn items, kept in its places.

- **Switching:** press the button next to Dismiss in the hero window, or **X**. The button shows the outfit worn now. It works on your own turn, outside battles and hero meetings, and while you hold no item.
- **What moves:** what comes off goes to the backpack. An item that belongs to both outfits stays where it is. The spellbook and the war machines are not part of an outfit.
- **The first switch changes nothing:** until then, outfit II is a copy of outfit I.
- **The price:** what comes off costs the Movement and Mana it would cost by hand (see below).
- **Missing items:** an item the hero no longer has leaves its place empty, and the game tells you.

### Movement, vision and travel from items

- **Movement follows the rule of Mana.** Taking an item off costs the Movement it is giving the hero now. Putting it back helps from the next morning. The status bar shows the Movement or Mana you would lose before you take an item off.
- **Vision counts from the next day.** An item that improves vision helps a new wearer from the next day, so one Spyglass no longer serves several heroes in a day. The status bar says when an item's effect on the map begins tomorrow.
- **An item that grants a way to travel serves one hero a day.** Flight, water walking, free boarding and protection from whirlpools work at once for the first hero who wears the item that day, and for another hero from the next morning. The status bar names the hero it serves.

## Daily Movement growth

Heroes gain **+1 maximum daily Movement per level gained**, added after percentage bonuses to base Movement (including Logistics) and before percentage bonuses to total Movement. With no other modifiers, level `n` has `200 + (n - 1)` maximum Movement. This applies to both land and sea; creature combat Speed remains unrelated. Current saves preserve their captured Movement allowance.

In the current version, the hero screen places the captured flat per-level growth, normally a green **+1**, beside current/maximum Movement and centers the complete group. It shows growth per level, not the accumulated level bonus or another award. Captures without that growth show no green increment. The display does not refill Movement or change the land/sea calculation.
