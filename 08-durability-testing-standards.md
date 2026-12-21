# 08 — Engineering and validating a 600 km shoe

**Shoemaker Pro Max · 21 December 2026 · Australia**  
Scope covers custom road walking and running. Prices and stock are web snapshots. Numbers marked as proposed are workshop decisions to validate against a commercial control, outside certification or clinical practice.

## Recommendation for a custom multi-material shoe maker targeting 600 km life

**Build a serviceable hybrid first.** Put a graded, printed thermoplastic polyurethane (TPU) midsole between a removable sockliner or orthosis and replaceable rubber ground-contact pads. Make a second version with dense printed TPU pads on the same geometry. Compare wet traction, abrasion, peel and mass before investing in more print heads. Keep the better outsole, even if both midsoles look pristine.

Define two outcomes in advance. **Unrepaired life** ends at the first functional failure or replacement. **Service life** can reach 600 km with documented consumable changes, provided the original structural midsole, upper, fit and intended support survive. Report each repair, cost, downtime and kilometres on each component. A new sole at 350 km gives a 350 km original sole. Require both shoes to pass. Publish results by wearer, surface and configuration.

## Translate distance into exposure

A step goes from one foot to the other. A stride returns to the same foot. The often-quoted 600,000 steps assumes **1 m per step**, or a 2 m stride. A literal 1 m stride doubles that step count. For symmetric gait, contacts per shoe ≈ km × steps/km ÷ 2. Hours = total steps ÷ cadence ÷ 60, using both feet for cadence.

| Example over 600 km | Steps/km | Steps across pair | Contacts per shoe | Cadence, steps/min | Moving hours |
|---|---:|---:|---:|---:|---:|
| Run, 1.25 m steps | 800 | 480,000 | 240,000 | 180 | 44.4 |
| Run, 1 m steps | 1,000 | 600,000 | 300,000 | 170 | 58.8 |
| Walk, 0.77 m steps | ≈1,300 | 780,000 | 390,000 | 110 | 118.2 |
| 300 km each, last two profiles | 1,150 average | 690,000 | 345,000 | 170 / 110 | 88.5 |

These are scenarios. Measure steps over a known route at each pace. Short steps can push the requirement above 400,000 contacts per shoe. At 30 km/week a pair reaches 600 km in 20 weeks. Two equally rotated pairs each see 300 km in that time and reach 600 km each in 40 weeks. Record rest, standing hours and calendar age independently. Rotation allows drying and recovery but provides no automatic mileage bonus.

Keller et al. measured vertical peaks rising from about 1.2 body weights walking to 2.5 at 6 m/s [1]. For 80 kg including pack, that spans **0.94–1.96 kN** through the supporting foot. Do not apply this entire load to a small heel coupon. Integrate measured regional pressure over area. For example, 200 kPa mean over 20 × 20 mm is 80 N. Record contact time, strike, slope and braking. Walking accumulates more compressions, running changes loading rate and peak, and court sports add lateral shear and twisting that require separate trials.

## What wears out and when

Brooks quotes 300–500 miles (483–805 km) for performance running shoes [2]. No defensible universal failure order emerged. A heel striker may wear through lateral rubber before the foam packs down. Another wearer may lose support or tear a lining while tread remains. The printed column below gives **inspection hypotheses** because comparable long-distance data are sparse.

| Distance | Conventional evidence and checks | Printed or hybrid checks |
|---|---|---|
| 0–300 km | Establish break-in separately. One of three models changed tibial acceleration significantly by 50 km [3]. Look for sockliner flattening, hot spots, heel rub, toe mesh and early glue lift. | Look from the first outing for incomplete welds, seam splits, buckled cells, loose pads and hard edges at material transitions. |
| 450–500 km | In 15 rearfoot runners, investigators estimated 16–33% heel cushioning loss by 480 km. Runners still struggled to detect the change at 640 km [4]. Check foam set and support under load. | Compare deflection and rebound by zone. Look under the liner for broken infill, squeaks, heel lean, polished lugs, forefoot cracks and adhesive separation. |
| 600–800 km | In 33 runners the New Balance 738 largely preserved the pressure pattern at 700 km except at midfoot [5]. Check outsole drainage, heel lining, eyelets, upper tears and toe bond. | Require retained cushioning, grip and attachment. Inspect pad corners, wear-through into lattice, layer separation, trapped grit and fatigue at stiff inserts. |
| 1,000 km | A small conference study of three models found changes generally under 10% in acceleration and pronation relative to controls [3]. These endpoints cannot establish tread safety. | Optional extension only after passing 600 km. Recheck hydrolytic damage, repaired joints and liner. Section a retired shoe to compare failed and intact zones. |

**Why test several endpoints?** Cook et al. found less than 60% initial shock absorption remaining after 250–500 simulated miles, with smaller losses in volunteer-worn shoes [6]. One EVA study reported mean peak plantar pressure doubling after 500 km [7]. In 22 trained runners at 13 km/h, energy cost rose from 14.87 to 15.21 W/kg in worn PEBA shoes after 450 km, whereas EVA changed from 15.15 to 15.13 W/kg [8]. Economy, interface pressure, impact absorption and perceived comfort measure different things.

**Foams and lattices.** Aimar et al. tested three EVA foams, expanded TPU and PEBA for 200,000 severe cycles (maximum logarithmic strain 1.6, roughly 80% thickness reduction). The TPU had the slowest deterioration, yet lost 25% of initial specific peak stress and 40% of specific absorbed energy. EVA showed greater initial residual strain than TPU and PEBA [9]. Residual strain during rapid cycling differs from compression set after a defined recovery. There is no basis here for a universal EVA/TPU/PEBA set ranking or assuming printed filament behaves like expanded beads.

* Printed TPU honeycombs at 2 Hz and minimum/maximum load ratio 0.1 lost roughly 30% rigidity and 50% normalised absorbed energy by 100,000 cycles [10]. Track performance before fracture.
* Printed orthoses survived at least 700,000 flex cycles in 7,000-cycle blocks. A previously worn, stored specimen showed internal infill damage after further testing [11]. Sole impact, abrasion and bond life remain separate questions.
* Carbon identifies EPU 41 and Digital Light Synthesis for adidas 4D. adidas describes a Continental outsole on 4DFWD [12]. I found no controlled public 600 km retention series for that combination or an equivalent fused-filament shoe. Treat it as evidence for separating cushion and tread.
* For 23 occupational right shoes, the geometric mean tread wear was 6.7 mm³/km, range 1.7–20.0 [13]. Linear extension gives **1.0–12.0 cm³** per shoe at 600 km, useful only for scale. The location of a smooth patch matters for wet friction [14]. Measure local depth and smooth area as well as mass.

## Which tests to buy or reproduce

Use the current full method and a qualified lab for comparable results. ISO 20344 describes PPE test procedures and ISO 20345 sets safety-footwear requirements [15]. Neither predicts road kilometres. The public scopes below guide method selection. Workshop variants later in this report are comparative screens.

| Priority | Methods | Decision or measurement |
|---|---|---|
| 1. Cushioning | ASTM F1976-24 replaced withdrawn F1614 [16] | 8.5 kg falling mass, 30–70 mm drop range, nominal 5 J total input for running shoes. Compare force–time, peak and deformation at heel and forefoot before and after cycling. ASTM lists the document at US$76. |
| 1. Wet grip | ASTM F2913-24, ISO 13287, SATRA TM144 [17] | Dynamic friction of finished shoe on declared surfaces and contaminants. Test new, worn and re-soled examples at heel and forefoot. |
| 1. Flex and attachment | ISO 24266 or SATRA TM92 whole shoe, ISO 17708 upper/sole and layer adhesion [18] | Record first crack, bond opening, peel N/mm and failure plane. Ask for dry and conditioned results. |
| 1. Wear and cut growth | ISO 4649:2024 rotating drum (DIN abrasion), ISO 20871 or TM174 for outsoles. ISO 17707, TM161, TM60, ASTM D1052, TM133 [19–20] | Lower comparable volume loss is better. CTC describes a 2 mm starter notch and 30,000 Bennewart bends for ISO 17707. Ross flex uses a cut strip, TM60 bends 90° and reports growth per 1,000 cycles. TM133 uses a belt. |
| 2. Packing and recovery | ASTM D575 compression, D395 rubber set, ISO 1856 cellular set, ISO 8307 foam ball rebound, ASTM D2632 solid rubber vertical rebound [21] | Separate static set, cyclic softening, damping and local resilience. Match specimen class and thickness. |
| 2. Upper and lining | TM31 Martindale, ISO 17704 abrasion, 17694 flex, 17696 tear [22] | Compare wet/dry heel lining, toe mesh, seam and eyelet damage. ASTM D4060 Taber suits organic coatings, a poor first choice for deep tread. |
| 3. Material selection | ASTM D638 plastics tension, D695 rigid plastics compression, ISO 604 plastics compression, ISO 1798 flexible foam tension and elongation [23] | Compare print directions and rigid inserts. ISO 1798 does not measure rebound. Use actual stack specimens for flexible structures. |
| Exposure | ISO 1817 liquid effects, TM344 polyurethane hydrolysis, ASTM G154 fluorescent UV, D1149 rubber ozone cracking [24] | Retest mechanical properties against unaged twins. TM344 suggests intervals including 7, 10 and 14 days. Outsource controlled UV and ozone. |

## Workshop plan and purchasing

Australian listings checked 21 December 2026, AUD including GST, before delivery. All four pages showed stock [25–26].

| Component | Price | Practical limit |
|---|---:|---|
| Core Electronics CE08687 20 kg beam | $6.55 | ≈196 N full scale. Suitable for the 80 N coupon example with correct cantilever mounting. |
| SparkFun SEN-13879 HX711 amplifier | $19.05 | Selectable 10/80 samples/s. Use for slow curves and cycle trends. At 2 Hz the higher setting gives 40 readings/cycle, inadequate for impact peaks. |
| Unexpected Maker TinyPICO [D] ESP32 CE11236 | $32.25 | Counter, temperature and data logger. |
| RS PRO UXT 134-203, 500 kg S-beam | $589.47 | ≈4.90 kN nominal tension/compression, IP67. Verify excitation, amplifier, dynamic rating and overload margin before purchase. |

**Start at A$57.85 for coupon electronics.** Add frame, displacement indicator, calibrated masses, fixtures, motor, power supply, guards and shutdown controls separately. Borrow a university universal testing machine (UTM) for force calibration, peel and full-shoe curves. Prioritise professional impact and wet-slip tests over a homemade drop tower. Guard moving and stored-energy hazards, interlock access, provide independent emergency stop and overload shutdown, and isolate before adjustments [27].

### Comparative rigs and measurements

1. **Baseline.** Condition clean samples unloaded for 24 h at 23 ±2 °C, record humidity. Mark lateral/medial heel, first and fifth metatarsal heads and toe. Use a positioning jig and fixed light preload for stack height. Weigh dry shoes without loose liners and liners separately. Take three readings per point, same operator and dwell. Use Shore A for dense pads and an appropriate softer O or OO durometer for foam [28]. Record scale, thickness and backing. A tip over a cell void mostly measures structure. Keep flat witness coupons.
2. **Ball rebound.** Release a 16 mm steel ball from 500 mm in a clear, non-contact guide onto a flat supported coupon. Film side-on at 240 fps against a ruler. Median of five first bounces, measuring bottom of ball relative to the surface. A 200 mm return gives 100 × 200/500 = 40% rebound and restitution coefficient √0.40 ≈ 0.63. Reject side strikes. Keep thickness, backing and locations identical. This low-energy result cannot quantify whole-shoe running energy return.
3. **Compression and set.** Use parallel platens on a screw press or stepper-driven lead screw with inline cell and separate travel gauge. Check force at five known loads up and down, zero and subtract fixture deflection. Precondition ten cycles. Record force versus displacement at fixed speed, stiffness between 20% and 80% of target force, peak deflection and unloading/loading work ratio. For set, clamp a separate coupon to 75% original thickness for 22 h at room temperature. Measure after 30 min and 24 h. Set = 100 × (original − recovered)/(original − spacer). A 20 mm sample recovering to 19 mm from 15 mm has 20% set and 5% height loss.
4. **Fatigue.** Use a guarded geared eccentric with guided platen, spring compliance, travel limit and Hall switch counting completed strokes. An industrial actuator with force feedback better maintains load as material softens. A fixed cam maintains travel, so log falling peak force. Start at 1–1.5 Hz, verify waveform against wearer data, record temperature, pause if more than 5 °C above field operating temperature. Test 5,000-cycle blocks with recovery to baseline temperature. Check at 1k, 10k, 50k, 100k, 200k and target. Repeat curves immediately and after 24 h. At 2 Hz, 400k takes 55.6 active hours.
5. **Flex and peel.** Bend identical notched strips around the same mandrel through 90°, photograph against a scale every 5,000 bends. Separately hinge a lasted shoe at its actual forefoot crease through the measured walking angle, starting around 30° for setup. Inspect upper folds and bonds. Prepare 20 mm wide bonded strips including print interfaces. Peel at fixed 90° and 100 mm/min, report mean steady force/width and adhesive, substrate or layer failure. A 60 N plateau gives 3 N/mm. Include a wet-aged set.
6. **Wear and grip.** Traverse a dense, flat sample over fresh P80 abrasive on a guarded drum or linear sled. Fix 10 N normal load, 0.1 m/s and 40 m travel. Alternate candidates with reference rubber, brush, dry and weigh to 0.001 g. Loss in mm³ = 1,000 × loss in g / density in g/cm³. Measure worn lugs directly. Separately pull a weighted shoe horizontally at steady speed across the same dry then water-wet tile and concrete. Divide steady horizontal force by normal force. Keep load, speed, direction, water film and temperature constant. Use a fixture without a wearer. This screen cannot establish safe slip resistance.
7. **Environment.** Compare dry twins with 24 h room-temperature immersion. Blot consistently, weigh immediately and after drying. Uptake % = 100 × wet mass gain / dry mass. Distinguish trapped lattice water from absorption using solid coupons. Run ten wet/dry cycles with a separate 0.9% saline group as a sweat proxy. Screen another set for seven days at 40 °C/high humidity with logged conditions. Recheck peel, flex, mass, hardness and curves. No accelerated interval has a fixed Brisbane service equivalent.

For a fatigue curve, test at 80%, 100% and 120% of measured working peak with fixed load ratio, geometry, temperature and frequency. Plot applied stress against cycles to fracture (S–N), and separately to 15% stiffness drift. Mark survivors as right-censored. Published solid TPU plate tests at 5 Hz and load ratio 0.1 span 10³–10⁷ cycles [29]. Printed welds, bending struts and self-heating change the curve. Never convert accelerated overloads, drum metres or notch flexes directly to road kilometres.

## Make wear predictable and serviceable

* Start with **3–4 mm** replaceable rubber at lateral heel and push-off, drainage grooves, rounded edges and recessed glue lines. Keep the join away from maximum bending. For a 3 mm wear allowance including a 1 mm reserve, the 600 km budget is 0.33 mm/100 km. Losing 0.5 mm/100 km suggests service near 400 km if wear stays linear. Refit the trend after each inspection.
* Compare dense 90–95A TPU with rubber on identical footprints. Ultrafuse TPU 95A's data sheet reports 64 mm³ ISO 4649 loss and ISO 815 set of 38% at 23 °C/72 h versus 90% at 70 °C/24 h [30]. These are distinct exposures and a material benchmark. Australian stock for this grade was unconfirmed. Hardness alone says little about wet grip.
* Thicken and fillet nodes under measured high loads. Grade density gradually into sidewalls and provide solid bonding lands. Test both print directions. Keep glass/carbon-filled TPU and fibre scrims buried unless testing rules out exposed fibres, edge cracking, poor interlayer fusion and grip loss. Reinforce eyelets, offer a replaceable heel patch and preserve orthosis seating depth after repairs.
* Prefer hydrolysis-resistant polyether TPU in persistent humidity. Polyester TPU needs grade-specific evidence [31]. Rinse salt, remove liners, air-dry in shade and avoid hot cars, direct sun, heaters and compressed storage. Trial heat welding compatible TPU offcuts [32]. Restrict solvent welding to manufacturer-approved systems with appropriate controls. For rubber, have a cobbler prepare and rebond the pads with a compatible primer/adhesive. Recheck peel, stack symmetry and traction. Retire collapsed structural lattices.

## 600 km validation checklist

These **proposed engineering gates** use new, conditioned shoes as baseline. Confirm repeatability, then lock thresholds before trials. Outsource unresolved measurements.

- [ ] **Freeze the build.** Record CAD revision, material lot, drying, print orientation, wall count, nozzle temperatures, adhesive, cure and mass. Screen at least three independently printed specimens per condition from different builds. Include a comparable commercial shoe and unaged duplicates.
- [ ] **Qualify the bench design.** Cycle heel and forefoot assemblies separately at local loads for 1.2 × planned contacts. That gives 360k running or 468k walking cycles, or 180k run plus 234k walk for the mix. Flex a whole shoe for the planned contact count. Wet-test peel on matched sacrificial units. Section one. Reject progressive cracks, exposed reinforcement, bottoming, unstable tilt or separation.
- [ ] **Pilot and replicate.** Begin with short dry walks, inspect after 1, 5 and 20 km, then introduce intended running gradually. Use three independent wearer/pair trials per claimed use profile for an exploratory decision. Match a commercial comparator by terrain and accumulated distance. For one custom wearer, replicate builds and limit conclusions to that wearer. Stop immediately for pain, rubbing injury, instability, slipping, loose tread or sudden loss of support.
- [ ] **Inspect at 0, 50, 100, 200, 300, 400, 500 and 600 km** plus any incident. Log GPS and steps each outing. Repeat the same route, pace, socks, orthosis and photo angles with scale. Compare to new and 50 km baselines. Use pressure mapping at 0/300/600 km where available. Record repairs without resetting pair distance.
- [ ] **Pass at 600 km** only if every structural and fit check passes, recovered local stack loss ≤10%, stiffness drift ≤15%, matched impact peak rise ≤15%, aged peel ≥80% of fresh and no worse than control, critical grooves ≥1 mm, wet friction ≥90% of own new value and at least equal to the matched control. Check for local smooth patches regardless of depth. Confirm impact and traction in a lab before wider release. A missing measurement remains unverified.
- [ ] **Report uncertainty.** Show every pair, worst side, median, range, time to first failure and censored withdrawals. Repeat readings and left/right shoes are dependent. With zero failures in three independent representative pairs, the one-sided 95% lower survival bound is only 0.05^(1/3) ≈ 37%. Reaching 90% at that confidence takes 29 of 29 passes under identical assumptions.

**Log design** — join these tables using pair ID and date. Use one inspection row per side and zone. Retain raw curves and photos.

| Sheet | Columns |
|---|---|
| Outings | Pair, wearer, date, activity, km, cumulative km, steps, minutes, carried kg, terrain %, wetness, temperature, rest hours, comfort 0–10, incident |
| Inspections | Pair, date, km, side, zone, recovery hours, stack mm, tread mm, smooth area mm², mass g, Shore scale/value, rebound %, N/mm, impact N, friction, peel N/mm, defect mm, photo ID, action |

## Key takeaways

* Budget cycles per shoe and activity. Measure the wearer's actual steps.
* Screen structural fatigue, adhesion, wet traction and tread together.
* A pristine exterior can hide substantial stiffness loss.
* Start with replaceable rubber and qualify printed tread against it.
* Require real 600 km field results and distinguish original parts from replacements.

## Open questions

1. What are the heaviest loaded wearer, shortest step, hottest sole temperature and steepest regular descent?
2. Is a planned resole acceptable within 600 km, and at what cost and downtime?
3. Which plantar pressure and alignment changes are unacceptable for each orthosis, and which local lab can repeat wet traction and impact tests?

## Sources

1. [Keller et al. — reaction forces versus speed](https://pubmed.ncbi.nlm.nih.gov/11415629/)
2. [Brooks — replacement guidance](https://support.brooksrunning.com/hc/en-us/articles/10043139042843-When-is-it-time-to-replace-my-shoes)
3. [Hennig & Fischer — 1,000 km, proceedings p. 87](https://csb-scb.com/wp-content/uploads/2019/04/CSB2010_16th_FullProceedings.pdf#page=113)
4. [Heel cushioning and perception through 640 km](https://pmc.ncbi.nlm.nih.gov/articles/PMC5534152/)
5. [Longitudinal plantar pressures through 700 km](https://pmc.ncbi.nlm.nih.gov/articles/PMC7084282/)
6. [Cook et al. — simulated and volunteer wear](https://pubmed.ncbi.nlm.nih.gov/4025676/)
7. [Verdejo & Mills — EVA heel fatigue](https://pubmed.ncbi.nlm.nih.gov/15275845/)
8. [PEBA versus EVA after 450 km](https://pubmed.ncbi.nlm.nih.gov/37858294/)
9. [Aimar et al. — compression fatigue of five foams](https://laurent-orgeas.github.io/papers/aimar_et_al_2024_footsci.pdf)
10. [Compression fatigue of printed flexible honeycombs](https://doi.org/10.1088/2053-1591/add4ce)
11. [Flexural fatigue of printed TPU orthoses](https://www.mdpi.com/2076-3417/13/22/12149)
12. [Carbon — adidas 4D](https://www.carbon3d.com/resources/case-study/adidas-ultracraft-4d) · [adidas — 4DFWD](https://www.adidas.com/us/blog/680801-what-is-4dfwd)
13. [Gait kinetics and tread wear rate](https://pmc.ncbi.nlm.nih.gov/articles/PMC8167927/)
14. [Longitudinal traction and tread wear](https://pmc.ncbi.nlm.nih.gov/articles/PMC7506145/)
15. [ISO 20344](https://www.iso.org/standard/73221.html) · [20345](https://www.iso.org/standard/73222.html)
16. [ASTM F1976](https://store.astm.org/f1976-24.html) · [F1614 withdrawal](https://store.astm.org/standards/f1614)
17. [F2913](https://store.astm.org/standards/f2913) · [ISO 13287](https://www.iso.org/standard/74965.html) · [TM144](https://www.satra.com/knowledge-hub/test-methods/tm144)
18. [ISO 24266](https://www.iso.org/standard/78251.html) · [TM92](https://www.satra.com/knowledge-hub/test-methods/tm92) · [ISO 17708](https://www.iso.org/standard/68281.html)
19. [ISO 4649](https://www.iso.org/standard/86603.html) · [20871](https://www.iso.org/standard/63230.html) · [TM174](https://www.satra.com/knowledge-hub/test-methods/tm174)
20. [ISO 17707](https://www.iso.org/standard/31478.html) · [CTC flex procedure](https://www.ctcgroupe.com/en/laboratory-analysis-test-pdf/14/flex-resistance.html) · [TM161](https://www.satra.com/knowledge-hub/test-methods/tm161) · [TM60](https://www.satra.com/knowledge-hub/test-methods/tm60) · [D1052](https://store.astm.org/standards/d1052) · [TM133](https://www.satra.com/knowledge-hub/test-methods/tm133)
21. [D575](https://store.astm.org/standards/d575) · [D395](https://store.astm.org/standards/d395) · [ISO 1856](https://www.iso.org/standard/70213.html) · [8307](https://www.iso.org/standard/70214.html) · [D2632](https://store.astm.org/d2632-15r24.html)
22. [TM31](https://www.satra.com/knowledge-hub/test-methods/tm31) · [ISO 17704](https://www.iso.org/standard/38260.html) · [17694](https://www.iso.org/standard/60978.html) · [17696](https://www.iso.org/standard/31467.html) · [D4060](https://store.astm.org/standards/d4060)
23. [D638](https://store.astm.org/d0638-22.html) · [D695](https://store.astm.org/d0695-26.html) · [ISO 604](https://www.iso.org/standard/31261.html) · [1798](https://www.iso.org/standard/41059.html)
24. [ISO 1817](https://www.iso.org/standard/91331.html) · [TM344](https://www.satra.com/knowledge-hub/test-methods/tm344) · [G154](https://store.astm.org/standards/g154) · [D1149](https://store.astm.org/standards/d1149)
25. Core Electronics AU — [20 kg beam](https://core-electronics.com.au/makerverse-20kg-load-cell.html) · [HX711](https://core-electronics.com.au/sparkfun-load-cell-amplifier-hx711-38610.html) · [TinyPICO](https://core-electronics.com.au/tinypico-d-esp32-development-board.html)
26. [RS Australia — 500 kg S-beam](https://au.rs-online.com/web/p/strain-gauges/0134203)
27. [WorkSafe Queensland — machinery guarding](https://www.worksafe.qld.gov.au/resources/videos/films/machinery-guarding)
28. [ASTM D2240 durometer hardness](https://store.astm.org/standards/d2240)
29. [TPU high-cycle fatigue mechanisms](https://pmc.ncbi.nlm.nih.gov/articles/PMC9958809/)
30. [Ultrafuse TPU 95A data sheet, p. 3](https://move.forward-am.com/hubfs/AES%20Documentation/Flexible%20Filaments/TPU%2095A/TDS/Ultrafuse_TPU-95A_TDS_EN_v1.0.pdf#page=3)
31. [BASF — Elastollan chemical resistance](https://www.basf.com/dam/jcr%3Ae42483e4-4087-3544-a6a2-f958427c1030/Elastollan_Properties-Chemical-Properties.pdf#page=10)
32. [Covestro — Processing of TPU, §5.6](https://solutions.covestro.com/-/media/covestro/solution-center/brands/downloads/imported/1557310146.pdf#page=27)
