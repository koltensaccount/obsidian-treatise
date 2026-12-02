# Treatise

A clean, pure-CSS Obsidian theme inspired by classic reference encyclopedias and modern academic textbooks — serif display headings paired with crisp sans-serif body prose, warm ivory Light mode, elevated charcoal Dark mode, booktabs tables, and structured mathematical environments.

![Treatise — Light Mode](assets/preview-light.png)

![Treatise — Dark Mode](assets/preview-dark.png)

## Features

- **Encyclopedia Readability + Textbook Structure:** Serif display headings (`Iowan Old Style` / `Charter` / `Palatino` / `Georgia`) paired with clean humanist sans-serif body text, classic section hairlines, descender-clearing link underlines, and calibrated MathJax sizing.
- **Balanced Light & Dark Themes:** Warm ivory paper in Light mode and an elevated charcoal reading canvas over a recessed sidebar in Dark mode, plus crisp `@media print` paper overrides.
- **Structured Mathematical Callouts (Pure CSS, Zero Plugins Required):**
  - **Definitions & Formulas:** `definition`, `formula` (botanical teal slab)
  - **Theorems & Results:** `theorem`, `proposition`, `lemma`, `corollary`, `axiom`, `conjecture` (whisper-tinted cobalt plate)
  - **Collapsible Disclosures with Flush-Right QED (`□`):** `proof`, `answer`, `solution`
  - **Inline Remarks:** `remark`
- **Booktabs Tables:** Centered tables with clean top, header, and bottom rules and tabular numerals.
- **Mobile & iPadOS Friendly:** Touch-sized collapsible headers, responsive heading scale, narrow-pane table scrolling, and zero sticky touch hover traps.

## Installation

### From Obsidian Community Themes
1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Treatise** and click **Install and use**.

### Manual Installation
1. Download `theme.css` and `manifest.json` from this repository.
2. Place them in `<your-vault>/.obsidian/themes/Treatise/`.
3. Select **Treatise** under **Settings → Appearance → Themes**.

## Building from Source

Requires Python 3 (zero external dependencies):

```bash
python3 scripts/build.py
python3 scripts/build.py --check
```

## License

MIT © 2026 koltensaccount
