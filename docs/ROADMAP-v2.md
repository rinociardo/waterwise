# WaterWise v2.0 — requirements

Requirements only. Design, sequencing and estimates come later; nothing here
says *how*. Where a requirement changes the numbers the model produces, the
ATBD (`docs/WaterWise — Model Description (Algorithm Theoretical Basis
Document)-1.pdf`, kept locally and out of the public repo) is updated
before the code.

Status at the time of writing (6 December 2026, v1.17.0): the map is a
20 × 10 m local grid with eyeballed positions; data lives in one browser's
localStorage; the app is served from GitHub Pages.

---

## R1. Site map from the survey

- The map is drawn from the exact lot measurements: the survey plat, supplied
  as a QCAD/DXF drawing.
- The whole lot is shown, backyard included, in real units (the plat's own
  units, lot feet).
- Every plant is positioned on that map.
- Existing plant positions carry over to the new map rather than being lost.
- **Privacy:** the repository is public, so the survey plat as committed and
  as served must not expose the property's address or lot number.

## R2. Per-plant slope and solar irradiation

- Each plant has a ground slope and a solar irradiation value, the latter
  taken from the solar ray-tracing.
- Both are stored with the plant and shown in the app.

## R3. Site factors vs. learned kSite

- Slope and irradiation are correlated with each plant's learned kSite and
  with its gauge readings.
- Goal: predict a starting kSite for a new plant from its position, instead
  of seeding it from a sun-exposure label.

## R4. Sun and shade view on the site plan

- Shows sun and shade across the site plan.
- Two modes:
  - an animation across the year, at adjustable speed;
  - a chosen date (default: today), stepped hour by hour.

## R5. Notifications tab

A tab of its own, separate from Today, collecting:

- **Data-quality warnings** — e.g. plants with unsurveyed or missing
  positions, plants whose K₀ sits at the 1.0 floor, missing or fallback
  weather.
- **Model-vs-gauge discrepancies** — plants whose readings persistently
  disagree with the model.
- **Seasonal events** — dormancy start, frozen ground (start and end),
  emergence.
- **Known issues** — the open items currently recorded in the README.

## R6. One shared garden across devices

- All devices see and edit the same garden: plants, log, readings, learned
  kSite, positions and settings.
- Replaces Export JSON / Import JSON as the way to move data between devices.
- `js/sync.js` (merge logic, currently a stub with tests in
  `tests/sync-tests.js`) is the starting point.

## R7. Custom domain

- The app is served at `waterwise.rinociardo.com`.

## R8. Map editing

- Plants can be moved to their real position directly on the map.
- v1.17 already supports dragging a plant on the Map tab (the position is saved
  and survives updates). Still missing: entering a position as exact
  coordinates, which R1's survey-accurate placement needs.

## R9. Species water-use coefficient

- Each variety can carry a water-use coefficient (a Kc multiplier on daily
  use), so a high-water-need species such as the swamp rose mallow drinks more,
  rather than only tolerating less drying (its current `mad` 0.25).
- The ATBD is updated with the definition and the chosen values first; the
  code follows.

## R10. Import applies the seed merge immediately

- After Import JSON, plants added to the seed since the export appear at once,
  without a page reload. (v1.17: they appear only on the next load.)

## R11. Exports without a copy of the plant list in seedMerge

- An export carries the plant list once. The `seedMerge` summary holds only
  its counts (added / updated / removed), not a full copy of every plant.
