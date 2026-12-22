# AI-cost lens, knitted-upper re-check & raw-wool end-to-end (22 Dec 2026)

**Why this note:** two corrections to earlier assumptions.
1. **Software/programming/design labour is trending to ~A$0** wherever the task can be measured or simulated. Many earlier notes treated “learning CAD/lattice/FEA/Klipper/pattern software”, “needs a programmer”, “budget engineering time” or “buy the ecosystem for ease of use” as big costs. That is mostly false now: AI can write, wire and iterate the code/design; the scarce inputs are physical measurements, machine time, materials and validated wear testing.
2. **Knitting re-check:** earlier guidance (“skip knitting; Kniterate $26k; industrial €35k”) overlooked the **used/new Chinese shoe-upper flat knitting machine market at ~US$3.5–9k** and the cheap **Brother + AYAB** path — and treated the DIY/stepper route too dismissively. Also investigates **raw sheep wool → scoured → carded → spun → yarn → knit upper** end to end.

---

## 1. AI lens — what is actually expensive now?

**Near-zero / AI-solvable when measurable or simulable:**
- Scan → last morphing + per-foot allowances (Blender/Python/trimesh scripts), parametric sole bodies, grade/zone thickness, graded gyroid/TPMS/SDF lattice generation, multi-part 3MF export, slicer modifier automation (Orca/Bambu Studio CLI).
- FEA setup/post-processing (CalculiX/PrePoMax/FEBio scripts, coupon calibration, DOE, statistics, fatigue-curve fitting, pressure-map → density field).
- Firmware/machine control: Klipper macros, toolchanger docks/pick-place/offsets, input shaping, filament profiles, CAN/stepper tuning, safety interlocks, camera failure detection; printer-farm job queues.
- Knit CAD/pattern generation for AYAB/Img2Track/industrial flat machines, size grading from scan dimensions, jacquard/float generation, machine-vision stitch inspection.
- Mould/former CAD (draft, vents, registration keys, split lines), thermoforming tool generation, composite layup patterns.
- Measurement pipelines: photogrammetry cleanup, phone-scan calibration, pressure insole calibration/analysis, test-rig logging, wear-study database, image-based tread/peat measurement, reporting UI (this brief).
- Business/ops: quoting, BOM/costing, supplier search, instruction generation, SOPs, e-commerce, image renders.

**Still genuinely expensive / cannot be simulated away:**
- Printer hours and filament (20–55 h and A$25–60 per pair of soles; 45–100 h whole-shoe prints).
- Physical sensors/rigs: load cells, cameras, pressure insoles, scanner hardware, mechanical fatigue rig, wear-testing.
- Machine tools: knitting machine + shipping/rigging/floor space, mould/furnace/vacuum equipment, CNC/laser, sewing/heat press.
- Human field data: 600 km logged wear trials, blinded comparison, clinician review for orthotics/diabetic users.
- Material/process qualification: batch consistency, adhesion, fatigue, wet grip, hydrolysis; cheap supplier risk.
- Logistics/duty/import; power/ventilation/workshop space; time to physically build/commission/tune machines.

**Decisions this changes:**
- **Don't pay for software seats or ecosystems.** Free stack + AI is enough: Blender/Python, CloudCompare/PyMeshLab, PrePoMax/CalculiX/FEBio, Orca/Bambu Studio/PrusaSlicer, AYAB/Machine control scripts. nTop/Rhino/Fusion paid tiers are optional conveniences, not requirements.
- **Open/DIY hardware becomes more attractive:** Voron/RatRig/Sovol toolchanger (AI writes macros and calibration scripts; remaining cost is physical build/commissioning time), AYAB Brother hack, OpenKnit/Circular Knitic firmware, custom mould/FEA pipelines. Still count real commissioning hours and hardware robustness, not “programming skill”.
- **Budget shifts to truth machines:** printer, dryer/filtration, durometer/load cells/rigs, scan + pressure measurement, wear-test shoe budget, and (later) a used shoe-upper knitter or mini-mill processing. Add A$300–600 for a sensor/rig kit before considering paid software.
- **Validation discipline is now the bottleneck:** AI can generate 100 plausible sole designs a day; only coupons + pressure + 600 km wear can tell you which are real. Keep the gates in the Durability tab.

---

## 2. Knit machines — re-checked with real prices (Dec 2026)

**Earlier recommendation was too pessimistic.** We compared Kniterate ($26k) and industrial new machines (€35k+ used Shima) and said “skip knitting”. The missing middle: **used/new Chinese 14G shoe-upper flat knitting machines at ~US$3.5–9k**; **used Brother + AYAB at ~A$500–1,800**; **3D-printed circular sock machines** for booties; and AI-generated patterns/grading make the design side near-free.

| Route | Price (Dec 2026, search snapshots) | Gauge / capability | Verdict for our shoe |
|---|---|---|---|
| **Used Chinese shoe-upper flat machine** (Cixing SF3 36" 3-system shoe vamp; used 3-system sports running-shoe-upper machine; Cixing HP2-52S/SF3-36S/SF3-52S 14G 2017–19) | **US$3,300–4,500** single/used listings (one lot $2,800–3,200 at 30-pc MOQ); Alibaba used Cixing SF3 36" **$4,500** | 14G (some 12/14/16G), 36–52", 3 systems, jacquard/transfer/tuck/eyelet; 16 yarn feeders on new SF; ~100 pairs/day factory claim | **Best value path to real seamless/3D shoe uppers.** Cheap enough vs printers; but 935–1,280 kg, 2.3–3.25 m long, 1.9 m tall, 1.5 kW 220V single-phase (Cixing SF specs); shipping/rigging/floor space + used-machine risk. Needs yarn cones + pattern conversion; AI can help generate/convert patterns and grade sizes |
| **New Chinese shoe-upper flat machine** (Arrow Star AS52-3S 56", 12/14G, 3-system; HAOYUE/others 36" 3-system; "3D flyknit shoe upper" 10G?/12–16G) | **US$5,200–8,900** (some 36" **$7,220–8,900**; flyknit upper quotes $5.2–5.8k / $3.5–4k at volume; AS52-3S $9.5–10.8k; compact 22" CY-2-22 14G shoe-vamp machine = negotiate) | 12–16G, 36–72", three-system jacquard; some with 16 feeders; supports transfer/tuck/eyelet/jacquard/shaping | New gives warranty/spares/support; 22" compact 14G machine (1800×1000×1400 mm) could fit a garage; still heavy. Buy after validating upper design via factory samples or used machine |
| **Used Stoll / Shima (sweater/shoe capable)** | ~US$4,300–9,700 used (Stoll CMS 502 ~$7k; Shima SVR122-like $5–5.5k; shoe-vamp upper machine $8–8.5k); used Shima SWG041n2 €35,500 for whole-garment | 7–14G, industrial reliability when serviced; proprietary CAD/parts | Good if a known-good machine + spares/technician is local; higher integration risk than Chinese 14G shoe machines |
| **Kniterate** | Website May 2026: **€14,399 launch (was €15,999)** ≈A$25–28k; 250 kg, 85 dB; shipping/duty/training extra; co-founder acknowledged Sept 2025 delivery backlog/cash-flow constraints | 7G, 252 needles/bed (504 total), 6 yarn carriers, shaping automatic; published width conflicts (29" vs 36"); tuck+knit same traverse limitation | Not a budget machine; 7G coarse for fine shoe uppers; good for panels/prototypes/panels if EU support matters. Only buy through a sample test |
| **Brother KH-940 (or 930/950i/965i/900/910/CK-35/KH-270) + AYAB** | Used **€300–2,500** (eBay ~£300–1,000; US $695–1,541; reconditioned £1,650–2,100); AYAB Shield v1.4TH for Arduino Uno R3 (open hardware CC BY-SA; parts ~€20–50: 2× ULN2803A, etc.; or EMSL AYAB Interface board no soldering) | Standard **4.5 mm** gauge (200 needles, 2-colour single-bed + double-bed jacquard with ribber); AYAB replaces controller reversibly (Arduino Uno R3, AYAB 1.0); you still push the carriage by hand; Img2Track (KH-970 etc; 60-stitch free, 200 with key) is the cable-only alternative | **Cheap, practical way to knit booties, collars, stretch panels, sock-bootie liners and test swatches**; 4.5 mm is coarse relative to 14G shoe uppers, so use as comfort inner layer or under a TPU cage; AI can generate AYAB images/patterns and grading. Condition of 1980s electronics is the risk; AYAB cannot fix dead solenoids |
| **3D-printed circular sock machine (CSM) / stepper DIY** | Free STLs: Legare-style CSM with ribber (Printables 355228, 62 files, 40+ printed parts), CSM under €50 design (Printables 1444730, 4.5 mm BB bearings), Sockinator 80-needle (Thingiverse 6160954), Circular Knitic (open hardware, NEMA23 stepper, 60 needles, Arduino Uno, laser-cut acrylic, BOM CSV), OpenKnit Wally120 flat machine (original BOM ~US$400: 120 needles, one stepper + four servos + Arduino Leonardo, 3D printed parts, acrylic/aluminium frame; early beta and dated) | Circular: tubes only (sock/bootie, heel/toe with hand-manipulated needles; some motorised) ~60–80 needles; OpenKnit flat: coarse 120-needle experimental machine | **Yes, a few steppers + 3D printing can make a real circular bootie/sock knitter** (weekend-to-weeks build; BOM ~€50–300 + needles; commercial metal needles needed). A **shaped fine-gauge flat shoe upper** is much harder: 200–500 latch needles, selection/transfer, yarn carriers, take-down precision; OpenKnit was slow/beta and is not a 14G shoe-upper replacement. AI writes motor/firmware/pattern code easily; the hard part is needle/cam friction, tension, tuning and reliability |
| **Outsource first knit uppers** | Contract knit factories (China shoe-upper flat-knit mills; seamless garment makers) / local sample knitters — quote needed | 14G jacquard, 3-layer structures, sample-to-production | **Recommended first step before buying a knitter:** pay for 2–4 sample uppers on real 14G machines, test fit/wear, then decide whether in-house machine pays back (one used machine may equal 10–30 sample runs) |

### Design recipe for a durable knit shoe upper (from Woolmark/industry)
- **3-layer flat-knit structure (14G Stoll/Woolmark):** inner **100% Merino** for next-to-skin comfort/dryness/odour; middle **fusible yarn** (~100 denier preferred) to heat-fix the 3D shape; outer **wool/polyamide Sirofil-type yarn** for abrasion resistance.
- **Proven examples:** APL TechLoom Breeze = **80% Australian Merino wool blend** in a stretch-rebound knit upper (Woolmark certified); Vivobarefoot 3D-knitted Merino blend (highly twisted Südewolle yarn, Stoll 14G).
- **Reinforce the failure zones:** toe-box crease, heel lining and eyestay still fail first; add TPU film overlays/printed TPU cage, fusible yarn in the vamp, and a printed/thermoformed heel counter. Pure wool on the outer abrasion surface is not enough.
- **Gauge reality:** 14G = fine dense shoe-upper knit (industrial); 7G Kniterate and 4.5 mm domestic Brother are coarser; circular sock machines make tube booties. Match yarn count to gauge (Nm/denier); AI can generate shape/grading once the machine API/pattern format is known.

### Hardware recommendation (knit)
1. **Months 0–3 (sole-first):** buy 2–4 cones of **75/25 merino/nylon** or 80% merino stretch yarn (ready-made) + optionally a used **Brother KH-940 + AYAB** (A$500–1,800) or a 3D-printed circular sock machine for **booties/panels**; learn gauge/pattern/fit cheaply. AI helps with AYAB patterns.
2. **Months 3–6:** outsource 2–4 sample **14G shoe uppers** (3-layer wool/fusible/nylon or synthetic engineered mesh) from a shoe-upper knit factory; compare against cut-and-bond mesh/strobel upper. This validates design without capex.
3. **After a validated upper design + ~100 km wear:** buy a **used/new Chinese 14G shoe-upper flat machine** (target US$3.5–7k used; compact 22–36" if space-limited) OR continue outsourcing small runs. Budget shipping/rigging (~1 t), 2.4×1.0 m floor + 1.9 m height, 220V, yarn supply, spares; AI covers the pattern/grading/config software side. Keep the H3C for TPU cages/counters and moulds.
4. **Don't buy Kniterate** at €14.4–16k unless you need its specific 7G panels/studio workflow and can test one first; a used Chinese shoe machine + Brother/AYAB combo costs less and does more relevant work.

---

## 3. Raw sheep wool → yarn → upper: full end-to-end reality check

### Costs of fibre and processing (verified Dec 2026)
| Item | Cost | Notes |
|---|---|---|
| Australian wool auction (clean, Dec 2026) | **A$17.75/kg clean** EMI (Eastern Market Indicator, Dec 2026); 19 micron ~A$22.02/kg clean / ~A$14.60/kg greasy (Nov 2026); 21 micron ~A$59.70/head; ~5 kg greasy fleece/head → ~A$73/head at 19µ | Commodity prices are per clean kg; farm-gate/hobby raw fleece often **A$10–20/kg greasy**. Top-making/roving/yarn retail adds margin |
| Hobby raw fleece (AU example) | Tarndie (VIC) Polwarth raw fleece **from A$27** for 2–3 kg (≈A$9–14/kg), 21–23µ, 9–13 cm staple, skirted | Uncoated, non-mulesed; contains dirt/VM; a 2–3 kg fleece yields ~1–1.5 kg usable after skirting/scouring/carding (20–50% loss typical; HMI yield 17–21µ ≈65–67% at top stage) |
| Scouring | NZ Greenacres **NZ$5.50/kg** scour, **NZ$18/kg wash+card**; US ~**$4.75–10/lb** raw; UK Shire Mill → roving £40/kg all-in | Hot water + non-ionic detergent; lanolin removed; no agitation/felting; 1–2 h + 24–48 h drying. Superwash (shrink-resist) is an industrial chemical process (Hercosett/chlorination) — not a home step |
| Carding | Greenacres NZ$13/kg; US mills **$14–23/lb** finished/incoming; drum carder **$600+**, hand carders ~$100 | Opens/blends fibres; essential before spinning; VM removal |
| Spinning | Mini-mill charges ~**£40–60/kg incoming → ~£65–70/kg finished yarn** (UK info); US mills **$30–57/lb** ($66–125/kg) for carded+spun; Shire Mill **£75–90/kg finished** (chunky→4-ply); hand-spun 0.5 kg ≈ 2 weeks | Small mills have minimum batches (1–5 kg/lot); shipping both ways; yield loss after scouring/carding |
| DIY spinning equipment | Used wheel $200+ (new $600–1,200), e-spinner $150–300 (Electric Eel), drop spindle ~$20; carders $100–600+ | Cash-cheap used, but **labour dominates**: 1 kg yarn by hand is weeks of spinning/ply/ finishing; don't value your time at zero unless it's a hobby |
| Ready-made wool/nylon sock yarn vs DIY | Ready **75/25 merino/nylon 4-ply** cones/skeins retail ~A$30–90/kg; luxury hand-dyed £/€ higher | Superwash, high-twist, nylon-reinforced — already engineered for abrasion and machine knitting; hard to beat on cost and consistency for first builds |

### End-to-end options for ~1 kg of yarn (enough for 4–8 upper/bootie trials + swatches)
1. **Cheapest cash + least hassle (semi-DIY via mini mill):** buy 2–3 kg local raw fleece (A$27–60) → send to mini mill: wash + card + spin to 4-ply/fingering (≈A$100–250/kg finished, 4–12 week turnaround) → receive ~1 kg custom yarn for roughly **A$150–300 total** (plus freight). Blend 20–25% nylon at carding, or ply with nylon thread, for abrasion. Use on Brother+AYAB (4.5 mm) for booties/panels or send pattern to a 14G knit sample service.
2. **Full DIY (cash-cheap, time-expensive):** buy raw fleece (~A$10–20/kg) + hand carders (~$100) + used wheel/e-spinner ($200–350) → scour/card/spin/ply yourself: ~A$150–450 equipment + 2–6 weeks part-time per kg. Good if spinning is a hobby; produces uneven thickness unless practised — risky for 14G machine (needs consistent fine count) but acceptable for coarse 4.5 mm panels/booties and comfort inner layers.
3. **Buy ready yarn (recommended for first prototypes):** 75/25 merino/nylon knitting yarn or 80% Merino stretch yarn; faster, consistent, superwash, abrasion-ready. Use raw-wool story later as a premium "single-origin local fleece" line once fit/wear is solved.
4. **Ignore wool for the outer upper:** pure wool is soft/breathable/odour-resistant but low abrasion/wet strength; the 3-layer Woolmark approach (inner merino, middle fusible, outer wool/polyamide) or wool blend **plus TPU overlays/cage + rubber/TPU protections** is the realistic 600 km construction. Raw hand-spun pure wool would fail at the toe crease/heel quickly.

### Raw-wool verdict
- **"Cheap end to end" is true at the fleece and mini-mill level (roughly A$150–300 per kg finished custom yarn, plus your time) — but not cheaper than buying engineered 75/25 wool/nylon yarn for prototyping**, and it does **not** solve the durability problem by itself.
- **Recommended wool strategy:** source local non-mulesed Merino/Polwarth fleece (A$10–20/kg greasy) for story/premium inner layers; have a mini mill produce a 75/25 wool/nylon 4-ply or a 3-layer knit specification (merino inner / fusible mid / wool-nylon outer); keep knit gauge 14G for outer upper or 4.5 mm for bootie/panels; add TPU cage/fusible/heel counter. Track greasy→clean yield (~50–65%), yarn count, Martindale/abrasion and wet strength before 600 km trials.
- If you want wool processing in-house eventually: start with a used spinning wheel/e-spinner + hand carders (~A$300–500) and a used Brother+AYAB; consider a drum carder only after proving demand. A mini-mill toll service is cheaper than owning carder+spinner until >5–10 kg/batch.

---

## Sources / links
- AI lens: this brief’s Software, Printers and Build-plan panels; AYAB/OpenKnit/GitHub/Klipper docs linked below.
- Knit hardware:
  - Cixing SF series shoe-upper flat machine specs: https://www.cixing-group.com/products/shoe-upper-flat-knitting-machine/sf-series
  - Used Cixing SF3 36" shoe vamp $4,500: https://alibaba.com/product-detail/Good-Condition-Used-Cixing-SF3-36_1601938556402.html
  - Used Cixing HP2/SF3 14G 2017–19 $2,800–3,200 (30-pc MOQ): https://hftextilemachinery.en.made-in-china.com/product/qFxQsTpObukg/China-Cixing-Shoe-Upper-Flat-Knitting-Machines-New-HP2-52s-Sf3-36s-Sf3-52s-36-52-Inches.html
  - 3D shoe upper flat machines $5.2–9.8k: https://www.accio.com/plp/3d-shoe-upper-knitting-machine-wholesale
  - Arrow Star AS52-3S $10.8k/9.5k: https://www.alibaba.com/product-detail/Knitting-machine-for-sneaker-uppers-shoe_62594402466.html
  - 22" CY-2-22 14G shoe-vamp machine: https://m.made-in-china.com/product/3D-Automatic-Shoe-Upper-Knitting-Machine-Shoe-Making-Machine-915160815.html
  - Kniterate pricing €14,399–15,999: https://www.kniterate.com/product/customist-launch · FAQ (250 kg, 85 dB): https://support.kniterate.com/faq/
  - Kniterate delivery/cash-flow note: https://innovationauthority.com/entries/kniterate
  - Brother KH-940 prices: https://www.knitsewworld.com/used-knitting-machines (US$695–1,541) · https://www.machine4u.co.uk/collections/brother-knitting-machine (£1,650–2,100 reconditioned) · eBay DE/UK listings €300–2,500
  - AYAB supported devices / shield / interface: http://www.ayab-knitting.com/supported-devices · http://www.ayab-knitting.com/ayab-shield · https://shop.evilmadscientist.com/productsmenu/835
  - Img2Track vs AYAB guide: https://thatpainter.com/how-to-hack-a-brother-knitting-machine-cables-img2track-and-ayab
  - OpenKnit: https://github.com/g3rard/OpenKnit · https://www.instructables.com/Building-the-Open-Knit-machine/ (BOM: 120 needles, 1 stepper, 4 servos, Arduino Leonardo) · http://openknit.org/build/
  - Circular Knitic: https://github.com/var-mar/circular_knitic (NEMA23 stepper, 60 needles, Arduino Uno) · 3D-printed CSM: https://www.printables.com/model/355228-circular-sock-knitting-machine-for-my-mom-and-you · CSM under €50: https://www.printables.com/model/1444730-circular-knitting-machine-csm · Sockinator: https://wiki.hackerspace.pl/projects/sockinator
- Wool knitting: Woolmark footwear toolkit https://www.woolmark.com/globalassets/_06-new-woolmark/_industry/support/resources/exclusive-resources/block-1---wool-in-the-world/gd4385-merino-wool-footwear-toolkit.pdf · Woolmark knit upper 3-layer https://www.woolmark.com/industry/product-development/product-innovations/wool-knitted-upper · Vivobarefoot x Woolmark https://www.woolmark.com/industry/product-development/product-innovations/vivobarefoot-x-woolmark · sock yarn 75/25 rationale https://thewoolshop.co.nz/blogs/news/how-to-choose-sock-yarn-what-actually-makes-a-good-sock-yarn
- Wool prices/processing: Wool market update Nov 2026 https://episode3.net/fibre/wool-market-update-nov-2026 · AWI Week 24 Dec 2026 https://www.wool.com/market-intelligence/weekly-price-reports/20262027/week-24-december-2026 · Tarndie raw fleece https://www.tarndie.com/onlineshop/p/raw-fleece · Greenacres NZ prices https://www.greenacresfibres.co.nz/prices.php · Shire Mill UK https://www.shiremill.co.uk/processing-options · Small-scale yarn making info sheet https://www.thenaturalfibre.co.uk/sites/default/files/files/nfc%20info%20on%20smallscale%20spinning%20July%202019.pdf · Spinnery US 2026 price sheet https://www.spinnery.com/wp-content/uploads/2026/05/2026-Custom-Price-sheet.pdf · fleece processing times/loss https://dreamcatcheralpacas.com/posts/how-to-process-a-fleece-for-spinning · spinning equipment costs https://textiledataviz.org/Textiles/Spinning
