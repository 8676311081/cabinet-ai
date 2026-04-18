# Cabinet AI — Design System · 档案柜设计系统

Self-contained bilingual (EN / 中文) design system overview page, extracted from the Claude Design standalone HTML bundle.

## Structure

```
design-system/
├── index.html          # Entry point — full overview (all tokens, surfaces, specimens inline)
├── assets/
│   └── fonts/          # 124 woff2 font files (Instrument Serif, Crimson Pro, Inter, JetBrains Mono)
└── README.md
```

## Viewing

Open `design-system/index.html` in a browser. No build step; no external network calls (all fonts served from `assets/fonts/`).

## Notes

- The page is self-contained — inline CSS, inline SVG, fonts loaded from the local `assets/fonts/` directory via `@font-face` declarations.
- Fonts are referenced by UUID filename (preserved from the bundle) so `@font-face` `src: url(...)` paths match.
- Total size: ~6.8 MB (370 KB HTML + 6.4 MB fonts).
