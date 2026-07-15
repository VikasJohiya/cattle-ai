# Cattle.AI — a 72-hour design sprint

**An AI-powered livestock briefing for ranchers — designed, built, and craft-tuned as working HTML prototypes.**

> Every morning, a rancher decides where to spend attention across hundreds of animals. Cattle.AI is a briefing that starts simple and gets sharper the more you show it about your herd — plain language, not a dashboard built for vets.

**[▶ Open the live prototypes](https://vikasjohiya.github.io/cattle-ai/)** · no install, no build step — every prototype is a single HTML file.

---

## The user

Travis, 48. Third-generation beef cattle rancher in Central Texas. 420 head, 12-hour days, poor connectivity. Comfortable with a smartphone, suspicious of complex software. Trusts his own eyes over data — but would act faster on illness alerts if they came from a system he trusted. His pain: **he doesn't know an animal is sick until it's already bad.**

Every design decision below answers to him: reading in glare at 6am, one thumb, under a minute.

## The product idea

The briefing earns trust incrementally. Day one it knows only the weather and the region; every pasture walk the rancher logs makes the next morning's briefing more specific. The system says what it knows, and is honest about what it doesn't — no fake intelligence.

---

## The craft experiment

This repo is also a documented experiment in **interaction craft as a reusable layer**. The same screen is built four times; each version keeps the previous one's work and adds exactly one discipline. The deltas are the point.

| # | Prototype | What it adds |
|---|-----------|--------------|
| 01 | [Baseline](prototypes/01-baseline.html) | The full onboarding + briefing flow as originally designed |
| 02 | [Craft layer](prototypes/02-craft-layer.html) | Same pixels, new behavior: load choreography, spring press states, scroll physics |
| 03a | [Tag & Ledger](prototypes/03a-tag-ledger.html) | Visual direction A on top of the craft layer |
| 03b | [First Light](prototypes/03b-first-light.html) | Visual direction B on top of the craft layer |

### 02 — The craft layer (same pixels, different feel)

Governed by a personal taste file — motion constants, spring presets, choreography grammar — so none of it was described per-screen; it's inherited by default.

- **Load choreography** — the hero illustration settles from a 1.035 scale (600ms expo-out, the screen's one hero moment), content staggers in at 42ms intervals, the FAB pops last with the only bounce on screen. Entrance waits for fonts; nothing moves twice.
- **Press states everywhere** — firing on `pointerdown` for 0ms perceived latency, springing back on release.
- **Scroll physics** — the hero parallaxes at 0.35×, its overlay fades, and the extended FAB collapses to a perfect 56px circle past 40px of scroll.
- **Counted numbers** — the temperature counts up in tabular figures.
- **Reduced motion respected** — every movement becomes a 150ms fade.

<p>
  <img src="assets/craft-entrance.gif" width="330" alt="Entrance choreography: the hero settles, content staggers in, the FAB pops last">
  &nbsp;&nbsp;
  <img src="assets/craft-scroll-physics.gif" width="330" alt="Scroll physics: hero parallax, overlay fade, and the FAB collapsing to a circle">
</p>

*Left: entrance choreography (replayed). Right: scroll physics — parallax, overlay fade, FAB collapse.*

### 03 — Two visual directions, one screen

Both directions keep the craft layer byte-identical and change only the visual system.

**A — Tag & Ledger.** The tool the rancher owns. Bitter (slab serif) over Public Sans — almanac numerals, extension-bulletin plainness. The signature: **ear-tag step markers** — the yellow tag every animal wears, numbering the morning's jobs, punched hole and all. Squarer cards with ruled headers; working pasture green for the primary action.

**B — First Light.** The morning itself. The hero's sun spills a radial glow into the body — anchored at the sun's exact x-position — fading through dawn cream into calm paper. Frosted-glass cards, a sunrise-gradient CTA, Albert Sans / Figtree.

<!-- Screenshot: side-by-side of both directions -->

---

## Design system notes

- Warm paper surfaces, saddle-ink text, all text pairs ≥ AA (most ≥ 7:1) — designed for sunlight glare
- 15px body type (a 48-year-old reads this outdoors)
- 4pt spacing grid · transform/opacity-only animation · one primary CTA per screen
- Single-file HTML prototypes: no framework, no build — open and read the source

## Colophon

Designed and directed by **Vikas Johiya** · built in collaboration with Claude Code, governed by a hand-tuned interaction-craft taste file. Illustration drawn in SVG by hand-tuned paths — same artwork across all four prototypes.

*Prototypes are design artifacts, not production code. Content and persona are fictional.*
