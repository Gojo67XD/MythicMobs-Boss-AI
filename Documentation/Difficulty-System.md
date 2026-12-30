# Ming Hua AI — Difficulty System

## Overview

Ming Hua features three difficulty levels: Easy, Medium, and Hard.

Each difficulty has its own mob configuration, AI brain, phase update logic, and weighted decision-making behavior.

The difficulty system does not rely solely on increasing the boss's health. It also modifies how frequently the AI makes decisions and how likely it is to select different attack formats.

The objective is to create distinct combat experiences across all three difficulties.

---

## 1. Boss Statistics

Each difficulty has a different health pool.

| Difficulty | Health | Damage | Movement Speed |
|---|---:|---:|---:|
| Easy | 100 | 8 | 0.3 |
| Medium | 250 | 8 | 0.3 |
| Hard | 500 | 8 | 0.3 |

The boss retains the same base damage and movement speed across difficulties in the provided configuration. The primary differences are health, AI scheduling, and decision-making probabilities.

---

## 2. AI Execution Intervals

The boss brain is executed using MythicMobs timers.

| Difficulty | Phase 1 | Phase 2 |
|---|---:|---:|
| Easy | 100 ticks | 70 ticks |
| Medium | 100 ticks | 60 ticks |
| Hard | 90 ticks | 60 ticks |

Minecraft normally runs at 20 ticks per second.

Therefore:

- 100 ticks = 5 seconds
- 90 ticks = 4.5 seconds
- 70 ticks = 3.5 seconds
- 60 ticks = 3 seconds

These intervals determine how frequently the corresponding brain skills are triggered. They are not necessarily the total duration of an attack or combo.

Hard difficulty evaluates its Phase 1 brain more frequently than Easy and Medium.

---

## 3. Move Format Probabilities

One of the main differences between difficulties is the probability distribution used for selecting attack formats.

The AI chooses between:

- **Single:** One ability.
- **Double:** Two sequential abilities.
- **Combo:** A predefined sequence of abilities.

### Easy

| Move Format | Weight | Probability |
|---|---:|---:|
| Single | 10 | 55.56% |
| Double | 6 | 33.33% |
| Combo | 2 | 11.11% |

Easy favors individual attacks and has a lower probability of selecting combos.

### Medium

| Move Format | Weight | Probability |
|---|---:|---:|
| Single | 10 | 52.63% |
| Double | 6 | 31.58% |
| Combo | 3 | 15.79% |

Medium provides a more balanced distribution while allowing slightly more frequent combo execution.

### Hard

| Move Format | Weight | Probability |
|---|---:|---:|
| Single | 4 | 22.22% |
| Double | 8 | 44.44% |
| Combo | 6 | 33.33% |

Hard heavily favors multi-ability executions. Double and Combo together account for approximately 77.78% of move format selections.

These probabilities are conditional on reaching the move format selection stage. They do not represent the overall probability of executing a specific attack.

---

## 4. Difficulty-Based Attack Selection

Difficulty also influences which versions of abilities are selected from the corresponding attack pools.

Depending on the skill definitions, different difficulty variants can be used to adjust the combat experience.

This allows the same general attack concept to have different implementations across difficulties without requiring an entirely separate AI architecture.

The attack pools and their individual weights determine which abilities are selected.

---

## 5. Phase Progression

Ming Hua has two combat phases.

Each difficulty has its own phase update skill:

| Difficulty | Phase Update Skill |
|---|---|
| Easy | `MingHuaEasyUpdatePhase` |
| Medium | `MingHuaMediumUpdatePhase` |
| Hard | `MingHuaHardUpdatePhase` |

These skills check the boss's health and determine when the transition condition is satisfied.

The transition itself is handled by the shared skill:

`MingHuaPhase2Transition`

The shared transition includes visual effects, sounds, player interaction, and changes to the boss's combat buffs.

---

## 6. Combo Timing and Delays

**Important: Combo delays are not dynamically calculated.**

All delays used between abilities in Double attacks and predefined combos are manually configured within the MythicMobs skill definitions.

For example, a combo might execute an initial ability, wait for a specified number of ticks, and then execute the next ability.

The timing is entirely dependent on the values configured by the creator.

### Manual Timing Responsibility

Users who want to add their own abilities or create custom combos must manually configure the delays between individual skills.

When creating a combo, consider:

- The execution duration of each ability.
- The time required for visual effects and animations.
- Whether the previous ability needs to finish before the next one begins.
- The intended pacing of the entire sequence.

There is no automatic synchronization system that calculates the correct delay based on an ability's animation or execution duration.

**Users are responsible for crafting and testing their own delays for every custom combo.**

An incorrectly configured delay may cause abilities to overlap, interrupt one another, or execute with unintended timing.

---

## 7. Difficulty Design Philosophy

The three difficulty levels are designed to create different combat patterns through configuration rather than relying exclusively on increased statistics.

- **Easy:** More frequent individual attack selections and a simpler overall attack distribution.
- **Medium:** A balanced mixture of individual attacks, double attacks, and combos.
- **Hard:** A greater emphasis on sequential attacks and complex combo executions.

This approach allows difficulty to influence the boss's decision-making behavior, making encounters more varied as players progress through the difficulty levels.

---

## Conclusion

The Ming Hua difficulty system combines different boss statistics, AI execution intervals, phase progression, attack pools, and weighted selection probabilities.

By changing the decision-making distribution rather than simply increasing damage, the system provides a configurable foundation for creating increasingly complex boss encounters using MythicMobs.
