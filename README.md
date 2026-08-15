# The Hayabusa Dossier — Lineage of a Falcon

A single-file, offline, dependency-free web page tracing the Suzuki GSX1300R Hayabusa
backwards from 1999 to a loom workshop in Hamamatsu in 1909 — the part of the story most
riders never carry.

**Created:** 2026-08-15 · **Tool:** Claude Opus 5 (Anthropic) · **Built for:** Pradeep Goel (Goyal)
**Compiled by:** Vipul Anand

---

## Purpose

Almost every Hayabusa page begins in 1999 with a top-speed number. This one treats 1999 as
the *outcome* and spends its weight on the ninety years of preconditions: a silk-market
collapse, a 36cc bicycle engine, a Cold War defection that transferred two-stroke science
out of East Germany, a rotary-engine near-bankruptcy, a styling gamble in 1980, a weight
obsession in 1985, and a ram-air arms race in the 1990s.

The page exists to be *retained*, not merely read. It is a learning artifact with four
separate retention mechanisms built in.

## The central claim

Two facts do the heavy lifting, and both are verifiable and under-told:

1. **The record was a by-product.** Koji Yoshiura, who designed the shape, has said the
   project was pencilled at 900–1,100cc early on and that the fastest-production-motorcycle
   title emerged from pursuing handling, safety, acceleration and originality — not from a
   brief to break a record.
2. **The exhaust is applied rocket acoustics.** Walter Kaaden's expansion chamber came out
   of wartime pressure-wave work at Peenemünde. It reached Suzuki in 1961 when Ernst Degner
   defected at the Swedish Grand Prix and carried the knowledge to Japan. Suzuki's first
   world title followed in 1962.

The SVG diagram's exhaust hotspot deliberately jumps to 1961 for this reason.

## Features

### Interactive SVG instrument (signature element)
- Schematic side profile drawn entirely in SVG paths — no photographs, no raster assets.
- **Three switchable layers:** Skin (bodywork), Airflow (animated flow lines and wake),
  Powertrain (engine, exhaust, frame, ECU).
- **Ten tappable hotspots**, distributed across the layers. Each opens a detail card
  explaining the component, then offers a jump button that scrolls straight to the era
  where that component's story is told.
- Keyboard accessible (`Tab` to a node, `Enter`/`Space` to open).

### Retention drills
| Drill | Placement | Mechanic |
|---|---|---|
| Spec-guessing before reveal | Top of page | Slider guess on top speed, then a delta-aware verdict |
| Recall question after each era | 8 sections | Three-option check with an explanatory verdict either way |
| Timeline scramble | Near the end | Reorder 8 shuffled events; correct rows lock green |
| Final examination | Last section | 8 questions across the whole lineage, scored out of 8 |

Wrong answers are never a dead end — every verdict explains the correct answer and, where
useful, gives a mnemonic hook (e.g. *"the exhaust on a fast Suzuki is applied rocket
acoustics, acquired by defection"*).

### Design
Set as a wind-tunnel test sheet rather than a magazine feature: smoke-flow cyan on tunnel
black, a scanline texture, a blueprint grid, and a single falcon-copper accent reserved
strictly for things that actually moved — records, ruptures, decisions. System font stacks
only (no webfont requests), so it renders identically offline.

## Accuracy policy

Sources: Suzuki's own global digital archive, Wikipedia (*Suzuki GSX1300R*, *Ernst Degner*),
Cycle World (December 2007), Motorcycle News' Degner retrospective, Audrain Auto Museum
collection notes, and bikesales.com.au's buyer's guide.

Anything genuinely disputed between sources carries a visible **[contested]** tag in the
body text rather than being smoothed into confident prose. Two items currently carry it:

- the widely quoted 0.27 drag coefficient
- how much Degner physically carried versus knew

Designer quotes are paraphrased rather than reproduced.

## Technical

- Single file, plain HTML/CSS/JS. No CDN, no build step, no framework.
- **No `localStorage`** — all drill state is in-memory, so the page behaves identically in a
  sandboxed viewer and on GitHub Pages.
- Responsive to small phones; `prefers-reduced-motion` respected; visible keyboard focus.
- Header comment block in the source carries date created, tool/model, and the originating
  prompt, per standing convention, so the repo crawler can catalogue it.

## Usage

Open `index.html` in any browser, or serve the folder via GitHub Pages. No install step.
