---
title: Model-ARLU
description: How far can one kind of node get by learning only from its own error?
cover:
  url: /_assets/gallery/model-arlu.jpg
  alt: A drawing of a neuron with its weights as a grid of purple and orange squares, beside charts of its weights, error and bias
tags: [research, local-learning]
moved_from: /projects/model-arlu/
---

# Model-ARLU

**Model-ARLU asks how much learning can stay local.** It repeats one small unit at every place in a graph. Each unit sees only
its neighbors and its own memory, forecasts what comes next, and learns from its own error.

```app
open: https://kotulc.github.io/model-arlu/dashboards/cell/
title: the cell dashboard
image: /_assets/gallery/model-arlu.jpg
```

## What makes it different

- **No error travels.** Most networks learn by passing errors back through every layer. A unit here never does that.
- **It runs in the page.** Its dashboards are live models you can watch learn.
- **It says what fails.** The project's site keeps the current scores, along with what doesn't work yet.

```stack
deck: /_assets/decks/model-arlu.deck.yaml
text: How one neuron learns on a budget
```

## Start

1. [Read the introduction](https://kotulc.github.io/model-arlu/introduction/). It says how the model is built and where it stands.
2. [Watch one cell learn](https://kotulc.github.io/model-arlu/dashboards/cell/) in your browser.
3. [Follow the guide](https://kotulc.github.io/model-arlu/guide/) to run the experiments yourself.

## In the full docs

| Page | What it covers |
|---|---|
| [Principles](https://kotulc.github.io/model-arlu/principles/) | The findings so far |
| [Models](https://kotulc.github.io/model-arlu/models/) | The current model, and the earlier ones |
| [Dashboards](https://kotulc.github.io/model-arlu/dashboards/) | Models that run live in the page |
| [Studies](https://kotulc.github.io/model-arlu/studies/) | The experiments, with what did not work |
| [Source](https://github.com/kotulc/model-arlu) | The code |
