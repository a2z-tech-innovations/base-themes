# Base-Themes

A collection of shadcn/ui themes built with [tweakCN](https://tweakcn.com), primarily sourced from Sanzo Wada's [Dictionary of Color Combinations](https://sanzo-wada.dmbk.io/).

## Usage

1. Visit [tweakCN](https://tweakcn.com)
2. Import the JSON file for your desired theme
3. Export to your project's `globals.css` or copy the CSS variables directly

## Themes

| Theme | Source | Description |
|-------|--------|-------------|
| `wada-281` | Combination #281 | Pale lemon yellow, benzol green, cobalt green, Antwerp blue—tropical/aquatic vibe |

## Structure

```
base-themes/
├── wada-281/
│   ├── global.css
│   └── preview.png
├── [theme-name]/
│   ├── global.css
│   └── preview.png
└── README.md
```

## Color Mapping Reference

When working with 4-color palettes from the Dictionary of Color Combinations:

| Role | Light Mode | Dark Mode |
|------|------------|-----------|
| Background | Lightest color | Derived dark from darkest |
| Foreground | Derived dark (needs ~15% lightness) | Lightest color |
| Primary | Darkest/most saturated | Brightest/most visible |
| Secondary | Mid-tone complement | Mid-tone complement |
| Accent | Remaining color | Can swap to light for pop |

**Always derive:** You'll typically need to create 1-2 additional colors (very dark for light mode foreground, very light for dark mode muted areas).

## Resources

- [tweakCN](https://tweakcn.com) - Visual shadcn theme editor
- [Sanzo Wada Color Dictionary](https://sanzo-wada.dmbk.io/) - Interactive color combinations
- [shadcn/ui Theming Docs](https://ui.shadcn.com/docs/theming)

## License

MIT
