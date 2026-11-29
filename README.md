# First Hand-Built Portfolio

Sean August Horvath's first website built from scratch in HTML, CSS, and JavaScript, made from December 2024 to April 2025 while he learned to code with AI. It holds 39 written case studies. It's retired, and still live at [developer-technologist.august.style](https://developer-technologist.august.style/).

## What's Here

  - `index.html`: the homepage, with case-study tiles you can filter by tag
  - `_pages/`: the 39 case studies. Jekyll's `pages` collection serves each one at `/<slug>`.
  - `base.css`: the one stylesheet every page shares
  - `CONVENTIONS.md`: the modular page system every case study follows
  - `assets/js/`: tag filtering, related projects, slideshows, charts, and parallax
  - `assets/entries/`: each case study's source text and images

## How It's Built

  - Plain HTML, CSS, and JavaScript, with no framework. GitHub Pages builds it with Jekyll, only for the clean URLs.
  - Every case study is assembled from the same pre-styled components in `base.css`, in a fixed section order, so a new page needs no new CSS. `CONVENTIONS.md` is the guide.
  - Images load from this repo through `raw.githubusercontent.com`. 355 of them come from the `new-clean-branch` branch, so that branch stays.
  - It was built alongside an MCP tool that let the model screenshot its own HTML and fix the UI in a loop. The `coding-visual-preview-tool` case study covers it.

## Run It Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html`, and any case study at `http://localhost:8000/_pages/<slug>.html`. The clean `/<slug>` links between pages only work in the GitHub Pages build. Images need a network connection.

## Status

Retired. The current portfolio is at [august.style](https://august.style).

## Contact

  - `sean@august.style`
  - [github.com/seanivore](https://github.com/seanivore)
