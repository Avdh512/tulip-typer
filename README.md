<div align="center">

<h1>🌷 Tulip Typer</h1>

<p><em>A typing game that grows a garden — forever.</em><br>
Type the sentence; vines, leaves and tulips bloom around your words.<br>
Hit <kbd>space</kbd>, the screen clears, and the next level begins. There is no last level.</p>

<a href="https://avdh512.github.io/tulip-typer/">
  <img src="https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-GitHub%20Pages-ff5c8a?style=for-the-badge&logo=github&logoColor=white" height="40" alt="Play now">
</a>
<a href="https://tulip-typer.surge.sh">
  <img src="https://img.shields.io/badge/MIRROR-Surge-8a5cf6?style=for-the-badge&logo=lightning&logoColor=white" height="40" alt="Surge mirror">
</a>
<a href="https://github.com/Avdh512/tulip-typer">
  <img src="https://img.shields.io/badge/SOURCE-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" height="40" alt="Source">
</a>

<br><br>

<img src="https://readme-typing-svg.demolab.com?font=Fraunces&weight=700&size=20&pause=900&color=FF5C8A&center=true&vCenter=true&width=560&lines=type+%C2%B7+grow+%C2%B7+bloom;infinite+levels;space+clears+the+screen;caterpillars+hatch+into+butterflies" alt="typing animation">

<br>

<img src="assets/demo.gif" width="620" alt="Gameplay demo">

<br><br>

**Live:** [avdh512.github.io/tulip-typer](https://avdh512.github.io/tulip-typer/) &nbsp;·&nbsp;
**Mirror:** [tulip-typer.surge.sh](https://tulip-typer.surge.sh) &nbsp;·&nbsp;
**Source:** [github.com/Avdh512/tulip-typer](https://github.com/Avdh512/tulip-typer)

<br>

![License](https://img.shields.io/badge/license-MIT-2ea44f?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=for-the-badge)
![Single file](https://img.shields.io/badge/single_file-HTML-orange?style=for-the-badge)
![Vanilla JS](https://img.shields.io/badge/vanilla-JS-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas-2D-2ea44f?style=for-the-badge&logo=html5&logoColor=white)
![PRs](https://img.shields.io/badge/PRs-welcome-ff69b4?style=for-the-badge)
![Stars](https://img.shields.io/github/stars/Avdh512/tulip-typer?style=for-the-badge&color=ff5c8a)
![Last commit](https://img.shields.io/github/last-commit/Avdh512/tulip-typer?style=for-the-badge)

</div>

---

## 🧭 At a glance

| | |
|:---|:---|
| **▶ Live** | [avdh512.github.io/tulip-typer](https://avdh512.github.io/tulip-typer/) |
| **⚡ Mirror** | [tulip-typer.surge.sh](https://tulip-typer.surge.sh) |
| **💻 Source** | [github.com/Avdh512/tulip-typer](https://github.com/Avdh512/tulip-typer) |
| **📦 Stack** | Canvas 2D · vanilla JavaScript · one HTML file |
| **🔒 Security** | [SECURITY.md](SECURITY.md) · no secrets, no backend, no tracking |
| **🙏 Thanks** | [Type Garden](https://type-garden.vercel.app/) by Akshat Agarwal |

## ♾ How the infinite levels work

There is **no final level** — the loop just keeps going:

```mermaid
flowchart LR
  A[⌨️ type the sentence] --> B[🌱 garden grows letter by letter]
  B --> C{sentence complete?}
  C -- not yet --> A
  C -- yes --> D[📊 results<br/>WPM · accuracy · consistency · PB]
  D -- press space --> E[🧹 screen clears · level + 1]
  E --> A
  style A fill:#ffe9f1,stroke:#ff5c8a,color:#241a12
  style B fill:#eafff0,stroke:#2f9e44,color:#241a12
  style D fill:#fff7e0,stroke:#ffb627,color:#241a12
  style E fill:#f3e8ff,stroke:#8a5cf6,color:#241a12
```

Every level builds its sentence from a word pool, and it grows longer as you climb:

> **length = min(110, 28 + 8 × (level − 1)) characters** · spaces cut the stems into words

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12+ |
|:---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| **Chars** | 28 | 36 | 44 | 52 | 60 | 68 | 76 | 84 | 92 | 100 | 108 | 110 |

- Finish a sentence → the results panel shows **WPM, accuracy, consistency, typos and level**
- Press **space** → the garden is cleared and **level + 1** begins (or hit `Tab` to restart the current one)
- Your **personal best WPM** is stored locally and updated when you beat it
- The cap is only on sentence length — the **level counter itself never ends** 🚀

## ✨ Highlights

| | | |
|:--:|:--:|:--:|
| 🌷 **Three flower species**<br><sub>tulips, daisies, bells — two per run</sub> | ♾ **Infinite levels**<br><sub>sentences grow every level</sub> | 🐛 **A whole bug squad**<br><sub>ladybug · bee · snail · dragonfly · firefly · caterpillar</sub> |
| 🦋 **Metamorphosis**<br><sub>caterpillars spin cocoons and hatch into butterflies</sub> | 💡 **Flow controls**<br><sub>breathe · still · gust · dance</sub> | 🎨 **12 palettes**<br><sub>vertical rail · Sunlit is the default</sub> |
| 📊 **Typing stats**<br><sub>WPM · accuracy · consistency · personal best</sub> | 🖼 **Export your garden**<br><sub>PNG (stats stamped) or SVG</sub> | ⚡ **Zero dependencies**<br><sub>one HTML file, no build step</sub> |

---

> ### 🌱 Standing on the shoulders of a garden
>
> **Inspired by [Type Garden](https://type-garden.vercel.app/) by Akshat Agarwal** — a beautiful
> interactive garden you type into life. Go play the original and show it some love.
>
> Tulip Typer is an independent reimagining: a typing **game** with levels, its own art
> (tulips, daisies, bells, bugs), palettes, flow controls and stats.

---

## 🎮 Controls

| Key | Action |
|:---:|---|
| <kbd>*</kbd> | type the sentence — every letter grows the garden |
| <kbd>space</kbd> | space inside the sentence · **next level** when it's done (screen clears) |
| <kbd>Tab</kbd> | restart the level |
| <kbd>Esc</kbd> | skip to a new sentence |
| <kbd>Click</kbd> | send a bug to visit your flowers |

## 🎨 Every palette

Twelve hand-tuned themes — switch them from the rail on the left of the game.

| # | Palette | Vibe | Swatches |
|:--:|:---|:---|:---|
| ✦ | **Sunlit** *(default)* | cream paper, tangerine blooms | ![](https://img.shields.io/badge/-FFF8E7?style=flat-square) ![](https://img.shields.io/badge/-FF8C42?style=flat-square) ![](https://img.shields.io/badge/-2F9E44?style=flat-square) ![](https://img.shields.io/badge/-8C2F0D?style=flat-square) |
| 1 | **Blossom** | plum night, pink tulips | ![](https://img.shields.io/badge/-160A12?style=flat-square) ![](https://img.shields.io/badge/-FF7EB6?style=flat-square) ![](https://img.shields.io/badge/-3FA34D?style=flat-square) ![](https://img.shields.io/badge/-FFE066?style=flat-square) |
| 2 | **Cream paper** | light linen, rose ink | ![](https://img.shields.io/badge/-FBF3E4?style=flat-square) ![](https://img.shields.io/badge/-E15A8C?style=flat-square) ![](https://img.shields.io/badge/-4C7A3F?style=flat-square) ![](https://img.shields.io/badge/-B23A5E?style=flat-square) |
| 3 | **Violet dusk** | deep purple, lilac petals | ![](https://img.shields.io/badge/-17102B?style=flat-square) ![](https://img.shields.io/badge/-B388FF?style=flat-square) ![](https://img.shields.io/badge/-3DDC97?style=flat-square) ![](https://img.shields.io/badge/-FFE066?style=flat-square) |
| 4 | **Mint garden** | pale mint, bubblegum daisies | ![](https://img.shields.io/badge/-E8F5E9?style=flat-square) ![](https://img.shields.io/badge/-FF6F91?style=flat-square) ![](https://img.shields.io/badge/-2E7D32?style=flat-square) ![](https://img.shields.io/badge/-C2185B?style=flat-square) |
| 5 | **Midnight gold** | navy night, golden blooms | ![](https://img.shields.io/badge/-0B1322?style=flat-square) ![](https://img.shields.io/badge/-FFD23F?style=flat-square) ![](https://img.shields.io/badge/-4C9F70?style=flat-square) ![](https://img.shields.io/badge/-FF6B6B?style=flat-square) |
| 6 | **Coral tide** | deep teal, coral flowers | ![](https://img.shields.io/badge/-062E33?style=flat-square) ![](https://img.shields.io/badge/-FF7A85?style=flat-square) ![](https://img.shields.io/badge/-20A39E?style=flat-square) ![](https://img.shields.io/badge/-FFE082?style=flat-square) |
| 7 | **Blush noir** | near-black, ivory blooms | ![](https://img.shields.io/badge/-0E0E10?style=flat-square) ![](https://img.shields.io/badge/-F8F0E3?style=flat-square) ![](https://img.shields.io/badge/-3E7C4F?style=flat-square) ![](https://img.shields.io/badge/-E15A8C?style=flat-square) |
| 8 | **Marigold** | burnt umber, marigold yellow | ![](https://img.shields.io/badge/-2B1A08?style=flat-square) ![](https://img.shields.io/badge/-FFB627?style=flat-square) ![](https://img.shields.io/badge/-6A994E?style=flat-square) ![](https://img.shields.io/badge/-BC4B00?style=flat-square) |
| 9 | **Lilac field** | lavender field, violet bells | ![](https://img.shields.io/badge/-F3EFFA?style=flat-square) ![](https://img.shields.io/badge/-9D4EDD?style=flat-square) ![](https://img.shields.io/badge/-52B788?style=flat-square) ![](https://img.shields.io/badge/-FFD166?style=flat-square) |
| 10 | **Sea foam** | midnight sea, white tulips | ![](https://img.shields.io/badge/-041F2E?style=flat-square) ![](https://img.shields.io/badge/-FFFFFF?style=flat-square) ![](https://img.shields.io/badge/-38B6A5?style=flat-square) ![](https://img.shields.io/badge/-FFC53D?style=flat-square) |
| 11 | **Rosy dawn** | pink dawn, crimson blooms | ![](https://img.shields.io/badge/-FCE4EC?style=flat-square) ![](https://img.shields.io/badge/-D81E5B?style=flat-square) ![](https://img.shields.io/badge/-388E3C?style=flat-square) ![](https://img.shields.io/badge/-FFC53D?style=flat-square) |

## 🧠 Under the hood

- **Stems** — parametric vines with a sine bend and a curled tip
- **Weave** — stems pass in front of and behind the type in alternating layers
- **Leaves** — two quadratic curves + vein, in three subtle greens per palette
- **Flowers** — canvas shapes with spring easing; buds open into full blooms
- **Tulips** — a darker pair of side petals wraps a bright, outlined centre petal
- **Life** — a frame-stepped "boil" gives a hand-drawn feel, letters lean toward your
  cursor, and bugs wander between flowers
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

## 🤝 Contributing

PRs are welcome — fork it, plant a new flower, add a palette, or tweak a flow.
Open an issue first for big changes so we can grow in the same direction. 🌱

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
