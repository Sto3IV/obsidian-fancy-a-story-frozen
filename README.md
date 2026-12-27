# ❄️ Frozen Kingdom Obsidian Theme

A highly aesthetic, deeply customized, and autonomous theme for Obsidian, heavily inspired by Nord and Aurora color palettes, designed for pristine organization, cool frosty aesthetics, and zero external dependency management.

![Frozen Kingdom Preview](screenshot.png)

## ❄️ Version 1.2.1 Highlights (`Obsidian 1.16.0+`)

**Obsidian 1.16 Native Controls, Nord Aurora Highlights & Pele Diagram Engine**
- **6-Color Nord Aurora Highlights**: Full support for Obsidian's multi-color highlight syntax (`==🔴 red==`, `==🟠 orange==`, `==🟡 yellow==`, `==🟢 green==`, `==🔵 blue==`, `==🟣 purple==` and default `==amber==`) across Reading View, Live Preview, Source Mode, interactive color-swatch widgets, and `==` autocomplete popups — all 14 Dark/Light pairs calibrated to strict **WCAG AAA** contrast (`7.10:1 – 9.82:1`).
- **Calibrated Pele Diagram Engine**: Native `--mermaid-*` and `--pele-*` tokens tuned for `Deep Polar Night` and `Frozen Ice` (`#7c97b3` steel-frost connectors instead of harsh white lines, elevated `#222936` node surfaces, 8-series Nord Frost/Aurora chart palette, and frosted glass `.pele-zoom` toolbar controls).
- **Monolithic Segmented `.stepper` Controls**: Eliminated overlapping borders on Obsidian 1.16's numeric stepper buttons (`Font size` `−` / `+`), unifying them into a crisp, single-capsule control with a centered `1px` frost hairline divider.
- **Strict Version Routing (`versions.json`)**:
  - `Frozen Kingdom v1.2.1` → **Obsidian `1.16.0+`** (`minAppVersion: "1.16.0"`)
  - `Frozen Kingdom v1.2.0` → **Obsidian `1.15.1 – 1.15.x`** (`versions.json` fallback)

## 🚀 Version 1.2.0 Highlights

**Deep Polar Night & Adaptive Hierarchy Engine**
- **Deep Polar Night Luminance**: Recalibrated dark-mode surfaces (`#1b2029` editor, `#141820` sidebar, `#11151c` ribbon/frame) to calm, low-brightness dark tones while preserving the pure cold Arctic Nord hue (`~218°–222°`).
- **Sharp, Compact Left Navigation**: Tightened file explorer row spacing (`2px` vertical padding, compact nested indents), `1px` hairline dividers and category-tinted indentation guides, and crisp `0px` sharp corners across all left-pane elements.
- **Snappy Micro-Animations**: Lightweight `120ms–130ms` transitions (`cubic-bezier(0, 0.55, 0.45, 1)`) for hover, active states, and folder expansion.
- **Adaptive Non-Collapsing Gradient Engine**: Replaced the fixed 25-item linear ramp with a `:has()` density-aware, headroom-clamped HSL gradient engine supporting up to 250 items per folder linearly plus an infinite cyclic triangle-wave fallback beyond 250 — eliminating whiteout clipping in large archive folders.

## ❄️ Version 1.1.0 Highlights

**Major Refactor & Paradigm Shift**
- **Autonomous & Standalone**: We have officially removed the dependency on the `Style Settings` plugin! The theme is now fully self-contained. No more wrestling with complicated snippet toggles or external UI configurations.
- **Thematic Nord / Aurora Hierarchy**: The file explorer is now a self-organizing rainbow of cold Nord and Aurora tones. The theme automatically targets root and level-2 folders and paints their subtree in beautifully balanced, frosty palettes (Arctic Cyan, Lunar Orchid, Pine Sage, Frost Amber, etc.).
- **Stepped Lightness Gradients (Depth Perception)**: Nested subfolders are no longer a flat list. Every time you descend a level in the hierarchy, the subfolders increment in lightness, naturally guiding the eye down the tree.
- **Total `Iconic` Plugin Integration**: Custom folder and file icons rendered by the `Iconic` plugin now flawlessly inherit the color and brightness shifts of the folders they reside in. Perfect visual harmony.

### 🎨 Git-Optimized Dynamic Palette Mapping

The theme is built around a structured hierarchy of primary and secondary folders, automatically assigning distinct, carefully curated colors based on their sequential order. This creates a visually intuitive and atmospheric vault structure that integrates flawlessly with the **Obsidian Git** plugin:

- **Root / Default** — Pure Nord Frost Ice (`#88c0d0`)
- **Primary Folder 00** — Frost-tempered Amber
- **Primary Folder 01** — Nord Aurora Cold Rose
- **Primary Folder 02** — Glacial Arctic Cyan
- **Primary Folder 03** — Glacial Pine & Sage
- **Primary Folder 04** — Nord Frost Topaz
- **Primary Folder 05** — Synthetic Ice-Violet
- **Primary Folder 06** — Aurora Copper Terracotta
- **Primary Folder 07** — Arctic Water Blue (`#81a1c1`)
- **Primary Folder 08** — Polar Slate Mist
- **Primary Folder 09** — Deep Sea Sapphire (`#5e81ac`)
- **Primary Folder 10** — Lunar Frost Amethyst (`#b48ead`)

**Why this structure?**
By mapping colors to a sequenced primary/secondary folder architecture, your vault naturally encourages a clean, root-level directory design. This predictability is ideal for version control:
- **Clean Commits:** It prevents root-level clutter by isolating knowledge domains into distinct top-level directories (`00`, `01`, `02`, etc.).
- **Effortless `.gitignore` Management:** You can easily ignore specific secondary or primary folders without complex wildcard rules.
- **Visual Branching:** The distinct color palette helps you instantly identify which "knowledge branch" you are currently navigating, reducing friction when staging files for Git.

## 🛠 Features

- **No CSS Snippets Required:** The folder styling is injected directly into `theme.css`.
- **Interactive States:** Hover and Active states on files ignite specific saturation and luminosity changes, making selection unambiguous and satisfying.

## 📥 Installation

1. Create a `Frozen Kingdom` folder in `.obsidian/themes/`.
2. Drop `theme.css` and `manifest.json` into this folder.
3. Select **Frozen Kingdom** from your Obsidian settings.
4. Enjoy the frost!

---

*Architected by Sto3IV & Ranni*
