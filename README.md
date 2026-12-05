<div align="center">

<img src="assets/hero.png" width="640" alt="Tulip Typer — a garden of flowers grown from a sentence">

<h1>🌷 Tulip Typer</h1>

<p><em>A typing game that grows a garden.</em><br>
Type the sentence — vines, leaves and flowers bloom around your words.<br>
Hit <kbd>space</kbd>, the screen clears, and the next level begins. Forever.</p>

<a href="https://avdh512.github.io/tulip-typer/">
  <img src="https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-GitHub%20Pages-ff5c8a?style=for-the-badge&logo=github&logoColor=white" height="38" alt="Play now">
</a>
<a href="https://tulip-typer.surge.sh">
  <img src="https://img.shields.io/badge/MIRROR-Surge-8a5cf6?style=for-the-badge&logo=lightning&logoColor=white" height="38" alt="Surge mirror">
</a>

<br><br>

<img src="https://readme-typing-svg.demolab.com?font=Fraunces&weight=700&size=20&pause=900&color=FF5C8A&center=true&vCenter=true&width=560&lines=type+%C2%B7+grow+%C2%B7+bloom;infinite+levels;space+clears+the+screen;caterpillars+hatch+into+butterflies" alt="typing animation">

<br>

<img src="assets/demo.gif" width="620" alt="Gameplay demo">

<br><br>

![License](https://img.shields.io/badge/license-MIT-2ea44f?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=for-the-badge)
![Single file](https://img.shields.io/badge/single_file-HTML-orange?style=for-the-badge)
![Vanilla JS](https://img.shields.io/badge/vanilla-JS-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)
![Stars](https://img.shields.io/github/stars/Avdh512/tulip-typer?style=for-the-badge&color=ff5c8a)
![Last commit](https://img.shields.io/github/last-commit/Avdh512/tulip-typer?style=for-the-badge)

</div>

---

> **Inspired by [Type Garden](https://type-garden.vercel.app/) by Akshat Agarwal** — a beautiful
> interactive garden you type into life. Go play the original and show it some love. 🌱
>
> Tulip Typer is an independent reimagining: a typing **game** with levels, its own art
> (tulips, daisies, bells, bugs), palettes, flow controls and stats.

---

## ✨ Highlights

| | | |
|:--:|:--:|:--:|
| 🌷 **Three flower species**<br><sub>tulips, daisies, bells — two per run</sub> | ∞ **Infinite levels**<br><sub>sentences grow every level</sub> | 🐛 **A whole bug squad**<br><sub>ladybug · bee · snail · dragonfly · firefly · caterpillar</sub> |
| 🦋 **Metamorphosis**<br><sub>caterpillars spin cocoons and hatch into butterflies</sub> | 💡 **Flow controls**<br><sub>breathe · still · gust · dance</sub> | 🎨 **12 palettes**<br><sub>vertical rail · Sunlit is the default</sub> |
| 📊 **Monkeytype-style stats**<br><sub>WPM · accuracy · consistency · personal best</sub> | 🖼 **Export your garden**<br><sub>PNG (stats stamped) or SVG</sub> | ⚡ **Zero dependencies**<br><sub>one HTML file, no build step</sub> |

## 🎮 Controls

| Key | Action |
|:---:|---|
| <kbd>*</kbd> | type the sentence — every letter grows the garden |
| <kbd>space</kbd> | space inside the sentence · **next level** when it's done (screen clears) |
| <kbd>Tab</kbd> | restart the level |
| <kbd>Esc</kbd> | skip to a new sentence |
| <kbd>Click</kbd> | send a bug to visit your flowers |

## 🌈 Palettes

| Palette | Swatches |
|:---|:---|
| **Sunlit** ✦ *default* | ![](https://img.shields.io/badge/-FFF8E7?style=flat-square) ![](https://img.shields.io/badge/-FF8C42?style=flat-square) ![](https://img.shields.io/badge/-2F9E44?style=flat-square) ![](https://img.shields.io/badge/-8C2F0D?style=flat-square) |
| **Blossom** | ![](https://img.shields.io/badge/-160A12?style=flat-square) ![](https://img.shields.io/badge/-FF7EB6?style=flat-square) ![](https://img.shields.io/badge/-3FA34D?style=flat-square) ![](https://img.shields.io/badge/-FFE066?style=flat-square) |
| **Midnight gold** | ![](https://img.shields.io/badge/-0B1322?style=flat-square) ![](https://img.shields.io/badge/-FFD23F?style=flat-square) ![](https://img.shields.io/badge/-4C9F70?style=flat-square) ![](https://img.shields.io/badge/-FF6B6B?style=flat-square) |
| **Mint garden** | ![](https://img.shields.io/badge/-E8F5E9?style=flat-square) ![](https://img.shields.io/badge/-FF6F91?style=flat-square) ![](https://img.shields.io/badge/-2E7D32?style=flat-square) ![](https://img.shields.io/badge/-C2185B?style=flat-square) |
| **Lilac field** | ![](https://img.shields.io/badge/-F3EFFA?style=flat-square) ![](https://img.shields.io/badge/-9D4EDD?style=flat-square) ![](https://img.shields.io/badge/-52B788?style=flat-square) ![](https://img.shields.io/badge/-FFD166?style=flat-square) |
| **+ 7 more** | *Citrus, Orchid, Moss, Tomato, Butter, Blush, Mono…* |

## 🧠 Under the hood

- **Stems** — parametric vines with a sine bend and a curled tip
- **Weave** — stems pass in front of and behind the type in alternating layers
- **Leaves** — two quadratic curves + vein, in three subtle greens per palette
- **Flowers** — canvas shapes with spring easing; buds open into full blooms
- **Life** — the page keeps a "boil" (frame-stepped jitter) for a hand-drawn feel,
  letters lean toward your cursor, and bugs wander between flowers
- **Rendering** — pure Canvas 2D · `requestAnimationFrame` · zero libraries

## 🚀 Quick start

```bash
git clone https://github.com/Avdh512/tulip-typer.git
cd tulip-typer
start index.html        # Windows
# or serve it
python -m http.server 8000
```

> No build step, no `npm install` — the whole game is one `index.html`.

## 🌍 Deploy

Live at **[avdh512.github.io/tulip-typer](https://avdh512.github.io/tulip-typer/)** (GitHub Pages) ·
mirrored at **[tulip-typer.surge.sh](https://tulip-typer.surge.sh)** (Surge).

```bash
npx surge . tulip-typer.surge.sh
```

## 🔒 Security

No secrets, tokens or personal data live in this repository — it's a static file with
zero dependencies. Vulnerabilities can be reported privately via
[GitHub Security Advisories](https://github.com/Avdh512/tulip-typer/security/advisories/new);
see [SECURITY.md](SECURITY.md).

## 🙏 Credits

<div align="center">

**Original inspiration** — [Type Garden](https://type-garden.vercel.app/) by **Akshat Agarwal**
<br><sub>the garden you type into life · go give it a star ⭐</sub>

<br>

**Built with**

<a href="https://opencode.ai"><img src="https://img.shields.io/badge/OpenCode-AI_coding_agent-111111?style=for-the-badge&logo=terminal&logoColor=white" alt="OpenCode"></a>
<a href="https://deepseek.com"><img src="https://img.shields.io/badge/DeepSeek_V4.1_Flash_1017-high-4D6BFE?style=for-the-badge&logo=openai&logoColor=white" alt="DeepSeek V4.1 Flash 1017"></a>

<br><br>

**Type** — [Fraunces](https://fonts.google.com/specimen/Fraunces) · **UI** — DM Mono
<br><sub>MIT licensed — fork it, remix it, plant your own 🌱</sub>

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF5C8A,100:8A5CF6&height=90&section=footer" width="100%" alt="footer">

<sub>⭐ If this made you smile, star the repo — it grows faster that way.</sub>

</div>
