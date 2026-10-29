# Orders

[Wiki home](Home) · [Progression](Progression) · [Combat](Combat) · [Orders](Orders) · [Creatures](Creatures) · [Heroes](Heroes) · [Towns](Towns) · [Skills](Skills) · [Spells](Spells)

The rules below describe the current revised profiles. Older saves retain their captured rules; a historical profile can differ from a newly started game. See [Wiki home](Home) for the development baseline and release distinction.

A hero normally spends **one Hero Action per round**, choosing a Spell or an Order. Orders cost no Mana. Most effects end with the round; Vanguard can last several rounds; specific perks and faction abilities can alter their duration, strength or action allowance. War machines do not receive ordinary Order benefits.

The table gives the ordinary effects **before Command, perks and other special bonuses**. Here, **A** and **D** mean the hero's current Attack and Defense ratings, including modifiers, and **L** is raw Leadership. For orientation, a starting Knight has 30 Attack and 45 Defense. Round percentage results to the nearest whole number.

| Order | What it does | Ordinary strength |
| --- | --- | --- |
| **Charge!** | Each eligible friendly stack gains a bonus on its first qualifying melee attack after moving at least three hexes. | +`10 + 0.20 × A`% melee damage. |
| **Hold the Line!** | Protects eligible friendly stacks while they remain at the positions they occupied when the Order was issued. | `10 + 0.20 × D`% less physical damage. |
| **Focus Fire!** | Marks one enemy. Eligible friendly shooters deal more ranged damage against that target and halve ordinary distance and obstacle damage penalties, from 50% to 25%. Legal adjacent shots also receive the reduced penalty; targeting restrictions still apply. | +`5 + 0.15 × A`% ranged damage. |
| **Riposte!** | Reduces incoming melee damage and strengthens retaliations. | `5 + 0.10 × D`% less melee damage; +`5 + 0.15 × A`% retaliation damage. |
| **Brace!** | Gives eligible defenders a pre-emptive strike against an enemy that moves at least three hexes into a melee attack. | Pre-emptive strike deals `50 + 0.25 × D`% of its normal damage. |
| **Feint!** | Eligible friendly stacks receive less physical retaliation damage after their melee attacks. It does not reduce ordinary attacks, shots, collateral or Brace strikes. | `min(60, round(15 + 0.015 × L))`% retaliation damage reduction. |
| **Vanguard!** | Grants eligible friendly stacks present when issued native Attack, Defense, Morale and percentage Initiative bonuses. | Attack, Defense and Morale each `+min(3, 1 + floor(min(A,D) / 75))`; Initiative `+min(18, round(5 + 0.05 × min(A,D)))`%. |
| **Second Wind!** | Gives a friendly stack that has completed its activation another activation this round, with reduced damage. | Retains `50 + round(0.015 × Leadership)`% damage, capped at 100%. |

**Second Wind's percentage is damage, not the chance of receiving the activation.** With 1,000 Leadership and no further bonuses, that additional activation deals 65% damage.

Command increases the attribute-derived part of Order strength by **10% / 20% / 30%** at Basic / Advanced / Expert. It does not multiply the flat starting value. For example, Charge! with 40 Attack gives +18% damage without Command, or +20% with Expert Command after rounding. Perks can specialize this further, and Warcasting rewards alternating Orders and Spells.

Vanguard lasts `T = clamp(floor(L / 750), 1, 3)` rounds, including the issuing round: an Order issued in round R ends after round `R + T − 1`. Duration uses raw Leadership, without Command or Warcasting scaling. Reissuing refreshes its eligible recipients rather than stacking duplicate grants. Undead and mechanical creatures are excluded; non-living Elementals can receive it. Their native immunity to Morale still applies, so a Morale bonus does not make a morale-immune Elemental act again. Initiative uses the native percentage calculation: at +18%, base Initiative 100 becomes 118; base Initiative 10 becomes 11 after integer truncation. Vanguard's own duration is not extended by the round-only Iron Will or Divine Discipline riders.

For Feint, Command and Warcasting increase the Leadership-derived term before the final cap. For Vanguard they increase the relevant Attack- and Defense-derived terms before taking the smaller rating and applying the steps/caps. Neither multiplies the flat starting value or Vanguard's duration. Crown and Altar's existing +20% improves only the applicable attribute-derived components for friendly recipients shared by the Divine Mandate pair; it does not become a blanket multiplier or duration bonus.

Lucky Day can double the Order's own potency. It does not double companion-perk riders or the fixed Crown and Altar increment, and final caps still apply: Feint at 60% reduction; Vanguard at +3 Attack/Defense/Morale and +18% Initiative. Target count, activation count and duration are unchanged.

Protect! and Flank! are retired from the current roster. Earlier saves keep their captured Orders and perk effects; loading them does not convert those effects into Feint, Vanguard or the revised perks.

The [combat rules](Combat) explain the shared Hero Action and damage-reduction cap. The [Martial Skills](Skills-Martial) develop individual Orders, while [Warcasting](Skills-Magic#warcasting) rewards alternating them with spells.
