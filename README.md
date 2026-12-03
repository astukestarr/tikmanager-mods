# TikManager community mods

Look-and-feel packs for [TikManager](https://github.com/astukestarr/tikmanager). A **mod** restyles the whole app —
colours, shapes, typography, and (optionally) the entire layout. Mods are **declarative only**: CSS-variable tokens, a
stylesheet, image assets and a sanitised HTML frame — **never any code** — so importing one is safe. A mod can't run
scripts, read sessions or reach the routers.

## Using these

In TikManager: **Appearance → Browse the mod library**, pick a mod, and it's added to the install for everyone to
choose. (Administrators only.) The library points at the repository named by `TM_MODS_REPO`, which defaults to
`astukestarr/tikmanager-mods`.

## Mods here

| Mod | What it is |
|---|---|
| **Battlestar Galactica** (`bsg`) | A Colonial CIC console — amber phosphor on black, canted-corner panels, a CRT scanline overlay. |
| **Stark Industries** (`stark`) | A J.A.R.V.I.S. holographic HUD — cyan and gold on navy, corner brackets, an arc-reactor glow. |

## Making one

Each mod is a top-level folder containing a `mod.json`:

```json
{
  "name": "My Mod",
  "author": "you",
  "version": "1.0.0",
  "description": "One line about the look.",
  "mode": "dark",
  "css": true,
  "layout": true,
  "swatch": ["#accent", "#bg", "#panel"],
  "tokens": { "--bg": "#000000", "--accent": "#ff9966", "...": "..." }
}
```

- **`tokens`** — CSS variables TikManager already uses (`--bg`, `--panel`, `--text`, `--accent`, `--good`, `--bad`,
  `--nav-bg`, `--nav-text`, `--radius`, …). Applied instantly, no stylesheet needed.
- **`css: true`** — the folder also has a **`style.css`**, scoped to `[data-mod="<id>"]`, for anything tokens can't do.
- **`layout: true`** — the folder also has a **`layout.html`**, an HTML frame with `data-slot="nav"`, `data-slot="topbar"`
  and `data-slot="main"` placeholders. TikManager moves its live navigation, header and main area into those slots, so a
  mod can wrap the whole interface in a bespoke frame. The frame is sanitised on import (allowlisted tags/attributes, no
  scripts, no inline styles).
- **`assets`** — optional list of image filenames in the folder to bundle (referenced from `style.css` as
  `/mods/<id>/<file>`).

No build step. Open any mod here as a starting point.
