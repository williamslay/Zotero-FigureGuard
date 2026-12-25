<p align="center">
  <img src="./assets/figureguard-icon.svg" alt="Zotero Figure Guard logo" width="96" />
</p>

<h1 align="center">Zotero Figure Guard</h1>

<p align="center">
  Keep figures in their original colors inside Zotero's dark-theme PDF reader while leaving the rest of the page dark.
</p>

<p align="center">
  <a href="https://www.zotero.org"><img alt="Zotero 7-11" src="https://img.shields.io/badge/Zotero-7--11-orange?style=flat-square&logo=zotero&logoColor=CC2936"></a>
  <a href="https://github.com/williamslay/Zotero-FigureGuard/releases"><img alt="Latest Release" src="https://img.shields.io/github/v/release/williamslay/Zotero-FigureGuard?style=flat-square"></a>
  <a href="https://github.com/williamslay/Zotero-FigureGuard/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/williamslay/Zotero-FigureGuard/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green?style=flat-square"></a>
  <a href="https://github.com/williamslay/Zotero-FigureGuard/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/williamslay/Zotero-FigureGuard?style=flat-square"></a>
  <a href="https://github.com/williamslay/Zotero-FigureGuard/releases"><img alt="GitHub Downloads" src="https://img.shields.io/github/downloads/williamslay/Zotero-FigureGuard/total?style=flat-square"></a>
  <a href="https://zoteroplugins.org/p/zotero-figureguard"><img alt="Zotero Plugins grade" src="https://zoteroplugins.org/badge/zotero-figureguard.svg"></a>
  <a href="https://zotero-chinese.com/plugins/"><img alt="Zotero 中文社区 · 已收录" src="https://zotero-chinese.com/badges/listed.svg"></a>
</p>

<p align="center">
  <b>English</b> | <a href="./README.zh-CN.md">简体中文</a>
</p>

Zotero's built-in dark theme makes reading body text comfortable by inverting the entire PDF page—but it also applies the same blanket inversion and color remapping to every figure. In many papers, authors rely on distinct light fills or subtle hues on a white background (such as shaded regions, legend groups, or status blocks) to encode meaning; under Zotero's default dark mode, those different colors often collapse into the same muddy dark gray, losing critical information in the diagram.

**Zotero Figure Guard** automatically detects figure regions on each page and restores their original PDF colors in place, while keeping surrounding text and margins dark. It never modifies your PDF files, does not depend on Reading Mode, and leaves Zotero's layout and annotations untouched.

<table>
  <tr>
    <th width="50%">Zotero Dark Mode (Before)</th>
    <th width="50%">With Figure Guard (After)</th>
  </tr>
  <tr>
    <td align="center"><img src="./assets/example-figure-1.png" alt="Figure in Zotero default dark mode where Urgent Zone and Non-urgent Zone collapse into the same dark background" /></td>
    <td align="center"><img src="./assets/example-figure-2.png" alt="Same figure restored to original PDF colors showing distinct gray and warm-beige zones" /></td>
  </tr>
  <tr>
    <td>Blanket inversion collapses the distinct gray (<em>Urgent Zone</em>) and warm beige (<em>Non-urgent Zone</em>) fills into nearly identical dark gray.</td>
    <td>Original colors are preserved inside the figure, keeping the author's color-coded zones clear while the rest of the page stays dark.</td>
  </tr>
</table>

## Table of Contents

- [At a Glance](#at-a-glance)
- [Quick Start](#quick-start)
- [Manual Region Adjustment](#manual-region-adjustment)
- [Compatibility & Scope](#compatibility--scope)
- [FAQ](#faq)
- [Development & Documentation](#development--documentation)
- [Links](#links)
- [License](#license)

## At a Glance

- **Caption-anchored paper detection**: Built specifically for **academic research papers** with explicit figure captions (`Figure` / `Fig.` or PDF `/Figure` tags), detecting vector paths and embedded graphics (Form / Image XObjects) and merging grid or row-aligned subfigure panels into a unified region.
- **Selective color restoration**: Overlays original-color canvases on detected figure boxes while preserving Zotero's dark background for body text.
- **Interactive manual adjustments**: Right-click on any PDF page to adjust figure boundaries via 4 corner handles, manually draw missing or uncaptioned regions, remove original-color protection on a figure, or reset back to automatic detection.
- **Responsive to reading flow**: Automatically re-renders across scrolling, zooming, page turns, window resizing, and tab switches, prioritizing the active foreground tab and visible pages.
- **Persistent per-attachment cache**: Caches detected figure regions and manual overrides under `<Zotero Data Directory>/figureguard/` so reopening a paper skips re-detection and retains your edits.
- **One-click toolbar toggle**: Adds a toggle button (`Original` / `原色` depending on Zotero's UI language) in the PDF reader toolbar so you can pause or re-enable protection anytime.
- **Built-in update support**: Configured with Zotero's add-on update manifest so future releases can be checked and updated directly inside Zotero.

## Quick Start

### 1. Install

1. Download the latest **`.xpi`** package from the [Releases page](https://github.com/williamslay/Zotero-FigureGuard/releases) (e.g. `zotero-figure-guard-<version>.xpi` — do not download the `Source code` archive).
2. In Zotero, open **Tools → Add-ons**.
3. Click the gear icon in the top-right corner → **Install Add-on From File…**, and select the downloaded `.xpi`.
4. Restart Zotero if prompted.

> `SHA256SUMS.txt` is published alongside each release if you want to verify the download checksum.

### 2. Usage

- Open any PDF in Zotero under the dark theme: figures on visible pages are automatically restored to their original colors.
- Click the **`Original`** (or **`原色`** in Chinese Zotero UI) toggle in the PDF reader toolbar whenever you want to temporarily switch back to the unfiltered dark view.
- If an auto-detected box is slightly off or misses a figure, right-click on the page while **`Original`** mode is active to manually adjust, add, remove, or reset regions (see [Manual Region Adjustment](#manual-region-adjustment)).

<p align="center">
  <img src="./assets/swith_on.gif" alt="Clicking the Original toggle in Zotero's toolbar restores original figure colors while keeping body text dark" />
</p>

### 3. Updates

Once installed, future updates can be fetched directly inside Zotero via **Tools → Add-ons → gear icon → Check for Updates**.

## Manual Region Adjustment

When automatic detection slightly crops a label, misses an uncaptioned graphic, or covers an area you prefer to keep dark, you can override figure regions directly inside Zotero's PDF reader:

> Ensure the toolbar **`Original`** toggle is enabled—Figure Guard appends its entries below Zotero's native context-menu items without altering Zotero's own options.

| Goal | Right-click location & menu item | How it works |
| --- | --- | --- |
| **Resize an existing box** | Right-click inside an active original-color region → **`Adjust Original Color Region…`** | Drag any of the 4 corner handles to refine the bounding box, then click **`Confirm`**. |
| **Add a missed or uncaptioned area** | Right-click anywhere on a page → **`Add Original Color Region…`** | Click and drag across the page to draw a rectangle, adjust the 4 corner handles if needed, and click **`Confirm`**. |
| **Revert a single figure to dark mode** | Right-click inside an active region → **`Remove Original Color Protection`** | Immediately hides original-color restoration for that figure only so it returns to Zotero's dark rendering. |
| **Restore automatic detection** | Right-click a manually edited region (or a previously removed auto-detected area) → **`Reset to Automatic Region`** | Removes the manual override on that target—restoring the algorithm's box for detected figures, or deleting a standalone manual addition. |

- **Cancelling uncommitted edits**: Click **`Cancel`** or press **`Esc`** (`Escape`) at any time before confirming to discard in-progress changes cleanly.
- **Persistent per paper**: Confirmed adjustments, additions, removals, and resets are saved per attachment under `<Zotero Data Directory>/figureguard/cache/`, preserving your edits across restarts and future detector updates without touching the PDF file.

<p align="center">
  <img src="./assets/manual_adjustment.gif" alt="Demo of manual region adjustment via right-click menu, 4-corner handles, Confirm/Cancel bar, and Reset to Automatic Region" />
</p>

## Compatibility & Scope

**Why rule-based detection?** Figure Guard restores original colors in selected areas of Zotero’s dark reader. It does not try to detect every image. The current version locates figures using PDF captions, drawing instructions, and page layout. It does not bundle a detection model or an inference runtime. This keeps the installation small and limits the extra work during scrolling and page turns. If detection misses a figure or gets its bounds wrong, you can add or adjust the region from the right-click menu.

If you need to integrate another detector, describe your use case in [GitHub Issues](https://github.com/williamslay/Zotero-FigureGuard/issues). Based on demand, we can expose an optional detection interface for users who need it while keeping the default installation lightweight. This interface is not available yet.

- **Zotero compatibility**: The latest release supports **Zotero 7–10** (`figure-guard@zotero.org`). The unreleased development build raises the compatibility limit to **Zotero 11**, where it has been tested manually.
- **Primary target (academic papers, caption-driven)**: The detection algorithm is designed specifically for **scholarly research papers with explicit figure captions** (`Figure N` / `Fig. N` or PDF `/Figure` structure tags) in single-column and two-column layouts.
- **Intentional exclusions**: Pages without figure captions, uncaptioned standalone graphics (such as slides, posters, decorative illustrations, or uncaptioned screenshots), and **tables or algorithms** (`Table` / `Algorithm`) are intentionally skipped or rejected to prevent false positives on body prose and table layouts.

<details>
<summary>Known boundaries (click to expand)</summary>

- Uncaptioned figures, purely scanned bitmap PDFs, or unusual shading/masking pipelines are not covered by automatic detection (to maintain zero prose/table false positives in scholarly papers, uncaptioned graphics are intentionally skipped by the caption gate; you can still restore them anytime via right-click **`Add Original Color Region…`**).
- Extreme edge-case layouts (such as pure-code figures or tightly mixed table/figure regions without clear caption separation) may occasionally be skipped or cropped imperfectly.
- The extension is in `0.x` active iteration; see [docs/KNOWN_ISSUES.md](./docs/KNOWN_ISSUES.md) for tracked items and verification status.

</details>

## FAQ

<details>
<summary><b>Does this plugin modify my PDF files?</b></summary>

No. Figure Guard renders lightweight overlay canvases in the reader view layer only and never alters PDF files on disk or Zotero annotations.

</details>

<details>
<summary><b>Where are cached regions stored, and what happens when I update or uninstall?</b></summary>

Cached detection boxes and manual overrides are stored per attachment as JSON files inside Zotero's data directory under `<Zotero Data Directory>/figureguard/cache/`. Your data is preserved when closing Zotero, disabling the add-on, upgrading/downgrading versions, or clicking Undo after initiating removal. Once removal is confirmed in Zotero Add-ons Manager, `<Zotero Data Directory>/figureguard/` is automatically deleted.

</details>

<details>
<summary><b>What if the toolbar toggle disappears after switching tabs, or figures turn gray after long scrolling?</b></summary>

Try toggling the **`Original`** / **`原色`** button off and on again or switching tabs. Automatic button re-mounting and off-screen canvas recovery are built in; if you can still reproduce the issue reliably, please open an issue with diagnostics attached.

</details>

<details>
<summary><b>How do I collect diagnostics for a bug report?</b></summary>

In Zotero, open **Tools → Developer → Run JavaScript** and run:

```js
Zotero.getMainWindow().FigureGuard.probeAll();
```

Include the returned JSON along with your Zotero version and OS when opening a report on [GitHub Issues](https://github.com/williamslay/Zotero-FigureGuard/issues).

</details>

## Development & Documentation

To build from source, run tests, or inspect internals:

```bash
npm ci
npm run test:ci
npm run build       # outputs dist/zotero-figure-guard-<version>.xpi
```

Developer guides, release procedures, and coding-agent contracts live in dedicated documents:

| Document | Audience | Contents |
| --- | --- | --- |
| [docs/DEVELOPMENT.md](./docs/DEVELOPMENT.md) | Contributors / Developers | Repository layout, three-layer architecture, XPI verification, two-tier tests, offline probes |
| [docs/KNOWN_ISSUES.md](./docs/KNOWN_ISSUES.md) | Contributors / Maintainers | Real-device issues, root-cause notes, and verification checklist |
| [docs/RELEASING.md](./docs/RELEASING.md) | Maintainers | Branch model, versioning rules, tag releases, and GitHub Pages `updates.json` |
| [AGENTS.md](./AGENTS.md) | AI Coding Agents | Module contracts, Zotero runtime facts, test baselines, engineering constraints |

## Links

<p>
  <a href="https://linux.do/t/topic/3216131"><img alt="LINUX DO" src="./assets/linuxdo-logo.svg" height="44"></a>
  &nbsp;&nbsp;
  <a href="https://alternativeto.net/software/zotero-figure-guard/about/?utm_source=badge&utm_medium=referral"><img alt="Zotero Figure Guard | AlternativeTo" src="https://alternativeto.net/static/badges/badge-compact-dark.svg" height="44"></a>
</p>

## License

[MIT](./LICENSE) © williamslay
