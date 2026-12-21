# Orders

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

These are the Order rules of **Stable 0.94.3**. Persistent army Command is retired. Orders consume the ordinary Hero Action and cost neither Mana nor finite Command.

![The battle Orders window: eight Order cards with their current strength](images/battle-orders-window.png)

The battle **Orders** window is a framed dialog with one card per Order, showing each Order's current strength for the hero. The active Order is marked by its card's gold frame. Targeted Orders select stacks directly on the battlefield; right-click or Escape cancels without spending an action.

A hero normally spends **one Hero Action per round**, choosing a Spell or an Order. Orders cost no Mana. Most effects end with the round; Vanguard can last several rounds; specific perks and faction abilities can alter their duration or strength. War machines do not receive ordinary Order benefits.

The table gives ordinary effects **before Warfare, perks and other special bonuses**. **A** and **D** are current hero Attack and Defense; the **Formation Rating** is `F = floor((max(0,A) + max(0,D)) / 2)`. It replaces retired Leadership only for Second Wind damage, Feint potency and Vanguard duration. For orientation, a starting Knight has 30 Attack and 45 Defense. Round percentage results to the nearest whole number.

| Order | What it does | Ordinary strength |
| --- | --- | --- |
| **Charge!** | Each eligible friendly stack gains a bonus on its first qualifying melee attack after moving at least three hexes. | +`10 + 0.20 × A`% melee damage. |
| **Hold the Line!** | Protects eligible friendly stacks while they remain at the positions they occupied when the Order was issued. | `10 + 0.20 × D`% less physical damage. |
| **Focus Fire!** | Marks one enemy. Eligible friendly shooters deal more ranged damage against that target and halve ordinary distance and obstacle damage penalties, from 50% to 25%. Legal adjacent shots also receive the reduced penalty; targeting restrictions still apply. | +`5 + 0.15 × A`% ranged damage. |
| **Riposte!** | Reduces incoming melee damage and strengthens retaliations. | `5 + 0.10 × D`% less melee damage; +`5 + 0.15 × A`% retaliation damage. |
| **Brace!** | Gives eligible defenders a pre-emptive strike against an enemy that moves at least three hexes into a melee attack. | Pre-emptive strike deals `50 + 0.25 × D`% of its normal damage. |
| **Feint!** | Eligible friendly stacks receive less physical retaliation damage after their melee attacks. It does not reduce ordinary attacks, shots, collateral or Brace strikes. | `min(60, round(15 + 0.10 × F))`% retaliation damage reduction. |
| **Vanguard!** | Grants eligible friendly stacks present when issued native Attack, Defense, Morale and percentage Initiative bonuses. | Attack, Defense and Morale each `+min(3, 1 + floor(min(A,D) / 75))`; Initiative `+min(18, round(5 + 0.05 × min(A,D)))`%. |
| **Second Wind!** | Gives a friendly stack that has completed its activation another activation this round, with reduced damage. | Retains `min(100, 50 + round(0.10 × F))`% damage. |

**Second Wind's percentage is damage, not the chance of receiving the activation.** With 40 Attack and 60 Defense, F is 50 and the additional activation deals 55% damage before efficiency bonuses.

Warfare increases the attribute-derived part of Order strength by **10% / 20% / 30%** at Basic / Advanced / Expert. It does not multiply the flat starting value. For example, Charge! with 40 Attack gives +18% damage without Warfare, or +20% with Expert Warfare after rounding. Perks can specialize this further. With [Consecrated Arms](Skills-Faction#consecrated-arms), a Castle hero chooses one prayer and one of the committed Order’s recipients when issuing the Order: the spellbook opens on its Prayers bookmark for the choice, and the prayer can be skipped. Consecrated Arms adds no further attribute-derived Order bonus, casts no Light spell and grants no extra Hero Action.

Active Orders appear beneath the recipient’s animated creature portrait with the Order’s own icon. Hover over an icon to inspect its remaining duration and effect. Prayers appear separately as **Hero** effect cards with their prayer symbols.

Before efficiency bonuses, Vanguard lasts `T = clamp(1 + floor(F / 150), 1, 3)` rounds, including the issuing round: an Order issued in round R ends after round `R + T − 1`. Warfare and applicable shared efficiency bonuses scale the F term before the duration step; its fixed starting round is unchanged. Lucky Day and ordinary round-only extensions do not add duration. Reissuing refreshes its eligible recipients rather than stacking duplicate grants. Undead and mechanical creatures are excluded; non-living Elementals can receive it. Their native immunity to Morale still applies, so a Morale bonus does not make a morale-immune Elemental act again. Initiative uses the native percentage calculation: at +18%, base Initiative 100 becomes 118; base Initiative 10 becomes 11 after integer truncation. Vanguard's own duration is not extended by round-only perk riders.

Warfare and applicable shared efficiency bonuses scale Feint's and Second Wind's F-derived term, not their fixed base. The same shared efficiency scales Vanguard's F-derived duration term. Aggressive/Defensive Commander specialize Attack/Defense terms; they do not boost F. Vanguard potency and Initiative continue to use the smaller of the separately efficiency-adjusted Attack and Defense ratings, with their established steps and caps. [Warcasting](Skills-Magic#warcasting) makes Orders 20% / 35% / 50% stronger on friendly stacks that carry the hero's beneficial spells. Spell-Forge, the former Warcasting Skill, grants Arcane Inspiration after successful hero spells and does not scale Order strength.

Lucky Day can double the Order's own potency. It does not double companion-perk riders, and final caps still apply: Feint at 60% reduction; Vanguard at +3 Attack/Defense/Morale and +18% Initiative. Target count, activation count and duration are unchanged.

Protect! and Flank! are retired from the current roster; see the [Graveyard of Discarded Ideas](Graveyard-of-Discarded-Ideas#protect-and-flank).

The [combat rules](Combat) explain the shared Hero Action and the Resistance cap. The [Martial Skills](Skills-Martial) develop individual Orders, while [Warcasting](Skills-Magic#warcasting) strengthens Orders on stacks that carry your spells.
