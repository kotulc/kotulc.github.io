---
title: Intro
description: Projects, notebooks and studies in software, visualization and machine learning
layout: landing
landing:
  template: morph      # morph, thread, journey, map, matrix, depth, statement or notebook
  switch: false        # true puts a bar at the foot, to try the others. A list offers only those: [morph, notebook]
  colors: plasma       # accent, mono, identity, plasma, viridis, ember, or your own: ["#6a1b9a", "#f7b14a"]
  backdrop: grid    # none, lattice, grid or field
  type: plain          # plain, mono or serif
  pace: 1              # how much scrolling a section takes: 0.5 quick, 3 slow
---

# You are never finished learning.

New standards, systems, problems and opportunities are the norm in technology. This is what I have been exploring.

[See the projects](/projects/) [Background](/background/)

```section
show: pixels
image: /assets/kotulc.png
across: 24
alt: The letter k, drawn in cells of purple and orange
```

## Many roles, one view

Over a decade in the technology industry has let me draw insight from various perspectives.

[Read the CV](/cv/)

```section
label: Experience
show: terms
terms:
  - Software development
  - Quality assurance
  - System design
  - System administration
  - Technical support
  - Project management
height: 0.35
```

## Borrowed from biology

My core focus has been research that applies concepts and principles from biological systems to their artificial counterparts.

```section
label: Machine learning
show: network
layers: [5, 8, 8, 6, 3]
see:
  - /studies/model-arlu/
height: 0.5
```

## Seeing inside the black box

Interpretability is an active area of research, and visualizations will play a key role in shedding light on these systems.

[What does a Frogger agent learn to see?](/studies/drl-similarity/)

```section
label: Interpretability
show: picture
image: /_assets/gallery/drl-similarity.jpg
open: /studies/drl-similarity/
alt: Similarity across an episode of Frogger, layer by layer
height: 0.7
```

## Motion shows what happens in sequence

Animating a plot is nothing new. This project animates a whole set of them at once, for the data of a neural network.

```section
label: Visualization
show: matrix
columns: 18
rows: 11
see: /projects/visualizations/
height: 0.55
```

## Learn by doing

Active, hands-on exploration is one of the most effective ways to learn a new skill or trade.

[All the notebooks](/notebooks/)

```section
label: Notebooks
show: pictures
images:
  - { image: images/net_graph.png, title: A data-driven network graph, open: /notebooks/network-graph/ }
  - { image: images/net_charts.png, title: Charts of a network layer, open: /notebooks/charts/ }
  - { image: images/pipeline.png, title: A pipeline with Scikit-Learn, open: /notebooks/pipelines/ }
every: 4
height: 0.8
```

## The skill most often overlooked

Collecting information, troubleshooting, design and implementation all rely on consistent communication between everyone involved.

```section
label: Working together
show: flow
nodes:
  Information: [0, 0]
  Troubleshooting: [0, 2]
  Communication: [1, 1]
  Design: [2, 0]
  Implementation: [2, 2]
edges:
  - Information -> Communication
  - Troubleshooting -> Communication
  - Communication -> Design
  - Communication -> Implementation
mark: Communication
height: 0.45
```

## Old sites, new tools

A WordPress shop and this site's own Jekyll pages are now folders of Markdown in one network. Drag to compare.

```section
label: Conversions
show: compare
before: /_assets/conversions/frwheelworks-home-before.jpg
after: /_assets/conversions/frwheelworks-home-after.jpg
names: [WordPress, MndSite]
see:
  - { url: /gallery/conversions/, image: /_assets/gallery/conversion-kotulc.jpg }
  - url: https://kotulc.github.io/frwheelworks/
    title: Front Range Wheel Works
    text: A wheel shop in Golden, Colorado, and its reviews
    image: /_assets/gallery/frwheelworks.jpg
height: 0.65
```

## A journey, not a lone mountain

Exploring a previously mysterious domain is the one consistent thread tying my personal, professional and academic lives together.

[Projects](/projects/) [Gallery](/gallery/) [GitHub](https://github.com/kotulc)

```section
label: What comes next
show: ridge
heights: [0.2, 0.5, 0.35, 0.7, 0.45, 0.8, 0.6, 0.95]
height: 0.9
```
