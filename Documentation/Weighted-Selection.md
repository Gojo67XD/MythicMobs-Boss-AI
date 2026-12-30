# Ming Hua AI — Weighted Selection System

## Overview

Ming Hua uses weighted random selection to determine her combat behavior.

Rather than assigning an equal probability to every available action, each option receives a configurable weight.

The weight determines how frequently an option is expected to be selected relative to the other options in the same selection pool.

This system is used throughout the AI, including:

- Combat stance selection.
- Move format selection.
- Individual attack selection.
- Combo selection.

---

## 1. How Weighted Selection Works

Each available option is assigned a numerical weight.

The probability of selecting an option is calculated using:

\[
P(A)=\frac{W_A}{\sum W}\times100
\]

Where:

- \(P(A)\) is the probability of selecting option A.
- \(W_A\) is the weight assigned to option A.
- \(\sum W\) is the sum of all weights in the selection pool.

### Example

Consider a move format selection pool:

| Move Format | Weight |
|---|---:|
| Single | 10 |
| Double | 6 |
| Combo | 3 |
| **Total** | **19** |

The probabilities are:

| Move Format | Calculation | Probability |
|---|---|---:|
| Single | 10 / 19 | 52.63% |
| Double | 6 / 19 | 31.58% |
| Combo | 3 / 19 | 15.79% |

A higher weight means an option is more likely to be selected, but it does not guarantee that the option will be selected.

---

## 2. Difficulty-Based Move Format Selection

Each difficulty uses a different distribution of weights.

### Easy

| Move Format | Weight | Probability |
|---|---:|---:|
| Single | 10 | 55.56% |
| Double | 6 | 33.33% |
| Combo | 2 | 11.11% |
| **Total** | **18** | **100%** |

Easy mode strongly favors individual attacks, with fewer combo executions.

### Medium

| Move Format | Weight | Probability |
|---|---:|---:|
| Single | 10 | 52.63% |
| Double | 6 | 31.58% |
| Combo | 3 | 15.79% |
| **Total** | **19** | **100%** |

Medium provides a balanced distribution while slightly increasing the likelihood of combo execution compared with Easy.

### Hard

| Move Format | Weight | Probability |
|---|---:|---:|
| Single | 4 | 22.22% |
| Double | 8 | 44.44% |
| Combo | 6 | 33.33% |
| **Total** | **18** | **100%** |

Hard mode heavily favors multi-ability executions.

Double and Combo together account for approximately 77.78% of move format selections.

---

## 3. Range-Based Stance Selection

Weighted selection is also applied to combat stances.

For example, the Medium difficulty Close Range selection pool uses:

| Stance | Weight | Probability |
|---|---:|---:|
| Aggressive | 10 | 50% |
| Burst | 4 | 20% |
| Mobile | 6 | 30% |
| **Total** | **20** | **100%** |

This means that when the AI reaches this particular selection stage in Close Range, Aggressive has the highest selection probability.

Different range categories have their own selection pools, allowing the AI to adjust its combat behavior according to player positioning.

---

## 4. Conditional Probabilities

An important property of this system is that selection probabilities are conditional.

The probability of executing a particular attack depends on multiple preceding decisions:

1. The boss's current difficulty and phase.
2. The detected player range.
3. The selected combat stance.
4. The selected move format.
5. The final attack or combo selection.

For example, selecting an attack from a particular combo pool is only possible after the AI reaches that combo selection stage.

Therefore, the probability of selecting an individual attack cannot be determined from its weight alone.

Its overall probability depends on the weights of every selection stage leading to it.

---

## 5. Why Weighted Selection?

Weighted selection provides several advantages:

- **Controlled randomness:** Important attacks can appear more frequently without becoming guaranteed.
- **Difficulty scaling:** Different probability distributions create different combat patterns.
- **Behavioral variety:** Repeated encounters do not necessarily follow identical attack sequences.
- **Configurability:** Combat probabilities can be adjusted by changing weights rather than rewriting the entire AI.
- **Modular decision-making:** Each selection stage can maintain its own independent pool.

---

## Conclusion

The weighted selection system is one of the central components of Ming Hua's AI.

By combining range-dependent stance selection with difficulty-dependent move format probabilities, the system creates layered combat decisions.

Rather than simply increasing damage to make the boss harder, the AI changes the likelihood of different combat behaviors, making difficulty a matter of decision-making as well as raw statistics.
