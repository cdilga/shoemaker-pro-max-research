# 05 — Survey of what already exists: products, startups, services, DIY (as of 21 Dec 2026)

**Track:** commercial products, startups, custom/3D-printed shoe and orthotic services, prices, and what can be learned, copied or outsourced.
**Method:** web search plus page reads, 21 Dec 2026. Many sites (adidas.com, GearJunkie, Aetrex, Fleet Feet, all3dp, MakerWorld, Printables, Zellerfeld help centre) blocked fetching, so some facts rest on search snippets or secondary reports. Each claim is tagged **[V]** (read on the cited page), **[S]** (search snippet or secondary report) or **[?]** (unverified or contradictory). Prices are in the currency quoted; no FX applied.

---

## 0. Executive summary

1. **Only one company sells a fully 3D-printed, foot-scan-fitted shoe at consumer scale: Zellerfeld.** It prints TPU shoes on in-house extrusion printers for about US$180–200, is partnering with Nike, and has started a "fit profile" and subscription model. Nobody has published month- or kilometre-scale durability data on these shoes. Zellerfeld's own claim is "two years of wear per foam shoe, at least" (2024 interview) [V]. These are lifestyle/casual shoes, not a proven 600 km running platform.
2. **Performance running brands use 3D printing in the midsole only, at small volume.** The examples are adidas 4D (Carbon DLS), Brooks 3DNA (HP MJF, test-and-learn only), and Kiprun KIPNEXT 3D (HP MJF, ~US$250, China-only). The mass-market performance benchmark is injection-moulded PEBA/EVA foam plus a carbon plate and a knit upper, at US$250–330.
3. **3D-printed insoles are the one segment where printed custom products have a stable business.** Superfeet ME3D (US$109.99–139.99), Kila (US$249), and clinical printed orthoses (~A$650 at one Perth clinic). Their pattern is a fast phone or in-store scan, a parametric lattice driven by body mass and arch, and delivery in days. This is directly copyable at home for insoles.
4. **The gap a determined individual can fill** is the combination of orthotic-grade custom fit, repairability, multi-zone materials, and a verified life of 600 km or more. No product covers it.
5. **The most useful outsourcing and copy targets are:** Volumental or phone scanning; Superfeet-style parametric insole lattices; HEZO's replaceable-module design (liner, shell, tread); and HP MJF TPU 88A or SLS PEBA bureaus for sole prototypes.

---

## 1. Major brands: who actually uses printing or knitting

| Brand / product | What is printed or knitted | Price (as found) | Status / notes | Lesson |
|---|---|---|---|---|
| **Nike Alphafly 4** (launched 17 Sep 2026; broad release 29 Oct) | Atomknit upper (seamless knit); ZoomX LT PEBA foam; carbon Flyplate; dual forefoot Air Zoom units | US$280 [V Gear Patrol]; UK £254.99 [S] | Nike claims 10% more energy return and 5% lighter vs the prior model [V Nike]. No mileage claim. | The benchmark for "feel" is a PEBA/carbon-plate sandwich with a seamless knit upper. |
| **Nike Vaporfly 4** (Mar 2025) | PEBA ZoomX, carbon plate | US$260 launch; later listings US$270–290 [S] | ~169 g (US 8.5) [S] | Race shoes are short-life, with 10-marathon-class lifespans anecdotally [S Stuff] |
| **Nike × Zellerfeld Air Max 1000 / 1000.2 / 1000.3** | Nearly monolithic TPU, extrusion-printed in one build | US$179 (1000 and 1000.2); 1000.3 reported at US$180–200 [S; sources conflict] | Sold via SNKRS; Nike By You for 1000.3 [S]. | Nike is outsourcing printing to Zellerfeld rather than building it in-house. Lifestyle shoe, not a running claim. |
| **adidas 4DFWD 2 / Futurecraft 4D** | Midsole printed by Carbon DLS (resin lattice) | 4DFWD 2: US$200 at 2022 launch [S Hypebeast] | Futurecraft 4D appears in retail listings, and adidas said in the Speedfactory-closure statement that 4D (Carbon) production was unaffected [S, undated]. No 2026 official confirmation. | One reviewer after about a year of everyday wear: the midsole held up, but the knit upper tore and frayed, and sand lodged in the lattice [V 3DPrint.com, 2023, anecdote]. |
| **adidas ClimaCool 4D (Laced / Laceless)** (2026) | Whole shoe is lattice (upper and midsole), ~24 h print each | US$160 laced / US$140 laceless [V House of Heat, Apr 2026] | Marketed as recovery shoes, not for racing [V] | Adidas treats printed lattice as a recovery/lifestyle product, not a racing one. |
| **On Cloudboom Strike LS** | "LightSpray" robot-sprayed TPU upper, ~30 g, glued to the midsole and plate; super foam plus carbon Speedboard | US$330 (A$430 limited edition) [V On.com; S] | Reviewers flag fit risk because the one-piece upper cannot be adjusted [S Tom's Guide] | Printed uppers work for racing but are unforgiving on fit. This is a design constraint for custom-fit uppers: you must get the last right. |
| **Brooks Exhilarate-BL "3DNA"** (2023) | HP MJF printed lattice midsole | Not stated | Limited "test and learn" run for loyalty members [V 3DPrint.com]. Notebookcheck noted that gravel and dirt lodging in the open lattice is an unaddressed durability issue [V]. | Open lattices trap debris. Consider closed-skin or filled lattices for outdoor use. |
| **Kiprun (Decathlon) KIPNEXT 3D** (29 May 2026) | HP MJF printed variable-density lattice midsole, knit upper | ~US$250, select Decathlon stores in China only [V 3DPI] | Claims 75% energy return vs 50–65% for EVA; no independent verification [V]. Built in under six months with SomethingAdded (Barcelona). | A mass-market retailer now has an MJF midsole. This validates the route, but there is no durability data. |
| **Hoka Rocket X 3** | Dual-density PEBA, carbon plate, warp-knit upper | US$250 [S] | Conventional moulded foam. | Mainstream racers are not printed. |
| **Under Armour Architech / New Balance Zante Generate** | SLS lattice midsole (3D Systems; DuraForm Flex TPU) | US$300 (96 pairs) / US$400 (44 pairs) [S] | 2016–17 era, tiny runs, discontinued. | Early lattice midsoles were novelty products. |
| **Puma, Saucony, Asics, Salomon** | No 3D-printed running midsole found | n/a | Asics ACTIBREEZE 3D sandals, US$80 [S, older]. Salomon Aero Glide 3 uses eTPU pellet foam at US$160 [S]. | I found no printed running product from these brands (searched, not exhaustive). |
| **Peak (China)** | SLS TPU midsole "Future" | ¥1,299 (~US$188) [S, 2017] | Later Farsoon / Wanhua recycled-TPU SLS collaboration [S] | Chinese brands were early with SLS TPU. I found no 2026 launches from Anta, Li-Ning or Xtep. |

**Not verified:** Nike Flyprint (a printed textile upper); Puma and New Balance current printed models (searches returned only 2015–16 items); Hoka and Saucony have none that I could find.

**Benchmarks relevant to the 600 km target:**
- Brands recommend replacing running shoes at 300–500 miles (500–800 km) [S Brooks, REI].
- In a lab study of carbon-plated shoes made by ON, PEBA had a 1.8% running-economy advantage over EVA when new, but after 450 km of wear PEBA lost 2.28% while EVA showed essentially no change. The two ended up roughly equal. n = 22 men; the 450 km wear was done by one person [V Marathon Handbook; Rodrigo-Carranza, Hoogkamer et al., 2023]. **Foam durability, not peak return, is what limits a 600 km target.**
- For printed midsoles: TPM3D reports SLS PEBA compression set of 22–26% and no irreversible deformation after 200,000 flex cycles, in internal testing only [V 3Dnatives, May 2026]. A fatigue study of printed insoles found a progressive loss of stiffness and energy dissipation with cycles [S Springer 2025]. A paper on printed TPU midsoles (Fashion and Textiles, 2024) reportedly shows cushioning loss after about 45 km. I could not open it, so check the original before relying on this [?].

---

## 2. 3D-printed whole-shoe and DTC startups

### 2.1 Zellerfeld (Austin TX and Hamburg) — the market leader
- **Process and material:** extrusion-based printing of TPU "ZellerFoam", with no moulds, stitching or assembly and no glue [V Webull/PR Newswire, 21 Jul 2026; V Nike 1000.2 article]. "Thousands of printing units" (company claim). Gen3 printer (2025) reportedly 3× faster, multi-colour and autonomous [V via 3DPI link]. Single-pass dual-colour was demonstrated in early 2026 [V].
- **Price:** US$179–199 for most releases [V VAEN ONE US$186.29; Nike 1000.2 US$179]. A designer marketplace sets prices, with creators receiving 60% of profit [V Highsnobiety, 2024]. Delivery is "est. 3–4 weeks" [V].
- **Fit:** order, then scan your feet (the older method was a foot tracing). On 21 Jul 2026 the "ZellerFIT" persistent profile was launched. In Jun 2026 Zellerfeld partnered with Volumental, and it holds a roughly US$900–950k stake in Volumental, which remains independent [V 3DPI, 5 Aug 2026]. **A subscription preview offers four pairs a year, printed on demand, with no price yet** [V].
- **Durability:** claimed "two years of wear per foam shoe, at least" [V Highsnobiety, 2024]. Trustpilot reviews are mostly days to weeks old, with a few reports of rigidity or minor breakage [S]. **I found no independent month- or km-scale test.** Care: machine washable [V]. End of life: "recovered and re-printed" [V].
- **Gaps for our purposes:** no replaceable outsole zones, no orthotic correction, and no multi-hardness zoning stated; early colours were single-hue only [V 2024]. Help-centre details on returns and repair were unreachable (403) [?].
- **Funding data conflict:** aggregators give US$20M, US$30M or US$70M raised and a US$304M valuation (2025). None is reliable [S]. Treat as unknown.
- **Collaborations:** Nike (Air Max 1000 series), Baron Davis (OD Easy PZ, US$199), Sean Wotherspoon, Syntilay, Mallet London, and others [S].

### 2.2 Other printed-footwear players

| Company | Model | Process / material | Price | Notes |
|---|---|---|---|---|
| **HEZO (Germany, founded Feb 2022)** | Scan-to-print cycling shoes; the best example of a *modular* custom shoe | FDM; foamed TPU inner shoe plus rigid printed shell (PP on Wolfland 01; carbon-reinforced PA6 on Helu 02 Carbon) | €249 Wolfland 01, €279 Helu 03, €359 Helu 02 Carbon [V 3DPI, 19 Mar 2026] | Phone scan (3 photos, ~1,000 data points per foot); lead time 8–12 weeks; **60-day fit guarantee, 50% refund if adjustments fail**; **tread blocks, liners and shells independently replaceable**; ~300 km tested by BIKE magazine, with a warm feet complaint [V]. |
| **Lore Cycle** | Custom printed cycling shoe | Not verified | From US$1,349 [V 3DPI via HEZO comparison] | Premium positioning. |
| **Vivobarefoot VivoBiome Tabi Gen 02** | In-store Volumental scan; custom sandal | Carbon DLS with CARBON BL6 PU foam; ~91 g each, 2 mm sole | £110 / US$150 [V 3DPI, T3, May 2026] | Gen 01 was only 590 pairs. Partner factory: Oechsler (Mexico). Store locations differ between sources [?]. |
| **Syntilay** | AI-designed slides, printed by Zellerfeld | TPU | US$150 [V 3DPI, Jan 2025] | A design brand; it does not own manufacturing. |
| **OESH Shoes (US)** | Printed honeycomb-spring sandals/sneakers/clogs | FFF/FDM, pellet-extrusion R&D | US$120–160 (2018) [S] | Current status not verified. |
| **FITASY** | Scan-to-print insoles and shoes; single-shoe orders at half price (May 2026) | Additive, printer not named | Not stated | Targets prosthetic users and asymmetric feet [V 3DPI]. |
| **Hilos (Portland)** | HP MJF 5200 printed TPU footbed/heel, hand-assembled | MJF | US$175–375 [V Hackaday 2022] | About a dozen pairs per overnight run; printer US$270–500k; the writer was sceptical of the payback [V]. |
| **AYAME (Japan)** | 3D-printed **PLA lasts** (0.8 mm nozzle) from scans, leather shoes built traditionally | FDM lasts, six Prusa printers | ¥60–70k, down from ¥300k [V Prusa blog, 2023] | A hybrid route: print the last, not the shoe. Shoes are repairable. |
| **Peak, Kiprun, adidas, Brooks** | See section 1 | | | |
| **Fused Footwear, "Pebble"** | **Could not find reliable information** | [?] | | Flag for follow-up. |

### 2.3 Failures and what they teach
- **Feetz (Chattanooga, then San Diego):** founded 2013; US$1.25M seed from Khosla and JumpFund in Mar 2015; first 100 pairs at US$199 in Feb 2016; app foot-photo scan on an A4 sheet; a stated goal of 7-day delivery [V 3DPrint.com]. Crunchbase lists it as permanently closed and shows the founder/CEO role ending Nov 2018; a local news story said the founder was moving it to Silicon Valley to find material scientists and footwear operators [S]. **No source states why it closed.** The likely causes are my inference, not found facts: no footwear-industry operations experience; consumer-grade fit from phone photos; small capital for a physical product; early FDM/SLS materials; and a shoe that had to be perfect on the first print.
- **Wiivv → FitMyFoot:** Kickstarter hits (4,829 backers, US$566k on sandals; a record insole campaign); a US$4M seed in 2017 with the eSoles acquisition; a Dr. Scholl's partnership selling US$99 custom 3D inserts with a 30-day money-back guarantee [V 3DPrint.com, 2019]; renamed FitMyFoot in Oct 2020 with a new CEO [S]. A 2017 review noted the heel cup was so specific that misplacement made it jut up [V]. **Current status unverified [?].** The pattern is that a scan-to-print insole company pivoted to being a technology partner for a big brand.
- **Under Armour Architech / New Balance Zante Generate:** 96 and 44 pairs; US$300–400; not continued [S].
- **Common failure modes across these:** (1) fit from phone data without a try-on step; (2) a 7–12 week lead time, which kills repeat purchase and makes returns expensive; (3) materials of that era (SLS TPU/nylon, early FDM) that were stiff or fatiguing; (4) too few units to amortise design effort; (5) a printer fleet that is capital-intensive (MJF US$270–500k).
- **Zellerfeld and HEZO's apparent mitigation** (not confirmed as the reason) is a fit guarantee (HEZO 50% refund), a stored fit profile, and designer-led demand.

---

## 3. Custom insoles and orthotics

| Product | Price | Scan | Process / material | Turnaround | Notes |
|---|---|---|---|---|---|
| **Superfeet ME3D / ME3D Max** | US$109.99–139.99; Max +US$30 [V superfeet.com] | iPhone 13+ on iOS 26 at home, or in-store via retail partners; inputs are arch shape, body mass, foot length [V] | Printed "support cap" with a stability lattice scaled to body mass, bonded to SuperRev foam (4.5 mm) or Max (6.5 mm); made in Bellingham WA; reported as HP MJF by GearJunkie [S, could not verify] | 5–10 business days [V] | 60-day satisfaction guarantee; sizes M 3.5–15, W 4.5–14, standard width only; cannot be hand-modified [V]. |
| **Superfeet FitStation** | No price on page [V] | 3D foot scan plus a dynamic pressure mat, with a trained fitter | Same product | n/a | Consumer product, explicitly not clinical. |
| **Fleet Feet "fit id" + Superfeet** | n/a | Volumental scan (foot length, width and arch height from 11 points in under 5 s) plus a 20–30 s force-plate walk (added Sep 2020) [V Volumental] | Trim-to-fit insoles | In store | Over 5M scans; 20% of customers have a half-size difference between feet [V Volumental, 2022; vendor figure]. |
| **Kila v2.0** | US$249 per pair, US$199 each if you buy two [V Strength Running, Aug 2026] | iPhone FaceID scan | NanoPEBA foam (same family as race foams); "reinforced construction for high-mileage durability" [V 3DPI, Jun 2026] | Made in San Diego; time not stated | Competes on foam quality. |
| **Aetrex 3D-printed orthotic** | About US$150 [V 3DPrint.com, Sep 2020 article; may be outdated] | Albert scanner (~30 s, pressure mapping); Albert 3DFit scanner from US$1,995 [S Aniwaa] | 3.5 mm polypropylene [V]; an earlier EOS "digital foam" TPU programme [V] | "Days" | Best for dress shoes and cleats [V]; sold through retailers. |
| **Dr. Scholl's Custom Fit (kiosk)** | US$27–94 online (CF models) [S Walmart] | FootMapping kiosk (old article) | Prefabricated inserts | Immediate | Not made-to-measure; the printed Wiivv inserts were US$99 (2019) [V]. |
| **Currex RunPro** | ~US$55–60 [S] | none | Dynamic-arch off-the-shelf | n/a | A sport insole benchmark, not custom. |
| **Australian podiatry clinics** | Custom 3D-printed orthoses up to A$650 at one Perth clinic; off-the-shelf from A$120 [S]; the TAC Victoria fee schedule lists A$328.91 for a custom moulded thermoplastic orthosis [S] | In-clinic 3D scan plus gait assessment; scans are saved so identical pairs can be re-ordered [S] | 3D-printed plastic or EVA | n/a | Clinical prescription is the only route with specific modification (posting, wedging, offloading). |
| **Phits, eSoles, Sidas, Footbalance** | **Not verified** | | | | I found no current price or process data. |

**What to copy from insole products:** input set (arch, body mass, foot length); lattice stiffness scaled to body mass; 4.5–6.5 mm foam plus a printed cap; a saved scan so re-orders are free; a 60-day guarantee.

---

## 4. Services and marketplaces

### Scanning
- **Volumental** (3,000+ stores, 60+ countries; "66M+" to "80M+" scans claimed [S]) is the scanner behind Fleet Feet, New Balance, Red Wing, Stride Rite and The Athlete's Foot (AU/NZ, ~145 stores per a vendor piece that may be dated) [S]. Zellerfeld and Vivobarefoot are plugging it into print pipelines. Scanner price per store: not found.
- **Aetrex Albert**: sold through AetrexB2B.com, with the 3DFit scanner from US$1,995 [S].
- **Foot Locker "Fit Lab"**: no information found [?].
- **Phone scanning** is now mainstream (Superfeet needs iPhone 13+ with iOS 26; Kila uses FaceID; HEZO uses 3 photos). Wiivv's early guidance was app photos at under 10 minutes [V 2017].

### Print bureaus (for soles, midsoles and insoles)
| Service | Technology / material | Price info | Notes |
|---|---|---|---|
| **JLC3DP** | FDM TPU 95A; 1.6 mm wall (1.2 mm min); ±0.3 mm; max 250×250×250 mm; 72 h build [V, updated 21 Aug 2026] | "From US$3.00", raised from US$1 in Dec 2025 [V] | Cheap prototypes, but 95A only and the size limit rules out long soles in one piece. |
| **Xometry (US production)** | MJF TPU 88A: 9 MPa tensile, 220% elongation; min feature 0.508 mm; 5-day lead time [V] | "Moderate"; quote only | The best MJF flexible material in service bureaus. |
| **Craftcloud** | Aggregator offering TPU in FDM, SLS and MJF [S] | Instant quotes | Compare quotes for the same STL. |
| **Shapeways etc.** | Not verified | | |

I found no published per-cm³ TPU price. **Action:** upload one insole STL and one half-sole STL to Craftcloud and Xometry and record the quotes.

### Custom lasts and other routes
- Printed PLA lasts are used commercially (AYAME). Custom last makers and orthotic labs were not researched in depth here [?].
- Custom knit services: I found no direct-to-consumer custom-knit shoe-upper service. A search returned only patents (Nike-type flat-knit uppers) [S]. Kniterate and similar machines were not verified.

---

## 5. Open-source and DIY

| Project | What | Notes |
|---|---|---|
| **Gensole (Gyrobot, 2016)** | Browser tool for variable-density, open or closed-core TPU/TPE insoles for FDM; exports AMF for Slic3r [V 3DPrint.com] | Free for makers and non-commercial research; licence terms unclear. Cannot design orthotic corrections [V]. Used in a peer-reviewed study on a Prusa MK3S with TPU (PMC10237191) [S, page blocked]. |
| **Ergono3D** | Commercial browser insole generator | Not open source [S]. |
| **TU Delft thesis** | Variable gyroid lattice driven by pedobarographic peak pressure | Method reference [S]. |
| **Snapmaker "How to 3D print shoes" (30 Jun 2026)** | Vendor guide using a 4-toolhead U1: TPU 85–95A for the shoe, PLA supports; infill 10–25%; 20–40 mm/s; one test shoe took 41 h 21 min and 704 g [V] | Durability only "light daily wear". |
| **Hackaday (24 Aug 2026)** | Commentary on that guide: TPU 90A "sweet spot", 15% gyroid, PLA supports; commenters worry about dirt in layer lines and wear on 5+ km/day [V] | No distance data. |
| **Bambu forum lifespan thread (May 2025)** | Anecdotes: beach shoes lasted almost 2 years; TPU clogs from 2022 "still going strong"; poor layer adhesion fails fast [V] | No km data. |
| **Sloffies (Printables 437422)** | TPU slides with a PLA companion print [V Hackaday 2023] | Good starter file. |
| **N+ Open Bike Shoe Platform (2017)** | Open repairable shoe concept [S] | Dormant. |
| **Fabbaloo (Feb 2026)** | A ~5 mile test of a printed shoe: no cracking or delamination, lifespan not established [S, page blocked] | Short test only. |
| **MakerWorld gyroid TPU 85A/90A model; Printables SprintCore; QIDI "12 open-source printed shoes" list** | Shared STLs | Could not open to confirm licence or quality [?]. |

**Bottom line:** no documented home-printed shoe with a km-scale running test exists in what I could find. A shared STL ecosystem exists for slides, sandals and insoles, not for running shoes.

---

## 6. Gap analysis

| Dimension | Market today | Gap for a custom maker |
|---|---|---|
| **True custom fit** | Phone and Volumental scans (Zellerfeld, HEZO, Superfeet) | Scan to a shoe last plus an orthotic-grade footbed, with a try-on and adjustment loop. Only HEZO's guarantee and AYAME (hand-measured) address this. |
| **Durability to 600 km** | Brands say 500–800 km; printed shoes have no public km data; PEBA lost its edge by 450 km in one lab study | You would own the first published wear-out data. Plan to measure at 100 km intervals. |
| **Repairability** | HEZO swappable tread, liner, shell; Zellerfeld recycling only; AYAME resoles | Design modular wear zones. This is the clearest differentiator. |
| **Multi-material zoning** | Zellerfeld mostly single hue and single-material TPU; Superfeet two foams; HEZO foam plus rigid shell | Different Shore hardnesses per zone is open ground. |
| **Orthotic integration** | Consumer insoles say explicitly "not clinical"; podiatrists are the only route for corrections | Print the footbed to a podiatrist's prescription. Needs clinical input, which is outside this track. |
| **Multi-sport** | Racers, lifestyle shoes, cycling shoes, sandals | A single platform with swappable parts is not offered. |
| **Local production** | Zellerfeld Austin and Hamburg; HEZO Germany; Kila San Diego; Superfeet Bellingham | Home printing means no lead time; a US 3–4 weeks or EU 8–12 weeks is a competitor weakness. |

**Economics lessons:** printer capex (MJF US$270–500k) is why small companies print insoles and parts, not whole shoes; Zellerfeld and Superfeet absorb this with scale. A home maker has no capex problem but has a time problem (a shoe is 6–40 h to print [V Snapmaker]).

---

## 7. Recommendation for a custom multi-material shoe maker targeting 600 km life

1. **Do not start with a fully printed shoe.** The evidence for fully printed durability is thin. Start with: a printed (or PLA-last-derived) fit model, a **replaceable printed outsole/tread**, a **printed TPU midsole or footbed in zones**, and a **conventional knit or engineered-mesh upper**. This follows HEZO (modular), adidas 4D and Kiprun (printed midsole with a knit upper), and AYAME (printed last).
2. **Build insoles first.** This is the proven segment (Superfeet ME3D, Kila), with parametric tools (Gensole) and a clear scan-to-print loop. It also gives you wear data fast.
3. **Plan around the upper, not just the sole.** The adidas 4DFWD upper tore while the midsole survived [V anecdote]; the On LightSpray upper shows an unadjustable fit risk. Choose a proven upper material and make it replaceable or re-stitchable.
4. **Guard against lattice debris and layer-line dirt** (Brooks note; Hackaday comment): use closed skins on outdoor soles.
5. **Test protocol:** log km per pair; measure Shore hardness, midsole thickness and compression set at 0, 100, 300 and 600 km; compare against a reference shoe (e.g., a PEBA/EVA trainer).
6. **Outsource selectively:** use an MJF TPU 88A or SLS PEBA bureau for a few reference midsoles to compare against your FDM TPU prints; use a phone scan (iPhone LiDAR/FaceID workflows) or an in-store Volumental or Aetrex scan for the first foot model.
7. **Offer a fit guarantee to yourself:** budget 2–3 prototype iterations per foot per shoe, because the failure history shows fit returns are the real risk.

---

## Key takeaways
- Zellerfeld is the only scale player in printed whole shoes (US$179–199, 3–4 weeks, TPU, "two years of wear" claim, no independent test).
- Brands print midsoles only, in small runs (adidas 4D, Brooks 3DNA, Kiprun KIPNEXT 3D at ~US$250), and no brand prints a racing shoe midsole in volume.
- The adidas 4DFWD anecdote suggests the **upper** fails before the printed midsole.
- PEBA foam lost its running-economy advantage over EVA by 450 km in one lab study, so foam durability (not new-condition energy return) decides whether 600 km is realistic.
- Printed insoles are the viable consumer segment (US$110–250) with 5–10-day delivery and 60-day guarantees.
- HEZO's modular design plus a 60-day fit guarantee is the best template for repairability and fit risk.
- Feetz (closed by late 2018) and other early players teach: fit from photos without a trial loop, long lead times, and weak materials killed them. I found no authoritative post-mortem, so the "why" is inferred.
- No km-scale data on home-printed TPU shoes exists. Your project can produce it.

## Open questions
- Zellerfeld durability: any 6+ month owner reports, return rates, repair policy (help centre blocked).
- Whether adidas still sells Futurecraft/4D running models in late 2026 (only retailer listings and April 2026 ClimaCool coverage found).
- Superfeet's ME3D process (MJF or other) and cap material: GearJunkie says MJF, but Superfeet's own page does not say.
- Fused Footwear, "Pebble", Sols, Phits, eSoles, Sidas, Footbalance, Foot Locker Fit Lab: no verified information.
- The Fashion and Textiles paper behind the "45 km" cushioning loss (paywalled).
- Current status of FitMyFoot/Wiivv; the cause of Feetz's closure.
- Bureau TPU prices per cm³ (need real quotes).

## Sources
- Zellerfeld marketplace relaunch, ZellerFIT, Volumental, subscription: https://3dprintingindustry.com/news/zellerfeld-relaunches-marketplace-with-live-creator-rankings-and-persistent-fit-profiles-253553/
- Zellerfeld press release (reprint): https://www.webull.com/news/15264714805306368
- Zellerfeld Highsnobiety interview (2024): https://www.highsnobiety.com/p/zellerfeld-sneaker-launch-interview
- Zellerfeld VAEN ONE product page: https://shop.zellerfeld.com/products/vaen-one
- Zellerfeld × Volumental: https://3dprint.com/327582/zellerfeld-partners-with-volumental-to-advance-custom-fit-3d-printed-shoes/ and https://3dprint.com/327043/zellerfeld-invests-in-volumental/
- Nike Air Max 1000.2: https://3dprintingindustry.com/news/nike-releases-upgraded-air-max-1000-2-its-latest-3d-printed-sneaker-251221/ ; https://hypebeast.com/2026/5/zellerfeld-nike-airmax-1000-2-black-hyper-crimson-raffle-release-info ; https://www.gearpatrol.com/?p=1037813
- Nike Alphafly 4: https://about.nike.com/en-GB/newsroom/releases/nike-alphafly-4-helps-more-runners-go-the-distance-with-speed-and-confidence ; https://gearpatrol.com/footwear/nike-alpahfly-4-release-date-price-specs
- Nike Vaporfly 4 price: https://www.tomsguide.com/wellness/running/nike-launches-the-vaporfly-4-5-things-you-need-to-know-about-the-new-carbon-super-shoe
- On Cloudboom Strike LS: https://www.on.com/en-us/products/cloudboom-strike-ls-u-3ue3001 ; https://www.tomsguide.com/wellness/running/i-ran-80-miles-in-the-on-cloudboom-strike-ls-the-laceless-carbon-shoe-hellen-obiri-used-to-win-the-boston-marathon
- adidas ClimaCool 4D (Apr 2026): https://houseofheat.co/adidas/adidas-3d-printed-footwear
- adidas 4DFWD after a year: https://3dprint.com/303434/how-do-adidas-3d-printed-midsoles-hold-up-after-a-year-of-use/
- adidas 4DFWD 2 price: https://hypebeast.com/2022/8/adidas-4dfwd-2-release-date-info-interview
- adidas Speedfactory/4D statement: https://3dprint.com/259437/adidas-kills-the-speedfactory-industrie-4-0-funeral-date-not-yet-set/
- Brooks 3DNA: https://3dprint.com/303943/berkshire-hathaways-brooks-running-taps-hp-for-3d-printed-running-shoes/ ; https://www.notebookcheck.net/New-Brooks-3D-printed-running-shoe-returns-more-energy-from-unique-3D-lattice-midsole.759429.0.html
- Kiprun KIPNEXT 3D: https://3dprintingindustry.com/news/kipnext-3d-kiprun-enters-the-3d-printed-footwear-market-251919/
- TPM3D SLS PEBA: https://www.3dnatives.com/en/tpm3d-sls-peba-footwear-18052026/
- Hoka Rocket X 3: https://www.hoka.com/en/us/race-shoes/rocket-x-3/1168724.html
- Under Armour / New Balance printed midsoles: https://techcrunch.com/2015/11/26/new-balance-taps-3d-systems-to-develop-3d-printed-midsoles-in-running-shoes ; https://all3dp.com/2/3d-printed-shoes/
- Peak: https://3dprint.com/174093/peak-sport-3d-printed-sneakers/
- Asics ACTIBREEZE 3D: https://3dprint.com/292816/asics-enters-3d-printed-footwear-market-with-80-actibreeze-3d-sandals/
- PEBA vs EVA after 450 km: https://marathonhandbook.com/midsole-foams/ (Rodrigo-Carranza, Hoogkamer et al., DOI 10.1111/sms.14526)
- Shoe replacement guidance: https://www.brooksrunning.com/en_gb/blog/gear-maintenance/when-to-replace-your-running-shoes.html ; https://www.rei.com/learn/expert-advice/replace-shoes
- HEZO: https://www.3dprintingindustry.com/news/hezo-debuts-scan-to-print-cycling-shoes-with-custom-modular-fit-250074 ; https://www.bike-magazin.de/en/equipment/mtb-shoes-or-bike-shoes/hezo-wolfland-01-review-bespoke-gravel-shoes-for-250-euros/
- Vivobarefoot Tabi Gen 02: https://3dprintingindustry.com/news/vivobarefoot-launches-tabi-gen-02-custom-3d-printed-sandal-251380/ ; https://www.t3.com/active/outerwear/vivobarefoot-vivobiome-tabi-gen-02-launch-0526
- Syntilay: https://3dprintingindustry.com/news/syntilay-merge-ai-and-3d-printing-to-innovate-custom-footwear-235642/
- FITASY: https://3dprintingindustry.com/news/fitasys-single-shoe-option-shows-what-inclusive-footwear-looks-like-251704/
- Hilos (MJF shoe maker, Hackaday): https://hackaday.com/2022/06/21/inside-3d-printing-shoes
- AYAME (printed lasts): https://blog.prusa3d.com/ayame-custom-made-shoes_87467/index.md
- OESH: https://oeshshoes.com/2018/08/custom-3d-printed-oesh-sandals/ ; https://3dprintingindustry.com/news/a-day-in-oeshs-3d-printed-shoes-168299/
- Feetz: https://3dprint.com/50734/feetz-3d-printed-shoes/ ; https://3dprint.com/119288/feetz-100-custom-shoe-launch/ ; https://www.crunchbase.com/organization/feetz ; https://newschannel9.com/news/local/farewell-feetz-3-d-printed-shoe-company-moving-to-silicon-valley
- Wiivv / Dr. Scholl's: https://3dprint.com/233413/dr-scholls-partners-with-wiivv/ ; https://3dprint.com/172275/walking-with-wiivv/ ; https://techcrunch.com/startup-battlefield/company/wiivv-fitmyfoot/
- Superfeet ME3D: https://www.superfeet.com/me3d/ ; https://www.superfeet.com/en-us/fitstation ; https://3dprintingindustry.com/news/superfeet-takes-custom-3d-printed-insoles-direct-to-consumer-with-iphone-scanning-252093/ ; https://gearjunkie.com/footwear/superfeet-me3d-custom-3d-printed-insoles-review
- Kila: https://3dprintingindustry.com/news/kila-launches-version-2-0-of-custom-running-insoles-252104/ ; https://strengthrunning.com/2026/08/kila-custom-insoles/
- Aetrex: https://3dprint.com/272678/aetrex-launches-its-thinnest-3d-printed-orthotic/ ; https://www.aniwaa.com/product/3d-scanners/aetrex-worldwide-albert-3dfit/
- Dr. Scholl's Custom Fit (Walmart listings): https://www.walmart.com/c/kp/custom-insole
- Fleet Feet / Volumental: https://volumental.com/blog/customer-story-fleet-feet-five-million-foot-scans-enhance-fleet-feets-footwear-experience
- Australian orthotics pricing: https://www.melbournepodiatristsandorthotics.com.au/custom-orthotics-melbourne/ ; https://www.tac.vic.gov.au/providers/invoicing-and-fees/fee-schedule/podiatry-services
- Print bureaus: https://jlc3dp.com/help/article/tpu ; https://jlc3dp.com/blog/tpu-printing-price-adjustment-notice ; https://www.xometry.com/capabilities/3d-printing-service/tpu-mjf/
- Gensole: https://3dprint.com/140373/gensole-3d-printable-insoles/ ; https://pmc.ncbi.nlm.nih.gov/articles/PMC10237191
- DIY: https://hackaday.com/2026/08/24/straight-talk-on-3d-printing-footwear-at-home/ ; https://blog.snapmaker.com/blog/how-to-3d-print-shoes/ ; https://forum.bambulab.com/t/what-is-the-lifespan-of-3d-printed-shoes/169124 ; https://hackaday.com/2023/08/04/if-the-shoe-doesnt-fit-print-it ; https://www.fabbaloo.com/?p=234922
- Printed insole fatigue / midsole studies: https://link.springer.com/10.1007/s00170-025-16204-4 ; https://www.mdpi.com/2076-3417/13/22/12149 ; https://fashionandtextiles.springeropen.com/counter/pdf/10.1186/s40691-024-00402-x.pdf
