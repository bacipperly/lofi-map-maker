# Lofi Map Maker

Paint tiny pixel-glyph fantasy maps in the browser: mountains, forests, villages, roads and rivers, in the style of old-school game maps.

**Play it:** https://bacipperly.github.io/lofi-map-maker/

- **Brushes:** about 30 terrain and settlement brushes (including jungle, savanna, badlands, ice, salt flats, and a Lake brush that carves water into land), plus ground patterns, roads, rivers, trails, rails, walls, borders, tunnels and sea routes that join up as you draw, and 40 markers. There are also pixel-font text labels.
- **Your own glyphs:** redraw any brush or marker in the built-in pixel editor, with variants, and reset to the original at any time.
- **Themes:** The Mighty Haunt, Blasted Isle, Close Castles, Pocket Town, Atlas, Paper, Blueprint and Phosphor CRT. You can edit every colour.
- **Climate-driven island generator:**
  - Elevation, then temperature from latitude and altitude, then wind-carried moisture with rain shadows, then Whittaker-style biomes with dithered borders.
  - Rivers come from a water budget. Each cell's runoff is rain minus evaporation (from the Budyko curve), plus glacier melt, summed down the drainage map. A channel forms where enough water collects and widens downstream as tributaries join. Sources are springs at slope breaks, meltwater from snow and ice, and lake outlets.
  - Hollows in the terrain fill into lakes that always spill to the sea, or into salt flats in arid basins with no outlet. Equatorial maps get convective rain and rainforest moisture recycling. Roads take terrain-aware routes between villages and tunnel through peaks. Sea lanes run from the harbour out to sea and to nearby islands.
  - Mines, a dragon's roost, an inn on the longest road, skulls and treasure are placed as points of interest.
  - Seeded and tunable. A climate view shows the elevation, temperature, moisture and biome data behind the map.
- **Saving:** maps autosave in the browser. Save/Open map files, or export a PNG at 1–8×.

Everything is a single `index.html`, with no build step and no dependencies.
