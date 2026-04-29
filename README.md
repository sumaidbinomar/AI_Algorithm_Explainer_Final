<div align="center">

# 🧠 AI Algorithm Explainer

### *An Interactive, Zero-Dependency Teaching Tool for Four Classic Algorithms*

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![SVG](https://img.shields.io/badge/SVG-FFB13B?style=for-the-badge&logo=svg&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/SVG)

[![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen?style=flat-square)](#-engineering-philosophy)
[![No Build Step](https://img.shields.io/badge/Build_Step-None-blue?style=flat-square)](#-engineering-philosophy)
[![Works Offline](https://img.shields.io/badge/Offline-Ready-success?style=flat-square)](#-engineering-philosophy)
[![Dark Theme](https://img.shields.io/badge/Theme-Dark-181717?style=flat-square)](#-design-system)
[![Course](https://img.shields.io/badge/Course-BSD_404-purple?style=flat-square)](#-academic-context)

> **Open the file. See the algorithm. Understand it.**
> No frameworks. No npm. No bundler. Just HTML, CSS, JavaScript, and SVG.

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [The Four Algorithms](#-the-four-algorithms)
- [Live Demo & Quick Start](#-live-demo--quick-start)
- [Project Structure](#-project-structure)
- [Universal Features](#-universal-features-every-part-ships-with)
- [Engineering Philosophy](#-engineering-philosophy)
- [Design System](#-design-system)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [Browser Support](#-browser-support)
- [Academic Context](#-academic-context)
- [Roadmap & Acknowledgements](#-roadmap--acknowledgements)

---

## ✨ Overview

**AI Algorithm Explainer** is a four-part interactive teaching tool that visualizes some of the most beautiful algorithms in computer science. Every part is a **single, self-contained HTML file** — open it directly in any modern browser and learn.

This isn't a slideshow. It's a **playable algorithm**: step through it, scrub the timeline, jump to any past frame from the history table, watch counters tick up, hover pseudocode for tooltips, and read plain-English explanations grounded in your actual input.

> 🎓 **A peer with no prior knowledge should leave understanding the algorithm.** That's the bar.

### Why this exists

Algorithms textbooks are dense. Lecture slides are static. Code dumps don't teach intuition. This tool was built for the way most students actually learn — by **watching the thing happen** with concrete numbers, then poking it until it clicks.

---

## 🧮 The Four Algorithms

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Part 1 — Strassen's Fast Matrix Multiplication
**File:** [`strassen.html`](strassen.html) · **CLO-2**

Volker Strassen's 1969 breakthrough: multiply two 2×2 matrices in **7 multiplications instead of 8**. Recursively, this drops matrix multiplication from `O(n³)` to `O(n^log₂7) ≈ O(n^2.807)`.

**You'll see:**
- 🟦 Quadrant partitioning of A and B
- 🧪 The seven subproducts **P1–P7** computed live
- 🧮 Recombination into C₁₁, C₁₂, C₂₁, C₂₂
- 🌳 Recursion tree expansion
- 📈 Crossover plot: naive `n³` vs Strassen `n^2.807`

</td>
<td width="50%" valign="top">

### 🔢 Part 2 — Extended Euclidean & Modular Inverse
**File:** [`part2_extended_euclidean.html`](part2_extended_euclidean.html) · **CLO-3**

The arithmetic engine behind **RSA, Diffie–Hellman, and ECC**. Find integers `x, y` such that `a·x + b·y = gcd(a, b)` — Bézout's identity — and use it to compute modular inverses.

**You'll see:**
- ➗ Each division step `a = q·b + r` animated
- 📊 Live `(x, y)` Bézout coefficients
- 🔁 Back-substitution rewriting
- ✅ Identity verification with concrete numbers
- 🔐 Modular inverse mode + Lamé's Fibonacci worst case

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📐 Part 3 — Closest Pair of Points (Divide & Conquer)
**File:** [`part3_closest_pair.html`](part3_closest_pair.html) · **CLO-4**

Find the closest pair among `n` points in the plane in **O(n log n)** — beating the naive `O(n²)` quadratic check by exploiting geometry.

**You'll see:**
- ✂️ Recursive splitting at the median x
- 🎨 Color-coded left/right subsets
- 🪟 The **2δ-wide strip** overlay
- 🔬 The famous **7-point check window** sweeping y-sorted strip points
- 📍 Live "current closest pair" with distance

</td>
<td width="50%" valign="top">

### 🗺️ Part 4 — 2-Approximation for Metric TSP
**File:** [`part4_metric_tsp.html`](part4_metric_tsp.html) · **CLO-5**

Travelling Salesman is NP-hard, but if distances satisfy the triangle inequality, you can guarantee a tour **at most 2× optimal** in polynomial time using MST + DFS + shortcutting.

**You'll see:**
- 🌐 MST construction (Prim's / Kruskal's) edge by edge
- 🚶 DFS preorder walk traversal
- ✂️ Shortcutting duplicate visits into a Hamiltonian tour
- 📏 Live `MST cost`, `Tour cost`, `2·MST` upper bound, and ratio
- 🏙️ Click-to-place custom cities on the canvas

</td>
</tr>
</table>

---

## 🚀 Live Demo & Quick Start

### Option A — The "It Just Works" path

```bash
# Clone or download the repo
git clone https://github.com/<your-username>/AI_Algorithm_Explainer_Final_New.git
cd AI_Algorithm_Explainer_Final_New

# Open the landing page in your browser
# Windows
start index.html
# macOS
open index.html
# Linux
xdg-open index.html
```

That's it. **No `npm install`. No build. No server.** Double-click the file.

### Option B — Local static server (optional)

If you'd rather serve over HTTP:

```bash
# Python 3
python -m http.server 8000

# Node (no install)
npx serve .
```

Then visit `http://localhost:8000`.

### Option C — GitHub Pages

Deploy in one click:

1. Push the repo to GitHub.
2. **Settings → Pages → Source: `main` branch / root → Save.**
3. Share the URL: `https://<username>.github.io/<repo>/`.

---

## 📂 Project Structure

```
AI_Algorithm_Explainer_Final_New/
│
├── 🏠 index.html                       # Landing page — gateway to all four parts
├── ⚡ strassen.html                    # Part 1 · Strassen's Matrix Multiplication
├── 🔢 part2_extended_euclidean.html    # Part 2 · Extended Euclidean & Modular Inverse
├── 📐 part3_closest_pair.html          # Part 3 · Closest Pair of Points (D&C)
├── 🗺️ part4_metric_tsp.html            # Part 4 · 2-Approximation for Metric TSP
│
├── 📋 PRD.md                           # Full Product Requirements Document
└── 📖 README.md                        # ← You are here
```

Each `.html` file is **fully self-contained** — its own `<style>`, its own `<script>`, no shared assets, no cross-file dependencies. Move any one file to a USB stick, open it on any computer, and it works.

---

## 🎛️ Universal Features (Every Part Ships With)

Every part of the tool implements the same six feature pillars, so once you've learned one, you've learned all four.

<table>
<tr>
<td width="33%" valign="top">

#### 🎨 Layout & Theme
- Two-column layout (controls left ~420px, viz right)
- Collapses to single column under 980px
- Consistent dark theme across all parts
- Color-coded legend near visualization

</td>
<td width="33%" valign="top">

#### 🎮 Control Panel
- Custom input with validation
- ≥ 3 preset examples per part
- Speed slider **0.25× → 4×**
- Build · Step · Play · Pause · Reset
- `Step X / Y` counter
- Status: Idle / Ready / Playing / Paused / Done

</td>
<td width="33%" valign="top">

#### 🎬 Visualization
- Pure SVG, color-coded
- Smooth **150–300 ms** transitions
- Every pointer / index / variable labeled
- Live updates with no flicker

</td>
</tr>
<tr>
<td valign="top">

#### 📜 Pseudocode & Explanation
- Numbered pseudocode lines
- Currently-executing line highlighted live
- Hover tooltips on each line
- Plain-English step description with **concrete values from your input**

</td>
<td valign="top">

#### 📊 Statistics & History
- Live counters (multiplications, comparisons, MST edges, …)
- Scrollable history table (last 20–30 steps)
- **Click any history row → jump to that step**

</td>
<td valign="top">

#### 🎓 Educational Content
- Collapsible algorithm overview
- At least one fully worked example pre-loaded
- Highlighted **Key Concept** callout boxes
- Complexity & history context

</td>
</tr>
</table>

---

## 🔧 Engineering Philosophy

The whole tool is built around four constraints, treated as **non-negotiable**:

| Constraint | Why it matters |
|---|---|
| 🚫 **Zero external libraries** | No React, Vue, D3, jQuery, p5, Three, Tailwind, Bootstrap, or anything else. Everything you see is hand-rolled DOM + SVG. |
| 🚫 **Zero build tools** | No webpack, vite, esbuild, or `package.json`. The HTML file *is* the application. |
| 🚫 **Zero internet dependency** | No remote fonts, images, scripts, or stylesheets. Open it on a plane. Open it air-gapped. It still works. |
| 🚫 **Zero backend** | No servers, no APIs, no databases, no auth. The browser is the entire runtime. |

### The Step Engine Pattern

Each part uses a **deterministic pre-computed step list**:

```js
buildSteps(input) → Step[]

// Each Step is a frame snapshot:
{
  type: 'partition' | 'compute_p' | 'recurse' | 'merge' | ...,
  pseudocodeLine: 12,
  description: "Comparing P[3]=(4,7) with P[5]=(5,9), distance = 2.236",
  state: { /* full snapshot to render */ },
  counters: { multiplications: 7, comparisons: 14 }
}
```

The renderer is then a **pure function of `steps[currentIndex]`**. This is what makes:

- ✅ Step / Play / Pause / Reset trivially correct
- ✅ History row click → jump-to-step trivially correct (just set the index)
- ✅ Reverse stepping possible
- ✅ The whole UI deterministic and bug-resistant

---

## 🎨 Design System

A consistent palette across all four parts so the tool feels like one product.

| Token | Hex | Usage |
|---|---|---|
| `--bg-0` | `#07090d` | Page background |
| `--bg-1` | `#0d1117` | Elevated surface |
| `--bg-2` | `#161b22` | Panels & cards |
| `--bg-3` | `#21262d` | Inputs & subtle wells |
| `--border` | `#30363d` | Hairline borders |
| `--text-primary` | `#e6edf3` | Body text |
| `--text-secondary` | `#8b949e` | Labels |
| `--c-blue` | `#58a6ff` | Accent / active state |
| `--c-green` | `#3fb950` | Success / found |
| `--c-orange` | `#ffa657` | Candidate / pending |
| `--c-purple` | `#bc8cff` | Highlights |
| `--c-yellow` | `#d29922` | Pseudocode highlight |
| `--c-red` | `#f85149` | Errors / rejected |

**Typography:** System font stack only — no Google Fonts CDN.

```css
font-family: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont,
             "Helvetica Neue", Arial, sans-serif;

/* For pseudocode and numerical output */
font-family: ui-monospace, SFMono-Regular, Menlo, Consolas,
             "Liberation Mono", monospace;
```

### Animated Background

The landing page features two gently drifting radial-gradient blobs over a subtle grid overlay — pure CSS, no JavaScript animation loop, no performance cost.

---

## ⌨️ Keyboard Shortcuts

The landing page exposes number-key shortcuts:

| Key | Opens |
|:---:|---|
| <kbd>1</kbd> | Part 1 — Strassen |
| <kbd>2</kbd> | Part 2 — Extended Euclidean |
| <kbd>3</kbd> | Part 3 — Closest Pair |
| <kbd>4</kbd> | Part 4 — Metric TSP |

Inside each visualizer, common controls are keyboard-accessible (Tab to focus, Space/Enter to activate).

---

## 🌐 Browser Support

Tested and verified on:

| Browser | Version |
|---|---|
| 🟦 Chrome / Chromium / Edge | 100+ |
| 🟧 Firefox | 100+ |
| 🟦 Safari | 15+ |

Performance bounds (kept responsive without lag):

| Algorithm | Recommended max input |
|---|---|
| Strassen | 8×8 matrices (recursion depth 3) |
| Extended Euclidean | Integers up to 10⁹ |
| Closest Pair | 50 points |
| Metric TSP | 20 cities |

---

## 🎓 Academic Context

This project is the final deliverable for:

> **BSD 404 — Algorithms II**
> School of Engineering, Applied Sciences and Technology
> Spring 2026 · Instructor: Dr. Arash Kermani
> *Replaces 100% of the Final Examination · Worth 40% of the course grade*

### Course Learning Outcomes

| CLO | Topic Area | Algorithm | Marks |
|:---:|---|---|:---:|
| **CLO-2** | Fast Matrix Multiplication, Parallel Algorithms, FFT | Strassen's | 10 |
| **CLO-3** | Number-Theoretic Algorithms & Cryptosystems | Extended Euclidean | 10 |
| **CLO-4** | String Matching / Computational Geometry | Closest Pair (D&C) | 10 |
| **CLO-5** | Approximation Algorithms | 2-Approx Metric TSP | 10 |
| | | **Total** | **40** |

### Reference Quality Bar

This tool is built to match the depth and polish of these instructor reference projects:

- 📊 [Sorting Algorithms](https://arashkermaniprojects.github.io/sorting_algorithms/)
- 🔍 [String Matching](https://arashkermaniprojects.github.io/string_matching/)
- 📈 [Recurrence Relations](https://arashkermaniprojects.github.io/recurrence-relations/)

The full grading rubric, deliverables, and acceptance checklist live in [`PRD.md`](PRD.md).

---

## 🗺️ Roadmap & Acknowledgements

### Possible future iterations

- 🎥 Animated GIF / video previews on the landing page
- 🌍 Internationalization of the explanation strings
- 🧩 An optional Christofides 3/2-approximation panel for Part 4
- 🎙️ Built-in audio narration toggle
- 🌗 Light theme variant

### Built with

- ❤️ **Vanilla web fundamentals** — HTML5, CSS3, ES6+, SVG
- 📚 **CLRS** (Cormen, Leiserson, Rivest, Stein) — *Introduction to Algorithms*
- 📚 **de Berg et al.** — *Computational Geometry: Algorithms and Applications*
- 🎓 The **BSD 404** course materials and reference projects by Dr. Arash Kermani
- 🤖 AI assistance during development (per course policy: explicitly allowed and encouraged)

### License

Released for educational use. See repository for license details.

---

<div align="center">

### *"Tell me and I forget. Teach me and I remember. Involve me and I learn."*
— Benjamin Franklin

**Open the file. Press Play. Get involved.**

⭐ If this tool helped you understand an algorithm, consider starring the repo.

</div>
