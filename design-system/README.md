# Математика с Ильёй — Design System

A component library reverse-engineered from the production landing page
(`../index.html`). Every token value and every component rule here is copied
verbatim from that page, so the two stay in lockstep.

## Structure

```
design-system/
├── tokens.css                     # single source of truth for all design tokens
├── index.html                     # local preview gallery (open in a browser)
├── foundations/
│   ├── colors.html                # brand + light/dark theme palette
│   ├── typography.html            # Unbounded display + Inter body, fluid scale
│   └── spacing-radius.html        # spacing scale, radii, layout metrics
└── components/
    ├── buttons.html               # .btn — lime / outline / dark, default + CTA
    ├── badges-tags.html           # overline badge, rating tag, chips, subject pills, highlight
    ├── stat-cards.html            # .sc — dark / lime tiles, responsive grid
    ├── vibe-cards.html            # .vc — content card w/ photo / meme-grid / chips slots
    ├── format-card.html           # .fc — pricing card, default / lime / dark
    ├── section-header.html        # .sh — H2 + sub, purple accent / lime highlight
    ├── navbar.html                # fixed nav + mobile drawer
    ├── score-chart.html           # CSS-only bar chart (no JS)
    └── footer.html                # logo · links · copyright
```

## Tokens (from `tokens.css`)

| Group | Tokens |
|---|---|
| Brand | `--lime #C5EE30` · `--purple #6B3CE8` · `--dark #111111` · `--dark-card #191919` · `--star #F5A623` |
| Light theme | `--bg #F4F3EF` · `--bg-card #FFFFFF` · `--text #111111` · `--text-muted #6B6A66` · `--border #DDD9D0` |
| Dark theme | `--bg #111111` · `--bg-card #1C1C1C` · `--text #EEECE6` · `--text-muted #8A8882` · `--border #2E2E2E` |
| Type | `--ff-disp 'Unbounded'` (700/900) · `--ff-body 'Inter'` (400–700) |
| Radius | `--r 16px` · `--rl 24px` · pill `100px` |
| Layout | `--cw 1140px` (1240 ≥ 1600px) · `--nh 68px` · gutter 24 → 16 → 14px |

## Card markers

Each preview file's **first line** is a `@dsCard` comment:

```html
<!-- @dsCard group="Components" name="Buttons" subtitle="Lime / outline / dark" -->
```

`/design-sync` reads these to build the Design System pane index — no manual
registration needed.

## Preview locally

```bash
cd design-system
python3 -m http.server 8080
# open http://localhost:8080
```

## Sync to Claude Design

```bash
cd design-system
claude
› /design-sync
```

`/design-sync` diffs this folder against your Claude Design project and pushes
components one at a time. Keep changes here in sync with `../index.html`.
