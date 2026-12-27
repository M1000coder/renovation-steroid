# 🛠️ Renovation Steroid

**Paint, tiles, flooring and budgets measured before you buy.**

Built for home renovators and DIY planners: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Rooms & jobs** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Renovation Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Paint needed: Wall area (m²) = 42, Coats = 2, Coverage (m²/litre) = 10, Waste (%) = 10 → **9.24 litres**
- Tiles needed: Area (m²) = 12, Tile width (m) = 0.3, Tile height (m) = 0.6, Waste (%) = 12 → **74.67 tiles**
- Flooring cost: Area (m²) = 28, Price per m² (€) = 34, Waste (%) = 8 → **1,028.16 €**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/renovation-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Rooms & jobs board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Paint needed** (litres)
- **Tiles needed** (tiles)
- **Flooring cost** (€)
- **Wallpaper rolls** (rolls)
- **Concrete volume** (m³)
- **Plaster bags** (bags)
- **Skirting board length** (m)
- **Labour cost** (€)
- **Project budget with contingency** (€)
- **Insulation heat saving** (kWh/year)
- **Energy upgrade payback** (years)
- **Cost per m² renovated** (€/m²)

## Honest limits

- Material estimates from the dimensions and coverage you enter; waste, uneven walls and product differences change real quantities. Structural, electrical, gas and roofing work needs qualified professionals and local permits.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
