---
title: Kotulc
description: From four Jekyll pages to the front of a network
cover: /_assets/conversions/kotulc-home-after.jpg
tags: [conversion, jekyll]
related:
  - title: The source of this site
    url: https://github.com/kotulc/kotulc.github.io
---

# Kotulc

This site was four pages with GitHub's Minimal theme. Most of the work it described was elsewhere: notebooks in a viewer,
studies on sites of their own. The aim was **one place to find all of it**, with each project left where it is.

## Before and after

```compare
- before: /_assets/conversions/kotulc-home-before.jpg
  after: /_assets/conversions/kotulc-home-after.jpg
  names: [Jekyll, MndSite]
  title: The front page.
  text: The summary is as it was written. Every project is listed under it, and search covers them all
- before: /_assets/conversions/kotulc-notebooks-before.jpg
  after: /_assets/conversions/kotulc-notebooks-after.jpg
  names: [Jekyll, MndSite]
  title: The notebooks.
  text: They were thumbnails that led to a viewer. Each is a page now, found by search
- before: /_assets/conversions/kotulc-visualizations-before.jpg
  after: /_assets/conversions/kotulc-visualizations-after.jpg
  names: [Jekyll, MndSite]
  title: A project's page.
  text: The video loads its player only when it is pressed
- before: /_assets/conversions/kotulc-home-phone-before.jpg
  after: /_assets/conversions/kotulc-home-phone-after.jpg
  names: [Jekyll, MndSite]
  title: On a phone.
```

## What became what

| In Jekyll | Now |
|---|---|
| `_config.yml` and `_layouts/` | `mndsite.yaml` |
| `index.md`, `cv.md`, `notebooks.md`, `visualizations.md` | `docs/`. The words are the same |
| `layout: default` in each page | Nothing. A page needs a title |
| Links to a notebook viewer | The `.ipynb` files themselves, in `docs/notebooks/` |
| The logo and links at the left | `profile`, beside the pages that stand alone |
| An `<iframe>` | A `video` block |
| Links to other projects | [Members of the network](/projects/), covered by the search |
| `/visualizations/` | [/projects/visualizations/](/projects/visualizations/). The old address leads there |

## The hub

One more file makes a site the front of a network. `mnd.yaml` lists the others:

```yaml
title: Kotulc
url: https://kotulc.github.io/
home: { at: ., name: kotulc }
projects:
  - { at: ../frwheelworks, live: https://kotulc.github.io/frwheelworks/, look: own }
studies:
  - https://kotulc.github.io/model-arlu/
  - https://kotulc.github.io/drl-similarity/
```

- The members need no change to be listed. Each keeps its own repository, address and look.
- `npm run dev` shows it here, with the folders that are on this machine.
- A push publishes it. GitHub also builds it once a day, to pick up what is new on the others.

## What it asked of the tools

A network needed a server until now. **`mnd publish` writes one as files**, so GitHub Pages can serve the search, the feed and the
diagram of all sites. Two more came out of it: notebooks as pages, and `look: own` for a member that keeps its colors.

There is a cost. A network of files is as new as its last build, and no site can join it by itself: its owner adds each one to
the list. A server does both at once. [The two ways to run one](https://mndspace.io/advanced/run-your-own/)
