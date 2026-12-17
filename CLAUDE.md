# Galactic View — CLAUDE.md

## Project

Single-file browser astronomy visualization (`galactic-interactive.html`): an interactive 3D model of the Milky Way's disc showing where Earth sits in it, and what is straight overhead at 10 pm from 42°N on any date. One Earth moves round its orbit (drag it, or use the timeline slider); an arrow shows the observer's zenith and a "Galaxy view from Earth" card describes it in words.

No build step, no dependencies, no frameworks. Open directly in a browser. Served on GitHub Pages from `main`.

## File Layout

```
galactic-interactive.html   — entire app: HTML + CSS + JS (~2,000 lines)
README.md                   — public description (shown on GitHub)
CLAUDE.md                   — this file
.gitignore
```

## Code Structure

Sections are marked with `═══` banners (CSS and JS). Line ranges are approximate (2.1.0) and will drift — search for the banner text.

**`<style>` (~8–295)**

| Section | Lines | Purpose |
|---|---|---|
| Base, header, legend | ~8–172 | Google Fonts import, `:root` colour variables, `body` (`100vh` then `100dvh`, flex column, `overflow: hidden`), header text, legend swatches, canvas |
| Stage, timeline, sky card | ~173–201 | `.stage` / `.cwrap` (canvas fills a flex:1 wrapper), `.timeline` strip (safe-area bottom padding), `.skycard` overlay |
| Header layout | ~202–239 | `.masthead`; header as a 3-column grid ≥1001px, wrapping rows ≤1000px, legend row wraps ≤560px (phones); `.howto-btn` |
| WELCOME / HOW TO USE CARD | ~240–282 | Fixed overlay + centred card (`.welcome`, `.wc-*`), scroll-cue fade and "More ↓" pill (`.wc-wrap.more`) |
| FULL SCREEN | ~283–295 | `.fs-btn`; `body.fullview` hides `.masthead` and `header` |

**HTML (~297–373):** masthead → `<header>` (observer line + version, instructions, legend + `#howto` "How to Use" button) → `.main > .stage` (`.cwrap` with `#canvas` and `#fsBtn`; `.timeline` with `#tlDate`, `#doy` slider, `#today`, month labels; `#skycard`) → `#welcome` card.

**`<script>` (~374–1980)**

| Section | Lines | Purpose |
|---|---|---|
| VERSION | ~375–385 | `const VERSION` + one-line release comment; written to `#versionDisplay` |
| 3D MATH | ~386–439 | `rotateX/Y`, `PROJ_FOV`, `project`, vector helpers, `applyRot` (pure, no state) |
| GEOMETRY DEFINITIONS | ~440–588 | `ECL_TILT`, `eclNormal`, `AXIS_TILT`, `rotAxisN`, `SUN_POS`/`EARTH_POS`/`CORE_POS`, ring factories, `SEASONS`, `seasonArrowTip`, `ORBIT_R`, `earthOnOrbit` |
| GALACTIC DISC — "MILKY WAY PORTRAIT" | ~589–811 | Seeded particle disc (`makePortraitDisc`, cached) and its offscreen renderer `renderDiscLayer` |
| RENDER STATE | ~812–846 | `canvas`/`ctx`, background starfield, `rotX`, `rotY`, `zoom`, `DEFAULT_ZOOM`, `DEFAULT_RX/RY`, drag flags |
| MOVING EARTH | ~847–888 | Date ↔ orbit-angle mapping, `earthAngle`, `activeSeason` |
| OVERHEAD SKY | ~889–990 | `OBS_LAT`, `OBS_HOUR`, `skyAt`, card wording (`overheadWords`, `bandWords`, `updateSkyCard`), Earth hit-test state, `angleFromPointer` |
| DISC LAYERING | ~991–1112 | Front/behind-the-disc classification and splitting (`isBehindDisc`, `splitSegByDisc`, `splitLoopByDisc`, `clipPolyY`) |
| DRAW | ~1113–1750 | Draw primitives, `drawShadedSphere`, `fitDiscScale`, `fitLabelScale`, `polyDepth`, `render()` (~1375–1750) |
| INTERACTION | ~1751–1875 | Earth drag, mouse/touch/wheel handlers, opening-view fit (`fitDefaultZoom`, `viewUntouched`, `fullReset`) |
| RESIZE & LIFECYCLE | ~1876–1906 | Debounced `resize`/`orientationchange` → `fullReset`; timeline slider/Today wiring; initial `requestAnimationFrame(fitDefaultZoom)` |
| WELCOME CARD | ~1907–1953 | Open/close, first-visit logic, scroll cue, focus handling |
| FULL SCREEN | ~1954–1980 | `setFullView`, icon swap, Esc handling |
| ANALYTICS (HTML comment) | end | GoatCounter `<script>` — keep it last |

## Versioning

Update only `const VERSION = "x.y.z"` near the top of `<script>`, with a one-line comment above it summarising the release. Scheme:
- **Major** — significant new features or UI overhaul
- **Minor** — a few new features or major bug fixes
- **Patch** — small bug fixes

Each release on `main` is tagged `vX.Y.Z` (by Bob, after the merge).

## Coordinate System

All geometry is in galactic coordinates (unit space, disc radius ≈ 1):
- `+Y` = galactic north
- `+X` = anti-core (away from Sagittarius A*); the core is at `CORE_POS = [0,0,0]`
- `+Z` = toward the viewer in the default pose

`SUN_POS = EARTH_POS = [0.58, 0, 0]` — coincident at galactic scale. The solar system is drawn hugely enlarged (`ORBIT_R = 0.15`).

- **Ecliptic:** tilted `ECL_TILT = 60°` about the X axis. Ring points are `(r·cosθ, −r·sinθ·sin60°, r·sinθ·cos60°)` around `SUN_POS` (`makeEclipticDisc`, `earthOnOrbit`). Its north normal is `eclNormal = (0, cos60°, +sin60°)`.
- **Earth's axis:** `rotAxisN = (sin23.5°, cos23.5°·cos60°, +cos23.5°·sin60°)` — `eclNormal` rotated 23.5° toward +X, unit length.

### Axis-sign fix (2.0)

Before 2.0 the z term of `rotAxisN` was **negative** (and `eclNormal` was `(0, cos60, −sin60)`, the normal of a ring tilted the other way). That put the axis ~63° from the drawn orbit's normal instead of 23.5°, so every season's sky was wrong. Both are now `+sin60°`; the axis is exactly 23.5° from the drawn orbit normal. Don't flip either sign back.

## Key Constants and Where They Live

| Constant | Value | Where | Meaning |
|---|---|---|---|
| `PROJ_FOV` | 900 | 3D MATH | Perspective distance (pixels) used by `project` and the inlined disc projection |
| `ECL_TILT`, `AXIS_TILT` | 60°, 23.5° | GEOMETRY | Ecliptic tilt to the galactic plane; Earth's axial tilt |
| `ORBIT_R` | 0.15 | GEOMETRY (module level) | Earth orbit radius; also used for hit-testing and the sky card |
| `SEASON_NAME_DY` | 18 | GEOMETRY | Px between a season's arrow tip and its name |
| `ARM_WIND` | −1 | GALACTIC DISC | Spiral winding sign (trailing arms) |
| `STAR_COUNT` | 350 | RENDER STATE | Background starfield |
| `DEFAULT_RX`, `DEFAULT_RY` | 0.21, −0.50 | RENDER STATE | Default view rotation |
| `DEFAULT_ZOOM` | 1.11 | RENDER STATE | Starting zoom before `fitDefaultZoom` steps it down |
| `OBS_LAT`, `OBS_HOUR` | 42, 22 | OVERHEAD SKY | Observer latitude (°N) and local hour (10 pm) |
| `DISC_BACK_ALPHA` | 0.65 | DISC LAYERING | Opacity of items behind the disc |
| `HIT_R` | 30 | INTERACTION | Px radius for grabbing the Earth |
| `GAL_R` | 1.32 | `render()` local | Galactic disc radius |
| `AXIS_L` | 0.50 | `render()` local | Galactic N/S axis half-length |
| `ARROW_L` | 0.52 | `render()` local | Overhead arrow length |
| `LABEL_PAD` | 16 | `render()` local | Min px between outer labels and canvas top/bottom |
| `RING_PAD` | 16 | `render()` local | Px clearance for the EARTH label above the orbit ring |

`render()` also declares `CEQ_R` and `ROT_L`, and GEOMETRY still defines `makeDisc`, `makeCelestialEquator` and `rotAxisS`; none of these are used any more.

## 3D Pipeline and Projection

1. Geometry is defined in unit-space galactic coordinates.
2. `render()` computes `s = SCALE` and scales points with `sv(v)` / `sp(p)`.
3. `applyRot(v, rotX, rotY)` applies `rotateY(ry)` then `rotateX(rx)`.
4. `project(v, scale, ox, oy)`: camera at rotated `z = +PROJ_FOV` looking toward −z, so **larger rotated z is nearer and drawn larger**: `k = fov / (fov − z) · scale`, screen `(ox + x·k, oy − y·k)`. (Before the disc work this was `fov + z`, which reversed the perspective.)
5. `proj(pt)` = `applyRot` + `project(…, zoom, centre)`. Note that zoom is applied twice: once in `SCALE`, again in `proj`.

`renderDiscLayer` inlines the same rotate + project maths for speed (skipping points with `fov − z < 40`). Keep it in step with `project`.

The canvas is resized to its CSS box (`getBoundingClientRect`) at the start of every `render()`. There's no devicePixelRatio scaling.

## View Fitting

All fits are measured in the **default** view (`DEFAULT_RX/RY`), so dragging never changes the base size.

- **`fitDiscScale(w, R, 0.95)`**: bisection for the scale at which the projected disc rim spans 95% of the canvas width. Cached per size.
- **`fitLabelScale(w, h, LABEL_PAD, discFit, AXIS_L, ORBIT_R, ARROW_L)`**: bisection for the largest scale keeping the outer labels ≥16px inside the top and bottom. The labels are GAL. NORTH/SOUTH and the four season names, placed beyond each season's own arrow tip and tested at pill height. Cached per size.
- `SCALE = min(discFit, labelFit) · zoom`.
- **`fitDefaultZoom()`**: starts at `DEFAULT_ZOOM` and steps down 0.01 (floor 0.9) until every season name is ≥70px from the left and right edges and ≥24px from the top and bottom. It then records `_fitState = [rotX, rotY, zoom]`.
- **`viewUntouched()`**: true while rotation and zoom still equal `_fitState`. Layout changes (full screen on/off) refit only if the view is untouched; otherwise they just `render()`.
- **`fullReset()`**: restores `DEFAULT_RX/RY` and refits. Used on resize and orientation change (debounced 150 / 275ms) and on load.

## Rendering: Draw Order and Disc Layering

`render()` fills the background `#03040c`, draws the starfield, then builds three lists:

- **`back`**: items hidden by the disc from this viewpoint, drawn first at `DISC_BACK_ALPHA`;
- **`front`**: everything else;
- **`labels`**: text, drawn last in push order so it's never covered.

Draw order: **back (dimmed, depth-sorted) → disc layer → front (depth-sorted) → labels**. Within `back` and `front`, the painter's sort uses `{depth, fn}` with depth = average rotated z (`polyDepth`) and a stable sort.

A point is **behind** the disc if its line of sight toward the viewer (`viewVector()`) crosses `y = 0` inside the disc radius (`isBehindDisc`). Lines are split at `y = 0` and again where the covered stretch starts and ends: `splitSegByDisc` solves a quadratic, and `splitLoopByDisc` handles closed rings and merges runs so dashes stay continuous. The orbit fill is split into above- and below-plane halves with `clipPolyY`. The arrow shaft and the Sun–Earth tie line are layered piece by piece, and the arrowhead by its tip.

**Disc layer** (`renderDiscLayer`): particles from `makePortraitDisc` (seeded mulberry32, so they're identical every load; groups: warm disc, bulge + bar, arms, minor arms, rose HII patches, plus dust lanes) are drawn into an offscreen canvas. The steps are: an 18-ring underglow, additive (`lighter`) squares sized `min(2.2, max(1, s·zoom·0.0042))` px, a warm core glow, then dust lanes cut out with `destination-out`. The finished layer goes onto the main canvas with one `drawImage`.

Draw primitives (each calls `proj()`): `drawPoly`, `drawLine`, `drawArrow` / `drawArrowHead`, `dot`, `label` (Space Mono, dark outline and shadow), and `drawShadedSphere` (the Earth's day/night shading, lit from the Sun).

Scene contents: starfield, core glow and labels, galactic N/S axis (GAL. NORTH / GAL. SOUTH), dashed orbit ring with a faint fill, the Sun, the EARTH label above the ring, four season dots (the active one larger, with a ring), four season names (the active one on a dark pill outlined in its colour, the others at 45% opacity), and the moving Earth in the active season's colour. With the Earth come the overhead arrow (width 2.6, head 11), the Sun–Earth tie line, the Earth's axis (a through-line, 22px pole stubs over a dark halo, a north-pole dot and a bold "N"), and the date tag on the side away from the "N".

## Date ↔ Orbit Angle

`SEASONS` holds 4 entries `{name, color, orbitAngle}`:

| Season | Colour | `orbitAngle` | Earth position |
|---|---|---|---|
| Summer | `#f5a623` | π | core side (−X) |
| Autumn | `#bf5230` | π/2 | +Z side |
| Winter | `#64b5f6` | 0 | anti-core side (+X) |
| Spring | `#a5d6a7` | 3π/2 | −Z side |

The angle **decreases** with time.

- `angleFromDoy(doy) = wrap(π − (doy − 172)/365.25 · 2π)`, so day 172 (≈ Jun 21) maps to π.
- `doyFromAngle` is the inverse, rounded and wrapped to 1–365.
- `doyToday()` is clamped to 1–365.
- `doyLabel(d)` uses the fixed year 2026, so day ↔ date stays stable.

`earthAngle` starts at today. `activeSeason(a)` picks the season nearest by angle, so it switches at the cross-quarter points (early Feb, May, Aug and Nov), with 3° of hysteresis.

## Overhead Arrow and Sky Card

`skyAt(ePos)` builds the observer's local frame for Earth position `ePos`:

1. Anti-sun direction = local midnight.
2. Project it onto the celestial equator (⊥ `rotAxisN`), then turn it back by `(OBS_HOUR − 24)·15°` about the axis (east = `n × e`).
3. Tilt up by `OBS_LAT` to get the zenith `Z`, the north point `N` and the east point `E = N × Z`.
4. Bright band: sample galactic longitude every 2°, skip points below 3° altitude, and weight by `(0.25 + exp(−(l/35)²)) · sin(alt)^0.6`. The normalised sum gives `{v, alt, az}`, or `null` if nothing is up.

The arrow is `ePos + Z · ARROW_L`. Each season name is anchored at `seasonArrowTip` (the arrow tip at that season's own position), so the names don't move with the Earth.

`updateSkyCard(season)` runs inside every `render()`. It sets the season name and colour, the border colour, "Mon D · 10 pm · 42°N" (literal text — update it if `OBS_LAT` or `OBS_HOUR` change), and two rows:

- **Overhead** (`overheadWords(Z)`, with `up = Z.y` and `in = −Z.x`):
  - `up > 0.85`: "far above the disc, near its pole"
  - `up < −0.85`: "far below the disc, near its pole"
  - otherwise "above / below / along the disc" (threshold ±0.25), plus "toward the core / away from the core / beside the core" (threshold ±0.25)
  - shown as two lines.
- **Bright band** (`bandWords(band)`):
  - "below the horizon" if `null`
  - "overhead" if alt > 75°
  - otherwise "low in the" (alt < 25°), "high in the" (alt > 55°) or "in the", plus a 16-point compass direction.

## Welcome Card, How to Use, Full Screen

- **Welcome / How to Use card** (`#welcome`): a fixed modal overlay with `role="dialog"` and `aria-modal`.
  - The card is a flex column: scrolling text (`#wcText`), then the Explore Now button and footer, which are always visible.
  - It opens by itself on the first visit only. The `#howto` "How to Use" button reopens it scrolled to the top and sets `aria-expanded`.
  - It closes with Explore Now, ✕, a tap on the backdrop, or Esc; focus then returns to `#howto`.
  - It's an overlay, so opening it doesn't resize the canvas and no refit is needed.
- **Scroll cue:** `updateMoreCue()` toggles `.wc-wrap.more` only while the text overflows and isn't scrolled to the end. That shows a 56px fade and a "More ↓" pill, which smooth-scrolls to the very end. It's rechecked on scroll, resize, open and `document.fonts.ready`.
- **Full screen** (`#fsBtn`, top right of the canvas): toggles `body.fullview`, which hides the masthead and header; the canvas, sky card and timeline stay.
  - The icon path is swapped between four outward and four inward corners, and `aria-label`/`title` switch between "Full screen" and "Exit full screen".
  - It refits if `viewUntouched()`, otherwise just renders.
  - Esc exits it when the card is closed.
  - This is an in-page mode, not the browser Fullscreen API.

## localStorage

| Key | Purpose |
|---|---|
| `gv_welcome_seen` | Set when the welcome card first opens; suppresses the automatic open on later visits |

Every access is wrapped in try/catch (Safari private mode and some iframes throw). The 2.0 key `gv_help_seen` is no longer used.

## Interaction

| Input | Handler | Effect |
|---|---|---|
| Hover over Earth (mouse) | `onMouseMove` | Pointer cursor |
| Drag starting within `HIT_R` (30px) of Earth | `onMouseDown`/`onTouchStart` → `moveEarthTo` | Earth slides along its orbit (nearest of 720 projected points); slider follows |
| Drag elsewhere | `onMouseMove` / `onTouchMove` | `rotY += dx·0.007`, `rotX += dy·0.007`; `rotX` clamped to ±π/2 |
| Scroll wheel | `onWheel` | `zoom *= 1.08` or `0.93`; clamped to [0.3, 4] |
| Pinch | `onTouchMove` | `zoom *= dist/lastTouchDist`; clamped to [0.3, 4] |
| Slider `#doy` | `input` | Sets `earthAngle` from the day of year |
| Today `#today` | click | Jumps to today |
| How to Use `#howto` | click | Opens the welcome card |
| Full screen `#fsBtn` | click | Toggles `body.fullview` |
| Esc | `keydown` | Closes the card, otherwise exits full screen |
| Window resize / orientation change | debounced | `fullReset()` (default view, refit) |

## Style

- Fonts: `Cormorant Garamond` (masthead, header text, sky card, welcome card body) + `Space Mono` (canvas labels, UI, card labels).
- CSS variables: `--void #03040c`, `--panel rgba(5,8,18,0.92)`, `--border rgba(255,255,255,0.08)`, `--label #8a9ab8`, `--bright #e8eef8`.
- Gold accents: `#e8c87a` (labels, slider), `#f0d48c` (Explore Now), `#f6e2a8` (How to Use text).
- The canvas background is filled explicitly with `#03040c` in `render()`, so there's no white flash in iframes.

## Working Conventions

- **Single file** — keep entire app in `galactic-interactive.html`; do not split into multiple files
- **No frameworks** — vanilla HTML, CSS, and JavaScript only; no external libraries beyond Google Fonts and the GoatCounter visit-counter script at the end of the file (page visits only; dashboard https://bobmacw.goatcounter.com)
- **No build step** — file must open directly in a browser with no compilation or bundling
- **Versioning** — do not change const VERSION unless I ask; I'll ask for the bump when a branch is merged to main.
- **Observer** — primary use case is 42°N latitude (Newton, MA); all seasonal logic should reflect this
- **iPad workflow** — I work mostly on iPad: designs are mocked up in a Claude chat lab first, then built by Claude Code (cloud sessions) on a branch; I test in Safari and Chrome on iPad and Mac.
- **Coordinate system** — do not change the galactic coordinate convention (+Y north, +X anti-core, +Z toward viewer)
- **Style** — maintain the existing dark void aesthetic; Cormorant Garamond + Space Mono font pairing is intentional
- **Comments** — preserve the ═══ section banner style for new code sections

## Developer Workflow Rules
- Do not commit, push, merge or create branches unless I explicitly ask in the session
- Do not modify the VERSION constant in the code unless specifically asked to do so by me
- Comment extensively, on both the structure and purpose of the code - but equally important, the reason(s)  for making the change - e.g. to address an issue, or implement a specific feature or change.
- Previewing: cloud sessions can't forward a port. Push the branch and tell me the commit hash; I preview it privately before merging. (In a Codespace: static server on port 8000, private port, give me the forwarded https URL.)
- Releases: when I ask to merge, bump VERSION (Major/Minor/Patch per the Versioning section) in the release commit. Tags and branch deletion are done by me afterwards — cloud sessions can't push tags or delete branches.
- Testing before merge: no console errors; iPad landscape (1180×820) and portrait (820×1180), iPhone (390×844) and desktop (1440×900); slider visible at the bottom; drag Earth and view; How to Use opens/closes; full screen on/off; arrow and sky card correct on Jun 21, Sep 22, Dec 21, Mar 20.
