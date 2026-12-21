# Sole engineering, biomechanics and orthotic design

**Shoemaker Pro Max · Australian market · 21 December 2026**

## Recommendation for a custom multi-material shoe maker targeting 600 km life

Build a **repairable walking and easy-road shoe** first. Use a last for each foot, a textile upper, a removable pressure-tuned footbed, a continuous foam layer over a graded printed TPU carrier, and replaceable rubber contact patches. Compare against an all-foam control in the same upper. Put the printer to work on fit, load distribution and stability first. A second nozzle earns its cost only if a two-grade prototype beats the single-grade lattice on mass, comfort or fatigue without introducing bond failures.

Define success as **600 km on the original load-bearing midsole and upper**, with safe traction throughout. Report kilometres to first repair as well as total distance. Record a separate result for a pair that completes 600 km without consumable changes. No cited study qualifies a home-printed sole for that distance. Dimensions and pass/fail thresholds below are proposed engineering trials for an adult already comfortable in moderate-drop shoes, not clinical prescriptions.

## What to buy or benchmark

Web listings checked on the report date. Prices in AUD, before freight. Stock is a page snapshot, with no checkout confirmation. Lab measurements are individual samples and can differ from catalogue specifications.

| Item | Price and availability | Use |
|---|---|---|
| [ASICS GEL-CUMULUS 28][asics], men's 1011C143-003 | $240, listed with US sizes 7–16, 259 g, nominal 8 mm drop | [Lab][cum] measured 42.8/29.5 mm heel/forefoot, **13.3 mm** drop, 120.5/96.5 mm forefoot/heel platform, 139 SA heel absorption and 52.5% forefoot return. Measure the finished shoe. |
| [adidas Adizero EVO SL][adi], JS4494 | $204 sale, $240 list, US M10/W11 shown with add-to-bag | [Lab][evo] measured 36.1/28.1 mm, 147 SA and 73.5% forefoot return. Lightstrike Pro with Continental forefoot and separate heel rubber demonstrates selective coverage. |
| [Siddament grey TPU 85A][soft] and [eSUN black TPU 95A][hard], 1.75 mm, 1 kg | $27.99 and $44.96 sale ($49.95 list). Siddament shows conflicting low-stock and sold-out text. eSUN stock unconfirmed. | For 200 g of printed material per pair, about $5.60 or $8.99 before waste. Buy one first. |
| [Algeos Vibram OB1314][rubber], black 3.5 mm, 940 × 640 mm | $146.88 incl. GST, low stock | About $9.18 per pair if eight 300 × 125 mm pairs of blanks fit. Confirm usable borders, tread direction and actual thickness. |
| [Algeos Aortha A35 EVA][eva], OG2112 | $28.38 incl. GST, shown in stock, confirm thickness | Shore A35 closed-cell cover or insert stock. Qualify separately for structural cushioning. |

SA is RunRepeat's impact absorption metric. Use the [same protocol][method] for comparisons. High absorption can coexist with high or low energy return. Compare mass in the wearer's size, including laces and orthotic.

## Anatomy and construction choices

The **last** is the form that sets the internal shape during assembly. Include sock, insert volume, heel pitch and toe spring. The **upper** wraps and restrains the foot. Give the heel counter enough stiffness to limit slip, pad its edge below the ankle bones, and keep the toe puff or protective cap clear of nails and flex creases. A trail toe bumper resists scuffs without providing certified impact protection. Underfoot, distinguish the **lasting insole** closing the upper from the removable **sockliner or orthosis** against the foot. The **midsole** distributes load and controls bending. The **outsole** supplies friction and sacrificial wear thickness. [Construction guide][build]

| Method | Implication for this project |
|---|---|
| Strobel / slip lasting | Stitch a flexible fabric bottom to the upper, slip over the last and cement to the sole. Light, flexible. Hand-sew a test pair or outsource perimeter stitching. Check seam pressure and stretch. |
| Board lasting | Pull and cement upper margins under a board fixed on the last. Easier hand assembly and dimensional control, at the cost of extra bending stiffness. Try a thin forefoot board. |
| Cupsole | Bond the upper inside a preformed sole with raised sides, optionally side-stitch. Good containment. A bought cup dictates outline and may defeat a wide custom last. Print a shallow carrier instead. |
| [Vulcanised][vulc] / [direct injection][direct] | Cure rubber and sidewall tape with heat, or mould PU directly around the lasted upper. Outsource both. Tooling, processing temperatures and reactive chemistry limit one-off repairability. |
| [Goodyear welt / stitchdown][welt] | Welt joins upper and insole to a strip carrying an outsole seam. Stitchdown turns the upper outward onto the sole assembly. Both permit rebuilds. Hand stitchdown is feasible, machine welting specialist work. Peripheral bulk and weight favour walking boots. |

## From gait to geometry

Walking spends roughly [60% in stance][gait] and 40% in swing, with double support. In typical running a flight interval replaces double support. At initial contact the shoe brakes and cushions, then supports midstance, then rolls through heel rise, metatarsophalangeal (MTP) extension and toe-off. Pronation combines motions including eversion as the foot adapts to load. Supination typically accompanies stiffening for propulsion. Preserve comfortable motion.

Use **peak vertical force** screening bands of 1.1–1.5 × body weight (BW) walking and 2–3 × BW running. A [speed study][force] measured about 1.2–2.5 BW. [Top-speed runners][sprint] averaged 3.62 BW peak. Treat 5 BW as a sprint/impact stress case, since [short spikes][spike] can exceed it. At 75 kg those cases are 0.81–1.10, 1.47–2.21 and 3.68 kN respectively. These are whole-foot forces. Apply the measured contact distribution, braking shear and lateral loads separately.

Rearfoot strikers often load the posterolateral heel first. Midfoot contact spreads the initial demand, while forefoot strikers require earlier metatarsal support. [A 53-study review][strike] found a shift from knee towards ankle loading with non-rearfoot contact and insufficient evidence for injury prevention. Abrupt forefoot/minimal transitions can [increase Achilles loading][achilles]. Keep the habitual drop and strike initially.

**Fit from loaded geometry.** In [40 men][scan], full loading versus unloaded increased mean length 1.5%, ball width 4.3% and heel width 4.8%, while instep height fell 9.3%. Scan both feet seated and standing, then check single-leg loading, actual socks and post-exercise fit. Allow [about 10 mm][fit] beyond the longest toe. Start with 2–4 mm total extra internal ball width over loaded width, preserve hallux alignment and fifth-toe splay, then adjust for upper stretch. Fit the heel independently. Check downhill sliding and nail clearance.

### Prototype geometry windows

All dimensions in mm, unloaded, including tread and footbed. Pick heel and drop first, derive forefoot. Rocker onset is distance from heel as a percentage of sole length. Toe spring here means vertical tip clearance on a flat surface. These are trial settings informed by [shoe tests][method], [rocker research][rocker], [trail tread][tread] and [gym benchmarks][gym].

| Use | Heel / drop | Rocker onset / tip lift | Platform, stiffness and traction |
|---|---|---|---|
| Walking | 24–30 / 5–8 | 65–75% / 8–14 | Moderate heel cushioning, flexible MTP line, 2–4 outward flare on each side, broad siped rubber |
| Easy road running | 28–36 / 5–10 | 60–70% / 12–20 | Progressive heel compression, lively forefoot, 3–6 flare, 2.5–4 rubber at wear points |
| Trail | 24–32 / 4–8 | 65–75% / 10–16 | Contained heel, moderate torsion, optional flexible rock shield, spaced opposing 3–5 lugs, deeper for mud |
| General gym / court | 16–24 / 0–6 | 75–85% / 3–8 | Firm low base, 4–8 lateral outrigger, upper reinforcement, higher torsional resistance, non-marking herringbone with pivot zone |

Start with a 4 mm rear rise over the last 20 mm of heel, biased towards the measured contact edge. A sharp rear corner can catch, excessive bevel removes support, and a large lateral shelf can lever the foot during uneven landings. Test side slopes. A rocker rolls the shoe forward. Excessive toe spring can hold toes extended even at rest. Compare 30° bending force and torque summed at ±10° against the Cumulus sample (13.7 N and 14.7 N·m). Start within ±20% for road use, then tune flex and twist independently. Avoid a high soft road platform for cuts or loaded lifts.

## Foam, lattice and plate selection

**Read the test method first.** Density is mass per external volume. Compression set measures deformation retained after specified compression and recovery. Lower is generally better under identical conditions. Ball rebound, compression-loop efficiency (unloading work divided by loading work), returned joules and metabolic savings measure different things. Hardness scales Shore A, Asker C and Shore C are not interchangeable.

| Material | Example density g/cm³ | Resilience / compression set | Interpretation |
|---|---:|---|---|
| EVA, ethylene-vinyl acetate | 0.13–0.23 in [shoe samples][fatigue] | ≈54% / ≈55% at 0.17 in [Dow charts][dow] | Low mass, shapeable. Cell-wall damage and permanent flattening can shift load. |
| OBC, olefin block copolymer | ≈0.18 | ≈59% / ≈37% [same charts][dow] | Promising EVA alternative or blend component. Check tear and bonding after expansion. |
| PEBA, polyether block amide | 0.08–0.09 | 80% / 33% [RESPOND][respond] | Very light, resilient. [Nike ZoomX][foams] is a family example, not the tested sheet. |
| Expanded TPU | 0.16–0.20 | 60–63% / 42–46% [RESPOND][respond] | Supercritical gas can foam TPU. [Original Boost uses BASF Infinergy][boost] expanded beads. Fused beads and foaming filament have different structures. |
| TPEE, thermoplastic polyester elastomer | 0.15 ± 0.03 | 72% / 35% [RESPOND][respond] | Verify supplier data because the table repeats a PEBA heading. [Lightstrike Pro][foams] has used multiple chemistries including TPEE. Never infer Boost chemistry from Lightstrike branding. |
| PU, moulded polyurethane | 0.35–0.45 | 45–50% / <10% room temperature [DALTOPED Lite Energy][pu] | Dense supportive midsole grade. Ask for humid-ageing data and screen for crumbling. |

Dow figures are approximate graph readings. RESPOND quotes ASTM D3574 ball resilience and D395 set without complete conditioning details. Huntsman lists **20%** room-temperature set for its EVA comparison, illustrating why cross-table rankings mislead.

**Service evidence.** [Aimar et al.][fatigue] cycled five foams 200,000 times at 1.25 Hz. Mean maximum specific stress fell about 42%, with slower damage for bead TPU than two filled EVAs. [Wang et al.][life] found similar cushioning for EVA and one PU over 500 km, poorer performance for denser PU. In [another EVA shoe][heel], mean peak plantar pressure doubled by 500 km and microscopy showed wall damage at 750 km. In [22 trained men][wear] at 13 km/h, PEBA shoe energy cost rose from 14.87 to 15.21 W/kg after 450 km. EVA measured 15.15 then 15.13. The fresh PEBA advantage disappeared. These results do not define a polymer expiry distance.

**Plates.** A curved full-length continuous carbon laminate embedded in foam can redistribute bending and change MTP work and ankle leverage. [Plate position matters][plate]. A short nylon or TPU shank bridging heel to midfoot can resist twist while leaving toe-off flexible. Compare unplated, short shank and curved plate at matched mass. Reject edge pressure, unstable cornering or forced rollover. A [racing prototype][economy] saved about 4% metabolic energy versus two controls, yet [cutting the Vaporfly plate][cut] did not significantly change economy. Skip carbon initially. Chopped-CF TPU cannot reproduce directional continuous fibres.

## Build and test the first pair

**Cross-section.** Aim for 30/23 mm at the heel and forefoot under rubber. Combine 4 mm removable insert, 1 mm Strobel, 6 mm continuous foam, 15.5/8.5 mm printed carrier including skins and 3.5 mm rubber. Measure glue build and actual compressed drop. Use one 85A print first. Try the following **measured solid volume fractions** for lattice interiors, then repeat selected coupons in 95A. Durometer describes feedstock, not effective lattice hardness.

| Zone | Starting fraction and grade | Check |
|---|---|---|
| Heel centre | 20–28%, 85A | Progressive compression, no bottoming or lateral buckle |
| Heel rim and midfoot rails | 35–45%, 85A or separate 95A rail | Containment under asymmetric loads, no rigid medial ridge |
| Metatarsal heads | 22–32%, 85A under foam | Spread pressure, avoid a seam beneath a peak |
| Hallux and toe-off | 30–38%, 85A with optional 95A perimeter | Smooth flex at individual MTP axis, no abrupt stiffness step |

A [2026 printed gyroid study][gyroid] tested cubes across 20–70% infill, leaving dynamic fatigue and whole-shoe validation open. Screen gyroid and diamond coupons at 20/30/40% with at least two extrusion widths per critical wall. Grade transitions over two cells. If too few cells fit the forefoot thickness, use foam there. Divide measured mass by solid density and envelope volume to check actual fraction. Weigh coupons, check sectioned walls and repeat wet flex tests across layer lines. For example, a 400 cm³ envelope at 30% of [1.09 g/cm³ TPU][soft] weighs **131 g** before extra skins versus 68 g at 0.17 EVA. Foamed filament deserves a separate series because extrusion conditions change expansion and wall dimensions.

**Wear surface.** Use dense rubber at the actual heel landing patch, heads and hallux. Blown rubber reduces mass but test abrasion before using it at scuff points. Compare plain printed TPU on wet tile and asphalt against [conventional rubber][tread]. Keep CF-filled TPU off the ground until grip, abrasive debris and fatigue are tested. Use drainage channels, radiused edges and recessed flush patches bonded to a continuous sacrificial skin. Keep joints away from braking edges and flex lines. Test material-specific primer and adhesive on soaked peel strips. A cobbler can grind back and rebond worn pads without opening the lattice.

**Orthotic loop.** Map calibrated in-shoe pressure over at least 20 clean steps per foot at fixed speed, alongside rear and side video. Compare regional peaks, pressure-time integral, contact area and centre-of-pressure path with the usual shoe. Check heel, medial arch, lateral column, individual metatarsals and hallux. Sensors miss much shear. Repeat after fatigue and change one feature at a time.

- [Flat feet][arch] may load medial midfoot and central forefoot more. Trial broad, low arch contact in 1–2 mm removable increments. Cavus feet often concentrate pressure at heel and lateral forefoot. Try a conforming insert and local relief. Keep neutral feet comfortable and verify neighbouring loads.
- For metatarsalgia, a [small study][pad] lowered pressure from about 680 to 430 kPa when pad pressure peaked just proximal to the head. Re-map after every move. For plantar fasciitis, [guidelines][fascia] support orthoses alongside other care. Pronation has only a [small association][shin] with shin splints. Avoid automatic corrective wedges.
- **Neuropathy, poor circulation or ulcer history require specialist assessment.** For healed plantar ulcers, [IWGDF][diabetes] uses ≥30% peak reduction relative to current therapeutic footwear or <200 kPa under specified calibrated 2 cm² sensing conditions. This is a clinical recurrence-prevention criterion, never DIY clearance.

### What to simulate and what to prove physically

[Dynamic shoe FEA][fea] used time-varying plantar pressure and impact validation to optimise gel placement. [Five FFF TPU 95 topologies][fff] achieved under 4% peak-force and 6% specific-energy-absorption error in compression. Fit nonlinear, rate-dependent models to printed coupons. Include friction, self-contact and off-axis shear. Check mesh convergence and predict a withheld load case before trusting zone rankings. Prescribed pressure can test deflection. Predicting pressure redistribution requires a coupled foot model or measurement.

[Optimised compliant TPU mechanisms][cfm] returned 47% more energy at similar deformation than a Vaporfly Next% 2 reference in mechanical testing. [Twenty runners][shear] showed smoother motion without an economy gain in a different printed shear design. [Printed orthosis coupons][orth] showed 9.49% deformation after one million cycles. None proves full-shoe road life.

1. **Bench.** Test three replicates per candidate against equal-thickness foam. Record mass, load-deflection loops, rebound, recovered height after 24 hours and [5 J impact attenuation][astm]. Repeat at room temperature, hot and wet. Aim for forefoot return around 60% on the benchmark protocol, conditional on stable cushioning and no bottoming. Log peak force and absolute joules as well. Check outsole slip, lateral stability, seam peel and flex cracking before wear.
2. **Cycle budget.** Per shoe, contacts = 600,000 m ÷ (2 × step length). At 0.75 m walking that is 400,000. At 1.2 m running it is 250,000. Screen to 500,000 or 312,500 respectively with 25% margin. Use measured waveforms, rest intervals and temperature monitoring. Include forefoot bending and shear.
3. **Road log.** Check after 5, 25 and 50 km, then every 50 km through 600. Photograph fixed landmarks and gauge minimum rubber thickness. With 3.5 mm initial and 1 mm reserve, allowable loss averages **0.42 mm/100 km**. At 0.6 mm/100 km, plan replacement before 417 km. Replace earlier if texture or wet grip fails.
4. **Decision gates.** Investigate >10% recovered height loss or >15% change in impact peak, stiffness or regional pressure from the settled baseline. Stop for delamination, cracks, instability, bottoming, pain or skin damage. Replace the insert if it packs down, retest, and retire a failed carrier regardless of remaining rubber.

## Key takeaways

- Build a foam control and a single-grade lattice hybrid before investing in multi-material hardware.
- Customise fit and pressure relief independently of tread and propulsion.
- Budget weight using measured print density, including skins.
- Reserve the highest-wear zones for renewable rubber.
- Count contacts per shoe, and report first repair separately from retirement.
- Require both bench evidence and a logged 600 km field trial.

## Open questions

- What are the wearer's mass, habitual drop, step lengths, typical surfaces and existing orthotic thickness?
- Which pressure peaks persist after correcting fit, and how do they change late in a session?
- Is an outsole renewal acceptable, and what mass penalty is tolerable versus the preferred trainer?

## Sources

- **Products and test methods** — [ASICS Australia][asics] · [Cumulus 28 lab][cum] · [adidas Australia][adi] · [EVO SL lab][evo] · [Siddament 85A][soft] · [eSUN 95A][hard] · [Algeos Vibram][rubber] · [Algeos EVA][eva] · [RunRepeat methods][method]
- **Construction** — [Sneaker construction][build] · [Vulcanisation][vulc] · [ECCO injection][direct] · [Viberg methods][welt]
- **Gait, fit and geometry** — [Walking phases][gait] · [Force and speed][force] · [Top-speed loads][sprint] · [Track forces][spike] · [Strike review][strike] · [Achilles loading][achilles] · [Loaded geometry][scan] · [NHS fit][fit] · [Rocker review][rocker] · [Outsole tests][tread] · [Training shoes][gym]
- **Material properties** — [Aimar fatigue study][fatigue] · [Dow slides 12–14][dow] · [RESPOND data][respond] · [Foam families][foams] · [BASF Boost][boost] · [Huntsman PU][pu]
- **Durability and economy** — [500 km PU/EVA][life] · [Heel fatigue][heel] · [450 km economy][wear] · [Plate location][plate] · [Marathon energy cost][economy] · [Plate cutting][cut]
- **Orthoses and clinical guidance** — [Foot posture][arch] · [Pad position][pad] · [Heel pain guideline][fascia] · [Tibial stress review][shin] · [IWGDF prevention p. 52][diabetes]
- **Simulation and mechanical tests** — [Dynamic FEA][fea] · [Printed cells and FEA][fff] · [Compliant mechanisms][cfm] · [Printed shear midsole][shear] · [Printed orthosis fatigue][orth] · [ASTM F1976-24][astm] · [Gyroid wear and compression][gyroid]

[asics]: https://www.asics.com/au/en-au/gel-cumulus-28/p/AOP_1011C143-003.html
[cum]: https://runrepeat.com/asics-gel-cumulus-28
[adi]: https://www.adidas.com.au/adizero-evo-sl-shoes/JS4494.html
[evo]: https://runrepeat.com/adidas-adizero-evo-sl
[soft]: https://siddament.com.au/products/grey-tpu-85a
[hard]: https://shapeshop.com.au/esun/1274-esun-tpu-95a-black-flexible-filament-175mm-1kg-6922572277014.html
[rubber]: https://www.algeos.com.au/soling-and-footwear-materials/vibram-non-slip-sole
[eva]: https://www.algeos.com.au/aortha-low-medium-density-eva
[method]: https://runrepeat.com/testing-methodology
[build]: https://shoemakersacademy.com/wp-content/uploads/2023/01/Sneaker_Construction_101.pdf
[vulc]: https://shoemakersacademy.com/cold-cement-vs-vulcanized-shoe-construction/
[direct]: https://group.ecco.com/en/news/newsroom/news/2018/ecco-and-fluidform
[welt]: https://viberg.com/pages/making
[gait]: https://pubmed.ncbi.nlm.nih.gov/962568/
[force]: https://www.sciencedirect.com/science/article/pii/0268003395000682
[sprint]: https://pubmed.ncbi.nlm.nih.gov/20093666/
[spike]: https://courses.physics.illinois.edu/me481/sp2021/McMahon1979.pdf
[strike]: https://pubmed.ncbi.nlm.nih.gov/31823338/
[achilles]: https://pubmed.ncbi.nlm.nih.gov/28460179/
[scan]: https://pubmed.ncbi.nlm.nih.gov/16868327/
[fit]: https://www.guysandstthomas.nhs.uk/health-information/choosing-shoes-reduce-foot-pain
[rocker]: https://pmc.ncbi.nlm.nih.gov/articles/PMC13490342/
[tread]: https://runrepeat.com/guides/insights-into-road-and-trail-running-shoe-outsoles
[gym]: https://runrepeat.com/guides/best-workout-shoes
[fatigue]: https://laurent-orgeas.github.io/papers/aimar_et_al_2024_footsci.pdf
[dow]: https://www.4spe.org/files/events/2019/Polyolefins/proceedings/N004-Li-Yu-Jiang-Kummer-Advances-in-Polyolefin-Foams.pdf
[respond]: https://shop.nodesus.com/products/high-performance-supercritical-foaming-material
[foams]: https://runrepeat.com/guides/running-shoe-foams-guide
[boost]: https://plastics-rubber.basf.com/asiapacific/en/performance_polymers/products/infinergy/Applications/adidas
[pu]: https://www.huntsman.com/docs/Documents/PU_Elastomers_Footwear_DALTOPED_LITE_ENERGY.pdf
[life]: https://pubmed.ncbi.nlm.nih.gov/22967232/
[heel]: https://pubmed.ncbi.nlm.nih.gov/15275845/
[wear]: https://pubmed.ncbi.nlm.nih.gov/37858294/
[plate]: https://pubmed.ncbi.nlm.nih.gov/31096861/
[economy]: https://pubmed.ncbi.nlm.nih.gov/29143929/
[cut]: https://pubmed.ncbi.nlm.nih.gov/34280602/
[arch]: https://pubmed.ncbi.nlm.nih.gov/29524798/
[pad]: https://pubmed.ncbi.nlm.nih.gov/15973088/
[fascia]: https://www.orthopt.org/uploads/content_files/files/Heel_Pain_Plantar_Fasciitis_Revision_2023.pdf
[shin]: https://pubmed.ncbi.nlm.nih.gov/25558288/
[diabetes]: https://iwgdfguidelines.org/wp-content/uploads/2023/07/IWGDF-Guidelines-2023.pdf#page=52
[fea]: https://pubmed.ncbi.nlm.nih.gov/30675182/
[fff]: https://www.sciencedirect.com/science/article/pii/S0208521624000871
[cfm]: https://doi.org/10.1115/1.4064164
[shear]: https://pubmed.ncbi.nlm.nih.gov/35081870/
[orth]: https://pmc.ncbi.nlm.nih.gov/articles/PMC9210925/
[astm]: https://store.astm.org/f1976-24.html
[gyroid]: https://pmc.ncbi.nlm.nih.gov/articles/PMC13186003/
