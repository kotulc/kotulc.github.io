---
title: Front Range Wheel Works
description: From WordPress to a folder of Markdown, with the look it had
cover: /_assets/conversions/frwheelworks-home-after.jpg
tags: [conversion, wordpress]
related:
  - title: Front Range Wheel Works
    url: https://kotulc.github.io/frwheelworks/
  - title: Its source
    url: https://github.com/kotulc/frwheelworks
---

# Front Range Wheel Works

A mountain bike wheel shop in Golden, Colorado. Its WordPress site was no longer online: what was left was an export, the
photographs and a few screenshots. The aim was to bring it back **looking like itself**.

## Before and after

```compare
- before: /_assets/conversions/frwheelworks-home-before.jpg
  after: /_assets/conversions/frwheelworks-home-after.jpg
  names: [WordPress, MndSite]
  title: The front page.
  text: The banner, the charcoal panel and the newest post are where they were. Search, tags and filters are new
- before: /_assets/conversions/frwheelworks-about-before.jpg
  after: /_assets/conversions/frwheelworks-about-after.jpg
  names: [WordPress, MndSite]
  title: A page.
  text: The same words and picture. What the page holds is listed at its right
- before: /_assets/conversions/frwheelworks-chart-before.jpg
  after: /_assets/conversions/frwheelworks-chart-after.jpg
  names: [WordPress, MndSite]
  title: The chart.
  text: It was a picture. As a table it can be searched, read aloud and copied
- before: /_assets/conversions/frwheelworks-contact-before.jpg
  after: /_assets/conversions/frwheelworks-contact-after.jpg
  names: [WordPress, MndSite]
  title: The form.
  text: It needed a plugin and a captcha. It now opens the reader's own mail program
```

## What became what

| In WordPress | Now |
|---|---|
| Pages and posts, in a database | `docs/`, one Markdown file each, with posts by year |
| Categories and tags | The same words in each post's frontmatter |
| Featured image | `cover` |
| Galleries and captions | Pictures in a row, with the caption in quotes |
| Embedded videos | The video's address on a line of its own |
| Header image | `banner` on the front page. Its words were part of the picture, and are text now |
| Theme | `site/styles/wheelworks.css`, one file |
| Contact form plugin | A `form` block |
| `/2023/02/24/things-not-to-buy/` | `/posts/2023/things-not-to-buy/`. The old address leads there |

## The look

Most of it is settings. The purple goes in once, and links, tags, buttons and dark themes take it from there:

```yaml
theme:
  default: light
  tokens:
    light: { accent: "#7e0086" }
    dark: { accent: "#d58adb" }
styles: ./site/styles
```

The stylesheet does the rest: the typeface, the wordmark, and the panel at the left:

```css
.nextra-sidebar-container::before {
  content: "";
  position: absolute;
  inset: 0 0 0 -1.5rem;
  background: #333;
}
```

## What changed on purpose

- The panel is a straight block. Its ends were cut at a slant.
- The second panel, with the email address, is gone. The contact page has the form.
- Each link under the header has its own pages beside it. Every page used to be listed beside every other.
- The purple is lighter on the dark panel. The old one was hard to read there.
- The posts' author line is gone. Every post was by the site's own account.
- The captcha is gone, with the form's plugin.
- The icons for social profiles are gone. The export did not say where they led.

## What it asked of the tools

MndSite could not do all of this when the work began. These came out of it, for any site to use: a page with its title only in
frontmatter, captions in a row of pictures, `banner`, `form`, `styles`, a feed on the front page that leads with its
newest post, years that list newest first, and a build that ignores what is left of another app in the same folder.
