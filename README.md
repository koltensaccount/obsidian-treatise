# Treatise

Treatise is a pure-CSS Obsidian theme built around reference encyclopedias and academic textbooks. It pairs serif display headings with sans-serif body text, Light and Dark palettes, booktabs tables, and styled mathematical callouts.

![Treatise in Light mode](assets/preview-light.png)

![Treatise in Dark mode](assets/preview-dark.png)

## What Treatise includes

- **Encyclopedia and textbook typography.** Display headings use `Iowan Old Style`, `Charter`, `Palatino`, or `Georgia`, paired with sans-serif body text, horizontal section rules, link underlines that clear descenders, and scaled MathJax sizing.
- **Light, Dark, and print styles.** Light mode uses warm ivory paper, Dark mode uses a charcoal reading pane over a darker sidebar, and `@media print` overrides switch notes to white paper for printing.
- **Pure-CSS mathematical callouts.** Standard Obsidian callouts style mathematical blocks without plugins:
  - Use `definition` and `formula` for teal-accented definitions and formulas.
  - Use `theorem`, `proposition`, `lemma`, `corollary`, `axiom`, and `conjecture` for cobalt-tinted theorem blocks.
  - Use `proof`, `answer`, and `solution` for collapsible disclosures with a flush-right `□` QED symbol.
  - Use `remark` for inline remarks.
- **Booktabs tables.** Tables center on the page with top, header, and bottom rules and tabular numerals.
- **Mobile and iPadOS layout.** Collapsible headers have touch-sized targets, headings scale for narrow viewports, tables scroll horizontally inside narrow panes, and touch interactions avoid stuck hover states.

## Installation

### From Obsidian Community themes

1. Open Settings, go to Appearance, then Themes, and select Manage.
2. Search for Treatise and click Install and use.

### Manual installation

1. Download `theme.css` and `manifest.json` from this repository.
2. Place both files in `<your-vault>/.obsidian/themes/Treatise/`.
3. Open Settings, go to Appearance, then Themes, and select Treatise.

## Building from source

Building requires Python 3 with no external dependencies:

```bash
python3 scripts/build.py
python3 scripts/build.py --check
```

## License

MIT © 2026 koltensaccount
