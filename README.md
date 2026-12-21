# nx-graphs.fscss

> Pure-CSS radial / fan **link graphs** for the FSCSS ecosystem.  
> Hub · Metric stack · `uri()`-masked tree wires · Target chips  
> **No SVG DOM · No canvas · No JS chart runtime**

[![FSCSS](https://img.shields.io/badge/FSCSS-%E2%89%A51.2.7-333333?style=for-the-badge)](https://fscss.devtem.org)  
[![License](https://img.shields.io/badge/license-MIT-50CDAA?style=for-the-badge)](LICENSE)

Requires **FSCSS ≥ 1.2.7** (`uri()`, `@arr`, `inline()`, `num()`).

---

## Install

```bash
npm install fscss@^1.2.7
```

CDN (runtime):

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.7/runtime.min.js" defer></script>
```

Import the module:

```css
@import((*) from nx-graphs)
```

Or from this repo / jsDelivr:

```css
@import((*) from "https://cdn.jsdelivr.net/gh/fscss-ttr/nx-graphs.fscss@main/nx-graphs.fscss")
```

---

## Quick start

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.7/runtime.min.js" defer></script>
<style>
@import((*) from nx-graphs)

@nx-root()
@nx-page(body)
@nx-stage(.nx-stage)
@nx-hub(.nx-hub)
@nx-stack(.nx-stack)
@nx-node(.nx-node)
@nx-wires(.nx-wires, 16)
@nx-beam(.nx-beam)
@nx-targets(.nx-targets)
</style>

<div class="nx-stage">
  <div class="nx-beam"></div>
  <div class="nx-wires"></div>

  <div class="nx-hub">
    <div class="nx-hub-orb"></div>
    <p class="nx-hub-title">Federal Decree-Law<br/>No. 45 of 2021</p>
    <p class="nx-hub-sub">Data protection hub</p>
  </div>

  <div class="nx-stack">
    <div class="nx-node">
      <div class="nx-count">18</div>
      <div class="nx-meta"><strong>Services</strong><span>Linked</span></div>
    </div>
    <div class="nx-node is-active">
      <div class="nx-count">24</div>
      <div class="nx-meta"><strong>Related Federal Laws</strong><span>Primary</span></div>
    </div>
    <!-- more nodes -->
  </div>

  <div class="nx-targets">
    <div class="nx-chip" style="top:6.9%">
      <span class="nx-chip-name">Bank of New York</span>
      <span class="nx-chip-tags"><i class="nx-tag"></i><i class="nx-tag t2"></i></span>
    </div>
    <!-- tops: 40 + (i-1)*487.5/(n-1)  →  % of 580 -->
  </div>
</div>
```

---

## API

| Macro | Role |
|-------|------|
| `@nx-root()` | Design tokens (`--nx-*`) |
| `@nx-page(body)` | Full-page dark shell |
| `@nx-stage(.nx-stage)` | Graph frame (aspect 1000×580) |
| `@nx-hub(.nx-hub)` | Left orb + title |
| `@nx-stack(.nx-stack)` | Mid metric column |
| `@nx-node(.nx-node)` | Metric card (`.is-active` for origin) |
| `@nx-wires(.nx-wires, n)` | **Tree mask** — N cubics via `uri()` + `@arr` |
| `@nx-beam(.nx-beam)` | Soft bloom at fan origin |
| `@nx-targets(.nx-targets)` | Right chip column (`.nx-chip`, `.nx-tag`) |

### Wire count

```css
@nx-wires(.nx-wires, 9)   /* or 12, 16, … */
```

Compile-time:

1. `count(n, 1)` → index array  
2. `num(40 + (i-1) * 487.5 / (n-1))` → tip Y  
3. `inline()` injects N `<path>` + tip `<circle>` into one SVG  
4. `uri()` encodes → `mask-image: url("data:image/svg+xml,…")`

HTML cost for wires: **one empty** `<div class="nx-wires"></div>`.

### Chip vertical positions

Match mask endpoints (viewBox height 580):

```
top% = (40 + (i - 1) * 487.5 / (n - 1)) / 580 * 100
```

Example for **n = 16**: `6.9%`, `12.5%`, … `91.0%`.

### Tags

```html
<i class="nx-tag"></i>      <!-- accent -->
<i class="nx-tag t2"></i>   <!-- teal -->
<i class="nx-tag t3"></i>   <!-- amber -->
<i class="nx-tag t4"></i>   <!-- rose -->
```

---

## Tokens

Override after `@nx-root()`:

| Token | Default | Role |
|-------|---------|------|
| `--nx-bg` | `#05070d` | Page / stage base |
| `--nx-card` | `rgba(14,20,34,.94)` | Node surface |
| `--nx-border` / `--nx-border-hot` | blue alpha | Borders |
| `--nx-accent` / `--nx-accent-2` | `#6ea8ff` / `#5eead4` | Tags |
| `--nx-hub-size` | `100px` | Orb diameter |
| `--nx-font` | Inter, system-ui | Type |

---

## Architecture

```
nx-stage
├── nx-beam          ambient bloom
├── nx-wires         uri() mask (hub spokes + N cubics + tips)
├── nx-hub           orb + labels
├── nx-stack         metric nodes (.is-active = fan origin)
└── nx-targets       chips (absolute top%)
```

Same family as **st-core** (charts) and **icon-mask** (`mask-image` + data URI) — tokens, `@define`, array-driven geometry, compile-time only.

---

## License

MIT · Built with [FSCSS](https://fscss.devtem.org)
