# Ming Hua AI — Architecture

## Overview

Ming Hua uses a configuration-driven decision-making system implemented entirely through MythicMobs skills.

Instead of executing attacks in a fixed sequence, the boss evaluates its combat situation and selects abilities through a series of conditional and weighted decisions.

The AI is organized into several stages:

1. Brain execution
2. Range detection
3. Combat stance selection
4. Move format selection
5. Attack or combo execution

This structure allows the boss to produce different combat patterns depending on player distance, difficulty, and current phase.

---

## 1. Brain Execution

Each difficulty has its own brain entry points for Phase 1 and Phase 2.

| Difficulty | Phase 1 Brain | Phase 2 Brain |
|---|---|---|
| Easy | `MingHuaBrainEasy_Phase1` | `MingHuaBrainEasy_Phase2` |
| Medium | `MingHuaBrainMedium_Phase1` | `MingHuaBrainMedium_Phase2` |
| Hard | `MingHuaBrainHard_Phase1` | `MingHuaBrainHard_Phase2` |

The boss configuration determines when these brains execute through MythicMobs timers.

### Brain Execution Intervals

| Difficulty | Phase 1 | Phase 2 |
|---|---:|---:|
| Easy | 100 ticks | 70 ticks |
| Medium | 100 ticks | 60 ticks |
| Hard | 90 ticks | 60 ticks |

The intervals determine how frequently the boss evaluates its AI. Shorter intervals allow more frequent decision-making.

---

## 2. Range Detection

The AI evaluates the distance between Ming Hua and her target.

The intended range categories are:

- **Close Range:** Target is within 7 blocks.
- **Medium Range:** Target is beyond 7 blocks but within 15 blocks.
- **Far Range:** Target is beyond 15 blocks.

These categories influence which combat stances become available.

Range detection allows Ming Hua to adapt her behavior instead of relying on the same attacks regardless of player positioning.

---

## 3. Combat Stance Selection

After detecting the target's range, the AI selects a combat stance using weighted random selection.

The system contains five primary stances:

| Stance | General Combat Role |
|---|---|
| Aggressive | Offensive pressure |
| Mobile | Movement-oriented combat |
| Chase | Closing distance with the target |
| Control | Controlling player movement and positioning |
| Burst | Concentrated offensive sequences |

The available stances and their selection weights depend on the detected range and difficulty.

---

## 4. Move Format Selection

After selecting a stance, the AI determines how the next attack should be executed.

There are three move formats:

### Single
Selects and executes one ability from the corresponding attack pool.

### Double
Selects two abilities and executes them sequentially, with a configurable delay between executions.

### Combo
Selects a predefined sequence of abilities and executes it as a coordinated attack sequence.

This additional decision layer creates variation even when the same stance is selected multiple times.

---

## 5. Attack and Combo Execution

The final stage executes the selected ability or sequence.

Individual abilities are maintained as MythicMobs skill definitions and can be referenced by multiple decision-making pools.

Combos combine multiple abilities into larger sequences, often using delays to control their timing.

This separation between decision-making and ability execution makes it easier to adjust combat behavior without redesigning every individual attack.

---

## 6. Difficulty-Based Behavior

The three difficulty levels use different decision-making configurations.

Easy favors simpler attack formats, Medium provides a more balanced distribution, and Hard increases the likelihood of Double and Combo executions.

Difficulty therefore influences more than the boss's health: it also changes how the AI selects and executes attacks.

---

## 7. Phase Transitions

Ming Hua has two combat phases.

The boss begins in Phase 1 and changes to Phase 2 when its corresponding difficulty-specific phase condition is satisfied.

The transition is handled through dedicated update skills:

- `MingHuaEasyUpdatePhase`
- `MingHuaMediumUpdatePhase`
- `MingHuaHardUpdatePhase`

A shared transition skill, `MingHuaPhase2Transition`, handles the transition effects.

The transition includes visual effects, sounds, player interaction, and changes to the boss's combat buffs.

---

## Design Philosophy

The primary objective of this architecture is to create adaptable boss behavior through configuration-driven logic.

By separating range detection, stance selection, move formatting, and ability execution, the system creates multiple layers of decision-making.

This approach provides a flexible foundation for designing complex boss encounters using MythicMobs without implementing the AI in a conventional programming language.
