---
title: Convert your own site
description: From an export to a published site, and to a member of a network, step by step
tags: [conversion, guide]
related:
  - title: Bring an existing site
    url: https://kotulc.github.io/mndsite/get-started/existing-site/
  - title: Settings
    url: https://kotulc.github.io/mndsite/configure/configuration/
---

# Convert your own site

You need the old site's pages as Markdown, its pictures, and [Node 20 or later](https://nodejs.org/). Work on a branch, so the old site
stays up until the new one is ready.

## 1. Get Markdown

| From | How |
|---|---|
| Jekyll, Hugo, Docusaurus or Eleventy | It is Markdown already. Move the pages to `docs/` |
| WordPress | **Tools**, **Export**, then [wordpress-export-to-markdown](https://github.com/lonekorean/wordpress-export-to-markdown) |
| Notebooks | Put the `.ipynb` files in `docs/` |
| A folder of notes | Point MndSite at it |

## 2. Build it before you change it

```bash
npx github:kotulc/mndsite init
npx github:kotulc/mndsite dev
```

Set `content` in `mndsite.yaml` to your folder. Most pages come through as they are, and the build names each picture and link it
could not find. Fix those first.

## 3. Keep the old addresses

Say in each page where it used to be, and the old address leads to the new one:

```yaml
moved_from: /2023/02/24/things-not-to-buy/
```

## 4. Bring the look

Go only as far as you need. Each step is useful by itself.

1. **Colors.** Set `accent` under `theme.tokens`, for `light` and for `dark`.
2. **Mark.** Set `icon`, and `icon_mono: true` if it has one color.
3. **Navigation.** Put related pages in one folder, and list the main folders in `display.ribbon`. Each is a [collection](https://kotulc.github.io/mndsite/configure/organize/), apart from the others.
4. **Banner and profile.** `banner` in a page, `profile` in the settings: your picture, links and main pages, for a résumé or a portfolio.
5. **Your own CSS.** Name a folder in `styles`. Use the `--mnd-…` variables for colors, so every theme still works.

## 5. Join a network, or start one

To join one, name it in `mndsite.yaml`:

```yaml
network: https://index.example.org/
hub: { title: The network, url: https://index.example.org/ }
```

To start one, list your sites in `mnd.yaml` on the site that is to be the front.
[How this one is set up](/gallery/conversions/kotulc/#the-hub)

## Watch for

- **Text inside pictures.** A chart or a banner with words in it can't be searched or read aloud. Retype it.
- **Camera data.** Photographs may hold the place they were taken. Remove it before you publish.
- **Forms.** Files can't receive one. A `form` block opens the reader's mail program, or sends to a form service.
- **What the old site never finished.** Exports hold drafts, test pages and unused pictures. Leave them behind.
- **What is dead.** Old links go stale. Check each, and drop the ones that lead nowhere.
