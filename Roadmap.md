# 🗺️ Roadmap

Current version: **1.9.2**

We follow a **patch → patch → patch → update** cadence. Patches are small, focused fixes and tweaks. Updates are larger feature drops that bump the second number.

---

## ✅ Shipped

### Update 1 — The Mod Loader
- Monkey-patched WebSocket, rAF, Canvas2D, and input
- `window.TerritorialMods` public API
- `mods/` folder with manifest + per-mod `mod.json`
- Example mod, Simple Name Bots, Panorama Background

### Update 1.5 — The Client
- Client chrome bar (brand + version + layout switcher)
- F10 mod menu with per-mod toggles (persisted in `localStorage`)
- Layout engine (sidebar / grid / circles)
- Hidden game-menu clutter (Logs, Clan Charts, Gold Transfer, etc.)
- Automatic store-icon & clan-bar hiding

### Patch 1.9 — Icons & Rebrand
- SVG icon system for all menu buttons
- Custom splash animation with logo
- Full-screen panorama on the menu

### Patch 1.9.1 — Icon Fix
- Inline-styled icon rendering (no CSS dependency)
- Buttons correctly re-recognized after icon replacement
- Layout engine respects hidden elements

### Patch 1.9.2 — Hover Animations
- Bouncy hover lifts with layout-aware variants
- Radial glow that follows the cursor
- Diagonal shine sweep across each button
- Click ripple from the exact cursor position
- Staggered fade-in on menu load

---

## 🚧 In Progress

### Patch 1.9.3 — Sidebar Collapse *(next)*
- Click a button to collapse the sidebar to icons only
- Remembered per-user in `localStorage`
- Smooth width transition

### Patch 1.9.4 — Page Transitions
- Fade + slide transitions between menu → lobby → in-game
- No more hard cuts

### Patch 1.9.5 — Settings Panel
- Auto-generated UI from each mod's `mod.json` (sliders, checkboxes, dropdowns)
- Per-mod settings stored in `localStorage`

---

## 🔮 Planned

### Patch 1.9.6 — Theme System
- Accent color picker that flows through to the client chrome
- Preset themes: Midnight (default), Cyberpunk, Forest, Mono

### Patch 1.9.7 — Mod Profiles
- Save multiple sets of enabled/disabled mods
- One-click switch between profiles

### Patch 1.9.8 — Hot Reload
- Edit a mod's `main.js` → click reload → mod re-runs
- No full page reload needed

### Update 2.0.0 — Full Client
- In-client mod browser (browse / install / update)
- Profile manager with avatars
- Statistics dashboard
- Community mod registry integration
- Full documentation site

---

## 💡 Under Consideration

- Multi-image panorama cycling (drop N images, cross-fade between them)
- Vertical pitch on the panorama (mouse Y tilts the view)
- Custom sound pack system
- Keyboard shortcut editor
- Auto-updater for the client itself

---

## 📝 How to request a feature

Open a GitHub Issue with the label `enhancement` and describe:
1. What the feature does
2. Why it would improve the client
3. Any reference screenshots or mockups

Features with the most 👍 reactions get prioritized.