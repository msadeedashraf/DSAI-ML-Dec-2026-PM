# Project Deep Blue — IBM's Chess-Playing AI

Deep Blue was a chess-playing supercomputer developed by IBM. In May 1997, it became the first computer to defeat a reigning world chess champion, Garry Kasparov, in a match under standard tournament conditions.

## 1. Project Overview

| Attribute | Details |
|---|---|
| Organization | IBM |
| Project origins | 1985, Carnegie Mellon University |
| IBM development | 1989–1997 |
| Objective | Defeat the world chess champion |
| AI category | Artificial Narrow Intelligence (ANI) |
| AI approach | Classical, search-based AI |
| Specialized chess chips | 480 |
| Processing capability | Up to approximately 200 million chess positions per second |
| Machine Learning | Not its primary approach |
| Deep Learning | No |
| Generative AI | No |

## 2. Deep Blue vs. Garry Kasparov

| Year | Kasparov | Deep Blue | Winner |
|---|---:|---:|---|
| 1996 | 4 | 2 | Kasparov |
| 1997 | 2.5 | 3.5 | Deep Blue |

Each match consisted of six games. A draw awarded half a point to each player.

## 3. How Did Deep Blue Work?

Deep Blue primarily relied on computational power, search algorithms and human-engineered chess knowledge rather than modern machine learning.

```mermaid
flowchart TD
    A[Input: Current chessboard position] --> B[Generate legal moves]
    B --> C[Search possible future positions]
    C --> D[Evaluate positions using chess knowledge]
    D --> E[Output: Best evaluated chess move]
```

Key techniques:

- **Minimax:** Evaluates moves while considering the opponent's best responses.
- **Alpha-beta pruning:** Skips branches that cannot improve the search result.
- **Evaluation functions:** Assign scores to positions using factors such as material, king safety and pawn structure.
- **Parallel processing:** Searches many positions using specialized hardware.

### Simplified Example for Students

Imagine Deep Blue has three possible moves with the following scores after considering potential opponent responses:

| Move | Evaluation score |
|---|---:|
| A | +2 |
| B | +5 |
| C | -3 |

```text
        Current position
        /      |       \
    Move A   Move B   Move C
      +2       +5       -3
                |
          Select Move B
```

Deep Blue selects Move B because it has the highest evaluated advantage. These scores are illustrative, not historical match data.

## 4. Deep Blue vs. Modern AI

| Feature | Deep Blue | AlphaZero | ChatGPT |
|---|---|---|---|
| Milestone year | 1997 | 2017 | 2022 |
| Developer | IBM | Google DeepMind | OpenAI |
| Primary approach | Search-based AI | Deep reinforcement learning and search | Generative AI |
| Neural networks | No | Yes | Yes |
| Learns from game self-play | No | Yes | Not its primary approach |
| Plays chess | Yes | Yes | Limited reliability without specialized tools |
| Generates text | No | No | Yes |
| General-purpose capabilities | No | No | Broad |

## 5. Evolution of Artificial Intelligence

| Year | System | Achievement |
|---|---|---|
| 1997 | IBM Deep Blue | Defeated the world chess champion using search-based AI. |
| 2011 | IBM Watson | Defeated human champions on Jeopardy! using natural language processing and machine learning techniques. |
| 2016 | Google DeepMind AlphaGo | Defeated Lee Sedol using neural networks, reinforcement learning and tree search. |
| 2017 | Google DeepMind AlphaZero | Learned chess, shogi and Go through self-play. |
| 2022 | OpenAI ChatGPT | Brought conversational generative AI to mainstream users. |

## 6. Key Takeaways for Students

**Not all Artificial Intelligence is Machine Learning.**

- **Traditional AI:** Humans design rules, evaluation functions and decision-making algorithms.
- **Machine Learning:** Machines learn patterns from data or experience.
- **Deep Learning:** A subset of machine learning that uses multilayer neural networks.
- **Generative AI:** AI that generates new content, often using deep learning models.

Deep Blue demonstrated that a machine could outperform human experts in a specific intellectual task without relying on deep learning or generative AI.

### Classroom Discussion

**Question:** If Deep Blue could defeat the world's best chess player but could not recognize a cat in a photograph, could we consider it Artificial General Intelligence (AGI)?

**Answer:** No. It is Artificial Narrow Intelligence (ANI) because its capabilities are restricted to a specific domain.

## Reference

- [IBM — The History of Deep Blue](https://www.ibm.com/history/deep-blue)
