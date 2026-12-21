# Whole-shoe TPU prints on Bambu H3C — good or a larp? (21 Dec 2026)

**Links checked:** the Facebook reel by **The 3D Printing Zone** (`facebook.com/share/r/1FDMvpWvdo/`, whole TPU shoe on a P3C with 2.85 mm TPU) and the YouTube Short **“I 3D printed running shoes on the Bambu Lab H3C!?”** (`youtube.com/shorts/F8GSNUYSFW0`, The 3D Printing Zone, 54 s, 10 Nov 2026). Context from the channel’s long-form **“I Tested the H2C vs H3C So You Don’t Have To”** (`youtube.com/watch?v=1SJRRpRPzQU`) and the follow-up short **“Can you run in 3D printed shoes without dying?”** (`youtube.com/shorts/5bZClPRzv6g`, 85 s, 18 Nov 2026).

## Is it real? Yes — not a larp

- The Short shows blue/yellow/black running shoes on an H3C build plate, then the creator holding them. His long-form explains they were printed with **three materials**: **TPU 75A** (2.85 mm, blue) for the soft upper and cushioning zones, **TPU 90A** (1.75 mm, black) for structure/stability, and **PLA** (yellow) as support because PLA barely sticks to TPU. He says these shoes **can’t be printed on any other printer he owns** (75A failed on Snapmaker U1, H2D and H2C). The Short highlights the **nine toolheads / nine heads**.
- The model is almost certainly **BounceBerry X** (MakerWorld model 3539336 by CloudBerry): a dual-material trainer developed specifically for H3C — TPU 75A upper/body and a higher-resilience/90A functional midsole + anti-roll structure, PLA supports. H3C profiles are listed at **80.7 h single plate / 100.7 h two plates** and custom-scalable by shoe size (290 mm example).
- **Third-party reproductions agree it works:**
  - **Fabbaloo** (hands-on H3C, Part 4): shoe of TPU 75A + 90A with PLA supports took **64.5 h**, completed perfectly, fits, “wearable”, “a bit heavy for a shoe”.
  - **CNC Kitchen** (~400 h H3C review): 2.85 mm TPU is the standout feature; printed the BounceBerry X in 75A + 90A + PLA over **two days**; “looks incredible”, “feels much closer to my first pair of Zellerfeld shoes”; also successfully printed **Recreus 60A TPU at 10 mm³/s** on the 2.85 mm tool. Noted **PLA supports at the back were hard to remove without damaging the soft 75A**, and a **full 1.75 mm TPU spool built tension and pulled filament out of a parked tool** (printer detected and paused; not a failure).
  - A Reddit user reported a 45+ h print with **2,100+ tool changes** and no toolchanger/feed faults (only a self-inflicted reload error).
- **But the creator’s own follow-up run** (“Can you run in 3D printed shoes without dying?”) shows him running outdoors in the blue shoes and ends with a **bleeding/blistered toe** (“look at that… it’s nasty”) — real-world fit/friction still bites.

## Verdict against our 600 km, custom, orthotic-friendly target

| Question | Answer |
|---|---|
| Is the printing real? | **Yes** — genuinely 3-material 75A + 90A + PLA whole running shoes on H3C, reproduced by third parties. |
| Is it a finished performance shoe? | **No** — it is a **prototype / demo / lifestyle trainer**; no rubber or cast-PU wet-grip outsole, no replaceable wear parts, no custom scan/pressure-driven last, no orthotic slot, likely heavy (Fabbaloo), 45–100 h/pair, and the creator’s own run ended in a bleeding toe. No 600 km durability data. |
| Adopt or not? | **Adopt the machine and the design patterns; do not adopt whole-shoe single-process TPU as the final architecture.** |

## What to adopt into Shoemaker Pro Max

1. **Printer confirmation — Bambu H3C leads the single-machine shortlist** (already our pick after the US 9–12 diagonal correction): 330×320 bed fits US 9–12 diagonally, 9 toolheads, dedicated **2.85 mm tool** for TPU 75A (and 60A per CNC Kitchen), AMS 3H drying, near-zero purge. The whole-shoe prints are strong evidence the multi-tool soft-TPU path is reliable over 2,100+ tool changes.
2. **Material set for printed soft parts:** add **TPU 75A (2.85 mm)** and trial **Recreus 60A** (2.85 mm, 10 mm³/s claim) as comfort/cushioning and upper-cage materials; keep **90A/95A** for structure/rails/outsole skins, **64–68D/PA12-CF** for heel counters/shanks, **PLA** as release support.
3. **Dual-soft-material zoning pattern (BounceBerry X):** soft 75A upper/skin with local sparse infill + harder 90A midsole ribs/cage. Use this for (a) our **printed upper/cage experiments**, (b) **recovery slides / sandal prototypes**, and (c) a **benchmark whole-shoe prototype** scaled to the wearer’s US 9 last; compare mass, comfort, heel slip and wear against our hybrid cupsole plan. Keep sole-only prints (20–55 h) for iteration — don’t burn 80–100 h per experiment.
4. **Support/geometry lessons:** design self-supporting overhangs (≤45°) and avoid PLA supports on thin 75A heel/back panels, or add breakaway tabs; where supports are needed, place them away from high-flex soft zones. Dry TPU thoroughly (70 °C/8 h; AMS 3H dry up to 85 °C), store <20% RH, and manage full-spool tension on 1.75 mm TPU bypass (CNC Kitchen’s parked-tool pull-out) — use partly used spools or low-drag feed for long jobs.
5. **Run a BounceBerry X benchmark:** download the MakerWorld model, print the US 9-compatible profile on the H3C (or commission someone with one), and log mass, stack/drop, heel slip, comfort RPE, outsole wear and wet grip over 50–100 km. It becomes the open-source “what whole-print TPU can do” control — not the final product.

## What not to adopt (and why)

- **Whole-shoe TPU as the 600 km product:** the outsole is printed TPU, not replaceable rubber/cast PU → worse wet grip/abrasion and no renewable wear zones; the 75A upper walls are thin and rub-prone (creator’s bleeding toe, hard-to-remove supports); no published 600 km fatigue/cushioning retention; likely heavier than our ≤290 g target; 45–100 h/pair is far slower than our 20–55 h sole-only + upper workflow.
- **No custom data in the stock model:** BounceBerry X scales by size, not a per-foot scan/last or pressure-map-driven density field. Our edge remains: real scan + callipers + pressure mapping + independent left/right lasts, removable orthotic/contoured footbed, weight/load-tuned graded lattice, replaceable rubber heel/toe pods and a logged 600 km protocol.
- **Printed-only structure for heel lock:** add a deliberately shaped 64–68D printed or thermoformed heel counter + gusseted tongue rather than relying on the printed lattice upper’s compliance.

**Bottom line:** The Short is **real and impressive**, and it meaningfully de-risks our H3C + 2.85 mm TPU choice — adopt the H3C, the 75A/60A material options and the 90A-cage + 75A-soft zoning pattern, plus print a BounceBerry X benchmark. But it is **not** the shoe that beats FIZO or our 600 km spec, because it lacks a real rubber/PU outsole, custom scan-driven last, orthotic footbed, replaceable wear parts and documented durability. Our hybrid cupsole still wins on the things that matter; now we can use whole-shoe 75A/90A prints as a fast(ish) upper/cage prototype and control.

## Sources
- YouTube Short (H3C running shoes): https://youtube.com/shorts/F8GSNUYSFW0
- Long-form H2C vs H3C review/transcript: https://www.youtube.com/watch?v=1SJRRpRPzQU
- Follow-up Short (running test): https://youtube.com/shorts/5bZClPRzv6g
- Facebook reel (P3C whole shoe): https://www.facebook.com/share/r/1FDMvpWvdo/
- BounceBerry X model: https://makerworld.com/en/models/3539336-bounceberry-x-a-dual-material-print-trainer
- CNC Kitchen H3C review (Nov 3 2026): https://www.cnckitchen.com/blog/bambu-lab-h3c-review
- Fabbaloo hands-on H3C Part 4 (Nov 3 2026): https://www.fabbaloo.com/news/hands-on-with-the-bambu-lab-h3c-3d-printer-part-4
- Bambu Lab H3C TPU printing guide (1.75 vs 2.85 mm, supported grades): https://wiki.bambulab.com/en/h3c/manual/tpu-printing-guide
- Reddit H3C shoe report (summary): https://titan-3d.ru/news/kak-bambu-lab-h3c-izmenil-moiu-3d-pechat-osobenno-tpu
