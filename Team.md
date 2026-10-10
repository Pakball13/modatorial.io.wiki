# 🤝 Contributing to Modatorial.io

First off — thank you. Every bug report, feature request, mod, and pull request makes the client better for everyone.

This page explains how to contribute, what we expect, and how to get your changes merged.

---

## 📜 Before you start

Please read:

1. [Rules & Fair Play Policy](Rules-and-Fair-Play-Policy) — the hard line on cheating
2. [How It Began](How-It-Began) — the project's philosophy
3. [Roadmap](Roadmap) — what we're working on right now

**Cheating contributions are permanently banned.** No exceptions. If your PR enables automation, ESP, packet forgery, or anything that breaks fair play, it will be closed and you will be blocked from the repo.

---

## 🗺️ Ways to Contribute

You don't have to write code to help.

### 🐛 Report a bug
Open an Issue with the `bug` label. Include:

- Client version (bottom-left of the chrome bar)
- Browser + OS
- Steps to reproduce
- Console output (any `[ModLoader]` lines)
- Screenshot if visual

Well-documented bugs get fixed fast.

### 💡 Suggest a feature
Open an Issue with the `enhancement` label. Describe:

- What the feature does
- Why it improves the client
- Any reference screenshots, mockups, or prior art

Features with the most 👍 reactions get prioritized.

### 📖 Improve the wiki
Typos, missing info, unclear explanations — the wiki lives in the repo's **Wiki** tab. You can suggest edits by opening a Discussion.

### 🎨 Design
SVG icons, UI mockups, animation ideas, theme palettes. Post them in Discussions with the `design` tag.

### 🎧 Audio
Menu sounds, click feedback, ambient loops. Post in Discussions with the `audio` tag.

### 🧪 Test
Try Modatorial.io on different browsers and OSes. Report anything that breaks.

---

## 🛠️ Writing a Mod

The easiest way to contribute code is to write a mod. See the [Mod Development Guide](../blob/main/MODDING.md) in the repo root.

**Short version:**

1. Create a folder in `mods/<your-mod-id>/`
2. Add three files:
   - `mod.json` — metadata
   - `main.js` — mod logic
   - `icon.png` — optional cover
3. Register the folder name in `mods/manifest.json`
4. Test → open a PR

The `window.TerritorialMods` API gives you:

- `api.on(event, fn)` — pub/sub events
- `api.addHook(name, fn)` — engine-level hooks (`netSend`, `netRecv`, `preUpdate`, `postUpdate`, `preRender`, `postRender`, `keyDown`, `keyUp`, `mouseDown`, `mouseUp`, `mouseMove`)
- `api.showToast(msg)` — on-screen toast
- `api.addButton(text, onClick)` — floating button
- `api.readModFile(mod, 'assets/foo.png', 'image')` — read files from your own folder
- `api.setMenuBackground((ctx, w, h) => {})` — draw behind the menu UI

---

## 💻 Contributing to the Client

Modatorial.io's client code lives in:

- `modLoader.js` — the mod loader, client chrome, layout engine, patchers
- `css/client.css` — client styling and animations
- `css/splash.css` — splash screen
- `index.html` — splash
- `game.html` — the game wrapper with `__TT__` internals expose line

### Code style

- **Plain JavaScript**, no build step, no bundler
- **2-space indentation**
- **Single quotes** for strings (except in HTML/CSS)
- **Semicolons** always
- Prefer **`const`/`let`** over `var`
- Prefer **early returns** over deep nesting
- **Comment why, not what** — the code says what it does; comments explain intent
- Keep functions small — under ~50 lines where possible

### Naming

- `camelCase` for variables and functions
- `SCREAMING_SNAKE_CASE` for module constants
- `PascalCase` for classes (rare in this codebase)
- Prefix private helpers with `_` if there's a real risk of collision

### Logging

Every module logs through the loader's logger so users can grep:

```js
[ModLoader] your message here