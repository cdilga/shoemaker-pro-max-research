# Size fit envelope — AUS/US men’s 9 to largest 12

**Added 21 Dec 2026.** Target wearer range for Shoemaker Pro Max: roughly **AUS/US men’s 9**, with **US/AUS 12 as the largest size we care about**. All dimensions below are planning estimates for an adult walking/running last with 12–16 mm length allowance, 2–4 mm width ease, a printed cupsole rim and normal lateral flare. **Measure the real last/sole outline and check it in the slicer before buying a printer.**

## Size estimates

| Size | Nominal Mondopoint foot length | Internal length (+ fit) | Outer sole footprint incl. rim/flare (est.) | 45° bounding square (no clearance) | Min. square bed for one-piece flat print (~+10 mm clearance) |
|---|---|---|---|---|---|
| **US/AUS 9** | ~270 mm (EU 42.5–43) | 283–285 mm | **~290–300 × 110–118 mm** | ~290–296 mm | **~305 mm** |
| **US/AUS 12 (largest)** | ~295 mm (EU 46.5) | 309–313 mm | **~320–330 × 122–132 mm** | ~327–337 mm | **~340 mm** |

Context: at 270 mm foot length, a 1.2M-scan retail dataset found 5th–95th percentile forefoot width 94.4–110.2 mm (mean 102 mm) — wide feet at size 9 may need the upper end of the width estimate, i.e. plan for ~120 mm outer. Width scales roughly with length for size 12.

## Printer bed fit

| Printer bed | US 9 sole flat | US 12 sole flat | Verdict for this project |
|---|---|---|---|
| 256 mm class: Bambu P3C, X2D; Prusa CORE One (~250×220) | **No** — at 45°, max length with 110 mm width ≈ 256√2 − 110 ≈ 252 mm | **No** | Coupons, uppers, small parts, smaller feet only. Cannot print a one-piece US 9+ sole flat. |
| 270 mm: Snapmaker U1 | **No** (~296 > 270) | **No** | Budget toolchanger for parts/smaller feet only. |
| 300–320 mm: Creality K2 Pro (300³), QIDI Plus5 (320×320), Bambu H2D (325×320) | **Yes** (10–25 mm spare) | **No / borderline** — a 330 mm outline wants ~340 mm at 45° | Fine for US 9–~10.5. |
| 330×320 mm: Bambu H3C, H2C; A2L | **Yes** | **Borderline** — US 12 at bed edge; 45° box ~337 mm vs 320 Y. Verify the exact outline | Best soft multi-material if you accept size 12 needs checking or a second larger printer. |
| 350–360 mm: Creality K2 Plus / Anycubic S1 Max (350³), Prusa XL+ dual (360³) | **Yes** | **Yes** — 330 + clearance fits; 45° box ~337 < 350 | Fit-safe for US 9–12; XL+ dual is the fit-safe two-material option. |
| 390 mm: QIDI Max4 (390×390×340) | **Yes** | **Yes** — generous margin | Cheapest fit-safe single-material machine for the whole range. |

## Shortlist consequence

- **Bambu P3C (A$1,899)** is a great-value 5-tool Swaptek toolchanger, but its 256 mm bed **rules it out as the sole printer** for US 9–12 one-piece soles. Use it only as a companion for uppers, TPU-on-textile panels, coupons, insoles and smaller parts.
- **QIDI Max4 (A$1,449)** is the cheapest machine that fits both US 9 and US 12 soles with margin — single nozzle, TPU ≥95A recommended (QIDI warns <85A quality suffers), 65°C chamber.
- **Prusa XL+ dual (US$2,980 dual; AU listings A$4,315–5,495)** is the fit-safe **two-material** route for the full 9–12 range (independent direct-drive Nextruders; 290°C nozzle; check soft-TPU feed via flex bypass).
- **Bambu H3C (A$3,999)** is the best soft multi-material option (75A tool, 65°C chamber, 330×320×325 mm) and fits US 9–~10.5 with margin; **US 12 is borderline** — verify the real outline, or pair it with a Max4 for the largest pair.
- Split-printing a sole with a bonded/interlocked midfoot seam is a fallback only; the join sits in the flex zone.

See [`brief.html`](brief.html) → Printers tab for the full comparison and evidence links; [`printers-hardware-multimaterial.md`](printers-hardware-multimaterial.md) and [`07-execution-workflow-budget-safety.md`](07-execution-workflow-budget-safety.md) for sources and pricing.
