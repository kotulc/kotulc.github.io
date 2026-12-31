---
title: DRL-Similarity
description: What does a Frogger agent learn to see as its play improves?
cover:
  url: /_assets/gallery/drl-similarity.jpg
  alt: Line charts of similarity across an episode, above a frame of the game Frogger and a ranked list of scores
tags: [research, reinforcement-learning]
moved_from: /projects/drl-similarity/
---

# DRL-Similarity

**DRL-Similarity studies how an agent's inner picture of a game changes as it gets better at playing.** It replays the same short
clips of Atari Frogger through checkpoints of one training run, and compares what each makes of them.

```app
open: https://kotulc.github.io/drl-similarity/episode-similarity/
title: the episode explorer
image: /_assets/gallery/drl-similarity.jpg
```

## What makes it different

- **One question.** Does a stronger checkpoint treat similar moments more alike, and different ones more apart?
- **You can check it.** Pick frames, compare checkpoints, and follow a whole episode through the agent's layers.
- **It is exploratory.** The first study uses a single training run, so it isn't evidence about learning in general.

## Start

1. [Read the introduction](https://kotulc.github.io/drl-similarity/). It says what is compared, and why.
2. [Look at the saved frames](https://kotulc.github.io/drl-similarity/frame-selection/) the comparisons are made from.
3. [Follow a whole episode](https://kotulc.github.io/drl-similarity/episode-similarity/), step by step.

## In the full docs

| Page | What it covers |
|---|---|
| [Similarity comparison](https://kotulc.github.io/drl-similarity/similarity-comparison/) | The same frames, seen by different checkpoints |
| [Episode clusters](https://kotulc.github.io/drl-similarity/episode-clusters/) | Groups and paths through a recording |
| [Appendix](https://kotulc.github.io/drl-similarity/appendix/) | How each measure is defined, and how to read the plots |
| [Source](https://github.com/kotulc/drl-similarity) | The code |
