# Materials: filament matrix for multi-material 3D-printed shoe soles and hybrid uppers

**Track:** Materials (sub-agent report) · **Date:** 21 Dec 2026 · **Status:** web-verified where cited. Prices are as listed on the day, in the currency shown, and change often. Values marked *(vendor)* are manufacturer claims. Values marked *(unverified)* or *(eng. estimate)* are mine and need testing.

---

> **⚠ Price correction (22 Dec 2026):** The prices in this file were collected from Western brand stores and local AU retail; they **overstate real filament costs by 2–4×** for commodity TPU, foaming TPU, PEBA and PA-CF. The owner’s single AliExpress search for *foaming tpu filament* found ANTINSKY TPU85A-LW at **AU$35.79/kg free shipping** (vs ~€40–45/0.7 kg for colorFabb varioShore). AliExpress audit (at least one search per product, links in the audit file): **ANTINSKY TPU85A-LW AU$35.79/kg**; **eSUN TPU-LW £17.45/0.75 kg**; **85A 1 kg from $20.66**; **95A 1 kg from $16.32** (GEEETECH); **PEBA from $27.07**; **PA12-CF $27.99–61.70** (ELEGOO PAHT-CF early-bird $33.09). Use these for budgeting; treat brand-store prices below as consistency benchmarks. Full table + links: [filament-ali-express-audit.md](filament-ali-express-audit.md) and the **Filament Finder** in `brief.html` → Materials.

## 1. Summary

- **Keep the load-bearing sole in one polymer family.** Hard and soft TPU grades fuse together almost like a single part. TPU bonds weakly to PLA, PETG, ABS and PC, and studies show the PLA–TPU interface delaminating ([Springer 2025](https://link.springer.com/article/10.1007/s00170-025-17099-x)). One family covers every zone, from about 60A to 75D: soft 60–85A, 90–98A, 64–68D, and NinjaTek Armadillo at 75D.
- **PEBA filament now exists and is the bounciest printable option.** Siraya Tech, eSUN, Spectrum and MatterHackers sell it in 85–95A, with Bayshore rebound of about 60–78% *(vendor)*. Two foaming PEBAs reach 0.48–0.73 g/cm³: Siraya Rebound PEBA Air and eSUN PEBA‑LW. PEBA's weak point is durability, so it should go in the propulsion and forefoot zones, wrapped in TPU.
- **Foaming TPU lets one nozzle print several densities.** You change the density by changing nozzle temperature and flow. Products include colorFabb varioShore (92A→~55A, 0.7–0.9 g/cm³), Recreus Filaflex Foamy (78A→51A) and Siraya Roamr TPU Air HR 80A/85A, which is sold specifically for footwear.
- **CF and GF fill helps rigid parts and hurts flexing ones.** Carbon-fibre nylon (PA6‑CF or PA12‑CF) suits shanks, heel counters and plates. Fibre-filled TPU (TPU‑GF at 64–67D, TPU‑CF at 95A–70D) suits stiff, abrasion-resistant inserts. Nothing with fibre in it should go into a zone that flexes on every step.
- **The 600 km target is plausible but not yet proven for printed lattices.** 600 km is about **250k impacts per foot when running and about 430k when walking**. The evidence is thin and conflicts: one patent reports TPU/PEBA lattices with EVA-like permanent set after 100k cycles, while one FDM‑TPU midsole study reports cushioning loss after about 45 km. Plan to run your own cyclic test to at least 300k cycles.
- **Printer constraints decide which grades you can use.** Bambu's 85A and 90A cannot be loaded from the AMS. On the H2D they load only in the right nozzle. The H2C Vortek system does not support 85A. Bambu's new TPU 75A is 2.85 mm only and needs the H3C with a dedicated hotend. Soft grades need a direct-drive tool each.

---

## 2. TPU/TPE families for FDM: the hardness ladder

### 2.1 What the Shore numbers mean for a sole

Shore A and Shore D are different scales. Roughly, 95A ≈ 45–50D, and 64–75D is "semi-rigid TPU". Shore hardness also describes solid material only. A printed lattice behaves much softer, because its stiffness depends mostly on geometry and relative density.

| Shore | Approx. solid Young's modulus (Gent relation, *eng. estimate*) | Where it belongs in a shoe |
|---|---|---|
| 60A | ~3.6 MPa | Comfort top layer, sock-liner and collar padding (solid or low-infill) |
| 70A | ~5.5 MPa | Insole top, tongue and collar pads |
| 78–85A | ~8–13 MPa | Midsole lattice (cushioning), heel crash pad |
| 90A | ~21 MPa | Midsole lattice (stability or medial posting), flexible outsole on light users |
| 95–98A | ~44 MPa and above (UltiMaker TPU 95A measured **67 MPa XY / 56 MPa Z** printed: [TDS](https://um-support-files.ultimaker.com/materials/2.85mm/tds/TPU-95A/TDS-TPU95A-V2.01-250915.pdf)) | Outsole wear skin, lattice skins, sidewalls |
| 64–68D | Bambu TPU for AMS: **1190 MPa** XY *(TDS)* | Heel counter, midfoot torsion bar, toe bumper, cleat bases |
| 75D | (NinjaTek Armadillo) | Semi-rigid heel clip, shank, eyelet stays |

The Gent estimates are only good for ranking grades; they are not design values. Lattice stiffness scales roughly with (relative density)² for bending-dominated cells and with relative density for stretch-dominated cells (Gibson–Ashby, *eng. estimate*). A 20%-dense 90A gyroid can therefore act far softer than solid 85A. This is how printed midsoles reach foam-like cushioning.

### 2.2 Product matrix: flexible TPU and TPE (verified listings)

| Product | Shore | Key specs | Print notes | Price seen | Source |
|---|---|---|---|---|---|
| **Bambu TPU 85A** | 85A (nominal, no numeric TDS value) | Softest Bambu grade; "cushioning" | Manual load only, **not AMS** (AMS HT per MatterHackers; sources conflict); **H2D right nozzle only**; dry 70 °C/8 h; **not supported for full multi-material** | €43.99 (EU store); A$74 Bunnings; NZ$97 PB Tech | [Bambu wiki](https://wiki.bambulab.com/en/h2/h2d-tpu-printing-guide), [EU store](https://eu.store.bambulab.com/fr/collections/all/products/tpu-85a-tpu-90a), [Bunnings](https://www.bunnings.com.au/bambu-lab-tpu-85a-light-cyan-spool-_p0854033) |
| **Bambu TPU 90A** | 90A | Firmer than 85A | Same loading limits as 85A; Bambu markets it with PLA/PETG on dual-nozzle printers via beam interlocking | €43.99 | [Bambu TPU 90A](https://bambulab.com/en-ca/filament/tpu-90a) |
| **Bambu TPU 95A HF** | 95A | Density ~1.22; tensile **27.3 MPa XY / 22.3 MPa Z**; elongation >650% | High-flow grade; **the only TPU Bambu's H2D beam interlocking officially supports** | ~US$40–45/kg | [Bambu page](https://bambulab.com/fr-fr/filament/tpu-95a-hf), [H2D soft/hard guide](https://wiki.bambulab.com/en/h2/manual/soft-and-hard-filament-multi-material-printing-guide) |
| **Bambu TPU 95A** (standard) | 95A | Tensile 29.6 XY / 23.2 Z MPa; >700% | — | — | [TDS](https://cdn.shopify.com/s/files/1/0645/5876/0155/files/Bambu_TPU_95A_Technical_Data_Sheet.pdf) |
| **Bambu TPU for AMS** | **68D** *(vendor/retail; not on TDS)* | ρ 1.26; E 1190 MPa XY; 230 °C nozzle | AMS-feedable; semi-rigid | ~US$35–45/kg | [TDS](https://cdn.shopify.com/s/files/1/1339/4265/files/Bambu_TPU_for_AMS_Technical_Data_Sheet.pdf) |
| **Bambu TPU 75A (2.85 mm)** | 75A | Ultra-soft; up to 10 mm³/s *(vendor)* | **H3C only, with a 2.85 mm hotend** (0.4/0.6/0.8, ~US$35); dry 70 °C/8 h | — | [All3DP](https://all3dp.com/4/bambu-labs-new-tpu-75a-is-ultra-soft-prints-fast-brings-back-2-85-mm-filament/), [Bambu store](https://us.store.bambulab.com/products/bambu-hotend-for-2-85mm-filament-h3c?id=794122263539523590) |
| **Prusament TPU 95A** | 95A | **Polyether** (most TPUs are polyester): lower moisture uptake and better hydrolysis resistance; elastic to −50 °C; abrasion figure published (ISO 4649) | Drying optional | US$34.99 / €38.99 per **500 g** | [Prusa blog](https://blog.prusa3d.com/prusament-tpu-95a-now-thats-a-flex_115316/) |
| **Polymaker PolyFlex TPU95** | 95A | Elongation 551% (ISO 37) | — | ~US$30–35/kg | [TDS V5.4](https://polymaker.com/wp-content/uploads/lana-downloads/PolyFlex-TPU95_TDS_EN_V5.4.pdf) |
| **Polymaker PolyFlex TPU95‑HF** | "closer to **98A**" | 26.6 MPa; 496% | High-flow | — | [Polymaker wiki](https://wiki.polymaker.com/polymaker-products/polymaker-filaments/prime-materials/flexible-tpu/polyflex-tm-tpu95-hf) |
| **Polymaker PolyFlex TPU90** | 90A | Elongation ~639% (ASTM D638) | Bowden-hostile | — | [TDS V5.6](https://polymaker.com/wp-content/uploads/TDS_Polymaker_PolyFlex-TPU90_V5.6_2025-12-11_EN.pdf) |
| **NinjaTek NinjaFlex** | 85A | 660% at break, 65% at yield | Direct drive essential | ~US$40–55/0.5–0.75 kg | [NinjaTek specs](https://ninjatek.com/support/technical-specs/) |
| **NinjaTek Cheetah** | 95A | 580% / 55% yield | Faster version | ~US$45/0.5 kg | same |
| **NinjaTek Armadillo** | **75D** | 295% at break / 18% yield | Rigid TPU | — | [Armadillo TDS](https://cdn.shopify.com/s/files/1/0603/6609/files/Armadillo-TDS.pdf) |
| **Recreus Filaflex 60A "Pro"** | 60A | ~950% *(vendor)* | Very slow; soft path needed | ~€30–40/0.5 kg | [Recreus](https://recreus.com/en/blogs/learn-with-recreus-1/what-is-shore-hardness) |
| **Recreus Filaflex 70A** | 70A | ~900% | — | — | [TDS](https://cdn.shopify.com/s/files/1/0413/1065/0535/files/FILAFLEX_70A_ULTRA-SOFT___TECHNICAL_DATA_SHEET___TDS___2020.pdf) |
| **Recreus Filaflex 82A** | 82A | 42 MPa; 650–665% | — | — | [Recreus PDF](https://gzhls.at/blob/ldb/e/2/0/c/d335b4460a82721f2db2ac001e1de495e50b.pdf) |
| **Siraya Tech Flex TPU 64D** | 64D | Original AMS (not AMS 2) compatible | Wear-resistant semi-rigid | — | [Siraya manual](https://siraya.tech/pages/siraya-tech-flex-tpu-64d-filament-user-manual) |
| **Sunlu TPU 95A / 90A** | 90/95A | Budget | — | **US$21.99/kg** (3 kg MOQ) | [Sunlu](https://store.sunlu.com/products/moq-3kg-tpu-3d-printer-filament-1kg) |
| **eSUN eTPU‑95A** | 95A | Budget/mid | eSUN: dry 60 °C/8 h | €33.99/kg (LV), ~US$29 ex-VAT (3DJake) | [aio.lv](https://aio.lv/en/product--esun-etpu-95a175gp1--4324275.md), [3DJake](https://www.3djake.com/esun/tpu-95a-black-2) |
| **Overture TPU 95A** | 95A | — | Overture: dry 45–50 °C | US$49.99 (3rd-party Newegg; probably inflated) | [Newegg](https://www.newegg.com/p/298-00N0-00080) |
| **Envalior Arnitel ID2045 (TPC/TPEE)** | 34D (~86A) | Up to ~400% elongation; UV and chemical resistant; heat resistant to ~140 °C; ~50% bio-based | 220–245 °C; dry 80 °C/4 h | Nexeo/colorFabb resell; patchy stock | [colorFabb](https://colorfabb.com/arnitel-id2045-grey), [Galaxus](https://www.galaxus.ch/en/s1/product/nexeo-3d-filament-arnitelid-2045-tpc-black-05kg-175mm-tpc-175-mm-500-g-black-3d-printer-filament-22702405) |
| **taulman PCTPE** (nylon-TPE) | ~60D *(unverified)* | 497%; 34.8 MPa | Mostly **discontinued or unavailable** | — | [MatterHackers](https://matterhackers.com/store/l/taulman-natural-pctpe-175mm-1kg/sk/MCAMWFTM) |

### 2.3 Foaming and variable-density TPU (the "eTPU-like" route)

These filaments carry a heat-activated blowing agent. A hotter nozzle and less flow give more foam, which means lower density and softer parts. With one spool you can print a dense outsole skin at low temperature and a foamed midsole at high temperature in the same job, by setting different temperatures per region or per object.

| Product | Hardness range | Printed density | Rebound | Print temp | Price | Source |
|---|---|---|---|---|---|---|
| **colorFabb varioShore TPU** (92A base; also 85A and 95A versions) | 92A unfoamed → **~55A** foamed (MatterHackers measured ~65A min) | 1.2–1.3 → **0.7–0.9 g/cm³** (1.4–1.6× volume expansion) | n/a | 190–250 °C; flow 60–70% when foaming | ~€40–45/0.7 kg | [colorFabb](https://colorfabb.com/varioshore-tpu), [support](https://support.colorfabb.com/hc/en-150/articles/360003021858-VarioShore-TPU) |
| **Recreus Filaflex Foamy** | 78A → **51A** | 1.05 → 0.945 (90% flow) → 0.814 (80%) → **0.709 g/cm³** (70%) at 250 °C | n/a | ~250 °C | ~€35/0.6 kg | [TDS](https://cdn.shopify.com/s/files/1/0413/1065/0535/files/FILAFLEX_FOAMY___TECHNICAL_DATA_SHEET___TDS___2023.pdf) |
| **Recreus Filaflex 95A Foamy** | 95A base | ~1.2 nominal | n/a | — | — | [Filament2Print](https://filament2print.com/fr/flexibles-tpe-tpu/2761-filaflex-95-foamy.html) |
| **Siraya Tech TPU Air** | 63A → ~85A | — | — | — | ~US$40–50 | [All3DP](https://all3dp.com/4/siraya-tech-launches-three-new-flexible-materials-including-an-ams-compatible-tpu/) |
| **Siraya Tech Roamr TPU Air HR 80A / 85A** (footwear-specific) | 80A (comfort), 85A (high-wear and support zones) | Filament 1.05 g/cm³ | **48–50%** energy return *(vendor; one sponsored article says ~25%, which is unresolved)* | — | US (Amazon) first | [TDS 80A](https://siraya.tech/pages/roamr-tpu-air-hr-80a-tds), [3DPI](https://3dprintingindustry.com/news/new-tpu-material-could-boost-comfort-and-rebound-in-footwear-248538/) |

Foamed prints have a closed-cell skin over a core that is partly porous. Their real-world fatigue and compression set are **largely undocumented**: I found no published cyclic data for foamed FDM TPU. Expect more permanent set than solid-strut lattices, and test before using foam in the main cushioning zone.

### 2.4 PEBA (Pebax-type) filaments: now a real option (2025–26)

PEBA is the polymer used in super-shoe foams such as Nike ZoomX. Peer-reviewed FFF work on Arkema Pebax Rnew grades down to 25D found them printable, with *better* process stability than TPU because they shear-thin less ([Schär et al., Polymers 2022](https://mdpi.com/2073-4360/14/23/5092)). Commercial filaments:

| Product | Shore | Density | Rebound (Bayshore) | Other | Price | Source |
|---|---|---|---|---|---|---|
| **Siraya Rebound PEBA 85A** (Fibreheart) | 85A | ~1.0 | **62%** (ASTM D2632) | — | US$59.99/800 g | [Siraya](https://siraya.tech/products/fibreheart-rebound-peba-85a-black-elastic-flexible-filament), [guide](https://siraya.tech/pages/siraya-tech-rebound-peba-85a-user-guide) |
| **Siraya Rebound PEBA 95A** | 95A | ~1.0 | **~78%** *(vendor)* | 395% elong.; Vicat 92 °C; flexible to −60 °C | ~US$62–66/kg (All3DP table) | [All3DP](https://all3dp.com/4/siraya-tech-launches-rebound-peba-95a/), [TDS](https://siraya.tech/pages/siraya-tech-rebound-peba-95a-tds) |
| **Siraya Rebound PEBA Air** (foaming) | 70A–95A (temperature-dependent; 81A at 240 °C) | **0.55–0.73** | **60%** | 230–270 °C nozzle, 60–100 °C bed | US$69.99/800 g | [Siraya](https://siraya.tech/products/siraya-tech-rebound-peba-air-70a-95a-foamed-elastic-filament), [All3DP](https://all3dp.com/4/3d-print-lighter-stronger-springier-parts-with-nylon-based-foaming-rebound-peba-air/) |
| **eSUN PEBA‑85A / 90A** | 85A / 90A | 1.01 | up to **70%** (85A, blog) | >520% (90A) | ~A$50–60/800 g (Cubic Tech AU) | [eSUN](https://www.esun3d.com/peba-85a-product/), [Cubic Tech](https://cubictech.com.au/products/esun-peba-90a-flexible-3d-print-filament-800g-1-75mm) |
| **eSUN PEBA‑LW** (foaming) | temperature-tuned | **0.48** fully foamed | — | 210–270 °C | ~US$55/800 g *(unverified)* | [eSUN](https://www.esun3d.com/peba-lw-product/) |
| **Spectrum PEBA** | 92A | 1.02 | not published | >500%; −40 to +80 °C | ~€40/800 g | [Spectrum](https://spectrumfilaments.com/en/filament/peba/) |
| **MatterHackers Build PEBA 90A** | 90A | — | 70% max | — | — | [MatterHackers](https://www.matterhackers.com/store/l/black-mh-build-series-peba-90a-flexible-filament-175mm-08kg/sk/MSM1CGSU) |

For comparison, Siraya markets PEBA as "up to twice as bouncy as TPU", which implies solid TPU filament rebounds at about 35–40%. That figure is inferred, not measured. **PEBA's drawbacks:** it absorbs moisture like nylon, so treat it "like a technical resin" and print it from a dry box ([All3DP](https://all3dp.com/1/3d-printing-with-peba-the-super-bounce-alternative-to-standard-tpu/)). PEBA foams in the shoe industry are known to wear and compress out faster than TPU or EVA ([RunRepeat foam guide](https://runrepeat.com/guides/running-shoe-foams-guide)). How well PEBA bonds to TPU in FDM has **not been characterised publicly**: PEBA is polyamide-based, and nylon is reported to bond well to TPU ([Juncker Lab screen](https://static1.squarespace.com/static/5ab922b89f8770e76e7eded5/t/65c396f106c4b922514d20bf/1713908729893/Multi_Material_FDM_Compatibility.pdf), informal), but you must test it.

---

## 3. Fibre-filled TPU and rigid composites (plates, shanks, heel counters)

### 3.1 Fibre-filled TPU

| Product | Fill | Shore | Notes | Source |
|---|---|---|---|---|
| Siraya Fibreheart **TPU‑GF** | 15% short GF | >64D base, feels harder | 240–270 °C; dry 50–60 °C 6 h+; wears AMS paths | [Siraya guide](https://siraya.tech/pages/fibreheart-tpu-gf-filament-user-guide) |
| **QIDI TPU‑GF** | 15% chopped GF | 67D | — | [QIDI](https://au.qidi3d.com/products/tpu-gf) |
| Retail **TPU‑CF 95A** (CTRL V via Siddament AU) | CF | 95A | 220–240 °C; hardened nozzle | [Siddament](https://siddament.com.au/products/tpu-cf-95a-black) |
| **Flex Hard CF** (German TDS) | CF | **70D** | ρ 1.22; Tg −24 °C | [TDS](https://3d-drucker-experte.de/media/pdf/35/05/f8/flex-hard-cf-TDS-en.pdf) |
| Academic TPU + 0–20 wt% CF | CF | 87.5A → 93.5A | Hardness rises only modestly | [Fabbaloo summary](https://www.fabbaloo.com/news/researchers-investigate-tpu-cf-properties) |

**What fibre does to TPU:**
- Modulus goes up a lot, and creep and heat sag go down.
- Elongation, notch resistance and flex-fatigue life drop sharply. Fibre ends start cracks under repeated bending.
- Grades stay matte with lower stringing. They are abrasive to brass nozzles and AMS paths, so use hardened steel or ruby.
- The softness gain is small: 20% CF moves TPU only about 6 Shore A points. For more stiffness, step up a grade (95A→64D→75D) rather than add fibre.
- **Use:** heel counters, torsion bars, cleat or spike bases, and toe bumpers, where stiffness matters and cyclic strain is low.
- **Avoid in:** forefoot flex grooves, the outsole flex zone, and anything bent more than a few percent strain on every step.

### 3.2 Rigid fibre composites for shanks and plates

| Material | Example | Stiffness | Strengths | Shoe-relevant failure modes |
|---|---|---|---|---|
| **PA6‑CF** | Polymaker PolyMide PA6‑CF | **8.6 GPa XY / 3.8 GPa Z** dry; drops to about 5.7 GPa conditioned | Tough, fatigue-tolerant | Absorbs water, so the modulus **falls sharply in a sweaty, wet shoe** (Jabil PA6 copolymer CF: 10.6 GPa dry → 0.49 GPa conditioned in XY) ([Polymaker](https://polymaker.com/wp-content/uploads/lana-downloads/PolyMide_PA6_CF_TDS_V5.4.pdf), [Jabil](https://www.jabil.com:443/dam/jcr:b08bf9d4-e9c1-46cd-9592-3150ac22dd32/Jabil_PA4535CF_Filament_TDS_030623.pdf)) |
| **PA12‑CF / Bambu PAHT‑CF** | Bambu PAHT‑CF (PA12-based), Polymaker PA12‑CF | ~4–6 GPa | **Lower water uptake** than PA6, so stiffness is stable when wet | Needs drying and an enclosure; Z strength is weak (~21 MPa for Polymaker PA12-CF) ([Bambu](https://eu.store.bambulab.com/en-fi/products/paht-cf)) |
| **PETG‑CF / PET‑CF** | Bambu PETG‑CF (~2.9 GPa) | Medium | Easy to print | Brittle under repeated bending; creeps when warm (~74 °C HDT class) ([Bambu guide](https://cdn1.bambulab.com/filament/a5e185aed14e6/filament-guide-en-4.pdf)) |
| **PLA‑CF** | many | Medium | Cheapest | Creeps in a hot car or a shoe; brittle; **avoid for footwear** |
| **PPS‑CF** | Polymaker Fiberon | Very high | Chemically inert, dimensionally stable | 300+ °C nozzle, hard to print; overkill |

**Reality check on "carbon plates":** printed short-fibre composites reach about 3–9 GPa. Laminated continuous-fibre plates are several times stiffer *(eng. estimate)*, so a printed PA‑CF plate has to be much thicker and heavier to match. For a propulsion plate, either buy or laminate a continuous carbon plate and enclose it in the printed TPU midsole, or print a thicker **PA12‑CF shank** for stability only. Rigid composites also bond poorly to TPU. Retain them mechanically (pockets, dovetails, through-pins over-printed in TPU) or glue them. Do not rely on co-printed fusion.

---

## 4. Multi-material bonding: what fuses and what delaminates

| Interface | Co-print bond | Evidence | Recommendation |
|---|---|---|---|
| TPU ↔ TPU (any hardness 60A–75D) | **Excellent**: same chemistry, fuses like one part | Standard practice | Use it to build zone hardness. Overlap boundaries by 2–3 perimeters or interleave layers |
| TPU ↔ foaming TPU | Good | Same base polymer | Print a dense skin over the foamed core |
| TPU ↔ PEBA | **Unknown** | No published data | Run peel and lap-shear tests before relying on it |
| TPU ↔ nylon / PA‑CF | Good *(informal)* | Juncker Lab screen: nylon "worked well with TPU" | Plausible for shank interfaces; verify |
| TPU ↔ PLA | **Weak** without geometry help | Delamination at the interface ([Springer 2025](https://link.springer.com/article/10.1007/s00170-025-17099-x)); adhesion improves with lower layer height and a temperature gradient ([PMC8585249](https://pmc.ncbi.nlm.nih.gov/articles/PMC8585249/)) | Fine as **support/interface** material (easy to remove); bad as structure |
| TPU ↔ PETG | Weak to medium | Bambu uses beam interlocking; informal screens show weak PLA-PETG-ABS combos | Mechanical interlock only |
| TPU ↔ ABS | Lap shear ~4.7 MPa; doubles with bed at 68 °C vs 30 °C | Harris 2019 via [Springer](https://link.springer.com/article/10.1007/s00170-025-17099-x) | Not useful in shoes |

**Bambu beam interlocking:** the H2D soft/hard guide says it "currently only supports TPU 95A HF", because heat softens softer grades. The TPU 90A product page claims PLA/PETG multi-material with interlocking. The two sources conflict, so follow the wiki ([guide](https://wiki.bambulab.com/en/h2/manual/soft-and-hard-filament-multi-material-printing-guide), [beam interlocking](https://wiki.bambulab.com/en/software/bambu-studio/beam-interlocking)).

**Supports:**
- **PLA as a support interface for TPU** is the easiest combination. It releases cleanly *because* it bonds poorly. Bambu recommends light-coloured PLA.
- **BVOH or PVA** soluble supports with TPU are listed as compatible by Flashforge, BCN3D, Polymaker and Forward AM. Users report brand-dependent adhesion that ranges from "reasonable" to "terrible" ([Prusa help](https://help.prusa3d.com/article/water-soluble-materials-pva-bvoh_162860)).
- For lattices, design self-supporting geometry with overhangs of 45° or less and print the sole outsole-down. This avoids soluble supports entirely.

**Joining the upper to the sole:** this is not co-printing, so standard footwear practice applies. Use PU-based shoe cement, or TPU hot-melt film activated by heat, and clean or prime the TPU surface first (*general industry practice, not verified in this pass*). Alternatively, print a TPU lasting margin or flange directly onto the textile (see §6).

---

## 5. Durability against a 600 km target

### 5.1 How many cycles is 600 km?

Running: about 1.2 m per step, so roughly 2.4 m per foot cycle, gives **~250k impacts per foot**. Walking: about 0.7 m per step gives **~430k per foot** *(eng. estimate)*. Peak loads are about 2–3× body weight running and about 1.2× walking. A credible bench validation is **≥300k cycles running-equivalent plus 500k walking-equivalent**. Track the change in peak force, energy return and permanent set.

### 5.2 What the literature shows

| Material | Durability evidence |
|---|---|
| EVA (benchmark) | In-vivo study: peak force **+4.9%** after 500 km ([PMC5534152](https://pmc.ncbi.nlm.nih.gov/articles/PMC5534152)). Mechanical test: +4.8% peak force and −0.5% energy return at 500 km. A 1985 study found ~70% of shock absorption retained at ~800 km ([PubMed](https://pubmed.ncbi.nlm.nih.gov/4025676/)). Degradation is "very rapid, then settles" ([Deakin via phys.org](https://phys.org/news/2017-05-how-far-can-your-shoes.pdf)) |
| PEBA foam | Best rebound but the least durable; racing foams "trade longevity for performance" ([RunRepeat](https://runrepeat.com/guides/running-shoe-foams-guide)) |
| A‑TPU foam (Puma) | ~88% responsiveness retained over a simulated marathon vs ~85% for PEBA ([Outside](https://run.outsideonline.com/gear/a-tpu-super-foam/?scope=anon)) |
| Printed TPU/PEBA lattice midsoles | Patent testing: permanent deformation after **100k cycles comparable to EVA**, with PEBA giving higher energy return ([US 12121099](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12121099)) |
| FDM TPU midsole (biomimetic) | Kept cushioning longer than EVA, **but** "lose cushioning ability after extended use, such as after 45 km" ([Fashion & Textiles 2024](https://fashionandtextiles.springeropen.com/articles/10.1186/s40691-024-00402-x)). **This is a red flag; read the full paper** |
| Carbon EPU lattice (adidas 4DFWD) | Commercial printed-lattice precedent (DLS resin, not FDM). Reviewers call it "promising"; it firms up 21% when cold ([RunRepeat](https://runrepeat.com/adidas-4dfwd)) |
| Neat TPU, cyclic | Modulus fell **~60% after the first 10 cycles** at 50% of break stress (Mullins-type softening) ([Rigotti 2021](https://pegoretti.dii.unitn.it/resources/Untitled-Folder/Papers/254-Rigotti-Low-cylcle-fatigue-PU_JAPS-2021.pdf)) |

**Practical implications:**
- **Pre-condition the sole** with a few hundred compressive cycles before measuring or fitting it. Without this, the shoe "breaks in" softer than designed.
- **Keep strut strain low.** Use more, thicker struts at moderate relative density rather than a few slender struts buckling hard. Fatigue and compression set depend on peak local strain.
- **Use rounded nodes and minimum radii of 0.5 mm or more.** FDM stair-stepping and node notches are where cracks start.
- **Compression set data for TPU is sparse.** Injection-grade figures are about ≤30% at 70 °C/24 h for a 95A seal TPU ([SKF](https://cdn.skfmediahub.skf.com/api/public/0901d19680186fdb/pdf_preview_medium/0901d19680186fdb_pdf_preview_medium.pdf)), and no FDM filament publishes ISO 815 values. Measure your own (§8).

### 5.3 Anisotropy (print orientation)

- Bambu TPU 95A HF: tensile **27.3 MPa XY vs 22.3 MPa Z** (−18%).
- UltiMaker TPU 95A: modulus 67 vs 56 MPa (−16%).
- In a raster-angle study, loading across rasters failed at **~5 MPa and 50–60% strain**, against ~20 MPa and 230% strain along them ([ETS study](https://espace2.etsmtl.ca/id/eprint/32382/1/166%20-%20Effect%20of%20raster%20angles%20on%20the%20ani.pdf)).

So a sole printed flat (the usual orientation) is loaded mostly in compression through Z, which is fine. Flex-zone bending puts the outsole skin in XY tension, which is also fine. The weak case is **peel at the sidewalls, toe spring and heel bevel**, where layers get pulled apart. Use continuous perimeters, a 0.15–0.2 mm layer height, a hot nozzle, and minimal part cooling on TPU.

### 5.4 Hydrolysis, UV, ozone, temperature

- **Polyether TPU** resists hydrolysis, sweat and microbes better than polyester TPU ([Formerra](https://formerra.com/products/chemistries/thermoplastic-polyurethane-tpu), [Covestro](https://solutions.covestro.com/en/highlights/articles/theme/product-technology/chemical-properties-tpu)). Prusament TPU 95A is explicitly polyether. Most other filaments do not state their chemistry, so ask the supplier. For a 600 km shoe that gets wet and sweaty, **prefer a polyether grade for the outsole and midsole.**
- **Aromatic TPU yellows under UV**, cosmetically at least. Mechanical loss is small in general-purpose grades (Covestro). Aliphatic TPU does not yellow but is rare as filament.
- TPU and PEBA are essentially ozone-resistant compared with diene rubbers *(general knowledge)*.
- **Cold stiffening matters.** The 4DFWD lattice firmed 21% after 20 minutes in a freezer. PEBA (flexible to −60 °C) and polyether TPU (−50 °C) do best.

### 5.5 Abrasion and outsoles

- Solid TPU at 95A or harder has abrasion loss similar to rubber. BASF markets Elastollan GripTec as rubber-comparable for grip ([BASF](https://plastics-rubber.basf.com/global/en/performance_polymers/products/elastollan/elastollan_griptec)), and Prusament publishes an ISO 4649 value.
- **Wet grip is TPU's weak point** compared with soft rubber compounds *(general knowledge; vendor claims only)*. Use siping and lug geometry, and consider an inset of bonded rubber outsole in the forefoot for road running.
- No independent km-based wear data exists for FDM TPU outsoles ([MDPI Lubricants 2025](https://www.mdpi.com/2075-4442/13/2/89) is the closest, on printed TPR/SLA tread blocks). A WSU sneaker thesis ranked NinjaFlex the best FDM material for every sneaker component ([WSU](https://rex.libraries.wsu.edu/esploro/outputs/graduate/3D-Printing-Functional-Materials-for-Sneakers/99901019234801842)).
- **Wear budget:** give the outsole skin 2.5–4 mm of solid 95–98A in heel-strike and toe-off zones, plus a contrasting-colour wear indicator layer *(design suggestion)*.

---

## 6. Hybrid uppers: material notes

- **Printed TPU on textile** (print directly onto stretched mesh) works best with 85–95A TPU on open, textured polyester or nylon mesh. The melt penetrates and locks around the fibres mechanically. Use this for eyestays, heel-counter skins, toe caps and lace loops.
- **Fully printed uppers** need ≤85A in thin walls, about 0.8–1.2 mm. Without perforation they breathe poorly. Polyether TPU is more hydrolysis- and sweat-tolerant.
- **Heel counters:** 64–68D TPU (Bambu TPU for AMS, Siraya TPU 64D) or TPU‑GF give a stiff counter that fuses to a softer TPU collar in one print. This beats a PETG or PLA counter, which would crack and delaminate.

---

## 7. Processing: drying, hardware fit and safety

### 7.1 Drying and hygroscopicity

| Material | Drying (vendor) | Notes |
|---|---|---|
| TPU (generic) | 50–70 °C for 4–8 h (Prusa: 60 °C 4–6 h; eSUN 60 °C 8 h; Bambu 85A/90A **70 °C 8 h**; some users report 75 °C 18 h for Bambu 95A) | Re-absorbs moisture quickly; wet TPU strings, foams and loses Z strength ([Prusa](https://help.prusa3d.com/article/drying-filament_332086), [Snapmaker](https://www.snapmaker.com/blog/tpu-drying-temperature/)) |
| Foaming TPU / PEBA Air | Dry thoroughly | Moisture plus a blowing agent gives uncontrolled foam |
| PEBA | Nylon-like | Print from a heated dry box |
| PA‑CF | 80 °C+ for many hours | Moisture swings stiffness by an order of magnitude |
| BVOH / PVA | Very hygroscopic | Keep sealed |

Do not exceed vendor maximums, or spools fuse ([Prusa](https://help.prusa3d.com/article/drying-filament_332086)).

### 7.2 Hardware constraints that follow from the materials (for the printer track)

- Soft TPU (≤90A) needs short, constrained direct-drive paths. Bambu 85A/90A are **not AMS-loadable**, are **right-nozzle only on the H2D**, and Bambu says **85A is unsupported on the H2C Vortek hotends** (90A "not recommended" on some positions) ([H2D TPU guide](https://wiki.bambulab.com/en/h2/h2d-tpu-printing-guide), [Vortek FAQ](https://wiki.bambulab.com/en/h2/manual/vortek-faq), [Tom's Hardware](https://tomshardware.com/3d-printing/bambu-lab-h2c-review)).
- **Bambu TPU 75A is H3C-only** and needs a 2.85 mm hotend. Retail listings name the hotend "H3C/P3C", which may be the "p3c" the owner mentioned; unverified.
- AMS-feedable TPUs are 64–68D or 95A HF. They cover outsole, counter and skin zones but **not soft cushioning**.
- **Implication:** a soft-plus-hard sole wants a toolchanger or IDEX machine with a dedicated direct-drive tool per soft grade, or a 2-material H2D job with soft TPU on the right nozzle and 95A HF or 68D on the left. Foaming filaments then give density variation from a single tool.
- **Hardened nozzles** are required for PA‑CF, TPU‑CF and TPU‑GF.

### 7.3 Safety: fumes, isocyanates, microplastics

- **TPU decomposition starts at about 230 °C** (UltiMaker TPU 95A and BASF Ultrafuse TPU 85A SDS). The listed decomposition products include **isocyanates, HCN, CO and NOx** ([BASF SDS](https://cdn.shopify.com/s/files/1/0789/2979/files/ULTRAFUSE_TPU85A_11120904_SDS_GEN_00_EN_2-0_NL07.pdf)). Polyurethane pyrolysis research shows **MDI release above about 200 °C** ([RSC 2023](https://pubs.rsc.org/en/content/articlepdf/2023/ay/d3ay00173c)). No study has measured MDI at desktop-printer nozzle temperatures.
- **Foaming grades print at 230–270 °C**, at or above that decomposition onset, and also release blowing-agent gas whose composition you should get from each SDS.
- TPU is a moderate-to-high emitter of ultrafine particles, below ABS and nylon and above PLA ([MDPI IJERPH 2021](https://www.mdpi.com/1660-4601/18/21/11670/html); workplace study in [Ann. Work Expo. Health 2025](https://academic.oup.com/annweh/article/69/3/284/7932357)).
- **Required setup:** an enclosed printer with HEPA plus activated-carbon filtration, vented outdoors or to a well-ventilated non-living space, and printing at the low end of each grade's temperature window. Isocyanates are respiratory sensitisers, and repeated low exposure is the real risk for a home workshop running foaming TPU daily.
- **Microplastics:** every outsole sheds wear particles. A TPU outsole is no worse than rubber in kind, but design wear indicators and replaceable outsole pads rather than whole-sole replacement. Collect sanding and support waste.

---

## 8. Recommendation: material spec for a custom multi-material shoe maker targeting 600 km

**Zone map (v1, all TPU-family, so it co-prints and fuses):**

| Zone | Material (first choice → alternative) | Form |
|---|---|---|
| Outsole wear skin (heel strike, toe-off) | **Prusament TPU 95A (polyether)** or **Bambu TPU 95A HF** → Polymaker TPU95‑HF (~98A) | 2.5–4 mm solid, lugs and sipes, wear-indicator colour layer |
| Midfoot outsole and flex grooves | TPU 90–95A | 1.5–2 mm solid; no fibre |
| Heel cushioning lattice | **TPU 85A–90A** (Bambu 85A/90A, NinjaFlex 85A) → Roamr TPU Air HR 80A foamed | Graded gyroid or TPMS at 15–30% relative density, stiffer medially if posting is needed |
| Forefoot propulsion lattice | **PEBA 85–95A** (Siraya Rebound PEBA, eSUN PEBA) → TPU 90A | Lattice, **wrapped in a TPU skin**; PEBA is for rebound, not wear |
| Comfort layer / top-sheet | Foaming TPU (varioShore, Filaflex Foamy, Roamr 80A) at 0.7–0.9 g/cm³ or 60–70A solid | 3–5 mm, orthotic contours from the foot scan |
| Medial post or stability rails | TPU 95A or 64D sidewall | Solid rails fused into the lattice |
| Heel counter | **TPU 64–68D** (Bambu TPU for AMS, Siraya TPU 64D) → TPU‑GF 64–67D | Fused to the softer TPU collar |
| Shank / torsion plate | **PA12‑CF (Bambu PAHT‑CF)**, mechanically captured → continuous carbon plate insert | Captured in a TPU pocket, not co-printed |
| Supports | PLA interface layers (light colour) or self-supporting design | — |
| Upper reinforcements | TPU 85–95A printed onto polyester or nylon mesh | Eyestays, toe cap, heel skin |

**What to buy first** (to cover the matrix on one or two printers):
- Bambu or Prusament 95A (polyether) ×2 kg
- TPU 85A ×1 and 90A ×1
- TPU for AMS 68D ×1
- Siraya Rebound PEBA 85A ×1
- Roamr TPU Air HR 80A or varioShore ×1
- PAHT‑CF ×0.5
- A heated dry box and filament dryer
- A hardened nozzle
- Enclosure filtration

Budget via AliExpress (22 Dec 2026 audit): roughly **A$340–500** for the filament matrix (95A ×2 kg, 85A, 90–95A, 64D, foaming TPU, PEBA, PA12-CF, PLA) plus ~A$200–300 for drying/filtration — about half the earlier Western-retail estimate (~US$450–600 + US$150–300). Full per-item table: [filament-ali-express-audit.md](filament-ali-express-audit.md).

**Avoid:**
- PLA, PETG or PLA‑CF in any structural or flexing shoe part (creep, brittleness, delamination from TPU).
- Fibre-filled anything in flex zones.
- Polyester TPU of unknown brand for long-life parts.
- Foamed TPU as the *main* cushioning without your own fatigue data.
- PEBA as an outsole.
- Printing foaming grades without ventilation.

**Validation programme (needed to claim 600 km):**
1. Material coupons: compression set (ISO 815-style, 22 h at 23 °C and at 50 °C), Bayshore rebound, and DIN 4649 abrasion for each grade *as printed*.
2. Interface coupons: T-peel and lap-shear for TPU 85A↔95A, TPU↔PEBA, TPU↔68D and TPU↔PA12‑CF (captured).
3. Lattice cells: cyclic compression to 300k cycles at running load, measuring stiffness, energy loss and permanent set at 1k, 10k, 100k and 300k cycles.
4. Whole-sole wear trials: 3–5 pairs logged to 600 km.

---

## Key takeaways

1. A single TPU family, from 60A to 75D, can cover every sole zone and co-prints with near-cohesive bonds. This is the core reason multi-material TPU sole printing works.
2. PEBA filaments (Siraya, eSUN, Spectrum; about 60–78% rebound) are the best printable "super-foam" material. Use them in the forefoot, enclosed in TPU, and test the PEBA–TPU bond.
3. Foaming TPU and PEBA (0.48–0.9 g/cm³, about 50–95A from one spool) give density grading without extra toolheads. Their fatigue data is missing.
4. Fibre fill belongs in rigid parts only. Use PA12‑CF for shanks (stable when wet). PA6‑CF loses most of its stiffness when wet, and PETG‑CF and PLA‑CF crack or creep.
5. TPU bonds poorly to PLA and PETG, so treat PLA as a support material. Bambu's beam interlocking officially supports only TPU 95A HF.
6. 600 km is roughly 250k to 430k cycles per foot. Patent data suggests lattices can match EVA's permanent set at 100k cycles, but one FDM study saw cushioning loss at about 45 km, so your own cyclic testing is required.
7. Prefer polyether TPU (Prusament states it; ask other suppliers) for resistance to sweat and hydrolysis. Pre-condition parts to get past Mullins softening.
8. Hardware: soft TPU grades are not AMS-friendly, are right-nozzle-only on the H2D, are not supported on the H2C Vortek, and Bambu's TPU 75A needs the H3C. A toolchanger or dual-direct-drive machine fits the matrix best.
9. Foaming grades print at or above TPU's ~230 °C decomposition onset, and the SDS lists isocyanates. An enclosure, filtration and venting are mandatory.

## Open questions

- PEBA↔TPU co-print bond strength, and whether foaming PEBA survives 300k or more cycles.
- Polyether vs polyester chemistry of Bambu, Polymaker, eSUN and Siraya TPUs (not published; ask suppliers).
- Roamr TPU Air HR rebound: the vendor says 48–50%, a sponsored article says ~25%.
- Full text of the Fashion & Textiles 2024 "loses cushioning after 45 km" finding: what geometry and density?
- Bambu TPU 85A/90A numeric Shore, tensile and compression-set values (none published).
- Wet-grip coefficients of printed TPU outsoles versus rubber, and whether bonded rubber forefoot pads are needed for road running.
- Actual isocyanate and VOC concentrations when printing foaming TPU at 250–270 °C in an enclosure.
- Whether "P3C" is a real Bambu model that supports the 2.85 mm TPU 75A hotend.

## Sources

- Bambu Lab: [H2D TPU printing guide](https://wiki.bambulab.com/en/h2/h2d-tpu-printing-guide) · [Soft & hard multi-material guide](https://wiki.bambulab.com/en/h2/manual/soft-and-hard-filament-multi-material-printing-guide) · [Beam interlocking](https://wiki.bambulab.com/en/software/bambu-studio/beam-interlocking) · [TPU 85A/90A EU store](https://eu.store.bambulab.com/fr/collections/all/products/tpu-85a-tpu-90a) · [TPU 90A](https://bambulab.com/en-ca/filament/tpu-90a) · [TPU 95A HF](https://bambulab.com/fr-fr/filament/tpu-95a-hf) · [TPU 95A TDS](https://cdn.shopify.com/s/files/1/0645/5876/0155/files/Bambu_TPU_95A_Technical_Data_Sheet.pdf) · [TPU for AMS TDS](https://cdn.shopify.com/s/files/1/1339/4265/files/Bambu_TPU_for_AMS_Technical_Data_Sheet.pdf) · [2.85 mm hotend H3C](https://us.store.bambulab.com/products/bambu-hotend-for-2-85mm-filament-h3c?id=794122263539523590) · [Vortek FAQ](https://wiki.bambulab.com/en/h2/manual/vortek-faq) · [PAHT-CF](https://eu.store.bambulab.com/en-fi/products/paht-cf) · [Filament guide PDF](https://cdn1.bambulab.com/filament/a5e185aed14e6/filament-guide-en-4.pdf)
- [All3DP: Bambu TPU 75A](https://all3dp.com/4/bambu-labs-new-tpu-75a-is-ultra-soft-prints-fast-brings-back-2-85-mm-filament/) · [Tom's Hardware H2C review](https://tomshardware.com/3d-printing/bambu-lab-h2c-review) · [Bunnings TPU 85A](https://www.bunnings.com.au/bambu-lab-tpu-85a-light-cyan-spool-_p0854033)
- Prusa: [Prusament TPU 95A](https://blog.prusa3d.com/prusament-tpu-95a-now-thats-a-flex_115316/) · [Drying filament](https://help.prusa3d.com/article/drying-filament_332086) · [Water-soluble materials](https://help.prusa3d.com/article/water-soluble-materials-pva-bvoh_162860)
- Polymaker: [TPU95 TDS](https://polymaker.com/wp-content/uploads/lana-downloads/PolyFlex-TPU95_TDS_EN_V5.4.pdf) · [TPU90 TDS](https://polymaker.com/wp-content/uploads/TDS_Polymaker_PolyFlex-TPU90_V5.6_2025-12-11_EN.pdf) · [TPU95-HF wiki](https://wiki.polymaker.com/polymaker-products/polymaker-filaments/prime-materials/flexible-tpu/polyflex-tm-tpu95-hf) · [PA6-CF TDS](https://polymaker.com/wp-content/uploads/lana-downloads/PolyMide_PA6_CF_TDS_V5.4.pdf) · [PA12-CF TDS](https://polymaker.com/wp-content/uploads/lana-downloads/PolyMide_PA12_CF_TDS_V5.4.pdf)
- NinjaTek: [Technical specs](https://ninjatek.com/support/technical-specs/) · [Armadillo TDS](https://cdn.shopify.com/s/files/1/0603/6609/files/Armadillo-TDS.pdf)
- Recreus: [Shore hardness guide](https://recreus.com/en/blogs/learn-with-recreus-1/what-is-shore-hardness) · [Filaflex 70A TDS](https://cdn.shopify.com/s/files/1/0413/1065/0535/files/FILAFLEX_70A_ULTRA-SOFT___TECHNICAL_DATA_SHEET___TDS___2020.pdf) · [Filaflex 82A PDF](https://gzhls.at/blob/ldb/e/2/0/c/d335b4460a82721f2db2ac001e1de495e50b.pdf) · [Filaflex Foamy TDS](https://cdn.shopify.com/s/files/1/0413/1065/0535/files/FILAFLEX_FOAMY___TECHNICAL_DATA_SHEET___TDS___2023.pdf) · [Filaflex 95 Foamy](https://filament2print.com/fr/flexibles-tpe-tpu/2761-filaflex-95-foamy.html)
- colorFabb: [varioShore TPU](https://colorfabb.com/varioshore-tpu) · [How to print varioShore](https://support.colorfabb.com/hc/en-150/articles/360003021858-VarioShore-TPU) · [Arnitel ID2045](https://colorfabb.com/arnitel-id2045-grey)
- Siraya Tech: [Rebound PEBA 85A](https://siraya.tech/products/fibreheart-rebound-peba-85a-black-elastic-flexible-filament) · [PEBA 85A guide](https://siraya.tech/pages/siraya-tech-rebound-peba-85a-user-guide) · [PEBA 95A TDS](https://siraya.tech/pages/siraya-tech-rebound-peba-95a-tds) · [PEBA Air](https://siraya.tech/products/siraya-tech-rebound-peba-air-70a-95a-foamed-elastic-filament) · [Roamr TPU Air HR 80A TDS](https://siraya.tech/pages/roamr-tpu-air-hr-80a-tds) · [Roamr 85A guide](https://siraya.tech/pages/roamr-tpu-air-hr-85a-user-guide) · [TPU 64D manual](https://siraya.tech/pages/siraya-tech-flex-tpu-64d-filament-user-manual) · [TPU-GF guide](https://siraya.tech/pages/fibreheart-tpu-gf-filament-user-guide)
- [All3DP: PEBA 95A launch](https://all3dp.com/4/siraya-tech-launches-rebound-peba-95a/) · [All3DP: PEBA Air](https://all3dp.com/4/3d-print-lighter-stronger-springier-parts-with-nylon-based-foaming-rebound-peba-air/) · [All3DP: PEBA guide](https://all3dp.com/1/3d-printing-with-peba-the-super-bounce-alternative-to-standard-tpu/) · [All3DP: Siraya 3 materials](https://all3dp.com/4/siraya-tech-launches-three-new-flexible-materials-including-an-ams-compatible-tpu/) · [3DPI: Roamr](https://3dprintingindustry.com/news/new-tpu-material-could-boost-comfort-and-rebound-in-footwear-248538/)
- eSUN: [PEBA-85A](https://www.esun3d.com/peba-85a-product/) · [PEBA-LW](https://www.esun3d.com/peba-lw-product/) · [Cubic Tech AU PEBA 90A](https://cubictech.com.au/products/esun-peba-90a-flexible-3d-print-filament-800g-1-75mm) · [eTPU-95A aio.lv](https://aio.lv/en/product--esun-etpu-95a175gp1--4324275.md) · [3DJake eSUN TPU-95A](https://www.3djake.com/esun/tpu-95a-black-2)
- [Spectrum PEBA](https://spectrumfilaments.com/en/filament/peba/) · [MatterHackers PEBA 90A](https://www.matterhackers.com/store/l/black-mh-build-series-peba-90a-flexible-filament-175mm-08kg/sk/MSM1CGSU) · [Sunlu TPU](https://store.sunlu.com/products/moq-3kg-tpu-3d-printer-filament-1kg) · [Newegg Overture TPU](https://www.newegg.com/p/298-00N0-00080) · [QIDI TPU-GF](https://au.qidi3d.com/products/tpu-gf) · [Siddament TPU-CF 95A](https://siddament.com.au/products/tpu-cf-95a-black) · [Flex Hard CF TDS](https://3d-drucker-experte.de/media/pdf/35/05/f8/flex-hard-cf-TDS-en.pdf) · [Fabbaloo TPU-CF study](https://www.fabbaloo.com/news/researchers-investigate-tpu-cf-properties) · [Jabil PA4535CF TDS](https://www.jabil.com:443/dam/jcr:b08bf9d4-e9c1-46cd-9592-3150ac22dd32/Jabil_PA4535CF_Filament_TDS_030623.pdf) · [taulman PCTPE (MatterHackers)](https://matterhackers.com/store/l/taulman-natural-pctpe-175mm-1kg/sk/MCAMWFTM) · [UltiMaker TPU 95A TDS](https://um-support-files.ultimaker.com/materials/2.85mm/tds/TPU-95A/TDS-TPU95A-V2.01-250915.pdf)
- Research: [Schär et al. 2022, PEBAX FFF](https://mdpi.com/2073-4360/14/23/5092) · [PLA–TPU interface, Springer 2025](https://link.springer.com/article/10.1007/s00170-025-17099-x) · [PLA–TPU adhesion, Materials 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8585249/) · [Juncker Lab multi-material compatibility](https://static1.squarespace.com/static/5ab922b89f8770e76e7eded5/t/65c396f106c4b922514d20bf/1713908729893/Multi_Material_FDM_Compatibility.pdf) · [Raster-angle anisotropy, ETS](https://espace2.etsmtl.ca/id/eprint/32382/1/166%20-%20Effect%20of%20raster%20angles%20on%20the%20ani.pdf) · [TPU low-cycle fatigue, Rigotti 2021](https://pegoretti.dii.unitn.it/resources/Untitled-Folder/Papers/254-Rigotti-Low-cylcle-fatigue-PU_JAPS-2021.pdf) · [FDM TPU biomimetic midsoles, Fashion & Textiles 2024](https://fashionandtextiles.springeropen.com/articles/10.1186/s40691-024-00402-x) · [Lattice midsole patent US 12121099](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12121099) · [Shoe cushioning over 500 km, PMC5534152](https://pmc.ncbi.nlm.nih.gov/articles/PMC5534152) · [1985 shock absorption study](https://pubmed.ncbi.nlm.nih.gov/4025676/) · [Deakin EVA degradation](https://phys.org/news/2017-05-how-far-can-your-shoes.pdf) · [MDPI Lubricants 2025 printed tread](https://www.mdpi.com/2075-4442/13/2/89) · [WSU 3D-printed sneakers thesis](https://rex.libraries.wsu.edu/esploro/outputs/graduate/3D-Printing-Functional-Materials-for-Sneakers/99901019234801842)
- Footwear foams: [RunRepeat foam guide](https://runrepeat.com/guides/running-shoe-foams-guide) · [RunRepeat energy return](https://runrepeat.com/guides/energy-return-in-running-shoes) · [Outside: A-TPU](https://run.outsideonline.com/gear/a-tpu-super-foam/?scope=anon) · [Carbon / adidas 4DFWD](https://www.carbon3d.com/adidas) · [RunRepeat 4DFWD](https://runrepeat.com/adidas-4dfwd)
- Durability and chemistry: [Covestro TPU chemical properties](https://solutions.covestro.com/en/highlights/articles/theme/product-technology/chemical-properties-tpu) · [Formerra TPU](https://formerra.com/products/chemistries/thermoplastic-polyurethane-tpu) · [BASF Elastollan GripTec](https://plastics-rubber.basf.com/global/en/performance_polymers/products/elastollan/elastollan_griptec) · [SKF ECOPUR compression set](https://cdn.skfmediahub.skf.com/api/public/0901d19680186fdb/pdf_preview_medium/0901d19680186fdb_pdf_preview_medium.pdf)
- Safety: [BASF Ultrafuse TPU85A SDS](https://cdn.shopify.com/s/files/1/0789/2979/files/ULTRAFUSE_TPU85A_11120904_SDS_GEN_00_EN_2-0_NL07.pdf) · [RSC 2023 PU degradation/MDI](https://pubs.rsc.org/en/content/articlepdf/2023/ay/d3ay00173c) · [MDPI IJERPH 2021 printer emissions](https://www.mdpi.com/1660-4601/18/21/11670/html) · [Ann. Work Expo. Health 2025](https://academic.oup.com/annweh/article/69/3/284/7932357) · [Snapmaker TPU drying](https://www.snapmaker.com/blog/tpu-drying-temperature/)
