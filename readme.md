# Tritanopia — Kiro Crew Theme

A Kiro Crew color theme built for **tritanopia** (blue-cone deficiency).

Tritanopia makes blue and yellow the primary confusion pair, and causes blue
and green to appear similar. This theme eliminates those pairs as semantic
discriminators and builds everything from four verified-safe hues.

## Verified tritanopia-safe palette

| Role    | Dark         | Light        | Notes                                     |
|---------|-------------|-------------|-------------------------------------------|
| Teal    | `#2ec4b6`   | `#1a9e96`   | Accent, links, interactive, info          |
| Lime    | `#a8d82d`   | `#7aab1c`   | Success / ok                              |
| Orange  | `#ff9f1c`   | `#c46000`   | Warnings, cautions                        |
| Red     | `#ef233c`   | `#c41a2a`   | Danger, errors, destructive actions       |

## Design decisions

- **Red vs teal** is the maximally safe pair — they differ on both the R and G
  channels, which tritanopes retain — so this pair carries the highest-stakes
  signal (danger vs. interactive).
- **Blue, cyan, yellow, magenta, and purple** are avoided as semantic
  discriminators. Pure blue is indistinguishable from green; yellow collapses
  near the red-orange range; cyan is in the blue-green confusion zone; purple
  and magenta read as red.
- **Backgrounds** use neutral-warm grays with no blue tint — a blue-tinted dark
  or light surface adds noise without benefit.
- **`--aim`** (AI crew indicator) maps to teal, the same family as `--accent`.
  The default purple crew indicator appears as red to a tritanope and would
  conflict with `--danger`; teal is unambiguous.
- Light-mode accent colors are darkened to meet WCAG AA contrast (4.5:1).
- The same four hues drive diff and JSON syntax highlighting.

## Related

Companion Obsidian theme: <https://github.com/symplrdudley/obsidian-theme-tritanopia>

## Installing

In Kiro Crew: **Settings → Display → Install theme** → paste the path to this
directory (or the GitHub repo URL once published).
