# Sports, fit and performance requirements for custom shoes

**21 December 2026 · Brisbane · Design brief for the activity picker**

Start with a **walking shoe and a neutral road trainer**. Share the foot model, removable footbed interface and upper patterns. Change the cushioning, flex line, tread and reinforcement for each use. A tall, springy road platform is a poor starting point for a lateral cut, a loaded squat or a cleat.

## Recommendation for a custom multi-material shoe maker targeting 600 km life

1. **Make one matched pair of controls per use.** Buy a familiar production shoe in the wearer's best size. Measure its mass, loaded deflection, bending force, traction, pressure distribution and comfort. Keep a duplicate unworn if budget permits. Print left and right lasts independently.
2. **Build the walker first.** Try 30/22 mm heel/forefoot, 8 mm drop, gently bevelled heel, broad contact patch, removable 5 mm liner, 3 mm siped rubber and under 340 g per shoe at men's US 9. Then try a 35/27 mm trainer under 290 g with a lighter mesh upper, 2.5–3 mm rubber in wear zones and a flexible forefoot. Stack includes the liner and outsole.
3. **Separate cushioning from wear.** Screen Filaflex 82A lattice cores against a single-material 95A lattice with thinner walls, then try a 95A perimeter, lace anchors and heel cradle [M]. Grade wall thickness over several cells. Avoid an abrupt material joint under the ball of the foot. Bond replaceable rubber patches to a continuous skin. Compare against integral TPU tread on wet pavement before committing. Test peel after sweat, soaking, heat and flexing. Keep open cells away from grit and skin.
4. **Set a mass budget before printing.** A 290 g trainer minus 95 g upper/liner/laces and 60 g rubber/adhesive leaves 135 g. At an assumed solid density of 1.2 g/cm³ and 500 cm³ envelope, that allows 22.5% solid volume including all skins and rails. Recalculate from the actual CAD volume and spool data. A solid TPU midsole can exhaust the budget before fitting the upper.
5. **Validate the original assembly.** Record distance to first repair separately from total service life. ASICS suggests 300–500 miles (483–805 km) for running shoes. In one advanced-shoe comparison the new PEBA shoe's running-economy advantage over EVA was gone by 450 km [D]. Neither establishes printed TPU life. Keep 600 km structural survival and retention of race performance separate.

## Fit the person before choosing the sport

| Evidence | What the software should do |
|---|---|
| 1,200,847 retail scans. Modal male/female length classes were 270/245 mm in North America and Europe, 255/235 mm in Asia. At 270 mm, North American men's 5th–95th percentiles were 94.4–110.2 mm width (mean 102), 54.6–70.8 mm instep height and 61.2–73.9 mm heel width [F1]. | Use region and sex only as starting references. Preserve heel width, arch, instep and ball girth independently. Retail customers are a selected sample. |
| SATRA reports >4 mm left/right length difference in 19% of UK and 24% of Chinese customers. About 2% in the UK differed by ≥8 mm [F2]. | Store separate toe outlines, longest toe, first/fifth metatarsal heads and heel-to-ball lengths. Repeat surprising measurements before making asymmetric tooling. |
| In 16 feet, partial loading increased mean width 2.9% versus unloaded. In 28 young adults, 10 minutes walking/running increased volume about 2%/3%. Toe-box shape changes local pressure [F3]. | Scan standing, then capture toe spread and a loaded lunge, ideally again after exercise. Preserve medial hallux clearance and fifth-toe contour. Volume change cannot be added directly to length. |

**Sizing display.** ASICS NZ men's/unisex crosswalk [F4]. Mondopoint describes the intended foot in millimetres, optionally with width. These are nominal correspondences. Actual brand labels, internal length and measured foot length can differ.

| US M | US W | UK | EU | CM label | Nominal MP length |
|---:|---:|---:|---:|---:|---:|
| 6 | 7.5 | 5 | 39 | 24.5 | 245 |
| 8 | 9.5 | 7 | 41.5 | 26 | 260 |
| 9 | 10.5 | 8 | 42.5 | 27 | 270 |
| 10 | 11.5 | 9 | 44 | 28 | 280 |
| 12 | 13.5 | 11 | 46.5 | 29.5 | 295 |

**Proposed internal clearances after lining**, measured from the standing, socked foot. NHS guidance suggests 10 mm ahead of the longest toe and ASICS about a thumb for running [F5]. Trial these ranges with a fitting shell. Width is extra **total** space across the loaded forefoot, with additional local space wherever toe splay requires it.

| Use | Extra length | Extra width | Reject if |
|---|---:|---:|---|
| Walk / stand | 9–12 mm | 1–3 mm | Heel lifts, toes touch roof or seams rub late in shift |
| Run / long / descent | 12–15 / 13–16 / 14–18 mm | 2–4 mm | Toe impact downhill, forefoot slides or hot spots build |
| Court / gym | 8–12 mm | 0–2 mm | Sidewall spills over on cut, little toe pinches |
| Cycling | 6–10 mm | 1–3 mm | Toes curl, forefoot goes numb or heel rises under power |

A 270 × 102 mm socked foot (MP 270/102) starts near 283 × 105 mm internally for running. With a barefoot scan, 1 mm compressed sock thickness adds roughly 2 mm across two sides. Never add it twice. Refit with actual hiking socks, insoles and closures.

### Overrides for the picker

* **Wide forefoot, bunion or high instep.** Expand the base under the metatarsals, move seams and overlays off prominences, use compliant knit windows and an adjustable gusset. Lock the heel separately. Sizing up alone moves the flex line.
* **Orthotics.** Scan the device in its seated position. Replace the liner, reserve its local thickness difference and recalculate effective drop. An 8/3 mm device replacing a flat 5 mm liner raises the heel 3 mm and lowers the forefoot 2 mm, adding 5 mm pitch before compression. Recheck counter engagement and dorsal clearance [F5].
* **Older users / falls.** Prefer a low, broad, firm platform, secure adjustable fastening, modest toe bevel and slip-tested outsole. Check turns, thresholds and stairs. Exclude loose slides for balance concerns [H].
* **Plantar heel pain / metatarsalgia.** Trial a contoured insert and moderate pitch against the user's comfortable shoe. One 29-woman study found 15% lower heel peak pressure with a 14 mm PU design versus 4 mm rubber, confounding pitch and material. For forefoot pain trial a removable dome 5 mm proximal to metatarsal heads with pressure checks on both sides of the dome [H]. Avoid fixed bumps or claims of treatment.
* **Diabetes with neuropathy, prior ulcer, poor circulation or loss of protective sensation.** Route to clinician-led footwear. No unsupervised wear trials. IWGDF guidance includes 10–20 mm extra length, adequate width/depth and no internal pressure points. For healed plantar ulcers, demonstrate ≥30% peak pressure reduction at high-pressure sites versus current therapeutic footwear or <200 kPa using the specified validated, calibrated in-shoe system with 2 cm² sensors [I]. An active ulcer requires specialist offloading assessment.
* **Children.** Prioritise growth checks over distance. NHS suggests at least 6 mm, ideally 10 mm, toe space [K]. Use a flexible forefoot, adjustable fastening and frequent remeasurement. Retire when outgrown.

## Market benchmarks and availability

**Lab measurements** from linked RunRepeat reviews, generally men's US 9. H/F and drop in mm, mass per shoe, AC = Asker C midsole hardness, ER = forefoot impact energy returned. RunRepeat tests the sole after upper removal at 12% and 75% of internal length [L]. Neither AC nor ER specifies filament Shore A, printed lattice stiffness or metabolic benefit. Do not convert between durometer scales. Prices per pair are **Australian listings in AUD** or **US reference prices in USD**, checked 21 Dec 2026. Listing availability varies by size. Reference prices do not establish current stock.

| Use and lab sample | H/F · drop | g | AC · ER | Construction cue and retail check |
|---|---|---:|---|---|
| [Brooks Ghost Max 3](https://runrepeat.com/brooks-ghost-max-3) | 38.5/31.2 · 7.3 | 303 | 33.8 · 50.5% | Broad cushioned walker/runner. [Brooks AU](https://www.brooksrunning.com.au/ghost-max-3-mens-neutral-running-shoe/110464.html?colour=078&width=1D) A$219.95 sale from A$279.95, add to cart |
| [ASICS Novablast 6](https://runrepeat.com/asics-novablast-6) | 39.2/32.1 · 7.1 | 249 | 35.1 · 69.1% | FF Blast Max, woven upper. [ASICS AU](https://www.asics.com/au/en-au/novablast-6/p/AOP_1011C243-102.html) A$260 |
| [ASICS Gel Kayano 33](https://runrepeat.com/asics-gel-kayano-33) | 36.8/28.3 · 8.5 | 298 | 32.8 top · 56.6% | Two foam layers, dual mesh. [AU range](https://www.asics.com/au/en-au/gel-kayano/c/au70139000/men/) A$280 incl. 2E/4E options |
| [Saucony Endorphin Speed 5](https://runrepeat.com/saucony-endorphin-speed-5) | 37.4/26.8 · 10.6 | 241 | 44.5 · 78.2% | PEBA, curved nylon plate, US$175 reference |
| [adidas Adios Pro 4](https://runrepeat.com/adidas-adizero-adios-pro-4) | 36.6/28.5 · 8.1 | 200 | 29.3 · 80.3% | Five carbon-infused rods. [AU white JR1656](https://www.adidas.com.au/adizero-adios-pro-4-shoes/JR1656.html) A$360, sold out |
| [Saucony Peregrine 15](https://runrepeat.com/saucony-peregrine-15) | 29.5/25.8 · 3.7 | 266 | 31.6 · 65.8% | 4.7 mm lugs, plastic forefoot rock plate, US$140 reference |
| [Salomon Speedcross 6](https://runrepeat.com/salomon-speedcross-6) | 36.5/22.4 · 14.1 | 296 | 52.9 · 48.1% | 5.8 mm measured lugs. [AU](https://salomon.com.au/collections/speedcross-6-mens) A$239.99, GTX A$269.99 |
| [Merrell Moab 3 Mid GTX](https://runrepeat.com/merrell-moab-3-mid-gtx) | 36.1/22.6 · 13.5 | 495 | 55.9/42 · — | 5 mm Vibram TC5+ lugs. [AU synthetic variant](https://www.merrellaustralia.com.au/products/moab-3-syn-mid-gtx-triple-black-triple-black) A$319.99 |
| [Nike Sabrina 3](https://runrepeat.com/nike-sabrina-3) | 26.1/20.6 · 5.5 | 352 | 37.8 · 70.9% | Radial tread, shank and lateral outrigger, US$135 reference |
| [ASICS Gel Resolution X](https://runrepeat.com/asics-gel-resolution-x) | 30.8/21.9 · 8.9 | 417 | 43.8 · 46.1% | Two pivot points, heel wrap. [AU hardcourt](https://www.asics.com/au/en-au/gel-resolution-x-hardcourt/p/AOP_1041A481-404.html?lang=en_AU) A$240 |
| [Nike Metcon 10](https://runrepeat.com/nike-metcon-10) | 22.8/16.2 · 6.6 | 312 | 34 · 61.2% | Hyperlift heel plate. [Nike AU](https://www.nike.com/au/t/metcon-10-mens-workout-shoes-AB8gzF2V) A$200, add to bag |

**Check the measurement method.** Salomon [specifies](https://salomon.com.au/products/speedcross-6-men-black-black-phantom) 10 mm drop and 5 mm lugs. Reproduce the lab measurement on a physical control before using catalogue dimensions in CAD.

## Minimum viable custom shoe spec and picker scorecard

**Engineering starting points**, informed by the controls above. Each row gives heel stack/drop in mm, grams per shoe, and a proposed validation distance or hours. Subtract drop for forefoot stack. ER targets use the lab method above. Hours are project test budgets, with no reliable universal retirement interval.

Collect activity, surface, wet conditions, pace, distance, body plus carried mass, training hours, preferred shoe, pain/fit history, orthosis and measured shape. Apply clinical and hardware exclusions first. **Score** each candidate 0–5 for how closely it meets the activity's cushioning, stability, grip, flexibility and low-mass targets, in that order. Read each digit as a separate weight. Multiply each score by its corresponding digit, sum the products, divide by the sum of the weights and multiply by 20 for a score out of 100. Require a pass on every row-specific check before ranking. Leave missing test data unranked. For example, 45332 weights stability highest. Score 5 for matching the target, 3 for a tolerable compromise and 0 for unusable. A rigid cycling platform can earn 5 for matching its flex target.

| Activity | Heel / drop · g | Life test | Weights | Essential build and pass check |
|---|---|---|---|---|
| Walk / commute | 26–34 / 5–10 · 260–340 | 600 km | 45332 | Siped heel, forefoot grooves, durable mesh. Wet turn and stair grip |
| Stand / older | 20–28 / 3–7 · 240–320 | 800 h | 45532 | Firm perimeter, broad heel, easy closure. No creep-induced lean after shift |
| Daily road | 32–39 / 6–10 · 240–290 | 600 km | 44334 | 60–70% ER, mild rocker, no plate. No bottoming or hot spots |
| Stability road | 33–38 / 6–10 · 270–320 | 600 km | 45323 | 55–65%, broad waist, asymmetric flares, no plate. Compare neutral under fatigue |
| Long run | 35–40 / 6–10 · 250–310 | 600 km | 54423 | 60–72%, gradual rocker, no plate. Swollen-foot fit and late-run heel hold |
| Tempo / 5–10 km | 28–37 / 4–9 · 190–245 | 400 km | 33445 | 68–78%, quick rollover, optional nylon plate. Fast corners and toe-off |
| Half / marathon race | 35–39 / 5–9 · 190–240 | 250 km performance, 600 km structure | 53425 | 72–80%, strong rocker, optional composite. Pace trial after long effort |
| Rocky trail | 26–33 / 4–8 · 260–330 | 600 km | 44533 | 3–4.5 mm broad sticky lugs, forefoot shield, toe rand. Wet slab and point loads |
| Mud / wet grass | 28–36 / 5–11 · 280–350 | 500 km | 34533 | 5–7 mm spaced chevrons, reversed heel, drain mesh. Shed clay without lug tears |
| Hiking / pack | 30–39 / 7–13 · 380–550 | 800 km | 45521 | 4–6 mm lugs, heel brake, shank, reinforced toe. Loaded descent and traverse |
| Basketball | 24–31 / 4–8 · 320–390 | 120 h | 55522 | Shank, radial rubber, heel cup, lateral flare. Landing and 90° cut |
| Tennis | 26–32 / 6–10 · 340–425 | 120 h | 45522 | Drag guard, pivot zone, heel wall. Slide stops without catching |
| Squash | 18–26 / 4–8 · 270–350 | 120 h | 35543 | Non-marking herringbone, TPU counter. Deep lunge and reversal |
| CrossFit / HIIT | 18–25 / 3–7 · 280–350 | 200 h | 35433 | Flat rigid heel, flexible toe, rope wrap. Loaded squat and repeated hops |
| Road / gravel / commuter cycling | Retain donor stack and pitch · 230–280 / 260–340 / 320–420 | 500 h each | 15115 / 15423 / 34442 | Match pedal, preserve release clearance. Clip cycles and loaded walk where applicable |

### Loads, movement and failure modes

**Walking and road.** Peak vertical force spans roughly 1–1.5 body weights walking and 2–2.9 running in a speed study [B]. For 80 kg, about 0.78–1.18 and 1.57–2.28 kN. Measure shear separately. Standing adds sustained compression, heat and heel/forefoot pressure. Let the walker flex at the metatarsals. Use breathable spacer mesh, smooth lining and a firm heel seat. For running, place wear patches from actual strike maps. Prototype a rocker starting 65–70% along the sole from the heel, shifting toward 60–65% for earlier rollover. Check calf/Achilles comfort, metatarsal loading and knee symptoms. Avoid prescribing a hard medial post from a static arch scan. Cochrane found no injury benefit from posture-based shoe selection in military trials [P].

**Competition gate.** For World Athletics World Rankings competitions, the April 2026 regulations specify a 40 mm road limit, at most one rigid structure in non-spiked shoes and approval requirements. Medical customisation and removable orthotics have separate provisions. A one-off print below 40 mm does not automatically qualify. Confirm the event rules before promising race eligibility [W].

**Choosing a fast platform.** First compare the same upper and rocker with no insert and with a replaceable nylon plate. Measure bending force, pressure under the metatarsals and comfort at target pace. Keep the lighter, more flexible version for short races if the stiffer one brings no repeatable benefit. For a marathon, reject a small early speed gain if heel hold, toe space or stability deteriorates after two hours.

**Trail and hiking.** At −9° running, normal impact peaks rose 54% and braking peaks 73% versus level in one study [T]. Reinforce downhill heel shear and uphill forefoot purchase. Try a segmented 0.8–1.5 mm nylon shield and wraparound abrasion rand. Lock the heel against nail strikes and blisters. Use a gusset and low screened drains for crossings, a membrane for sustained cold rain. Test retained water and drying time. A higher padded collar limits debris entry. Verify ankle freedom and stability on side slopes with the actual pack.

**Court and gym.** A 30 cm landing study found mean peaks of 4.2–4.6 body weights across sex groups [B]. Do not assign that entire load to each foot. Cuts add lateral impulse and rotation. Anchor low-stretch webbing from lace rows to sole, cage the heel and leave the toe joint free. Sabrina 3 measured 17.9 N·m torsional resistance and Metcon 10 measured 16.6 N·m on the same lab method. Start around 16–20 N·m using that fixture and aim for a firm 4–5/5 heel counter on court. Compare against controls. Screen ankle rollover, knee torque from excessive grip and forefoot bruising. Test dusty courts separately. Use a low-profile, non-marking rubber for squash. Use clay-clearing herringbone for clay, abrasion rubber for hardcourt. [Salming Rebel](https://squash.com.au/squash-product/Salming-Rebel-Mens-Squash-Shoe-Black/3184/) lists 19/11 mm, 346 g men's US 10, EVA and torsion unit, A$179 with US 8.5 showing stock.

**Cycling.** At 250 W, 90 rpm and 170 mm cranks, mean equivalent tangential force is 156 N across the crank system. Peaks and off-axis loads need measurement. A seated 400 W test found 18% higher peak forefoot pressure in stiffer carbon shoes [C]. Use a round toe, secure heel, micro-adjustable closure and thin pressure-spreading footbed. Vent road shoes, protect gravel toes and shield commuter vents in rain.

| Shimano reference, EU 42 | Brand stiffness index · g | Keep intact |
|---|---|---|
| [RC703 road](https://bike.shimano.com/products/apparel/pdp.P-SH-RC703.html) | 10 · 244 | Vented carbon composite, 3-hole SPD-SL |
| [RX600 gravel](https://bike.shimano.com/products/apparel/pdp.P-SH-RX600.html) | 8 · 274 | Carbon-reinforced nylon, TPU lugs, recessed 2-hole SPD. [AU green](https://www.bikeplace.com.au/sh-rx600-spd-shoes-green.html) A$269.99, one listed |
| [EX500 touring](https://bike.shimano.com/es-AR/products/apparel/pdp.P-SH-EX500.html) | 5 · 359 | Walkable SPD interface, mesh upper. Choose rubber flats for platform pedals |

Retain commercial cleat chassis, inserts and fasteners. Customise above them. Reject interference, bolt movement, sole cracking or altered release. Never rely on printed threads in flexible TPU.

### Secondary activities

* **Minimalist.** [Vapor Glove 6](https://runrepeat.com/merrell-vapor-glove-6) measured 7.6/7.6 mm, 159 g, 75.6 Shore C outsole, US$90 reference. Trial 6–10 mm, zero drop, broad toes and flexible rubber for 400 km. Gradual transition matters for calf, Achilles and metatarsal load [S].
* **Recovery slides.** [HOKA Ora 3](https://stores.hoka.com/product/1480054/hoka-ora-recovery-slide-3?store=336825) US$60 reference, dual density and four vents. Trial 25–35 mm heel, 4–8 mm drop, cupped footbed, washable strap and wet-grip rubber for 150 h. Check toe gripping and strap fatigue.
* **Specialist branches.** [Golf](https://www.footjoy.com/product/men/shoes-men/shoes-men-spikeless/prosl/017PSL.html) needs rotational grip and walking comfort. Trial waterproof uppers on spikeless rubber over 30 rounds. [Football](https://www.nike.com/au/football/shoe-guide) needs surface-specific plates and close ball feel. Retain commercial studs. [Indoor climbing](https://www.rei.com/product/173879/butora-gomi-narrow-fit-climbing-shoes) needs precise edging, sticky rubber and tensioned rands. Outsource resoling. For [skiing](https://www.grip-walk.com/faq/) restrict work to professionally fitted liners/footbeds and preserve the certified boot–binding interface.

## Verify useful life

At 0.75 m walking or 1.1 m running **per step**, 600 km means roughly 400,000 or 273,000 contacts per shoe. Inspect at 0/50/150/300/450/600 km or every 25 hours. After equal recovery time, require ≤10% permanent stack loss, ≥90% initial ER and wet grip, no exposed cells, separation, containment failure or new pressure hot spots. Match the control's absolute grip before applying retention gates. On trail, measure remaining lug height and inspect roots. For cycling, 500 h at 90 rpm represents 2.7 million revolutions per foot. For standing, measure height recovery after repeated eight-hour shifts. Stop immediately for slipping, persistent pain, numbness or skin damage.

## Key takeaways

* Build the walker first and weigh every component.
* Preserve independent foot shape and orthotic volume.
* Use rubber controls for every surface.
* Verify energy return, comfort and structural life separately.
* Separate court, trail and cleated platforms from road designs.

## Open questions

Which wearer, pack weight, preferred drop and reference shoe define the first test? Which wet surfaces matter most? Can the printer maintain the mass budget and interlayer strength simultaneously? Does the owner accept a resole before 600 km?

## Sources

Product measurements and retail URLs appear beside each model above. Supporting sources follow.

* [M] [Recreus TPU grades](https://recreus.com/en/pages/faq) · [L] [RunRepeat laboratory methods](https://runrepeat.com/testing-methodology)
* [D] [ASICS replacement guidance](https://www.asics.com/us/en-us/blog/how-do-running-shoes-wear-over-time/) · [450 km running economy](https://pubmed.ncbi.nlm.nih.gov/37858294/)
* [F1] [Scan distributions](https://pmc.ncbi.nlm.nih.gov/articles/PMC6914786/) · [F2] [SATRA asymmetry](https://www.satra.com/bulletin/article.php?id=2115)
* [F3] [Loading](https://pubmed.ncbi.nlm.nih.gov/15077664/) · [Volume](https://www.sciencedirect.com/science/article/pii/S1466853X03000312) · [Toe pressure](https://pubmed.ncbi.nlm.nih.gov/23886242/)
* [F4] [ASICS sizes](https://www.asics.com/nz/en-nz/size-guide) · [ISO 9407](https://www.iso.org/standard/71594.html)
* [F5] [NHS footwear](https://myjointhealthhub.bnssg.nhs.uk/footwear/) · [ASICS running fit](https://www.asics.com/au/en-au/blog/how-should-your-running-shoes-fit//)
* [H] [Falls](https://pubmed.ncbi.nlm.nih.gov/19235118/) · [Heel pain](https://pubmed.ncbi.nlm.nih.gov/40509892/) · [Metatarsal domes](https://pubmed.ncbi.nlm.nih.gov/32375847/)
* [I] [IWGDF fit](https://pedorthics.org.au/wp-content/uploads/2024/01/IWGDF-Guidelines-2023.pdf#page=12) · [Prevention](https://iwgdfguidelines.org/wp-content/uploads/2023/07/IWGDF-2023-02-Prevention-Guideline.pdf#page=20) · [K] [Children's fit](https://www.evelinalondon.nhs.uk/resources/patient-information/Your-childs-footwear.pdf)
* [B] [Gait](https://pubmed.ncbi.nlm.nih.gov/2782094/) · [Landings](https://pubmed.ncbi.nlm.nih.gov/10331479/) · [Cuts](https://pubmed.ncbi.nlm.nih.gov/25102291/)
* [P] [Cochrane footwear review](https://www.cochrane.org/evidence/CD013368_paoxieyongyuyufangchengrenxiazhipaobushoushang) · [S] [Minimalist transition](https://pubmed.ncbi.nlm.nih.gov/42612386/)
* [W] [World Athletics C2.1A, regulations 3, 5, 6, 8 and Appendix 2](https://worldathletics.org/download/download?filename=61b09e88-36c9-4782-8563-2adce1e15ff0.pdf&urlslug=C2.1A+%E2%80%93+Athletic+Shoe+Regulations+%28effective+from+20+April+2026%29)
* [T] [Slopes](https://pubmed.ncbi.nlm.nih.gov/15652542/) · [Pack loads](https://pubmed.ncbi.nlm.nih.gov/40305925/) · [Hiking construction](https://www.rei.com/learn/expert-advice/hiking-boots.html)
* [C] [Cycling pressure](https://pubmed.ncbi.nlm.nih.gov/14587994/) · [Shimano pedal compatibility](https://bike.shimano.com/en-UK/technologies/details/pedal-lineup-chart.html)
