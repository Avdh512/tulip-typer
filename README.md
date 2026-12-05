# 🌷 Tulip Typer

**A typing game that grows a garden.** Type the sentence, watch vines and flowers
bloom around your words — then hit `space` to clear the screen and climb to the
next level. There is no final level.

![Tulip Typer](assets/hero.png)

![license](https://img.shields.io/badge/license-MIT-2ea44f)
![dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![vanilla JS](https://img.shields.io/badge/vanilla-JS-f7df1e)
![single file](https://img.shields.io/badge/single--file-HTML-blue)
![live](https://img.shields.io/badge/live-play%20now-ff5c8a)
![surge](https://img.shields.io/badge/surge-mirror-8a5cf6)

**▶ Play it live: [avdh512.github.io/tulip-typer](https://avdh512.github.io/tulip-typer/)** · **Mirror: [tulip-typer.surge.sh](https://tulip-typer.surge.sh)**

> **Inspired by [Type Garden](https://type-garden.vercel.app/) by Akshat Agarwal** —
> a beautiful interactive garden you type into life. Go play the original and show it some love. 🌱
>
> Tulip Typer is an independent reimagining: a typing *game* with levels, its own
> art (tulips, daisies, bells, bugs), palettes, flow controls and stats.

## 🎬 Watch it grow

![Tulip Typer gameplay](assets/demo.gif)

---

## ✨ Features

- **Infinite levels** — every sentence is longer than the last; the garden never ends
- **Living garden** — stems grow out of the letters you type, leaves unfold, and
  flowers bloom with a springy overshoot
- **Flower variety** — tulips (with buds), daisies, and hanging bells; each run
  picks **two species** so the garden stays clean
- **Subtle greens** — leaves use three shades derived from the active palette
- **Bug visitors** — ladybug, bee, snail, dragonfly, firefly, and a caterpillar
  that spins a cocoon and hatches into a butterfly 🦋
- **Flow controls** — the whole garden can breathe, stay still, gust, or dance
- **12 palettes** — switch themes from the vertical rail; the 4th (Sunlit) is the default
- **Typing stats** — live WPM, accuracy and typos; consistency and personal best
  (saved locally) on the results screen
- **Export** — download your garden as PNG (stamped with your stats) or SVG
- **Zero dependencies** — one HTML file, no build step, no framework

## 🎮 How to play

1. Open `index.html` in any modern browser
2. Type the sentence shown at the top of the screen
3. Watch the garden grow as you type
4. Finish the sentence → hit `space` to start the next level with a fresh screen
5. Keep going as long as you like

### Controls

| Key | Action |
| --- | --- |
| any letter | type · grows the garden |
| `space` | type a space — or start the next level when the sentence is done |
| `tab` | restart the current level |
| `esc` | skip to a new sentence |
| click | send a bug to visit the garden |

## 🧠 How it works

Each letter owns a small procedural garden, generated from a seeded RNG:

- **Stems** are parametric vines with a gentle sine bend and a curled tip
- **Weave layers** decide which stems pass in front of or behind the type
- **Leaves** are two quadratic curves with a vein, placed along the stem
- **Flowers** are canvas shapes (tulip petals, daisy petals, bell cups) animated
  with spring easing
- A subtle **"boil"** (frame-stepped jitter) gives everything a hand-drawn feel,
  and letters lean toward your cursor

## 🛠 Tech

- **Canvas 2D** + **vanilla JavaScript** — no libraries, no bundler
- **Fraunces** (Google Fonts) for the display type, **DM Mono** for the UI
- `localStorage` for the personal best
- PNG via `canvas.toBlob`, SVG via a small path serializer

## 🚀 Run locally

```bash
# clone
git clone https://github.com/Avdh512/tulip-typer.git
cd tulip-typer

# just open it
start index.html        # Windows
# or serve it
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## 🌍 Deploy

Live at **[avdh512.github.io/tulip-typer](https://avdh512.github.io/tulip-typer/)** — served from `main` with GitHub Pages.
Surge mirror: **[tulip-typer.surge.sh](https://tulip-typer.surge.sh)**.

Any other static host works too, since it is a single file:

```bash
# Surge
npx surge . tulip-typer.surge.sh

# GitHub Pages
# Settings → Pages → Deploy from branch → main / (root)
```

## 🎨 Palette

| Palette | Mood |
| --- | --- |
| Sunlit *(default)* | warm cream, tangerine blooms |
| Blossom | dark plum, pink tulips |
| Midnight gold | deep navy, golden flowers |
| Mint garden | pale green, pink daisies |
| Lilac field | lavender, violet blooms |
| …and 7 more | try them all |

## 📄 License

[MIT](LICENSE) © 2026 Avdh512

## 🔒 Security

No secrets, tokens or credentials are stored in this repository — the game is a
static HTML file with zero dependencies. If you spot a vulnerability, please see
[SECURITY.md](SECURITY.md).

## 🙏 Credits

- Inspired by [Type Garden](https://type-garden.vercel.app/) by **Akshat Agarwal** —
  an interactive garden you type into life
- Display typeface: [Fraunces](https://fonts.google.com/specimen/Fraunces)
- Built with ❤️ and a lot of `requestAnimationFrame`
