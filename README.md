# Toys & Art Vol.3 — Gacha

A browser-based gacha system for the MCTC Toys & Art Vol.3 event. Single HTML file, no build step, no backend. State persists in `localStorage`.

## Features

- 4-tier rarity (common 55% / uncommon 30% / rare 10% / legendary 5%)
- 51 unique handcrafted dioramas in the rare and legendary pools
- 3D card-flip reveal with stagger
- Magnified hover preview on every item card
- Rarity-tinted pull animation with orbiting sparks
- Confetti + screen shake + mascot fanfare on legendary pulls
- Chord-progression summon sounds that build with rarity
- Pull history with timestamps and Loot List with drop-rate explainer
- Catalog versioning so changes to items reset stale local state

## Run locally

Open `index.html` in any modern browser. No server needed.

```sh
# Optional: serve over a local HTTP server (recommended for the WebM mascot)
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Push the repo to GitHub (see commands below).
2. On github.com, open the repo → **Settings** → **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Pick branch `main` and folder `/ (root)`. Save.
5. Wait ~1 minute. Your site will be at `https://<your-username>.github.io/<repo-name>/`.

## Customizing items

Edit the `ITEMS` object at the top of the `<script>` block in `index.html`:

```js
rare: [
  { id: 'r1', name: 'Diorama #1', creator: 'Mei', stock: 2, image: 'images/dioramas/1.png' },
  ...
]
```

- `image:` path is optional — items without one fall back to the `icon:` emoji.
- `stock:` is per-item supply. When stock hits 0 the item drops out of the pool.
- After any catalog change, click **RESET** in the app (or bump `CATALOG_VERSION` in the script) to reload inventory from the new definitions.

## Asset layout

| Path | What it is |
|---|---|
| `index.html` | The whole gacha app |
| `gacha.html` | Same content (kept as a friendly alias) |
| `logo.png` | Horizontal pink main logo |
| `card-back.png` | Vertical purple logo used as the card back |
| `images/dioramas/*.png` | 51 transparent-background diorama photos |
| `videos/mascot.webm` | Chroma-keyed chibi mascot (VP9 alpha) |
| `videos/mascot-fallback.png` | Static fallback for the mascot |
| `T&A Vol.3 Logo *.png` | Spare logo variants (Blue / Purple / Horizontal / Secondary White) |

## Browser support

- Chrome / Edge / Firefox / Safari 15.6+ (VP9 alpha video required for the mascot).
- If the mascot file is missing or the codec is unsupported, the mascot silently hides — everything else still works.

---

**Status:** Prototype. Built for a single event.
