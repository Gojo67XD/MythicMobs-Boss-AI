# Ming Hua — MythicMobs Boss AI

A custom, multi-difficulty boss AI system built entirely with **MythicMobs**.

Ming Hua is a waterbending boss featuring a dynamic, range-aware decision-making system. Rather than relying on a fixed sequence of attacks, the AI evaluates player distance, selects combat stances through weighted probabilities, and determines whether to execute a single ability, a double attack, or a complete combo.

The system includes three difficulty levels, each with its own decision-making probabilities and attack behavior.

---

## Features

- **Three difficulty levels:** Easy, Medium, and Hard.
- **Two combat phases:** The boss transitions into a second phase as its health decreases.
- **Range-aware AI:** Decisions adapt to the distance between Ming Hua and her target.
- **Weighted stance selection:** Combat behavior is selected through configurable probability weights.
- **Dynamic attack selection:** The AI chooses between Single, Double, and Combo attack formats.
- **Combo system:** Multiple abilities can be chained together to create more complex attack sequences.
- **Modular skill architecture:** Brain logic, attack selection, combos, and individual abilities are organized within MythicMobs configurations.

## AI Architecture

The decision-making process follows this general structure:

1. **Brain Entry Point**  
   The appropriate AI brain is executed according to the boss's difficulty and current phase.

2. **Range Detection**  
   The AI evaluates the distance between Ming Hua and her target, categorizing the encounter into Close, Medium, or Far range.

3. **Stance Selection**  
   A weighted selection system determines the combat stance.

   Available stances include:
   - Aggressive
   - Mobile
   - Chase
   - Control
   - Burst

4. **Move Format Selection**  
   The selected stance determines the pool of available attack formats:
   - **Single:** Executes one ability.
   - **Double:** Executes two abilities with a configurable delay.
   - **Combo:** Executes a predefined sequence of abilities.

5. **Ability Execution**  
   The selected attack or combo is executed using the corresponding MythicMobs skill definitions.

## Difficulty System

Each difficulty has its own boss configuration and AI behavior.

| Difficulty | Boss Health | Phase 1 Interval | Phase 2 Interval |
|---|---:|---:|---:|
| Easy | 100 | 100 ticks | 70 ticks |
| Medium | 250 | 100 ticks | 60 ticks |
| Hard | 500 | 90 ticks | 60 ticks |

The difficulty system also modifies the probabilities used when selecting attack formats, creating different combat patterns across difficulties.

## Weighted Selection

The AI uses weighted random selection to determine its behavior.

For example, a selection pool with weights of 10, 6, and 3 has a total weight of 19.

The resulting probabilities are:

| Selection | Weight | Probability |
|---|---:|---:|
| Single | 10 | 52.63% |
| Double | 6 | 31.58% |
| Combo | 3 | 15.79% |

The same principle is applied to stance selection and individual attack selection.

These probabilities are conditional: the chance of a particular attack depends on the range, selected stance, and selected move format.

## Repository Structure

```text
MythicMobs-Boss-AI/
│
├── MingHua/
│   ├── MingHua.yml
│   └── MingHuaskills.yml   
│
├── Documentation/
│   ├── Architecture.md
│   ├── Difficulty-System.md
│   └── Weighted-Selection.md
│
├── README.md
└── LICENSE
```

## Requirements

- Minecraft server running a compatible version of Paper or Spigot.
- MythicMobs.
- Any additional plugins or dependencies required by the supplied mob and skill configurations.

Some abilities may rely on external plugins or resources. Check the configuration files and ensure their dependencies are installed before using the boss.

## Installation

1. Install MythicMobs and the required dependencies.
2. Copy the supplied mob and skill configurations into their corresponding MythicMobs configuration directories.
3. Reload MythicMobs or restart the server.
4. Verify that all referenced skills, mechanics, and external dependencies are available.
5. Spawn the desired Ming Hua difficulty variant.

## Project Goals

This project explores how complex boss behavior can be designed using configuration-driven logic rather than conventional plugin-based AI programming.

It focuses on:
- Probabilistic decision-making.
- Conditional combat behavior.
- Multi-phase boss encounters.
- Reusable skill composition.
- Difficulty-dependent AI behavior.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Author:** Gojo6767XD/Kz1eu

**Project:** MythicMobs Boss AI — Ming Hua
