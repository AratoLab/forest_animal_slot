# Forest Animal Party Slots 🦁🎰

A cheerful **4×4 forest-animal themed slot machine** that runs entirely in the browser — no build step, no server required.

Pull the classic lever (or hit Spin / Space), watch the woodland creatures spin, and collect wins across **10 active paylines**. Unicorn is **WILD** and substitutes for any animal.

**Live demo:** open [`index.html`](./index.html) or enable GitHub Pages.

---

## Features

- **4×4 grid** with adjustable rows (3–4)
- **10 paylines** (rows, columns & diagonals)
- **WILD Unicorn** — substitutes any symbol
- Cute custom SVG animals: Unicorn, Panda, Penguin, Dog, Cat, Rabbit, Pig, Chicken
- Balance / Bet / Last Win dashboard
- Bet sizes: 10 · 20 · 50 · 100 · MAX
- Classic lever animation + big Spin button
- Confetti celebration on wins
- Bilingual UI (**English / 中文**) with one-click toggle
- Background music & SFX toggles
- Paytable + visual payline guide
- Last-5-spins history
- Free refill when balance hits zero
- Fully responsive (mobile-first) + keyboard support (Spacebar)
- Beautiful nature backdrop (sky, mountains, lake, trees) with drifting leaves

---

## Tech Stack

| Layer        | Choice                                      |
|--------------|---------------------------------------------|
| Markup       | Single-file HTML5                           |
| Styling      | Tailwind CSS (CDN) + custom CSS             |
| Logic        | Vanilla JavaScript (no frameworks)          |
| Assets       | Inline SVG animals + emoji accents          |
| Fonts        | Fredoka + Noto Sans TC (Google Fonts)       |
| Audio        | Web Audio / HTMLAudio (toggleable)          |

Zero dependencies beyond the CDNs already included in `index.html`.

---

## Getting Started

```bash
# Clone
git clone https://github.com/AratoLab/forest_animal_slot.git
cd forest_animal_slot

# Open in any modern browser
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
