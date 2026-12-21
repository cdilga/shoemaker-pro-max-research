# Track: Custom orthotics and clinical/functional design guidelines for a DIY 3D-printed sole/insole

**Date:** 21 Dec 2026 · **Confidence tags:** [V] = read in a primary/secondary source this session; [S] = from a search snippet only (abstract level); [M] = my background knowledge, not verified this session (treat as a hypothesis to check).

---

## 0. Bottom line (read this first)

1. **Custom ≠ proven better.** The strongest syntheses (Cochrane 2022, 11 trials, 1,332 people) find custom foot orthoses (FO) beat sham clearly only for **painful pes cavus** (≈11/100 pain points at 3 months). For plantar heel pain, forefoot RA pain and juvenile arthritis, custom FO did **not** beat prefabricated or sham/non-custom comparators. [V]
2. **Comfort is the most reliable benefit.** Meta-analysis shows custom FO raise perceived comfort in healthy adults, and comfort links to a small running-economy gain. [S] So a comfortable, well-fitting insole is a legitimate goal even for people without pathology.
3. **Where "custom" really earns its keep: pressure redistribution** (diabetic or high-risk feet, painful forefoot). Rocker soles have strong evidence for lowering peak pressure; custom insoles moderate evidence; metatarsal pad/arch combination gives roughly 15–40% forefoot peak-pressure reduction depending on study. [V]
4. **A DIY maker should design for comfort, fit and load distribution, not for "correcting" biomechanics.** Keep corrections mild, make everything adjustable or replaceable, and send anyone with diabetes/neuropathy, a child, a structural deformity or a recent surgery to a clinician first.
5. **3D printing is clinically credible but not shown superior.** A 2025 review of 62 studies (33 insole-type) found printed devices at least as good as conventional on comfort/function, with mixed comfort data (two trials found *lower* comfort for printed shells). Few trials report shell thickness, lattice parameters, or durability numbers. [V/partly S]
6. **Spec direction for the project:** a replaceable ~3 mm semi-flexible insole shell/cap (TPU 90A–55D lattice zones + top cover), sitting in a sole with a deep-ish, reasonably firm heel cup, mild medial arch, mild rocker, and removable-insole architecture so a clinician can swap in their own device. Detail in §8.

---

## 1. Orthotic basics and evidence

### 1.1 Categories

| Category | What it is | Typical materials | Use |
|---|---|---|---|
| Prefabricated (OTC) | Mass-produced, sized only (Superfeet, etc.) | EVA/PU foam, rigid-ish cap | Comfort, mild arch support, trial before custom |
| Custom functional | Made from a 3D/2D foot impression, intended to alter foot/ankle function or loading | Polypropylene, carbon, nylon shells, 1.5–4 mm shells | Overuse injury, pes cavus, structural alignment issues |
| Custom accommodative | Total-contact, soft, redistribute pressure and cushion | Multi-density foams (Poron, Plastazote, EVA) | Diabetic/at-risk feet, painful prominences, arthritic feet |
| Semi-custom / 3D-printed "personalised" | Scan-driven, limited customisation (arch, size, weight) | MJF/SLS nylon or TPU, lattice | Consumer market |

IWGDF defines a custom-made insole as made from a 2D/3D impression, usually multilayer, often with a metatarsal pad or bar, designed to conform to the foot, cushion and redistribute plantar pressure. [V — IWGDF 2023 prevention guideline glossary]

### 1.2 Evidence by condition

| Condition | Best evidence | Effect size / verdict | Quality | Custom justified? |
|---|---|---|---|---|
| Plantar heel pain / fasciitis | Cochrane 2022 (5 trials, 691 pts); BJSM meta-analyses | Custom "may not reduce pain" vs sham at 3 or 12 months or vs non-custom at 2–3 months or 1 year; custom + night splints may help | "Silver"; low | Rarely; try prefab first [V] |
| Painful pes cavus | Cochrane 2022 (1 trial, 154) | Pain −11 pts (range 3–19) at 3 months, NNTB 5 | "Gold" (only condition so rated) | Yes [V] |
| Rheumatoid arthritis rearfoot | Cochrane 2022 (3 trials, 231) | −14 pts at 3 months vs supportive shoes/no treatment, NNTB 4 | Limited | Reasonable [V] |
| RA forefoot / metatarsalgia | Cochrane 2022; 2018 review of 9 RCTs (487 pts) on custom FO for forefoot pain | Cochrane: no clear benefit at 6 wks/3 months vs supportive shoes or soft non-custom FO. 2018 review: custom FO gave the most pain reduction in most included studies | Low | Unclear [V/S] |
| Hallux valgus | Cochrane 2022 (1 trial, 209); BMJ Open 2021 meta-analysis (9 studies) | Pain −9 pts (1–17) at 6 months vs no treatment; surgery beat FO by 10 pts at 6 months, 17 at 12 months. Toe separator best for HV angle (SMD 0.50) | Low | Optional symptomatic aid, not corrective [V/S] |
| Juvenile idiopathic arthritis | Cochrane 2022 (1 trial, 47) | −19 pts vs supportive shoes at 3 months; no difference vs prefab neoprene | "Silver" | Prefab first [V] |
| Patellofemoral pain | 2022 meta-analysis | Improves knee function and sport/rec function, **not** pain intensity; FO + exercise beats exercise alone | Low–moderate | Adjunct only [S] |
| Medial tibial stress syndrome | 2025 prevention meta-analysis; risk-factor reviews | Pronated foot posture is a strong-evidence risk factor; treatment effect of FO not confirmed in the data I read | Low | Unproven [S] |
| Achilles tendinopathy | 2015 systematic review | "Weak evidence": FO equivalent to physio and to no treatment | Weak | Not first line [S] |
| Running-injury prevention | 2022 meta-analysis, 12 studies, 5,321 runners | RR ≈ 0.6 for lower-limb injury, moderate quality; older (2007) pooled military data showed RR 1.49 (unfavourable) | Mixed | Plausible; unresolved [S] |
| Paediatric flexible flatfoot | Cochrane 2022 (16 trials, 1,058 children) | No support for high-cost custom FO in painless flexible flatfoot; newer 2024 meta-analysis finds pain/radiological benefit in older symptomatic children | Low | Not for asymptomatic kids [S] |
| Diabetic foot (at risk) | IWGDF 2023; Ahmed 2020 systematic review | See §3: pressure-relieving footwear is a strong recommendation for healed-ulcer feet | Moderate | Yes, clinician-led [V] |

**Why custom often fails to beat prefab:** the benefit seems to come from "something supportive and comfortable inside the shoe" more than from exact shape. Trials that use sham controls repeatedly show large sham effects. [M — consistent with the Cochrane conclusions above]

### 1.3 When custom is justified (practical rule)
- Painful pes cavus, RA/arthritic foot, structural deformity, prominent metatarsal heads in a high-risk foot, pre-ulcerative lesion, diabetic neuropathy with deformity.
- Failed trial of good prefab insoles (4–6 weeks) with a clear mechanical complaint.
- Odd foot size/shape, asymmetric legs, or shoe-fit constraints where an off-the-shelf shape cannot be made to fit.
- **Comfort/performance preference** in a healthy runner is a valid reason to customise, but should be framed as comfort, not treatment.

---

## 2. 3D-printed orthoses

### 2.1 Processes and materials

| Process | Material | Strength | Typical use | Notes |
|---|---|---|---|---|
| MJF / SLS nylon | PA11, PA12 (rigid shells) | Strong, thin (1–3 mm), no support, fatigue-resistant | Functional shells | Formlabs tested SLS Nylon 11, HP MJF PA11 and CNC polypropylene: all survived 60° static bend (≈40 mm) and 2 million dynamic bend cycles; Formlabs shell reached 4 million cycles with no damage; Ross Flex 1.5 million × 90° survived. Vendor-commissioned, shell thickness not stated. [V] |
| MJF / SLS TPU | Ultrasint TPU 90A, similar | Elastic, abrasion resistant | Semi-flexible/lattice insoles, cushioned | Materialise lists PA11 and Ultrasint TPU 90A-01 on MJF for orthotics [S] |
| DLS resin (Carbon) | EPU 41 etc. | Fine lattices, consistent | Diabetic insoles | Hudak 2022: printed lattice deformed only 9.5% after 1 million cycles at 300 kPa vs ≈25% for standard foam [V] |
| FDM | TPU 95A down to 60–70A | Cheap, accessible | Prototype/DIY insoles | Low-Shore TPU (60A/70A) is hard to print reliably [S] |
| DLP resin (flexible) | Elastic resins | Fine detail | Short-run | Durability/skin-contact data thinner [M] |

### 2.2 Clinical and engineering findings
- **2025 BMC Musculoskeletal Disorders review (62 studies, 3,815 participants):** printed orthoses performed at least as well as conventional on gait, function, comfort and fit. For insoles specifically, most studies were small and directional. [V/S]
- **Notable mixed findings:** two Xu 2019 trials (flatfoot, n=80; plantar fasciitis, n=60) found **lower comfort** with printed shells despite better metatarsal pressure. Wang 2021: 9 of 64 stopped due to discomfort. Walker 2023: printed insoles more comfortable than prefabricated on day 1 but no different from conventional by day 7/14. [V]
- **Pressure-optimised printed insoles** (Telfer 2017, 18 diabetic participants) cut mean peak pressure by ≈41 kPa (milled) vs ≈40 kPa (printed). [V]
- **Hudak 2022 case study (one 71-year-old diabetic):** peak pressure in the offload region fell from 248.8 kPa (shoe alone) to ≈208–209 kPa with printed insoles, and *rose* to 268.8 kPa with a standard-of-care insole. Shear stiffness matched foam (G ≈ 110–190 kPa vs 223 kPa for foam). n=1; preliminary. [V]
- **Durability:** one trial reports good durability over 21 months with a replacement recommendation at 18 months (summary-level, unverified). [S] A lattice study used ISO 10328 fatigue loading and concluded stiffness and energy dissipation matter more than infill density for peak pressure; gyroid TPMS suggested as best geometry. [S]
- **Lattice choice:** closed unit cells are stiffer than open; grid is stiffest; diamond gives the most uniform stress; Voronoi lattices can be tuned to match EVA foam stiffness to about 50% strain. [S]
- **Over-stiffness warning:** one study (Cheng 2021) found the "strongest" insole did not always perform best, probably due to over-cutting (excess arch). [V]
- **Moisture:** textile insoles had lower heel and sole humidity than printed TPU in one trial. [V] Printed shells need vent holes or a breathable top cover.

### 2.3 Commercial landscape (what actually exists, verified where marked)

| Product | Process / what's custom | Price | Notes |
|---|---|---|---|
| Superfeet ME3D | Scan (iPhone 13+ with iOS 26, or in store) captures arch shape, body mass, foot length; mass sets "Stability Lattice" thickness; structured printed cap + 4.5 mm (SuperRev) or 6.5 mm (SuperRev Max) foam | US$109.99–139.99 (+US$30 for Max); delivery 5–10 business days; 60-day guarantee | Superfeet states "exceeds 1,000 miles of projected cushioning durability" in lab testing and a general 500 miles/12 months for other insoles. Print process and polymer not disclosed. [V] |
| Materialise phits | Clinician-designed via CAD, MJF PA11 or TPU | Not found | Clinic-delivered [S] |
| Aetrex | In-store scanners + prefab/orthotic insoles | Prefab ≈US$60 (comfort insole); custom-printed price not found | [S] |
| Wiivv (iPhone-scan printed insoles) | Phone scan | Price not found; status in 2026 unconfirmed | [S] Check company is still trading |
| Stride Soles, SOLS, Sidas, Zoles, Currex, Footbalance | Mixed scan/semi-custom or prefab families | Not checked this session | Verify before citing |

Price anchor: a scan-based printed consumer insole costs roughly US$110–150; DIY material cost for an FDM TPU pair is likely well under US$10 [M].

---

## 3. Biomechanics and pressure targets

### 3.1 Pressure thresholds (the numbers that matter)
- **IWGDF 2023:** "Demonstrated plantar pressure relieving effect" means ≥30% reduction in in-shoe peak pressure at high-pressure locations during walking (vs current therapeutic footwear), **or** in-shoe peak pressure <200 kPa, when measured with a validated, calibrated in-shoe system with sensors ≈2 cm². Healed plantar ulcer (IWGDF risk 3): prescribe such footwear and encourage consistent indoor and outdoor wear — **Strong; Moderate certainty**. For deformity or pre-ulcerative lesion (risk 2–3): consider extra-depth shoes, custom footwear or insoles, toe orthoses — **Conditional; Low**. [V — I read this in the guideline PDF]
- Earlier work used ≥25% reduction or <200 kPa (Bus 2011). [V via Ahmed 2020]
- Extra-depth footwear = at least ~5 mm added depth vs off-the-shelf. [V]
- **Caution:** Lazzarini 2020 notes there are no known objective surrogate thresholds that indicate improved chances of ulcer healing; 200 kPa/30% are consensus targets, not proven safe limits. [partly S]

### 3.2 Effect of design features on peak plantar pressure (Ahmed 2020 review of 25 studies, no pooling) [V]

| Feature | Reported reduction | Notes |
|---|---|---|
| Rocker sole | up to 65% forefoot (n=10); "strong evidence" overall | Preece 2017: apex ≈52% of shoe length, ≈20° rocker angle, ≈95° apex angle gave 71–81% of cases below 200 kPa (extraction garbled in source; confirm) |
| Metatarsal pad | ≈16% alone; 36–39% with arch support (Guldemond 2007); up to 57% at 2nd MT head | Best when apex is ≈5–10.6 mm proximal to metatarsal heads, pad height 5–11 mm |
| Local cushion / plug removal | 15%; plug removal 32%, + arch support extra 9.5% | |
| Plastazote top cover | ≈14% | |
| Pad + cushion + cover combined | ≈22–24% | |
| Pressure-guided vs shape-only insoles | 21–32% better | Owings 2008 |
| Custom footwear overall | forefoot <200 kPa in only 29% of cases vs 81% midfoot | **Forefoot is the hard place** |

Another meta-analysis (54 studies) reported ≈36 kPa pooled reduction from metatarsal additions, and found arch profiles, metatarsal additions and apertures effective. [S]

### 3.3 Design parameters and how much correction is enough
- **Heel cup:** no industry standard. Sources describe shallow ≈10 mm, standard ≈14 mm, deep ≈18 mm, extra deep beyond. Deeper cups increase plastic contact and rearfoot control. [S]
- **Shell thickness:** conventional polypropylene 4.0 mm (<75 kg) to 4.5 mm (≥75 kg) in one study; milled blocks are stiffer than vacuum-formed sheet of the same thickness. [S] For nylon printed shells, 1.5–3 mm is the commonly quoted range [M — not confirmed in sources found; Materialise's generic PA12 guidance is ≥1 mm wall, 2–3 mm for hollowed parts].
- **Medial heel skive (Kirby):** creates a varus wedge within the heel cup. A 2 mm skive showed no significant pressure change; 4 and 6 mm skives *increased* peak pressure under the medial rearfoot in flat/pronated adults. [S] Implication: more correction is not automatically better; local pressure rises.
- **Rearfoot/forefoot posting angles:** I found no source giving evidence-based degrees. [M] Clinical practice commonly uses about 2–6° extrinsic rearfoot posting and a few degrees of forefoot posting; treat as a starting hypothesis only.
- **Arch fill:** high-volume arch support can annoy; "over-cutting" arch height reduced performance in a printed-insole study. [V] Start with ≈ the foot's own unloaded arch contour, not an arch lifted beyond it. [M]
- **Foot posture measures:** FPI-6 (multi-planar, reliable in a 30-person study) is preferable to navicular drop (unreliable, only fair agreement). A trial protocol uses navicular drop <5 mm minimal, 5–9 mm normal, ≥10 mm excessive; protocol-specific, not universal. [S]
- **Philosophy:** modern "tissue stress / comfort" thinking says orthoses work by altering load on symptomatic tissue and by comfort, not by "realigning" bones. [M, supported by the weak/inconsistent trial data above]
- **Over-correction risks:** new pain on the medial/lateral foot or arch, knee/hip symptoms, blisters at the heel cup, increased peak pressure under skive zones, supination-resistance rigidity causing lateral overload, and cramped toe box. Reported FO adverse effects in trials: added foot pain, ankle instability, skin irritation. [V]

### 3.4 The orthotic accommodation (volume) problem
- Removable sock liner: the shoe must have a removable footbed so a 3–6 mm insole replaces it, not stacks on it. NHS guidance recommends removable insoles, firm heel counters and extra toe depth. [S]
- Insole volume trade-offs: high-volume insole in a snug shoe = too tight; thin insole in a loose shoe = heel slip. [S] A heel-supporting insole reduces rearfoot dead volume.
- For a **3D-printed shoe you control the volume**: model the insole + last as one assembly. Subtract the insole volume from the interior, include a defined seat (recess 1.5–2 mm) so it cannot ride up, and keep forefoot depth ≥5 mm above the toe box when a thick forefoot cushion or met pad is present. [M design recommendation]

---

## 4. DIY / self-design: what NOT to do and safety rules

**Must involve a clinician (do not self-prescribe):**
1. Diabetes with any neuropathy, loss of protective sensation, PAD, or prior ulcer (IWGDF risk 1–3). Standard-looking pressure-relief doses, offloading and shoe fit must be verified with in-shoe pressure measurement. [V]
2. Children (growing feet, undiagnosed gait pathology; evidence for treating painless flexible flatfoot is poor). [V/S]
3. Rigid or structural deformity (rigid flatfoot, Charcot, severe hallux valgus, hammer/claw toes with callus).
4. Post-surgical, post-fracture, active infection, open wounds, rheumatoid with ulcers, unexplained persistent pain, night pain, swelling, redness.
5. Vascular disease, severe oedema, lack of sensation: numbness means pressure damage can occur unfelt.

**Safe zone for DIY (healthy adult, no neuropathy):** comfort tuning, mild arch support, heel-cup control, forefoot cushioning, mild rocker, mild met pad; changes made gradually.

**Red flags to stop and see a clinician:** pain that worsens over 2–3 days of wear, numbness/tingling, hot spots or red marks that persist >20–30 min after removal, blisters, callus under a metatarsal head, bruising, new knee/hip/back pain, toes cramped. [M]

**Iterative fit protocol:**
1. Baseline: comfort VAS (0–10) at 10 min, 1 h, and end of day, in each shoe.
2. Wear-in schedule (typical orthotic practice): 1–2 h day 1, add 1–2 h/day, build over 1–2 weeks; no running for the first 1–2 weeks. [M]
3. Change one parameter per iteration (arch height, heel cup, met pad) and keep a log.
4. Inspect skin after every wear for the first fortnight. Photograph pressure marks.
5. Pressure verification: ideal = in-shoe sensors (Pedar-class commercial systems cost tens of thousands of USD; Moticon/Tekscan/FSR hobby arrays are cheaper) [M]; fallback = pressure-indicating films, "ink mat" footprint, or Pressure-Plate/Phone-based apps (low accuracy). Never treat a DIY sensor as a clinical safety check.

---

## 5. Measurement-to-orthotic translation

| Measurement | Tool (DIY→commercial) | Design parameter it drives | Rule of thumb [M unless noted] |
|---|---|---|---|
| Foot length, width, ball girth, instep, heel width | Calipers/tape; phone photogrammetry/LiDAR scan; Volumental/Aetrex scanners | Insole outline, last volume, toe-box depth | Standing, weight-bearing; scan both feet |
| Arch height/flexibility (AHI, navicular drop, dorsal arch height ratio) | Ruler/photo-based, 3D scan seated vs standing | Arch fill volume, arch stiffness | Larger drop → firmer/more congruent arch; **but** keep corrections small; NDT has poor reliability [S] |
| Foot posture (FPI-6) | Observation, photos | Heel cup depth, medial skive, medial post | FPI ≥ +6/+7 = pronated range; ≈+4 mean in healthy adults [S] |
| Rear/forefoot alignment (varus/valgus) | Goniometer, clinician | Rearfoot/forefoot posts | Only a clinician should prescribe wedges beyond a few degrees |
| Plantar pressure map | Pressure mat, Pedar/Novel; phone-based approximations | Met pad position, local relief, rocker apex, softer zones under high-pressure sites | Use IWGDF-style targets (≥30% drop or <200 kPa) only when in-shoe measured |
| Centre of pressure path / gait line | Pressure plate | Medial/lateral post, arch support start point | Medial heel→2nd MT head is the typical "neutral" progression [M] |
| Body mass, activity | Scale | Lattice stiffness/shell thickness; ME3D scales stability lattice with mass [V] | Heavier = thicker/stiffer |

**Printable test insoles:** print 3–4 "trial insoles" (e.g. flat/soft, arch +3 mm, arch +6 mm, with/without met pad) at 50 g-class cheap TPU/PLA hybrid to let the wearer choose by feel before investing in the final. This matches how comfort-based selection works in the literature and avoids the "over-cut arch" trap. [M]

---

## 6. Comparison: designing options for the project

| Option | Pros | Cons | Fit with 600 km target |
|---|---|---|---|
| Single printed TPU insole (lattice zones) | Cheap, tunable, fits in any shoe | Cushion compacts; hotspot control limited | Replace at ≈300–600 km [M]; ME3D claims 1,000+ miles of cushion stack but that is a vendor lab claim [V] |
| Printed nylon shell + EVA/Poron top cover | Durable shell (millions of cycles), supportive | Shell can feel hard; comfort scores lower in two trials | Shell lasts; top cover is wear item (replace ~200–400 km) [M] |
| Integrated insole in sole | One part, tight tolerances | Not replaceable, hard for clinicians to modify | Poor for orthotic compliance |
| **Recommended:** replaceable insole + sole with supportive geometry | Best of both, clinician-swappable | Needs volume budget | **Good** |

---

## 7. Failure modes to design against
- Fatigue cracking at a thin arch/transition: use fillets, gradual thickness change; avoid sharp steps.
- Foam/lattice compression set: Hudak's foam lost ≈25% thickness in 1 million cycles at 300 kPa (≈ one year at 5,400 steps/day), while a printed lattice lost ≈9.5%. [V] For a 600 km life (~600,000 steps), plan for measurable compression: verify with your own cyclic test.
- Moisture/odour/skin reaction: vent the shell, use removable washable top cover; Superfeet itself disclaims hypoallergenicity. [V]
- Delamination of top cover; use mechanical retention, not glue-only.
- Heel slip from lost volume; insole seat and heel cup must be modelled with the shoe.
- Over-hard shell at the first metatarsal head causing pain; taper stiffness into the forefoot.

---

## 8. Recommendation for a custom multi-material shoe maker targeting 600 km life

**Positioning:** a comfort-and-fit-optimised shoe for healthy adults, with a **clinician-friendly removable insole slot**, not a medical device. State plainly that diabetics/neuropathic feet, children and post-surgical feet need clinical input.

### Spec (starting hypothesis; every number marked [M] needs bench/wear validation)

| Element | Spec |
|---|---|
| Insole architecture | Replaceable, 3.0–4.5 mm total (printed base 1.5–2 mm + 1.5–2.5 mm replaceable top cover); seat recessed in sole |
| Insole material | TPU 90A–55D print for a "cap" with a gyroid/Voronoi lattice zones; top cover EVA or Poron 1.5–2.5 mm, replaceable, perforated |
| Zones | Heel (softer, 60–70A-equivalent lattice), arch (firmer, 90A–95A, closed cell), forefoot (softer cushion, blended into rocker), 1st MT head (relief + stiff toe lever optional) |
| Heel cup | 14–18 mm walls, firm TPU 55D or PA, with smooth blend to the sole |
| Arch | Match standing contour of the user's scan, then lift ≤3–4 mm for first build; offer ±2 mm variants |
| Medial heel skive / posting | Off by default; max 2 mm if used (>2 mm showed pressure increase in study) |
| Metatarsal pad | Optional module, apex 6–10 mm proximal to MT heads, 5–8 mm high for comfort builds |
| Rocker | Mild forefoot rocker (apex ≈50–55% of length) in the sole for road running/walking; this has the strongest evidence for pressure reduction [V] |
| Shoe volume | Remove stock lining; add ≥5 mm toe-box depth headroom; model sock thickness; test fit with the insole in, not out |
| Orthotic compatibility | Insole slot depth sized for a clinician-made 3–5 mm device |
| Durability targets | Cyclic compression test on lattice at 300 kPa (≥1 million cycles, deformation ≤10–12%); shell: dynamic bend ≥2 million cycles |
| Replacement | Top cover at 200–300 km; insole at ~600 km; shoe sole as designed. All user-replaceable. |

### Validation plan
1. Bench: cyclic compression, Shore, compression set, lattice stiffness vs. foam baseline; dynamic bend.
2. In-shoe pressure for at least the builder (hobby FSR array acceptable for relative comparison only).
3. Staged wear tests: 50 km → 150 km → 300 km → 600 km with comfort VAS and photos of wear.
4. A podiatry/physio review of the design before offering the shoe to others.

### What to avoid
- Claims of treating plantar fasciitis, etc.; 3D-printed or not, evidence doesn't support custom superiority.
- Aggressive arch fill and medial skives.
- Gluing a lattice directly into the shoe (no way to replace or modify).
- Selling or lending to diabetic/neuropathic users without clinician sign-off.

---

## Key takeaways
1. Custom FO have clear evidence only for painful pes cavus, some RA/hallux valgus pain, and diabetic offloading; elsewhere they're equal to prefab/sham.
2. The commonly quoted diabetic targets are explicit in IWGDF 2023: ≥30% in-shoe peak-pressure reduction or <200 kPa, with in-shoe measurement.
3. Rocker soles (strong evidence, up to ~65% forefoot reduction) and metatarsal pad + arch (36–39%) are the best-evidenced pressure tools, and both are easy to build into a 3D-printed sole.
4. Printed insoles match conventional comfort/function but two trials show lower comfort for stiff printed shells; keep a soft top layer.
5. Lattice insoles can beat foam on compression set (9.5% vs 25% at 1M cycles in one study), which supports a 600 km life.
6. Modest correction beats heroic correction: deeper skives and over-cut arches increased local pressure.
7. Design the shoe around a removable insole and clinician override.
8. DIY exclusions: diabetes/neuropathy, children, deformity, post-surgery, vascular disease.

## Open questions
- What is the owner's foot condition? (healthy / pes cavus / planus / prior injuries.) This sets the arch strategy.
- Will an in-shoe pressure system be bought, or is relative FSR data sufficient?
- Will the shoe be offered to others? If yes, regulatory status (TGA in Australia: custom-made devices have a defined regime [M, not checked]).
- Which TPU grades and printers (other research tracks) can hit 60A–55D zones reliably, and what is their compression set at 300 kPa?
- Which shell/lattice combination is perceived as comfortable *and* durable (no good published data for MJF PA12 insoles; none found for FDM TPU lattices at 600 km).
- Verify Wiivv/Stride/SOLS current status and prices; I couldn't confirm them.

## Sources
- Cochrane 2022, Hawke et al.: https://www.cochrane.org/evidence/CD006801_custom-made-foot-orthoses-treatment-foot-pain
- IWGDF 2023 prevention guideline PDF: https://iwgdfguidelines.org/wp-content/uploads/2023/07/IWGDF-2023-02-Prevention-Guideline.pdf (PubMed: https://pubmed.ncbi.nlm.nih.gov/37302121/)
- Ahmed et al. 2020, J Foot Ankle Res (footwear/insole features): https://pmc.ncbi.nlm.nih.gov/articles/PMC7271493
- Lazzarini et al. 2020 offloading review: https://pmc.ncbi.nlm.nih.gov/articles/PMC8370012
- 2025 BMC Musculoskelet Disord review of 3D-printed orthoses: https://pmc.ncbi.nlm.nih.gov/articles/PMC12400727/
- Hudak et al. 2022, 3D-printed elastomeric insoles: https://pmc.ncbi.nlm.nih.gov/articles/PMC9210925
- Formlabs rigid insole shell testing: https://formlabs.com/global/blog/sls-3d-printed-insoles-mechanical-performance-analysis/
- Superfeet ME3D: https://www.superfeet.com/me3d/ and FAQ https://www.superfeet.com/en-eu/faq
- Materialise phits: https://www.materialise.com/en/healthcare/patients/phits-custom-3d-printed-insoles ; orthotics: https://www.materialise.com/zh/industries/medtech/orthotics-prosthetics
- Plantar heel pain meta-analyses: https://pubmed.ncbi.nlm.nih.gov/29555795/ ; https://pubmed.ncbi.nlm.nih.gov/28935689/
- PFP meta-analysis 2022: https://pubmed.ncbi.nlm.nih.gov/35721679/
- MTSS prevention 2025: https://pubmed.ncbi.nlm.nih.gov/40633262/
- Achilles tendinopathy orthoses review: https://pubmed.ncbi.nlm.nih.gov/25108348/
- Running injury / FO kinetics: https://www.pubmed.gov/38367456/ ; comfort and running economy: https://pubmed.ncbi.nlm.nih.gov/34726119/
- Paediatric flatfoot: https://www.cochrane.org/CD006311 ; https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9825043/ ; https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11327157/
- Hallux valgus orthoses: https://pubmed.ncbi.nlm.nih.gov/34408037 ; forefoot pain review: https://pubmed.ncbi.nlm.nih.gov/29423640/
- Kirby skive / heel cup: https://opedge.com/design-modifications-for-functional-foot-orthotics ; https://link.springer.com/doi/10.1186/1757-1146-5-20
- 3D-printed lattice insole studies: https://pmc.ncbi.nlm.nih.gov/articles/PMC8600303/ ; https://pmc.ncbi.nlm.nih.gov/articles/PMC11220122 ; https://link.springer.com/10.1007/s00170-025-16204-4
- Insole volume/fit guidance: https://www.rei.com/learn/expert-advice/insoles ; https://www.uhb.nhs.uk/media/cyajtzkw/guide-to-footwear-for-insole-use-orthotics-pi.pdf
- Foot posture measures: https://pmc.ncbi.nlm.nih.gov/articles/PMC8486009
- Ongoing 3D-printed vs thermoformed FO trial: https://clinicaltrials.gov/study/NCT07971366
