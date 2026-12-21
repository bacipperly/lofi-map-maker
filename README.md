# Lofi Map Maker

Paint tiny pixel-glyph fantasy maps in the browser: mountains, forests, villages, roads and rivers, in the style of old-school game maps.

**Play it:** https://bacipperly.github.io/lofi-map-maker/

- **Brushes:** about 30 terrain and settlement brushes (including jungle, savanna, badlands and ice), plus ground patterns, roads, rivers, trails, rails, walls and borders that join up as you draw, and 30+ markers. There are also pixel-font text labels.
- **Your own glyphs:** redraw any brush or marker in the built-in pixel editor, with variants, and reset to the original at any time.
- **Themes:** The Mighty Haunt, Blasted Isle, Close Castles, Pocket Town, Atlas, Paper, Blueprint and Phosphor CRT. You can edit every colour.
- **Climate-driven island generator:**
  - Elevation, then temperature from latitude and altitude, then wind-carried moisture with rain shadows, then Whittaker-style biomes with dithered borders.
  - Rivers follow a drainage map to the sea, and roads take terrain-aware routes between villages.
  - Seeded and tunable. A climate view shows the elevation, temperature, moisture and biome data behind the map.
- **Saving:** maps autosave in the browser. Save/Open map files, or export a PNG at 1–8×.

Everything is a single `index.html`, with no build step and no dependencies.
