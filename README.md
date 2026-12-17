# TWIN ATLAS

**Stitch two moments of the same place** — a zero-dependency HTML5 Canvas spot-the-difference atlas with 240 procedural scenes, 2,000 differences, 12 districts, and 8 playable modes.

**[Play Online → https://lichuhao544-a11y.github.io/twin-atlas/](https://lichuhao544-a11y.github.io/twin-atlas/)** · [Wide Folio View (`#folio`)](https://lichuhao544-a11y.github.io/twin-atlas/#folio) · [Verification Report](ACCEPTANCE.md)

![TWIN ATLAS — Harbor at dawn and dusk, Scene 19/240 Breeze Pier with 9 of 12 differences stitched and 3 remaining](screenshots/1-cover.png)

---

## Screenshots

| Playable Spread · Harbor (Dawn / Dusk) | 12-District Campaign Atlas |
| --- | --- |
| ![Scene 19/240 Breeze Pier with 9 of 12 differences found](screenshots/1-cover.png) | ![All 12 districts with 423/720 stars and 21/48 medals](screenshots/2-map.png) |
| **Results · Click Replay & Miss Heatmap** | **Aquarium District (Low Tide / High Tide)** |
| ![Scene 19 results with click replay, miss heatmap and per-stitch splits](screenshots/3-report.png) | ![Scene 179/240 Otter Square in the Aquarium district](screenshots/4-aquarium.png) |

---

## Gameplay & Scale

Compare paired prints of the same location captured at two different moments (such as **Dawn vs. Dusk** or **Low Tide vs. High Tide**). Click any discrepancy on either side to circle both prints and draw a stitch across the binding. Complete every stitch to bring the two moments together.

### Content Scale

| Metric | Count | Details |
| --- | ---: | --- |
| Scenes | **240** | 12 districts × 20 scenes per route (80 Easy · 80 Medium · 80 Hard) |
| Differences | **2,000** | 5, 8, or 12 targets per scene across **12 kinds of lie** |
| Districts | **12** | Harbor, Market, Observatory, Botanical, Railway, Festival, Library, Bakery Row, Aquarium, Mountain Village, Desert Caravan, Winter Fair |
| Progression | **720 stars · 48 medals** | Up to 3 stars per scene and 4 medal tiers (Copper, Silver, Gold, Prismatic) per district |
| Collectible Props | **240** | 20 unique hand-crafted procedural prop renderers per district |

> **12 Difference Types:** Missing, Added, Color shift, Moved, Resized, Rotated, Pattern swap, Number change, Shadow lost, Mirrored, Count change, and Material change.

### 8 Play Modes

- **Campaign** — Clear all 240 scenes across 12 districts to collect 720 stars and 48 medals.
- **Daily Seed** — One deterministic puzzle shared worldwide each UTC day.
- **Endless Twin** — Seeded shuffle with a carrying score bank across consecutive scenes.
- **Blitz 60** — Find every difference before a strict 60-second timer expires.
- **No-Hint Master** — Hard plates with both clue tools disabled.
- **Zen** — No clock, no time penalties, and no broken streaks.
- **Mirror** — The right-hand moment is horizontally reflected.
- **Cozy** — Expanded hit radius, zero penalties, and unlimited hints.

### 4 Field Tools & Controls

| Tool / Keys | Action |
| --- | --- |
| `H` · **Hint** | Pulse the next unsolved target for 1.85s |
| `S` · **Blink / Scan** | Flash a broad unsolved region for 2.1s without spoiling the exact coordinate |
| `Z` · **Twin Lenses** | Inspect both moments simultaneously through paired 2.25× magnifiers |
| `F` · **Freeze** | Stop the clock for 10s once per timed (non-Blitz) scene |
| `Arrows` · `Shift` · `Enter` | Move keyboard cursor, fine-tune position, mark a difference |
| `M` · `G` · `B` · `P` | Campaign map, play modes, prop collection, pause |

---

## Technical Highlights

- **Zero-dependency HTML5 Canvas**: The entire game, vector renderer, synthesized audio, UI, and verifier ship inside a single self-contained [`game/index.html`](game/index.html) (161 KB) with zero external network requests, zero third-party packages, and zero build tooling. Saves persist in `localStorage`.
- **Procedural Scene & Prop Generation**: Each plate uses a `600×520` logical canvas rendered at `2×` offscreen resolution (`1200×1040`). A shared scene base is painted once, paired prop layouts (from 240 dedicated prop drawers) are stamped on each side, and two distinct time-of-day lighting treatments are applied.
- **Deterministic Seeds & Built-in Verifier**: Difference placement, Endless permutations, and UTC Daily Seeds are driven by a 32-bit seeded LCG PRNG (`rng(seed)`). Open the browser console and run `await Atlas.verify()` to verify all **240/240 scenes** and **2,000/2,000 targets** locally (full test evidence in [ACCEPTANCE.md](ACCEPTANCE.md)).

### Run Locally

No install or build step required — open [`game/index.html`](game/index.html) directly in any desktop browser, or serve the `game/` directory with any static HTTP server. Append `#folio` on a landscape desktop for the wide atlas layout.

---

## Competition Result

- **make.fun Spot-the-Difference Competition** (`best-spot-the-difference-game-20261215-0400`): **#732 / 4,444**

## Credits & AI Collaboration

**Rowan** set the product direction, design/technical selection, and acceptance bar. **AI engineering crew** implemented the game code, procedural Canvas scenes, automated verification suite, and showcase captures.

## License

Released under the [MIT License](LICENSE).

---

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/lichuhao544-a11y/twin-atlas/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/lichuhao544-a11y/twin-atlas/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

<sub>Entered on [make.fun](https://make.fun/?ref=pv3q0nff&utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
