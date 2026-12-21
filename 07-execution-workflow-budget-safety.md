# 07 — Practical End-to-End Execution: Workflow, Budget, Build Plan, Safety, Assembly & Iteration

**Track:** Practical execution, from idea to a 600 km custom multi-material shoe
**Date:** 21 Dec 2026 · **Region focus:** Australia (AUD), with USD for reference
**FX used:** 1 USD ≈ A$1.53 (AUD/USD traded about 0.645–0.66 in Dec 2026; [FXStreet](https://www.fxstreet.com/news/australian-dollar-goes-through-065-to-a-13-month-low-202612142218), [BestExchangeRates](https://bestexchangerates.com/rates/aud-to-usd?amount=1&side=ccy2))
**Confidence legend:** ✅ checked against a cited source in Dec 2026 · ⚠️ estimate or engineering judgement, not checked · ❓ sources conflict or the claim is unverified

---

## 0. The one-paragraph answer

Most of a sole's zoning can come from **one TPU and its geometry**: lattice or infill density, wall count and thickness. Adding more materials comes second. Start with a single, well-dried TPU 90–95A on a reliable enclosed printer. Learn the full loop on flat coupons first, then a sandal, then a cupsole with a bought or strobel-lasted upper. Add a second and third material only once single-material soles survive a 100 km wear test. Those extra materials would be a soft 75–85A or foaming TPU for comfort zones, a stiff PA-CF or TPU-CF/GF plate, and a PLA support interface.

The printer that best fits this plan as of Dec 2026 is a **Bambu Lab P3C** (A$1,899, AMS Combo) or an **H3C** (A$3,999). Both are Swaptek toolchangers with a dedicated **2.85 mm flexible tool rated down to 75A** ([3Dnatives](https://www.3dnatives.com/en/bambu-lab-h3c-03112026/), [Core Electronics P3C](https://core-electronics.com.au/bambu-lab-p3c-ams-combo.html)). Soft TPU cannot be fed reliably through AMS-style single-nozzle swappers ([Bambu wiki](https://wiki.bambulab.com/en/ams/manual/ams-2-pro-ams-ht-faq)), so a toolchanger is the right hub.

Materials cost only about **A$40–90 per pair**. The real costs are your iteration time, at **20–60 printer-hours per pair**, and wear testing. For the 600 km target, plan the shoe around replacing the outsole and insole, and treat the midsole as the part that sets its life.

---

## 1. Stage-by-stage workflow (idea → 600 km shoe)

| # | Stage | Key outputs | Tools / methods | Typical time per iteration | Pass/fail gate before moving on |
|---|---|---|---|---|---|
| 1 | **Measure / scan feet + pressure** | Weight-bearing and non-weight-bearing scans of both feet, foot length/width/girth tape measurements, a plantar pressure map, gait video | Free in-store Volumental scan (The Athlete's Foot, 145 AU/NZ stores; [Volumental](https://volumental.com/blog/customer-story-the-athletes-foot-leverages-fit-technology-to-increase-sales-and-nps)); phone TrueDepth apps; structured-light scanner (Revopoint POP 3 Plus ~US$557, MetroY ~US$1,095 list, [Revopoint](https://www.revopoint3d.com/TCT_Asia_2026_explore)); foam impression box; pressure from a podiatrist clinic plate or Moticon OpenGo (€1,495/pair plus licences, [Moticon](https://www.moticon.de/moticon-launches-next-generation-opengo-sensor-insole)) | 1–2 days | Repeat scans agree within ±2 mm on length/width (⚠️ suggested tolerance) |
| 2 | **Design last / fit model + insole** | Last solid with toe allowance (~10–15 mm ⚠️), heel-cup and arch geometry, insole/orthotic shape | Morph a base last to the scan (Rhino+Grasshopper, Blender, Fusion); print the last in PLA | 1–3 days | A PLA "fit template", a sole outline plus heel cup, feels right standing |
| 3 | **Design sole** | Zone map (heel crash pad, midfoot stability, forefoot propulsion, outsole wear zones), parametric thickness, lattice/infill per zone, rim/stitch channel | Fusion/Rhino for the shell; zones as slicer modifier meshes (pragmatic) or explicit TPMS lattices (nTop/Grasshopper) | 2–5 days | Printable with only light support; all walls ≥1.5–2 mm ([Snapmaker](https://www.snapmaker.com/blog/how-to-3d-print-shoes/)) |
| 4 | **Simulate / FEA** | Stiffness of each zone under 2.5–3× body weight at the heel and forefoot (⚠️ typical running peak loads), strain hotspots | Homogenised lattice blocks in PrePoMax/CalculiX or FEBio (hyperelastic, free). Ogden fits of TPU lattices exist in the literature ([PMC9654194](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9654194/)) | 1–3 days | Predicted deflection within ±25% of coupon tests. Calibrate FEA *to coupons*, never the other way round |
| 5 | **Coupons & micro-tests** | 40×40×20 mm lattice cubes for each zone recipe, peel strips, outsole abrasion blocks | Durometer, ball-drop rebound, compression on a DIY rig, fatigue cycles, peel tests (see §6) | 1–2 weeks | Each zone hits its target stiffness and survives ≥100k fatigue cycles without strut cracks |
| 6 | **Print multi-material sole** | Left and right soles | Toolchanger: TPU 90–95A body, 75–85A/foam comfort zones, PA-CF or TPU-CF plate, PLA support interface | 1–3 days of printer time | Mass within ±5% of the slicer estimate, no visible under-extrusion, dimensions within ±1 mm |
| 7 | **Make / obtain upper** | Upper sewn to a strobel sock (slip-lasted), or a cut-and-sew/knit upper | Buy engineered mesh; walking-foot or post-bed sewing machine; or cannibalise a donor shoe upper for the first builds | 2–5 days | Upper fits the last without wrinkles |
| 8 | **Assemble** | Bonded and stitched shoe | Cupsole rim with a stitch channel, contact cement plus primer, sole press or vacuum bag, heel counter, removable insole | 1 day plus 24–72 h cure | Peel test on matching coupons ≥4 N/mm (❓ commonly quoted safety-footwear minimum; see §6) |
| 9 | **Fit & gait check** | Notes on comfort, hotspots, video gait, pressure re-map | 5 km walk, then 5 km run, slow-motion video, pressure insole if available | 1 week | No hotspots or numbness; gait asymmetry no worse than in the control shoe |
| 10 | **Wear test** | Logged checkpoints to 600 km | Protocol in §7 | 2–4 months | Meets the kill/continue criteria in §7 |
| 11 | **Repair / replace** | New outsole, insole, laces, rebond | Designed-in replaceable outsole and insole | 1 day | Repaired shoe passes stage 9 again |

**Loop structure:** run stages 5 and 6 many times, cheaply, before running 8–10. The most common amateur failure is going straight from CAD to a whole shoe. Each failed whole-sole print costs about 20–60 h of printer time and 0.5 kg of TPU, and a bad result tells you little about which zone was wrong.

---

## 2. Cost analysis

### 2.1 Printers (Dec 2026 shortlist for this task)

| Printer | Price | Multi-material architecture | Soft TPU handling | Fit for shoes |
|---|---|---|---|---|
| **Bambu Lab P3C AMS Combo** | A$1,899 inc GST ([Core Electronics](https://core-electronics.com.au/bambu-lab-p3c-ams-combo.html)); from US$1,149 ([EFTM](https://eftm.com/2026/11/bambu-lab-unveils-p3c-and-ams-3p-for-more-affordable-mult-toolhead-printing-283970)) | 7-dock Swaptek toolchanger, ships with 5 tools; 256×256×256 mm | Two open docks take a **2.85 mm TPU tool**; the Complete combo includes TPU 75A ([search summary of EFTM/All3DP](https://all3dp.com/4/bambu-lab-launches-the-p3c-the-bambu-lab-toolchanger-most-of-you-will-actually-buy/)) | ✅ **Best value hub.** 256 mm fits a ~US11 sole diagonally (⚠️ check your length) |
| **Bambu Lab H3C AMS Combo** | US$2,499; **A$3,999** inc tax ([3Dnatives](https://www.3dnatives.com/en/bambu-lab-h3c-03112026/)) | 9 tools; 330×320×325 mm; 350 °C; tool change in under 6 s | FlexFeed 2.85 mm path, TPU down to **75A** | ✅ **Best single machine**: both soles side by side, CF tools, mixed nozzle sizes |
| Bambu Lab H2C | A$3,399–3,699 ([Core Electronics](https://core-electronics.com.au/bambu-lab-h2c-ams-combo.html)) | Vortek, 6 hotends plus main nozzle | Soft TPU still via bypass/AMS HT | Superseded by the H3C for this task |
| Bambu Lab H2D | ~A$2,500–3,100 ([Core Electronics](https://core-electronics.com.au/bambu-lab-h2d-3d-printer-machine-only.html)) | Dual nozzle | TPU 85A only via external spool or AMS HT ([MatterHackers](https://www.matterhackers.com/store/l/bambu-lab-tpu-85a-filament/sk/MHJLUT9S)) | OK for 2 materials (e.g. TPU + PLA support) |
| Bambu Lab X2D | US$649 / A$1,049 ([Tom's HW](https://tomshardware.com/3d-printing/bambu-lab-x2d-review), [Core](https://core-electronics.com.au/bambu-lab-x2d-machine-only.html.plain.md)) | Dual nozzle; auxiliary nozzle is Bowden-fed | Primary nozzle takes TPU; auxiliary prints PLA supports | ✅ **Budget entry**: single-TPU soles with clean PLA supports |
| Snapmaker U1 | US$999 RRP; A$1,299 at JB Hi-Fi ([JB Hi-Fi](https://www.jbhifi.com.au/products/snapmaker-u1-3d-printer)) | 4-toolhead changer | Tested ≥90A; <90A still being evaluated ([MatterHackers](https://www.matterhackers.com/store/l/snapmaker-u1-3d-printer/sk/MHY30MK1)) | Proven shoe case study: 41 h, 704 g ([Snapmaker](https://www.snapmaker.com/blog/how-to-3d-print-shoes/)) |
| Prusa CORE One+ INDX (4-tool) | US$1,999 assembled / US$1,699 kit ([Prusa](https://www.prusa3d.com/en/product/prusa-core-one-gen-2-indx-8-tool/)) ❓ prices vary between sources | Bondtech INDX toolchanger | Good direct drive; check soft-TPU tool support | Strong open-ecosystem alternative |
| Bambu P2S Combo | US$799 ([Hackster](https://www.hackster.io/news/bambu-p2s-details-are-here-661b3d65f99e)) | Single nozzle + AMS | Soft TPU must bypass the AMS | Only for single-material TPU soles |

Note on the owner's "p3c": the **Bambu Lab P3C is a real product launched in Nov 2026**, not a typo. It is the recommended starter hub. Qidi says the Plus4 is discontinued ([GoodPrints3D](https://www.goodprints3d.com/blogs/3d/guide-prusa-core-one-l-vs-qidi-plus4)), so avoid it for a long project.

### 2.2 Consumables and materials

| Item | Price (AUD unless noted) | Notes |
|---|---|---|
| Bambu TPU 85A, 1 kg | A$77.87 ([PB Tech AU](https://www.pbtech.com/au/product/INKBAM0167/Bambu-Lab-TPU-85A-Filament---Flesh-with-Reusable-S)) | Not AMS-compatible |
| Bambu TPU 90A / generic TPU 95A, 1 kg | ~A$35–75 ⚠️ | Generic 95A is the cheapest learning material |
| Siraya Flex TPU Air 65–82A (foaming), 1 kg | US$44–50 ≈ A$67–77 ([MatterHackers](https://www.matterhackers.com/store/l/siraya-tech-flex-tpu-air-65a-82a-filament/sk/M1R9XV5N)) | Hardness set by temperature; ~65A at ~270 °C ([Siraya TDS](https://siraya.tech/pages/siraya-tech-flex-tpu-air-tds)). See the safety note in §8 |
| colorFabb varioShore TPU (foaming), 700 g | ~US$48–70 ≈ A$75–110 ([3DJake](https://www.3djake.com/colorfabb/varioshore-tpu-black?sai=8098)) | colorFabb lists shoe soles as a use ([colorFabb](https://support.colorfabb.com/hc/en-150/articles/360003021858-VarioShore-TPU)) |
| Bambu PAHT-CF, 1 kg | A$145 ([Core Electronics](https://core-electronics.com.au/bambu-lab-black-paht-cf-filament-with-spool-1kg.html)) | Dry 80 °C for 12 h ([Bambu via search](https://www.3dprintergear.com.au/bambu-lab-paht-cf-carbon-fibre-nylon-1kg-spool)) |
| PLA (support interface), 1 kg | ~A$25–35 ⚠️ | TPU barely adheres to PLA, so it peels off cleanly ([Hackaday](https://hackaday.com/2026/08/24/straight-talk-on-3d-printing-footwear-at-home/)) |
| Hardened steel nozzles/tools | ~A$20–60 each, or ~A$100–220 per tool-changer PrintTool ⚠️ | A hardened nozzle survived 2.5 kg of CF/GF filament ([Make](https://makezine.com/article/digital-fabrication/3d-printing-workshop/carbon-fiber-filament-ruins-nozzles/)); brass gouged after 250 g |
| Filament dryer (AMS HT or standalone) | A$232–238 for AMS HT ([West3D](https://west3d.com/en-au/products/bambu-lab-ams-ht-automatic-material-system)); standalone A$60–150 ⚠️ | AMS HT dries at up to 85 °C, but TPU uses its bypass |

### 2.3 Per-pair material estimate (US men's 9–10, running sole)

Geometry assumptions (⚠️ engineering estimate):
- Footprint about 190 cm², average stack about 28 mm, so the bounding volume is about 450 cm³ per shoe.
- Midsole lattice at 20–30% relative density gives 90–135 cm³ of solid.
- Outsole is 3 mm solid over about 150 cm².
- TPU density is about 1.2 g/cm³.
- This agrees with Creality's figure of 200–300 g per shoe, or 400–500 g with supports ([Creality](https://forum.creality.com/t/shoes-printing-white-paper-part-2/21931)).

| Component (pair) | Grams | A$/kg | A$ |
|---|---|---|---|
| Midsole TPU 90–95A plus walls | 260–360 | 40–78 | 10–28 |
| Comfort zones / foaming TPU | 40–80 | 70–110 | 3–9 |
| Outsole TPU 95A or 64D (or rubber sheet, below) | 100–130 | 40–78 | 4–10 |
| Plate / shank PA-CF or TPU-CF | 30–50 | 145 | 4–7 |
| PLA supports + interface | 30–150 | 30 | 1–5 |
| Toolchanger purge / prime waste | 5–30 | mixed | 1–2 |
| Single-nozzle AMS swaps instead | **+100–400 g** of purge ⚠️ | | +5–25 |
| **Sole materials total** | **~470–800 g** | | **~A$23–61** |
| Adhesive, primer, thread, laces, insole top cover | | | 10–25 |
| Upper (mesh/lining/foam, cut-and-sew) | | | 20–60 |
| **Complete pair, materials only** | | | **~A$55–145** |

Optional rubber outsole: Vibram Super Newflex 4 mm sheet ~€87 ([Extremtextil](https://www.extremtextil.de/en/vibram-rubber-sheet-supernewflex-8868-4mm-black.html)); generic 3 mm soling ~US$13 ([Walmart](https://www.walmart.com/ip/17516056891)). One sheet usually covers 1–2 pairs (⚠️).

**Print time:** soft TPU runs at about 2–4 mm³/s on most hotends and 95A at about 6–12 mm³/s (⚠️ typical community values). About 200 cm³ per shoe works out to **≈10–28 h per shoe, 20–55 h per pair**. Snapmaker's U1 hybrid shoe took 41 h 21 m for 704 g, and a clog set took 2 d 4 h for 790 g ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-clogs/)). The H3C's 2.85 mm flex path claims 3–5× more TPU flow ([3Dnatives](https://www.3dnatives.com/en/bambu-lab-h3c-03112026/)) ❓; that would cut times sharply if it holds true.

### 2.4 Measurement, software, workshop

| Category | Options & prices | Recommendation |
|---|---|---|
| Foot scan | TAF/Volumental in-store: free; phone TrueDepth apps (Foot ID, Podform3D, Structure Capture): free–low cost, accuracy unvalidated ([App Store](https://apps.apple.com/us/app/3dfootscan/id6443449305)); Revopoint POP 3 Plus ~A$850, MetroY ~A$1,400–1,700 | Start with the free store scan plus a phone scan plus a tape measure. Buy a structured-light scanner at the $3k tier |
| Pressure | Podiatry/biomech clinic session ~A$100–250 ⚠️; Moticon OpenGo €1,495 ≈ A$2,700 plus software ([Moticon](https://www.moticon.de/moticon-launches-next-generation-opengo-sensor-insole)); DIY FSR insole ~A$50–150 in parts ⚠️ (qualitative only) | Clinic session first; Moticon at the $10k tier, since in-shoe pressure in *your* shoe is the real validation |
| CAD | Fusion personal: free for revenue under US$1k/yr, 3-year terms, limited export ([Autodesk](https://www.autodesk.com/products/fusion-360/personal.html)); Blender/FreeCAD free; Rhino 8 + Grasshopper ~US$995 ⚠️ | Fusion or Rhino for the shell; Grasshopper for last morphing and lattices |
| Lattice | Slicer modifiers (free); nTop Preview free with limits ([nTop](https://support.ntop.com/hc/en-us/articles/6022955299091-nTop-Licensing-Options)); paid nTop is enterprise-priced | Slicer modifiers and infill first |
| FEA | PrePoMax/CalculiX free, Windows ([PrePoMax](https://prepomax.fs.um.si/downloads/)); FEBio free (hyperelastic); Abaqus Learning Edition (node-limited) | FEBio or CalculiX on homogenised blocks |
| Slicer | Bambu Studio / OrcaSlicer / PrusaSlicer, all free | Orca or Bambu Studio for modifier-mesh zoning |
| Durometer | Shore A digital A$180–750 (Hoffmann ~US$130, Checkline HP US$445; [Hoffmann](https://www.hoffmann-group.com/US/en/hus/p/495002-A), [Checkline](https://checkline.com/durometers/HP%20Series)) | ~A$200 unit plus a homemade stand. ASTM D2240 readings below 20 or above 90 are unreliable |
| Sewing | Juki DU-1181N walking foot ~US$1,350–1,650 new, US$750 used ([Meissner](https://meissnersewing.com/products/juki-du-1181n-walking-foot-industrial-sewing-machine-with-table-and-servo-motor-table-comes-assembled)); a post-bed machine is better for 3D uppers (used A$1,000–2,500 ⚠️) | Used walking foot at $6k; post-bed later |
| Knitting | Kniterate: US$7,499 at its 2017 launch, prices have risen since ([Core77](https://www.core77.com/posts/64979/guides)); Silver Reed SK840 domestic ~£1,350 | Outsource knit or buy mesh in year 1 |
| Adhesives | Renia Colle de Cologne + Rehagol primer (grafted polychloroprene; TR/PU/PVC rated, [Algeos](https://www.algeos.com/company-news/post/algeos-product-guides/renia-contact-adhesive-advice)); Barge All-Purpose; Aquaseal FD (urethane) for repairs | ~A$80–150 for a starter kit ⚠️ |
| Heat-activated film | Bemis Sewfree and Covestro TPU hot-melt films ([Bemis guide](https://www.bemisworldwide.com/wp-content/uploads/2023/07/Bemis_Sewfree_SelectorGuide_05_2023.pdf)); small heat press A$250–600 ⚠️ | For seam-free upper overlays and reinforcement |
| Hand tools | Lasting pliers, awls, skiving knife, heat gun, clamps, last (printed PLA) ~A$150–300 ⚠️ | Essential |
| Safety | HEPA+carbon enclosure filter or exhaust A$150–500; A1P2 respirator A$60–120; nitrile gloves; safety glasses; smoke alarm; CO2/dry-powder extinguisher ⚠️ | Mandatory from day 1 |

### 2.5 Tiered shopping lists (AUD)

| Budget | Buy | What it unlocks |
|---|---|---|
| **~A$1,500** | Bambu X2D (A$1,049) *or* Snapmaker U1 (A$1,299); standalone dryer; 3× TPU 95A + 1× TPU 85A + 1× PLA; Shore A durometer (~A$200); digital calipers; free store scan; Fusion/Orca; contact cement + primer; P2 mask, gloves, glasses | Single-TPU soles zoned by **geometry only**, with clean PLA supports; coupon testing; sandals and slides; resoling a donor shoe with a printed midsole |
| **~A$3,000** | **Bambu P3C AMS Combo (A$1,899) + 2.85 mm TPU tool + hardened tool**; PAHT-CF + foaming TPU; enclosure filtration or exhaust; Revopoint POP 3 Plus (~A$850) or a clinic pressure session; DIY compression/fatigue rig (A$300–600 ⚠️: load cell, linear actuator, Arduino) | **True multi-material soles** (3–4 materials, near-zero purge); your own scans; repeatable stiffness and fatigue data |
| **~A$6,000** | **Bambu H3C (A$3,999)** instead of the P3C, *or* P3C plus a second printer (X2D/P2S) for parallel TPU coupons; MetroY-class scanner; used walking-foot or post-bed sewing machine; heat press + TPU hot-melt film; lasting tools; vacuum-bag sole press | Both soles in one job; CF plates; cut-and-sew and strobel uppers; true cupsole assembly; 2× throughput |
| **~A$10,000** | Add Moticon OpenGo (~A$2,700+); ventilated workshop extraction; post-bed machine; test-rig upgrades (cycling at 2–3 Hz, ball-drop rebound camera); a bureau MJF TPU midsole for comparison | In-shoe pressure validation; data-driven tuning of each zone; benchmarking FDM against an industrial process |
| Beyond | Kniterate or a used industrial flat knitter; HP MJF or SLS run through a bureau for small batches | Knit uppers; consistent production soles |

### 2.6 Outsourcing soles

- **HP MJF TPU 88A** (Estane 3D TPU M88A / BASF Ultrasint TPU01) is the industrial midsole-grade powder. You can get instant quotes via Craftcloud/HP ([Craftcloud](https://craftcloud3d.com/en/material-guide/estane-3d-tpu-m88a)), Xometry, JLC3DP and PCBWay.
- No published per-cm³ rate exists. JLC3DP's FDM TPU starts at US$3 ([JLC3DP](https://jlc3dp.com/help/article/tpu)), and PCBWay cut TPU prices by up to 80% ([All3DP](https://all3dp.com/4/pcbway-slashes-flexible-tpu-printing-prices-by-up-to-80/)).
- ⚠️ My estimate for one lattice midsole in MJF TPU is about **US$60–250 per shoe**, depending on bureau and finish. MJF pricing scales with part volume and bounding box. Get a real quote with your STL.
- Use a bureau for **benchmark parts**, not for iteration. The 1–3 week turnaround kills the learning loop.
- Fully outsourced 3D-printed shoes exist commercially: Zellerfeld sells at US$149–189 ([3DPrinting.com](https://3dprinting.com/news/sean-wotherspoon-partners-with-zellerfeld-to-launch-3d-printed-footwear-collection/)), and its June 2026 Volumental tie-in feeds foot scans into printing ([3DPrint.com](https://3dprint.com/323572/3d-printed-footwear-moves-closer-to-the-mainstream/)). They make a useful baseline to buy and wear-test.

---

## 3. Practical TPU printing at shoe scale

| Topic | Practice | Why / source |
|---|---|---|
| **Orientation** | Print the sole **flat, outsole on the bed**. Layers then sit parallel to the ground, so compression acts across layers, flex bending is in-plane, and the tread prints crisp with no supports. Toe spring or rocker curves need PLA support under the toe and heel. Keep footbed contours shallow, or print the insole separately. Creality's alternative of heel down, toe up is only for whole-shoe prints ([Creality](https://forum.creality.com/t/shoes-printing-white-paper-part-2/21931)) | Interlayer bonds are the weak direction; peel/shear along layers is the main failure |
| **Supports** | Use **PLA support interface** for TPU, with 0–0.2 mm Z gap and tree supports only where needed. **Avoid PETG** next to TPU, because it bonds strongly to flex filaments ([Hackaday](https://hackaday.com/2026/08/24/straight-talk-on-3d-printing-footwear-at-home/)) ❓ one commenter reports clean removal on TPU-GF. Same-TPU supports fuse and are "a nightmare" to remove ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-clogs/)). PVA/BVOH soluble supports work but are costly and moisture-sensitive | Material pairs with poor adhesion give clean interfaces |
| **Bed adhesion** | TPU over-sticks to smooth PEI. Use textured PEI or a glue-stick release layer, and a 50–60 °C bed. Let it cool, flex the plate, and wick IPA under the edge ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-clogs/)) | Avoids tearing the outsole or the PEI |
| **Speed / flow** | Soft TPU: 20–40 mm/s outer walls ([Snapmaker](https://www.snapmaker.com/blog/how-to-3d-print-shoes/)). Run a max-volumetric-speed test for each spool. **Turn dynamic flow calibration off** for TPU and feed it by hand ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-clogs/)). Above ~50 mm/s Creality saw under-extrusion and interlayer cracks | Most TPU failures come from going too fast, not from the material |
| **Retraction / stringing** | Retraction off or ≤0.5–1 mm; avoid crossing perimeters; no Z-hop. If it strings, dry the spool first, then drop the temperature 5 °C at a time | Wet TPU strings and bubbles |
| **Temperature** | Run temperature towers for each spool. Typical TPU range is 210–235 °C. Foaming TPUs run hotter to foam, about 250–270 °C (Siraya). Creality saw interlayer cracking at 195–200 °C | Hotter gives stronger layers but more fumes (see §8) |
| **Layer height** | 0.2 mm with a 0.4 nozzle is standard. A 0.6 nozzle at 0.25–0.3 mm is stronger and faster for 95A midsoles ⚠️. Fatigue cracks start at layer notches, so prefer fewer, well-fused layers with more walls (2–3) | Snapmaker and the community converge on 0.2 mm |
| **Infill / lattice** | Gyroid at ~10–25% for cushioning and triangle/cubic for firm zones, assigned per zone with **modifier meshes** ([Snapmaker U1 case: 10/15/18/25%](https://www.snapmaker.com/blog/how-to-3d-print-shoes/)). Change density in small steps (±3%), because pattern matters more than density ([Hackaday](https://hackaday.com/2026/08/24/straight-talk-on-3d-printing-footwear-at-home/)). Explicit beam lattices bridge poorly in FDM; prefer TPMS (gyroid/Schwarz) sheets | Modifier meshes give fast iteration without any new CAD |
| **Drying & storage** | TPU at ~70 °C for 6 h before printing, then **print straight from a dryer box** ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-clogs/)). PA/PAHT-CF at 80 °C for 12 h. Store in sealed bins with desiccant below 20% RH ⚠️ | A 40-hour print outlasts the spool's moisture stability |
| **Nozzle wear** | CF/GF (PA-CF, TPU-GF) only through hardened steel or tungsten carbide. Hardened steel is fine at hobby volumes ([Bambu forum](https://forum.bambulab.com/t/fiber-filaments-and-nozzle-longivity/244771)) | Brass gouges within ~250 g |
| **PA-CF warping** | Enclosed chamber, brim, slow cooling; anneal according to the TDS. Small plates and shanks warp less than long thin ones. Add 0.3–0.5% scale compensation if needed ⚠️ | Nylon shrinks; TPU barely warps |
| **Multi-material purge** | Toolchangers: prime tower only, a few grams per job. Single-nozzle AMS: **purge for each colour change**, which can match the part's mass across hundreds of layers, and soft TPU cannot go through the AMS anyway. A TPU/PA mix in one nozzle contaminates both | A decisive reason to choose a toolchanger |
| **Material interfaces** | TPU of different hardness bonds well to TPU. Interlock TPU and PA-CF mechanically (dovetails, through-holes, a wrapped plate), because the chemical bond is weak ⚠️ | Delamination at hard/soft boundaries is the classic failure |
| **Calibration** | For each spool: temperature tower → max volumetric flow → flow ratio (wall-thickness check; Creality needed 105%) → pressure advance → a 40 mm full-thickness forefoot test section ([Snapmaker](https://www.snapmaker.com/blog/how-to-3d-print-shoes/)) | Spools vary from batch to batch |
| **Dimensional tolerance** | TPU shrinkage is small. Expect ±0.5–1 mm on length, mostly from over-extrusion bulge and elephant's foot ⚠️. Check against a PLA fit template of the outline. Use a 0.5 mm clearance where a cupsole rim meets the upper | Fit errors are length/width errors in mm, not percentages |
| **Warped sole fix** | Clamp flat between boards, 60–70 °C oven for 20–30 min, cool clamped ⚠️. Better: avoid warping with a cool bed, a cooler chamber and no draughts | TPU sets in its clamped shape below its softening point |
| **Post-processing** | Flush cutters and scalpel for support removal; brief heat-gun pass to remove strings and fuzz; seal open lattice tops with a printed skin or an insole top cover. Paint with flexible leather/fabric paint plus a flex additive after an IPA wipe; adhesion is mediocre on TPU ⚠️ | Open lattices trap grit; Hackaday commenters say layer lines collect dirt unless foaming TPU is used |

---

## 4. Uppers (practical options for year 1)

1. **Donor upper, months 1–3.** Remove the sole from a well-fitting shoe, keep its strobel-lasted upper, and bond it into your printed cupsole. This isolates sole learning from upper learning.
2. **Cut-and-sew engineered mesh, months 3–9.** Pattern it from your last (flatten the surface in Rhino or with tape-and-paper), add TPU hot-melt film reinforcements, sew it to a strobel sock, and slip-last it.
3. **Printed TPU cage over a mesh sock** (non-planar printing is in file 03).
4. **Knit**: outsource or defer, since a Kniterate costs more than US$7.5k and has a steep learning curve (file 02).

---

## 5. Assembly & bonding

**Recommended architecture: the "printed cupsole".**
- Print the sole with an **8–15 mm upturned rim** ⚠️ around the perimeter, deeper at the heel.
- Add a **stitch channel** with printed pilot holes 3–4 mm from the top edge at 5–6 mm pitch ⚠️.
- Give it a flat or slightly recessed **footbed shelf** for a removable insole.
- The strobel-lasted upper drops in, is cemented to the floor and the inner rim, and is then side-stitched through the rim with waxed polyester thread.
- This mirrors classic cupsole construction. It gives a mechanical lock (stitching) plus a chemical bond, so a glue failure is not a catastrophic failure.

| Joint | Prep | Adhesive / method | Notes |
|---|---|---|---|
| TPU sole ↔ textile/strobel upper | Abrade with P80–P120, IPA wipe, then a primer (Renia Rehagol for difficult soles) | Polychloroprene contact cement (Renia Colle de Cologne, Barge): coat both sides twice, open time 5–30 min ([Renia via Algeos](https://www.algeos.com/company-news/post/algeos-product-guides/renia-contact-adhesive-advice)), heat-activate with a heat gun (~60–80 °C surface ⚠️), then **press hard** | Clamp or press; Barge users stress clamping ([Mountain Project](https://www.mountainproject.com/forum/message/114970175)). PU-based shoe cements are an alternative. Renia does **not** list TPU by name, so test it |
| TPU ↔ TPU | Design as one print where possible; otherwise abrade | Urethane adhesive (Aquaseal FD / Shoe Goo-type) or hot-air plastic welding with TPU rod | Avoid solvent welding with THF/DMF: toxic and not worth it |
| TPU ↔ rubber outsole sheet | Abrade both; halogenate the rubber if it is SBR/natural (shoe-repair primer) | Contact cement + press | Rubber gives much better wet grip than TPU, so use it on the forefoot and heel |
| Upper overlays / reinforcement | Clean the fabric | TPU hot-melt film in a heat press; temperature per the TDS, start ~25 °F (~14 °C) above the film's softening point ([Bemis patent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8544191)) | Run press time/temperature trials on scraps |
| Heel counter | | A printed PETG/PA or TPU 64D counter, or thermoformable counter sheet, sandwiched between lining and upper and lasted in | Print it with ventilation holes and skived (tapered) edges |
| Plate / shank | | Encapsulated *inside* the TPU midsole (printed in place by the toolchanger, or dropped in a slot and bonded) | Never place a bare CF plate directly under the foot |

**Pressing.** A vacuum bag (a food vacuum sealer bag or a shop vac with a bag) or a DIY bladder sole press beats hand pressure. Press each section for ≥30–60 s ⚠️ and cure 24–72 h before running.

**Lasted vs slip-lasted.**
- *Slip-lasted* (strobel) suits printed cupsoles and running shoes best: flexible and simple.
- *Board-lasted* (upper pulled over an insole board and cemented) gives more stability but needs lasting pliers and a hard last. It is a good fit for walking or trail shoes.

**Bond strength testing.**
- Make 25 mm-wide peel coupons from the *same* materials, prep and cure as the shoe, and pull them at a steady rate with a luggage scale or force gauge.
- Upper/outsole bond is tested per **EN ISO 20344 §5.2** and reported in N/mm ([CTC](https://www.ctcgroupe.com/en/laboratory-analysis-test-pdf/142/upper-outsole-bond-strength.html)).
- A commonly quoted minimum for safety footwear is about **4 N/mm** ❓ (I could not check this against the paywalled standard). On a 25 mm strip that is about **100 N (~10 kg)**, a useful DIY pass mark.
- Re-test after 48 h soaked in water and after 1,000 flex cycles ⚠️.

---

## 6. Coupons & micro-tests (do these before whole soles)

| Test | DIY method | Metric / target |
|---|---|---|
| Hardness | Shore A durometer, 3 s dwell, on solid 6 mm coupons and on finished zones | Map print temperature → Shore A for each foaming spool |
| Compression stiffness | Bathroom scale + drill-press lever, or a load cell + linear actuator; 40×40×20 mm lattice cubes | Load–deflection curve. Target the heel lattice to deflect ~8–12 mm at 2.5–3× body weight over the heel's contact area ⚠️ |
| Rebound / energy return | Drop a steel ball (e.g. 25 mm) from 500 mm and film at 240 fps | Rebound height %; compare with EVA and PEBA reference shoes |
| Fatigue | Cam or actuator at 2–3 Hz to 2.5× body weight-equivalent pressure | **Running 600 km ≈ 270k footstrikes per foot (2.2 m per stride); walking ≈ 400k.** ⚠️ 300k cycles at 2 Hz is about 42 h. Track stiffness loss (accept <20% at 300k ⚠️) and strut cracks |
| Abrasion | Fixed load on a belt sander (P120) for a fixed time; or outsource ISO 4649 (DIN abrasion) | Mass loss relative to a rubber outsole sample |
| Adhesion / peel | 25 mm strips as in §5 | ≥4 N/mm ❓, cohesive (material) failure preferred over adhesive failure |
| Slip | Wet tile ramp: angle at which the shoe slips under a weighted last ⚠️ | Compare with a commercial rubber outsole. TPU is usually worse when wet |

**Benchmark context:** EVA midsoles lose 16–33% of heel cushioning by 480 km in vivo, and runners cannot perceive it ([PMC5534152](https://pmc.ncbi.nlm.nih.gov/articles/PMC5534152)). The 480–800 km "replace" rule is industry guidance rather than a hard threshold. So **600 km with <20–25% loss of heel stiffness/energy absorption** is a reasonable, measurable goal ⚠️.

---

## 7. Wear-test protocol (to 600 km)

- **Setup:** one test pair plus one **control** commercial shoe. Same routes, logged with GPS. Mark measurement points with a paint pen (heel centre, lateral heel, 1st MTH, 5th MTH, toe-off).
- **Checkpoints:** 0, 10, 25, 50, 100, 200, 300, 400, 500, 600 km.
- **Measurements at each checkpoint:**
  - mass to 0.1 g
  - stack height at the marked points (calipers)
  - Shore A at the marked points
  - ball-drop rebound at heel and forefoot
  - outsole tread depth (depth gauge)
  - photos (macro) of the flex groove, bond line and lattice
  - peel check by hand at the rim
  - comfort RPE 1–10 and a pain log (site, intensity)
  - optional pressure-insole capture at a fixed pace
- **Kill criteria (stop and inspect):**
  - any strut crack longer than 5 mm or a delamination longer than 10 mm ⚠️
  - bond-line gap longer than 10 mm
  - stack-height loss >15% or rebound loss >25% ⚠️
  - any new pain that lasts more than 48 h
  - visible exposed CF or a sharp edge
- **Progression:** walking 50 km → easy running 100 km → mixed training. Avoid races and long runs until 200 km of clean data.

---

## 8. Safety & health

| Hazard | Facts | Controls |
|---|---|---|
| **TPU fumes / UFPs / VOCs** | TPU SDSs caution against heating above ~230 °C and list **isocyanates** among the decomposition products ([BASF Ultrafuse TPU85A SDS](https://cdn.shopify.com/s/files/1/0789/2979/files/ULTRAFUSE_TPU85A_11120904_SDS_GEN_00_EN_2-0_NL07.pdf)). **Foaming TPUs are printed at 250–270 °C**, above that caution. FFF emissions vary by up to four orders of magnitude with polymer, additives and temperature ([UBA 2026](https://www.umweltbundesamt.de/system/files/medien/11850/publikationen/2026-12/167_2026_TEXTE.pdf)). Hot prints emitted 81× more particles in a CDC study ([CDC](https://stacks.cdc.gov/view/cdc/222670/cdc_222670_DS1.pdf)) | Enclosed printer **exhausted outdoors** (a ventilated enclosure cut emissions by ~96%; HEPA removed 99.95% of nano-particles, per [NIOSH](https://stacks.cdc.gov/view/cdc/258855/cdc_258855_DS1.pdf)). HEPA for particles **plus** activated carbon for VOCs, replacing the carbon regularly. Not in a bedroom; leave the room during long foaming prints |
| **PA / CF / GF** | Nylon is among the higher emitters ([All3DP](https://all3dp.com/2/3d-printer-filter-air-filter-3d-printer-hepa-filter/)). Sanding or cutting CF/GF composites makes fine fibre dust and sharp fragments | P2/N95 respirator plus safety glasses when cutting or sanding; wet-sand; vacuum with HEPA, never blow off with compressed air; nitrile gloves |
| **Adhesives / solvents** | Contact cements are solvent-borne and flammable (Renia is toluene/MEK-free but still solvent-based) | Organic-vapour respirator (A1/A2 + P2), cross-ventilation, no ignition sources, gloves; store cans sealed |
| **Skin contact** | Colourants, additives and residual adhesive can irritate; wear socks ([Snapmaker](https://www.snapmaker.com/blog/3d-printed-clogs/)) | Use a fabric insole top cover; patch-test new filaments on the forearm for 48 h ⚠️; let adhesives cure fully |
| **Biomechanical** | Custom hard spots or a mis-placed arch can cause blisters, metatarsalgia or plantar fasciitis. Shoe changes alter running loads, and runners adapt to cushioning changes without noticing ([Kong et al. via search](https://pmc.ncbi.nlm.nih.gov/articles/PMC5534152)) | Ramp up gradually (§7). If you have diabetes, neuropathy or a significant deformity, have a podiatrist review orthotic geometry |
| **Slip / trip** | TPU outsoles can be slippery when wet; open lattice edges can catch | Rubber outsole patches at heel and forefoot; wet-ramp test; round off rim edges |
| **Structural failure** | Lattice strut collapse, layer delamination, hard/soft interface separation, **CF plate fracture leaving sharp shards** | Fatigue-test coupons first; encapsulate plates; inspect at every checkpoint |
| **Electrical / fire** | Prints of 40+ h and dryers running unattended | Smoke alarm near the printer, non-combustible surroundings, camera monitoring, no extension-lead daisy chains, dry-powder/CO2 extinguisher |
| **Microplastics** | Outsole wear sheds about 1.4–40 g per person per year (UCSB study of 60 pairs; [Bren](https://bren.ucsb.edu/projects/quantifying-and-managing-microplastics-footwear-use-outsole-loss-through-wear)) | Replaceable outsoles; collect support and purge waste for recycling; avoid sanding outdoors |

---

## 9. Recommended 90-day starter plan

| Weeks | Milestones & experiments |
|---|---|
| 1–2 | Buy the printer and safety gear. Free Volumental scan at TAF, phone scan, tape-measure girths. Clinic pressure assessment if possible. Set up exhaust or filtration. Dry and calibrate TPU 95A and 85A (temperature tower, volumetric flow, flow ratio) |
| 3–4 | **Coupon matrix**: 3 infill patterns × 4 densities × 2 TPUs, i.e. 24 cubes. Shore, compression and ball rebound on each. Start a spreadsheet "recipe library" of zone recipes |
| 5–6 | Build the fatigue rig and run 100k cycles on the 4 best recipes. Peel coupons for 2 adhesives × 2 preps |
| 7–8 | **Printed slides/sandals** (single material, zoned by modifiers) for walking feedback. Print and wear a PLA fit template |
| 9–10 | **Donor-upper resole**: printed cupsole midsole/outsole bonded and stitched to a donor upper. First 25 km of walking |
| 11–12 | Add a second material: foaming TPU heel/forefoot inserts, or a PLA-supported rocker. Second resole. Begin the 100 km wear protocol |
| 13 | Review: which zone failed first, stiffness loss, comfort. Decide whether multi-material actually adds anything over geometry-only zoning |

## 10. 12-month roadmap

| Month | Milestone |
|---|---|
| 1–3 | Above. Exit criterion: a single-TPU cupsole on a donor upper reaches 100 km without bond or lattice failure |
| 4–5 | Multi-material: comfort zones plus an encapsulated PA-CF/TPU-CF shank. FEA of homogenised zones calibrated to coupons. Scanner purchase if phone scans proved inconsistent |
| 6–7 | First **own upper**: patterned from the last, cut-and-sew mesh, strobel, hot-melt overlays, printed heel counter. Walking-foot or post-bed machine |
| 8 | **300 km checkpoint** on the v2 running shoe; MJF bureau benchmark midsole printed for comparison |
| 9–10 | v3 informed by wear data: replaceable outsole pods (bonded rubber or 64D TPU), in-shoe pressure validation (Moticon or clinic) |
| 11 | **600 km** on v2/v3 with a control shoe. Document the degradation curve |
| 12 | Freeze a v1.0 "recipe": last, zone map, materials, print profile, assembly SOP, wear protocol. Explore a printed upper (non-planar) or knit outsourcing for v2.0 |

## 11. Top 10 mistakes to avoid

1. **Printing whole shoes before you have coupon data.** It wastes 40 h and 0.5 kg per failure and teaches little.
2. **Feeding soft TPU (<90A) through AMS-style feeders**, or mixing TPU and nylon in one nozzle. Jams, purge waste and contamination follow.
3. **Printing wet TPU** or printing it from an open spool on a 40 h job. You get bubbles, stringing and weak layers.
4. **Same-material or PETG supports under TPU.** They are nearly impossible to remove cleanly; use PLA interfaces.
5. **Relying on glue alone for the upper–sole joint.** Add a rim, stitching or a mechanical lock.
6. **A bare CF plate or hard PA next to the foot or exposed at an edge.** It creates hotspots and shard hazards.
7. **Calibrating FEA to the datasheet instead of to your printed coupons.** Printed TPU properties depend on the process.
8. **Changing several variables per iteration.** Change one zone or one material per version and log everything.
9. **Ignoring ventilation**, especially with foaming TPU at 250–270 °C, nylon, and solvent cements.
10. **Jumping to long runs in a new shoe.** Ramp up per §7, keep a control shoe, and stop on new pain.

---

## 12. Recommendation for a custom multi-material shoe maker targeting 600 km

- **Hub printer:** Bambu Lab **P3C** (A$1,899) with the 2.85 mm TPU tool and a hardened tool. Upgrade to or add an **H3C** (A$3,999) once throughput or bed size limits you. Both have toolchanger architecture, which avoids purge waste and soft-TPU feeding problems. ⚠️ Both launched in Nov 2026 with no long-term reliability data yet. If you want a proven platform, the Snapmaker U1 has a published shoe workflow, and the Prusa INDX is the open-ecosystem alternative.
- **Materials:**
  - Midsole body: TPU 90–95A, zoned by gyroid/triangle density.
  - Comfort zones: foaming TPU (Siraya TPU Air or varioShore) or TPU 75–85A.
  - Shank or propulsion plate: PA-CF or TPU-CF, encapsulated.
  - Outsole: TPU 64D/95A or bonded rubber sheet.
  - Supports: PLA.
- **Construction:** printed **cupsole with a rim and stitch channel**, a strobel/slip-lasted upper, contact cement plus primer plus side stitching, a removable insole, and a **replaceable outsole**. Plan for the midsole to set the shoe's life, and design everything else to be serviceable.
- **Validation:** coupon fatigue to ≥300k cycles, then a 600 km wear protocol with checkpoints and a control shoe. A realistic pass mark is <20–25% loss of heel cushioning metrics at 600 km.
- **Budget:** about A$3,000 for a capable start and about A$6,000 for complete in-house sole-plus-upper capability. Materials cost about A$55–145 per finished pair.

## Key takeaways

- **Geometry first, materials second.** One TPU with per-zone infill/lattice gets you most of the way. Multi-material is for interfaces, plates and comfort tuning.
- **Toolchanger over AMS** for soles. The Nov 2026 Bambu **P3C/H3C** add a dedicated 2.85 mm flexible tool rated to 75A, which matches this use case directly.
- **Per-pair material cost is small** (about A$25–60 for the sole). Printer time (20–55 h per pair) and iteration count dominate.
- **Test on coupons**: durometer, rebound, compression, fatigue to about 300k cycles (≈ 600 km of running footstrikes per foot), and peel tests before whole soles.
- **Cupsole with stitching plus cement** is the robust assembly route; aim for ≥100 N peel on 25 mm strips.
- **600 km is plausible**, but only measured, not assumed. EVA loses 16–33% of heel cushioning by 480 km without runners noticing.
- **Ventilation is non-negotiable.** Foaming TPU prints above TPU SDS temperature cautions, and nylon and solvent cements add to the load.

## Open questions

1. What is the real soft-TPU flow rate and reliability of the P3C/H3C 2.85 mm flex tool, and is 2.85 mm foaming TPU available, or only 1.75 mm?
2. Is there TPU-specific emission data, especially isocyanates from foaming TPU at 250–270 °C? Air monitoring (a PM2.5/UFP counter plus TVOC sensor) is advisable.
3. How does FDM TPU lattice fatigue compare with MJF TPU 88A at equal stiffness? This needs a bureau benchmark.
4. Which adhesive and primer combination gives cohesive failure on *printed* TPU (layer texture, possible surface additives)? Renia does not list TPU.
5. What is wet-traction performance of printed TPU tread compared with rubber, and is a hybrid rubber pod outsole needed for road running?
6. What is the accuracy of phone TrueDepth foot scans against structured light for last-making? No independent validation was found.
7. What is the current AU price and lead time of the P3C TPU tool, and of extra hardened PrintTools?

## Sources

- Bambu H2D AU pricing — https://core-electronics.com.au/bambu-lab-h2d-3d-printer-machine-only.html ; https://au.store.bambulab.com/collections/h2d
- Bambu H2C — https://www.tomshardware.com/3d-printing/bambu-lab-launches-beastly-seven-nozzle-3d-printer-at-formnext-h2c-model-launches-everywhere-but-the-us-due-to-tarrifs ; https://core-electronics.com.au/bambu-lab-h2c-ams-combo.html
- Bambu H3C — https://www.3dnatives.com/en/bambu-lab-h3c-03112026/ ; https://3dprint.com/336070/bambu-lab-releases-h3c-printer/
- Bambu P3C — https://eftm.com/2026/11/bambu-lab-unveils-p3c-and-ams-3p-for-more-affordable-mult-toolhead-printing-283970 ; https://core-electronics.com.au/bambu-lab-p3c-ams-combo.html ; https://all3dp.com/4/bambu-lab-launches-the-p3c-the-bambu-lab-toolchanger-most-of-you-will-actually-buy/
- Bambu X2D — https://tomshardware.com/3d-printing/bambu-lab-x2d-review ; https://blog.bambulab.com/xcellence-made-simple-bambu-lab-presents-the-x2d/
- Bambu P2S — https://www.hackster.io/news/bambu-p2s-details-are-here-661b3d65f99e
- Bambu AMS/TPU compatibility — https://wiki.bambulab.com/en/ams/manual/ams-2-pro-ams-ht-faq ; https://www.matterhackers.com/store/l/bambu-lab-tpu-85a-filament/sk/MHJLUT9S
- AMS HT pricing — https://west3d.com/en-au/products/bambu-lab-ams-ht-automatic-material-system ; https://www.matterhackers.com/store/l/bambu-lab-ams-ht/sk/M8N1PSUM
- Snapmaker U1 — https://www.tomshardware.com/3d-printing/snapmaker-u1-review ; https://www.jbhifi.com.au/products/snapmaker-u1-3d-printer
- Prusa INDX — https://www.prusa3d.com/en/product/prusa-core-one-gen-2-indx-8-tool/ ; https://all3dp.com/4/prusa-indx-orders-are-open-but-the-price-has-jumped-250-from-formnext-estimate/
- Qidi Plus4 / Core One L — https://www.goodprints3d.com/blogs/3d/guide-prusa-core-one-l-vs-qidi-plus4
- TPU 85A AU price — https://www.pbtech.com/au/product/INKBAM0167/Bambu-Lab-TPU-85A-Filament---Flesh-with-Reusable-S
- Siraya Flex TPU Air — https://www.matterhackers.com/store/l/siraya-tech-flex-tpu-air-65a-82a-filament/sk/M1R9XV5N ; https://siraya.tech/pages/siraya-tech-flex-tpu-air-tds
- colorFabb varioShore — https://support.colorfabb.com/hc/en-150/articles/360003021858-VarioShore-TPU ; https://www.3djake.com/colorfabb/varioshore-tpu-black?sai=8098
- PAHT-CF — https://core-electronics.com.au/bambu-lab-black-paht-cf-filament-with-spool-1kg.html ; https://www.3dprintergear.com.au/bambu-lab-paht-cf-carbon-fibre-nylon-1kg-spool
- Shoe printing guides — https://www.snapmaker.com/blog/how-to-3d-print-shoes/ ; https://www.snapmaker.com/blog/3d-printed-clogs/ ; https://hackaday.com/2026/08/24/straight-talk-on-3d-printing-footwear-at-home/ ; https://forum.creality.com/t/shoes-printing-white-paper-part-2/21931
- Nozzle wear — https://makezine.com/article/digital-fabrication/3d-printing-workshop/carbon-fiber-filament-ruins-nozzles/ ; https://forum.bambulab.com/t/fiber-filaments-and-nozzle-longivity/244771
- Outsourcing — https://craftcloud3d.com/en/material-guide/estane-3d-tpu-m88a ; https://jlc3dp.com/help/article/tpu ; https://all3dp.com/4/pcbway-slashes-flexible-tpu-printing-prices-by-up-to-80/ ; https://all3dp.com/1/uncover-real-3d-printing-service-costs/
- Zellerfeld / Hilos — https://3dprinting.com/news/sean-wotherspoon-partners-with-zellerfeld-to-launch-3d-printed-footwear-collection/ ; https://3dprint.com/323572/3d-printed-footwear-moves-closer-to-the-mainstream/ ; https://3dprint.com/320258/from-idea-to-footprint-hilos-and-3d-printed-shoes/
- Scanning — https://volumental.com/blog/customer-story-the-athletes-foot-leverages-fit-technology-to-increase-sales-and-nps ; https://www.revopoint3d.com/TCT_Asia_2026_explore ; https://apps.apple.com/us/app/foot-id/id1520075238 ; https://apps.apple.com/us/app/3dfootscan/id6443449305
- Pressure — https://www.moticon.de/moticon-launches-next-generation-opengo-sensor-insole ; https://www.moticon.de/opengo/sensor-insoles
- Software — https://www.autodesk.com/products/fusion-360/personal.html ; https://support.ntop.com/hc/en-us/articles/6022955299091-nTop-Licensing-Options ; https://prepomax.fs.um.si/downloads/ ; https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9654194/
- Durometers — https://www.hoffmann-group.com/US/en/hus/p/495002-A ; https://checkline.com/durometers/HP%20Series ; https://www.checkline.com/product/DD-100/DD-100-A
- Sewing / knitting — https://meissnersewing.com/products/juki-du-1181n-walking-foot-industrial-sewing-machine-with-table-and-servo-motor-table-comes-assembled ; https://www.core77.com/posts/64979/guides ; https://www.kniterate.com/
- Adhesives / films — https://www.algeos.com/company-news/post/algeos-product-guides/renia-contact-adhesive-advice ; https://leatherworker.net/forum/topic/124891-renia-colle-de-cologne-vs-syntic-total-a-superfix ; https://www.mountainproject.com/forum/message/114970175 ; https://www.bemisworldwide.com/wp-content/uploads/2023/07/Bemis_Sewfree_SelectorGuide_05_2023.pdf ; https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8544191 ; https://solutions.covestro.com/en/highlights/articles/stories/2021/tpu-film-for-efficient-textile-bonding
- Bond test standard — https://www.ctcgroupe.com/en/laboratory-analysis-test-pdf/142/upper-outsole-bond-strength.html
- Rubber soling — https://www.extremtextil.de/en/vibram-rubber-sheet-supernewflex-8868-4mm-black.html ; https://www.walmart.com/ip/17516056891
- Shoe lifespan — https://pmc.ncbi.nlm.nih.gov/articles/PMC5534152 ; https://www.outsideonline.com/health/training-performance/how-long-do-supershoes-last-research/
- Emissions / safety — https://cdn.shopify.com/s/files/1/0789/2979/files/ULTRAFUSE_TPU85A_11120904_SDS_GEN_00_EN_2-0_NL07.pdf ; https://www.umweltbundesamt.de/system/files/medien/11850/publikationen/2026-12/167_2026_TEXTE.pdf ; https://stacks.cdc.gov/view/cdc/222670/cdc_222670_DS1.pdf ; https://stacks.cdc.gov/view/cdc/258855/cdc_258855_DS1.pdf ; https://www.mdpi.com/1660-4601/18/21/11670/html ; https://all3dp.com/2/3d-printer-filter-air-filter-3d-printer-hepa-filter/ ; https://www.snapmaker.com/blog/is-tpu-toxic-to-3d-printing/
- Microplastics — https://bren.ucsb.edu/projects/quantifying-and-managing-microplastics-footwear-use-outsole-loss-through-wear ; https://www.mdpi.com/2673-8929/4/4/92
- FX — https://www.fxstreet.com/news/australian-dollar-goes-through-065-to-a-13-month-low-202612142218 ; https://bestexchangerates.com/rates/aud-to-usd?amount=1&side=ccy2
