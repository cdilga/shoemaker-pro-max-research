# Size fit envelope — AUS/US men’s 9 to largest 12

**Updated 21 Dec 2026 (diagonal correction).** Target wearer range for Shoemaker Pro Max: roughly **AUS/US men’s 9**, with **US/AUS 12 as the largest size we care about**. Dimensions are planning estimates for an adult walking/running last with 12–16 mm length allowance, 2–4 mm width ease, a printed cupsole rim and normal lateral flare. **Measure the real last outline and check it in the slicer (with brim, prime tower and exclusion zones) before buying a printer.**

## Method note: rotate the sole ~45°, don’t use the rectangle bound

A full rectangle of 300 × 118 mm needs ~296 mm square at 45° — far too pessimistic. A **tapered, rounded sole outline** fits a much smaller square when rotated ~45° so its long axis lies along the bed diagonal. Computed on realistic sole width profiles (and stress-tested with a rounded “stadium” outline):

- **US 9** (~290–300 × 110–118 mm outer): minimum square ≈ **230–247 mm** (typical sole ~230–239; rounded stadium up to ~247).
- **US 12** (~320–330 × 122–132 mm outer): minimum square ≈ **263–274 mm** (typical ~263–266; rounded stadium ~272).

Rotating in the XY plane keeps layers flat, so strength/anisotropy are unchanged. It is not a Z tilt.

## Size estimates

| Size | Nominal Mondopoint foot | Internal length (+ fit) | Outer sole footprint incl. rim/flare (est.) | Min. square bed rotated ~45° (tapered outline) | Min. bed placed flat |
|---|---|---|---|---|---|
| **US/AUS 9** | ~270 mm (EU 42.5–43) | 283–285 mm | **~290–300 × 110–118 mm** | **~230–247 mm** | ~300 mm |
| **US/AUS 12 (largest)** | ~295 mm (EU 46.5) | 309–313 mm | **~320–330 × 122–132 mm** | **~263–274 mm** | ~330 mm |

Context: at 270 mm foot length, a 1.2M-scan retail dataset found 5th–95th percentile forefoot width 94.4–110.2 mm (mean 102 mm) — wide feet at size 9 may need the upper width estimate. Width scales roughly with length for size 12.

## Printer bed fit (diagonal-aware)

| Printer bed | US 9 sole, rotated ~45° | US 12 sole, rotated ~45° | Verdict for this project |
|---|---|---|---|
| 250×220: Prusa CORE One (non-L) | **No** — short side 220 < ~230–240 | **No** | Too narrow even diagonally |
| 256×256: Bambu P3C, X2D | **Yes, tight** — ~230–247 in 256 leaves ~5–13 mm/side; check brim + prime tower | **No** — needs ~263–274 | **US 9 only** diagonally; not the US 12 machine |
| 270×270: Snapmaker U1 | **Yes** — ~12–20 mm/side spare | **No / too tight** — 0–7 mm total | US 9 yes; don’t plan US 12 on it |
| 300³–330×320: K2 Pro (300³), QIDI Plus5 (320×320), H2D (325×320), **H3C / H2C (330×320)**, A2L (330×320) | **Yes** | **Yes** — ~263–274 mm square leaves ~25–55 mm total; 300 mm K2 Pro is tightest (~26–37 mm) | **H3C fits US 9–12** one-piece diagonally (a typical 320 mm outline also fits flat along the 330 mm X axis) |
| 350–360: K2 Plus / S1 Max (350³), **Prusa XL+ dual (360³)** | **Yes** | **Yes** — flat along an axis with ~20+ mm margin | Fit-safe for US 9–12; XL+ dual is the fit-safe two-material option |
| 390: **QIDI Max4** (390×390×340) | **Yes** | **Yes** — generous flat fit | Cheapest fit-safe single-material machine for the whole range |

## Shortlist consequence

- **Bambu P3C (A$1,899)** — a tapered US 9 sole **can** be printed diagonally in its 256 mm bed, but with only ~5–13 mm per side: verify the real outline, keep brim small and place the prime tower in a corner pocket. **US 12 does not fit.** If the project only needs US 9, it is the best-value 5-tool multi-material option; for 9→12 it cannot be the only printer.
- **Bambu H3C (A$3,999)** — **fits the whole 9–12 range diagonally** in its 330×320 bed; best soft multi-material (dedicated 2.85 mm TPU tool to 75A, 65°C chamber, 9 tools). Single-machine pick.
- **Prusa XL+ dual (US$2,980 dual; AU listings A$4,315–5,495)** — fits US 9–12 flat with margin; independent direct-drive Nextruders; 290°C nozzle; check soft-TPU feed via flex bypass.
- **QIDI Max4 (A$1,449)** — cheapest fit-safe single-material machine (flat fit for all sizes; 390 mm bed; TPU ≥95A recommended).
- **Snapmaker U1 / Bambu X2D** — US 9 diagonally only (U1 roomier); good budget coupon/upper machines, not US 12.

See [`brief.html`](brief.html) → Printers tab; [`printers-hardware-multimaterial.md`](printers-hardware-multimaterial.md) and [`07-execution-workflow-budget-safety.md`](07-execution-workflow-budget-safety.md) for sources and pricing.
