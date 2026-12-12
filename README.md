# Nothing OS // Glyph

A Nothing OS theme for LastWave Desktop (`apiVersion: 1`, `minAppVersion: 3.0.0`). It bundles a circular dot-matrix font, an inline SVG schematic wallpaper, a floating sidebar rail, a custom playback bar, and a dedicated audio visualiser view at `/app/glyph-os`.

## Screenshots

### Home

![Nothing OS // Glyph home screen](previews/home.png)

### Now Playing

![Now Playing with synced lyrics over the cover artwork](previews/now-playing.png)

### Statistics

![Statistics page with dot-matrix readouts and segmented activity bars](previews/stats.png)

### Glyph OS Deck

![Glyph OS deck with a live spectrum, clock, active stream and queue](previews/deck.png)

## What it changes

- Typography: embeds the circular `Doto` (`ROND=100`) dot-matrix font as an offline `@font-face` for page headings, statistics readouts, and the deck clock. Body copy uses geometric sans, and technical labels use monospace.
- Wallpaper: draws concentric wireless-coil arcs, radial halftone dot rings, coordinate crosshairs, and a micro-dot grid inside `[data-lw="app-shell"]`. Both dark and light wallpapers are inline SVG data URIs and work offline.
- Music cards: enforces 1:1 square artwork with a 6px corner radius across shelves, search results, and library grids. Titles wrap up to two lines with ellipsis, and artist or source labels sit on one line below.
- Player bar: replaces the bottom bar via `LastWave.ui.registerPlayerBar` with a floating console holding a circular SVG track-progress ring around the artwork, a 48-segment LED scrubber, a 14x6 dot-matrix FFT canvas driven by `LastWave.player.onSpectrum`, segmented volume controls, and panel switches.
- Glyph OS deck: adds `/app/glyph-os` via `registerCustomApp` and `registerSidebarItem` with three spectrum modes (Glyph Ring, Dot Matrix, and Oscilloscope), a 30/60 FPS toggle, a live clock, active track controls, and a clickable queue list.
- Mini player window: mounts a compact Glyph Mini card in the separate mini player window and hides the native card. It holds the artwork, title, artist, a segmented LED seek bar, transport buttons, a like button and window controls. The window controls click the app's own hidden glyph buttons, so minimise, expand and close keep working.
- Built-in views: keeps Now Playing native so synced karaoke lyrics keep working, and restyles Statistics with dot-matrix KPI numbers, segmented LED bars, and circular calendar heatmap dots.

## Appearance and variants

The theme ships three variants (`carbon`, `light`, and `ash`):

| Variant | Background | Surface | Accent |
| --- | --- | --- | --- |
| Carbon (Dark, default) | `#050505` | `#151515` | `#E52B35` |
| Paper (Light) | `#F2F2F0` | `#FFFFFF` | `#E52B35` |
| Ash (Monochrome) | `#050505` | `#252525` | `#F4F4F4` |

Light mode uses `#F2F2F0` backgrounds, `#FFFFFF` cards and panels, `#E5E5E3` secondary surfaces, `#111111` primary text, `#777777` secondary text, and a dark-ink schematic wallpaper.

You can switch between dark and light appearance in three places without interrupting playback:

1. In LastWave **Settings**, using the `NOTHING OS // APPEARANCE` toggle mounted at the top of the page.
2. In the player bar, using the `LIGHT` / `DARK` button on the right cluster.
3. Inside **Glyph OS** (`/app/glyph-os`), using the `MODE` pill in the header.

Your choice is saved through `LastWave.storage` and restored on restart. Selecting the `Paper (Light)` variant in the Plugin Store also activates light mode.

## Install

1. Open LastWave Desktop.
2. Open **Settings**, then **Plugins**, and choose **Install Local Plugin**.
3. Select the `themes/nothing-glyph-os` folder.
4. Click **Install & Activate**.

LastWave copies the folder when installing, so reinstall the folder after editing any file to see changes.

## Files

- `manifest.json`: plugin metadata, variant definitions, and preview paths.
- `theme.css`: embedded `NothingDot` font, dark and light SVG wallpapers, centralised colour tokens, layout rules, and Performance Mode / `prefers-reduced-motion` guards.
- `theme.js`: thin-line icon pack, custom player bar, `/app/glyph-os` deck, spectrum visualisers, persistent appearance switcher, and cleanup handler.
