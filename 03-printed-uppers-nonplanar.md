# Track 03: Directly 3D-printed uppers and non-planar / conformal / multi-axis printing

**Date of research:** 21 Dec 2026. **Author:** research sub-agent (Claude).
**Method and confidence:** This is based on web search results and a few page fetches. Several key pages blocked fetching (All3DP and Fabbaloo returned HTTP 403). Where I only saw a search summary or snippet, I mark the claim *(snippet)*. Claims tagged **[inference]** are my own engineering reasoning, not sourced. Prices are in the currency quoted by the source; AUD was not found for any of these.

---

## 1. Bottom line first

1. **Fully printed TPU shoes exist and are on sale in 2026**, but only from companies running proprietary, large-scale printer farms (Zellerfeld) or consumer-FDM-based brands (PollyFab). Prices are roughly US$80–250 and the best-documented durability evidence is thin: "unproven" is the honest summary. No independent source I found shows a printed upper surviving 600 km of running.
2. **The upper is the weaker place to use a printer.** The 4D/4DFWD, Futurecraft, Brooks and New Balance programs all print midsoles and keep a knit or mesh upper. Nike's printed Flyprint upper (2018) was a one-off elite shoe. The industry has voted with its feet.
3. **Non-planar printing is real but narrow in 2026.** On a stock 3-axis printer it gives smooth curved *top surfaces* (PancakeSlicer, CurviSlicer). True 5-axis or 6-axis printing of a closed upper shell on a last is still research and robot-arm territory, and no TPU-specific results turned up.
4. **For a skilled maker, the best 2026 path to a 600 km shoe is hybrid**: a knit or engineered-mesh textile upper, with printed TPU functional parts (heel counter, toe cap, eyestay, lattice overlays) printed flat on the fabric or bonded on. Save the multi-axis effort for sole top surfaces and orthotic shells, where curvature matters and loads are higher.

---

## 2. State of the art: who prints what

### 2.1 Zellerfeld (the benchmark for fully printed shoes)

| Item | What I found | Source |
|---|---|---|
| Product | One-piece, fully 3D-printed shoe, "fused 3D lattice, no stitching, glue, or weak points" (their wording, TREX page). Materials branded **zellerFOAM** (TPU) and **ZellerMESH** (textile-touch mesh). | [Zellerfeld TREX](https://www.zellerfeld.com/products/trex) |
| Process | Extrusion-type, inferred from "fused lattice" and thermoplastic wording. The sources never say "FDM". Deutschland.de says each shoe is printed with "a single plastic thread". | [GreyB patents](https://insights.greyb.com/zellerfeld-patents-3d-printed-footwear/), [Deutschland.de](https://www.deutschland.de/en/topic/business/zellerfeld-3d-printer-trainers-cornelius-schmitt) |
| Patents | DE102020134848A1 (upper and sole as one printed piece, different structures in each). A newer application US20260257416A1 covers one volume model with surface info so a closed shell and an open mesh share one continuous infill pattern. | [GreyB](https://insights.greyb.com/zellerfeld-patents-3d-printed-footwear/), [Fabbaloo](https://www.fabbaloo.com/news/zellerfeld-patent-smooths-shoe-textures-with-continuous-infill) *(snippet)* |
| Price | Marketplace models from US$159 (WearTesters), Nike Air Max 1000.3 US$180, OD Easy PZ US$199, HUGO FORWARD loafer EUR 229 with 3–4 week delivery. BoF cites about US$250 average retail. | [WearTesters](https://weartesters.com/zellerfeld-3d-printed-footwear), [3DPI](https://3dprintingindustry.com/news/zellerfeld-and-baron-davis-launch-the-od-easy-pz-a-3d-printed-sneaker-born-from-the-culture-251800/), [Textilwirtschaft via search](https://www.textilwirtschaft.de/fashion-management/footwear-to-watch-hugo-laesst-mit-zellerfeld-loafer-aus-dem-3d-drucker-85486) |
| Custom fit | June 2026 partnership with Volumental: phone or in-store scan goes straight into the print pipeline. Zellerfeld previously invested about US$900k in Volumental, which says it stays independent. ZellerFIT (Aug 2026) keeps a persistent Fit Profile per customer. | [3DPrint.com](https://3dprint.com/327582/zellerfeld-partners-with-volumental-to-advance-custom-fit-3d-printed-shoes/), [3DPI](https://3dprintingindustry.com/news/zellerfeld-relaunches-marketplace-with-live-creator-rankings-and-persistent-fit-profiles-253553/) |
| Business model | Marketplace relaunched 21 Jul 2026 (creator rankings). A subscription (4 pairs/year) is *previewed, not launched*, no price. No waitlist mentioned in 2026 sources; Nike, HUGO and Havaianas collaborations exist. | [3DPI](https://3dprintingindustry.com/news/zellerfeld-relaunches-marketplace-with-live-creator-rankings-and-persistent-fit-profiles-253553/) |
| Funding | US$15M seed (Founders Fund, 2023); about US$20M total per CB Insights. | [FinSMEs](https://finsmes.com/2023/02/zellerfeld-raises-15m-in-seed-funding.html) |
| Durability evidence | Trustpilot about 4.5/5 on roughly 350 reviews, mostly positive, a minority report cracking (one "slides did not last 6 months", one split toe crease replaced free). A NY Sun opinion piece reports poor fit and production errors. No lab or 6–12 month independent test found. Zellerfeld's own replies say it is "constantly working to refine" material durability. | [Trustpilot](https://nz.trustpilot.com/review/zellerfeld.com?page=7), [NY Sun](https://nysun.com/article/dont-buy-zellerfeld-shoes) |

**What this tells a home maker:** Zellerfeld proves the *concept* (lattice upper plus sole in one print, zoned structure, scan-based fit). It does not prove 600 km of running. Its price points (US$160–250) and the mixed durability reports suggest it is built for lifestyle wear, not a runner's mileage.

### 2.2 Other printed-upper and printed-shoe players

| Player | What is printed | Status and notes |
|---|---|---|
| **Nike Flyprint** (Zoom Vaporfly Elite Flyprint, 2018) | TPU filament printed as a textile-like upper, patterns from Kipchoge data. 11 g lighter than Vaporfly 4%, low water retention. | Elite one-off. Not a mass product. [Nike](https://www.nike.com/launch/t/vaporfly-elite-flyprint-future-3d), [3DPrint.com](https://3dprint.com/210460/nike-flyprint-running-shoes/) *(snippet)* |
| **Nike Air Max 1000 (with Zellerfeld)** | Whole shoe printed in ZellerMESH, visible Max Air unit. | On sale, about US$180 (1000.3). Not Flyprint technology. [Highsnobiety](https://www.highsnobiety.com/p/nike-air-max-1000-oat/) |
| **Adidas 4D / 4DFWD** | **Midsole only**, via Carbon DLS (resin, about 39–40% bio-based). Upper is Primeknit. Over 1 million 4D midsoles made. Claims: 15% less braking force, 23% more cushioning than earlier 4D. A 2022 reviewer saw only discolouration after a year. | [Carbon](https://www.carbon3d.com/resources/case-study/introducing-adidas-4dfwd-the-worlds-first-3d-printed-anisotropic-lattice-midsole-designed-to-move-you-forward), [3DPrint.com](https://3dprint.com/303434/how-do-adidas-3d-printed-midsoles-hold-up-after-a-year-of-use/) |
| **Under Armour Architech** (2016) | SLS lattice midsole, 96 pairs at US$300; "ClutchFit auxetic" upper was separate. | Historic. [Dezeen](https://www.dezeen.com/2016/03/19/under-armour-3d-printed-architect-trainers-design-sportswear/amp/) |
| **New Balance** (FuelCell Echo Triple / 990 Sport) | Formlabs-printed lattice midsole. | Midsole only. [PopSci](https://www.popsci.com/new-balance-fuelcell-echo-triple-3d-printed-sneakers/) |
| **Brooks Exhilarate-BL** | HP MJF lattice midsole. | Midsole only. [Digital Engineering 24/7](https://www.digitalengineering247.com/article/running-shoe-hits-its-stride-with-3d-printing/Additive-Manufacturing) |
| **PollyFab** | One-piece lattice sneakers printed in soft elastic material. Retail ranges per 3DWithUs: Flux US$120–200, Aero US$90–150, Airpuff One US$80–100. | All3DP (2026) says long-term durability is "an open question"; vendor advises rotating two pairs; colour loss at high-friction areas is "expected wear". Gear Diary (Jun 2026) says open construction is poor for dirt, sand and rain. [All3DP](https://all3dp.com/4/are-fully-3d-printed-shoes-ready-for-everyday-wear-a-hands-on-pollyfab-review/) *(snippet)*, [Gear Diary](https://geardiary.com/2026/06/10/pollyfab-3d-printed-shoes-review/), [3DWithUs](https://3dwithus.com/pollyfab-3d-printed-shoes-comfort-design-and-durability-test) |
| **Hilos** (Portland) | Printed TPU platform with a leather upper; B2B (Interplay platform, 2024). | Hybrid model. Latest news I found is 2024. [3DPrint.com](https://3dprint.com/320258/from-idea-to-footprint-hilos-and-3d-printed-shoes/) |
| **Vivobarefoot** | Hybrid Wing (2024), VivoBiome Tabi Gen 01 scan-to-print sandal (May 2025). | Sandals and hybrids; an upper that is not a closed shoe. [3DPrinting.com](https://3dprinting.com/news/vivobarefoot-introduces-3d-printed-hybrid-wing-shoes) |
| **HUGO x Zellerfeld loafer** | Whole printed loafer, scan-based, made in Hamburg. | EUR 229 (one trade report). |

**Not verified:** I found nothing current on Syntilay, Fused Footwear, Feetz, Wiivv or "Holo". I do not state their status. HP's Podomesh insoles and the BASF Ultrasint TPU01 powder (Shore A 88–90, tensile 8–8.5 MPa, rebound 62–63%, min wall 0.8 mm) are the main powder-bed TPU route; no MJF *upper* product turned up. [Sculpteo TPU01](https://sculpteo.com/en/materials/jet-fusion-material/tpu01/), [HP Podomesh](https://reinvent.hp.com/us-en-3dprint-podomesh-insoles)

### 2.3 Industrial machine families (who can print what)

| Process | Good for | Why not for a full upper (my reasoning, **[inference]** unless cited) |
|---|---|---|
| Carbon DLS (resin) | Lattice midsoles at scale | Resin stiffness, post-cure, no fabric combination |
| HP MJF / SLS TPU powder | Lattice midsoles, insoles, sandals | Enclosed powder trapped in fine lattice, grey/sintered surface, powder-bed machines cost six figures; service bureaus (Sculpteo, Shapeways) can print one-offs |
| PolyJet / voxel (Stratasys) | Multi-material prototypes | Not evidenced for wearable uppers; I found no sourced footwear programme |
| Robotic extrusion | Large-format, conformal | Research only for shoes |
| FDM TPU farm (Zellerfeld, PollyFab) | Whole-shoe lattice | Slow (a full shoe takes days on one machine per MakerWorld notes), mostly cheap per part at scale |

---

## 3. What FDM TPU printing a whole upper looks like for a hobbyist

**What the maker community shows:**
- Open models on MakerWorld and Printables target TPU 85A/90A; one Cults3D model says 95A is only for heavier users or tests. [MakerWorld](https://makerworld.com/en/models/3029489), [Cults3D](https://cults3d.com/:2327405)
- A common upper recipe: **no perimeter walls, infill only (gyroid), exposed lattice**, often with fewer top layers to expose the structure. [MakerWorld 2408254](https://www.makerworld.com/en/models/2408254)
- A Snapmaker guide benchmarks a TPU+PLA shoe at **41 h 21 min and 704 g** of filament. [Snapmaker](https://www.snapmaker.com/blog/how-to-3d-print-shoes/)
- Creality advises **15–30 mm/s** for TPU and drying at 70°C for 10 h (paper spools). [Creality wiki](https://wiki.creality.com/en/k2-flagship-series/k2-plus/print-tpu-filament)
- Bambu H2D: TPU 85A/90A go only on the **right nozzle**, are manually loaded (not AMS), and only 90A supports multi-material with PLA/PETG. A TPU High-Flow Kit (up to 100% more flow, about 30% less print time for footwear with 90A) is H2D-only. PLA is used as the support material (Presq Fig. (0) slipper, Formism models). [Bambu wiki](https://wiki.bambulab.com/en/h2/h2d-tpu-printing-guide), [All3DP Presq](https://all3dp.com/4/bambu-lab-collaborates-with-presq-to-bring-new-h2d-printable-shoes-to-makerworld/)
- All3DP's Feb 2026 "office shoes with Bambu Lab" article: the printed upper was **not as soft as the filament feels**, early draft **layers separated** (duct tape fix), and the author was "not ready to commit". *(snippet)* [All3DP](https://all3dp.com/4/i-3d-printed-my-own-office-shoes-with-bambu-lab-heres-why-im-not-ready-to-commit/)
- A 2024 study on printed auxetic TPU (95A) soles measured comfort (lower peak plantar pressure at a 60° re-entrant angle) but not abrasion or fatigue. [Frontiers](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2024.1412518/pdf)

**Why a 600 km upper is hard on FDM (mostly [inference] from how layered TPU behaves; no source quantifies it):**
- **Layer lines and anisotropy.** Strength and elongation are lower across layers than along them. A shoe upper flexes at the toe crease, and a crease crossing layer interfaces is the natural crack site. The evidence that fits: one Zellerfeld reviewer reported a split toe crease, and the All3DP office-shoes author reported layer separation.
- **Flex-cycle count.** Rough count **[inference]**: 600 km of running is about 400k foot strikes per shoe, each flexing the forefoot. I found no published fatigue data for FDM TPU lattices at that count.
- **Skin and abrasion.** Printed mesh is rougher than knit and wears at friction points (PollyFab: colour loss). Open lattices admit sand, grit and water (Gear Diary).
- **Fit and heel hold.** Printed TPU is a single stiffness per zone and does not stretch like knit; a printed upper must be "zoned" to give heel lock, instep stretch and a flexible toe box.

---

## 4. TPU printed onto textiles (the realistic hybrid)

Direct-to-textile printing is studied and works with TPU.

| Finding | Detail | Source |
|---|---|---|
| Best polymer | TPU adheres better than PLA/PETG on textiles; TPU/TPE bond better to synthetic (nylon, PET) than natural fabrics. | [Iowa State (ITAA)](https://iastatedigitalpress.com/itaa/article/15769/galley/14544/view) |
| Peel strength numbers | Knit (80% nylon/20% elastane) with TPU: 2.92 N/mm; with TPE 2.84 N/mm. A PolyU study: 3.24 N/mm for TPU on knit at 260°C (above recommended print temperature). My conversion: roughly 29 and 32 N/cm. | [Iowa State](https://iastatedigitalpress.com/itaa/article/15769/galley/14544/view), [PolyU](https://research.polyu.edu.hk/en/publications/evaluation-of-the-influence-of-three-dimensional-printing-conditi/) *(snippet, check test method)* |
| Substrate structure | Han & Yun 2024: nylon highest peel strength, nonwovens outperformed woven and knit; surface roughness and porosity mattered more than fibre type. | [Fashion and Textiles](https://doi.org/10.1186/s40691-024-00405-8) *(snippet)* |
| Process levers | Nozzle-to-fabric gap matters more than bed temperature; thinner fabric bonds better; one wash can raise adhesion; ironing/heat treatment helps. | [CDATP papers](https://cdatp.journals.qucosa.de/cdatp/article/download/45/35) *(snippet)* |
| Handling | Fabric must be held taut and flat; compliant fabric wrinkles and stretches under the nozzle. A temporary adhesive backing (SenFabric preprint) fixes this on mesh. | [SenFabric arXiv](https://arxiv.org/pdf/2611.29016) *(preprint, not peer-reviewed as far as I could tell)* |

For comparison, 29 N/cm exceeds what most shoe adhesives specify for textile bonds **[inference, check ISO 17708 / SATRA specs before relying on this]**. The takeaway: **printing TPU overlays on flat, tensioned synthetic knit is a validated, cheap route** and gives a bond that does not rely on glue.

Consequences for shoe design **[inference]**:
- Print on *flat* panels (planar slicing, no 5-axis needed), then pull over the last and stitch/bond. Pre-stretch the fabric during printing to the amount it will see in wear, or prints will wrinkle when relaxed.
- Print geometries compatible with the fabric stretch directions: thin ribs, honeycomb with gaps, not continuous sheets.

---

## 5. Non-planar and multi-axis printing

### 5.1 Why layer-planar prints hurt curved surfaces
- **Stair-stepping** on curved top surfaces, which on a sole top surface or orthotic shell can be felt through a sock.
- **Anisotropy**: bonds between layers are the weak axis, and on a shell loaded across layers this is where it fails.
- **Elastomer fatigue**: repeated flex opens interlayer boundaries **[inference]**.

### 5.2 Software status on ordinary 3-axis printers (2026)
| Tool | What it does | Maturity | Source |
|---|---|---|---|
| **PancakeSlicer** (Alpaca Engineering) | Self-hostable, OrcaSlicer-based, four non-planar modes; smooth top surfaces; falls back to planar where the head would collide. Demonstrated on a Bambu A1 Mini with cooling shroud removed. Does not claim TPU. | Working software, not general | [Hackaday 15 Nov 2026](https://hackaday.com/2026-11-15/printing-smooth-upper-surfaces-with-a-non-planar-slicer/), [Tom's Hardware](https://www.tomshardware.com/uk/3d-printing/3d-printing-developer-creates-self-hostable-non-planar-printing-slicer-pancakeslicer-makes-non-planar-3d-printing-accessible-potentially-leading-to-rapid-community-development) |
| **CurviSlicer** (INRIA/NYU, ACM TOG 2019) | Slightly curved slicing on 3-axis; open source since 2020 | Research code | [LORIA](https://mfx.loria.fr/software/2020/03/23/curvislicer.html) |
| **QuickCurve** (arXiv 2406.03966), mixed planar/non-planar Python slicer (arXiv 2411.07225) | Faster curved layers | Research | [arXiv](https://arxiv.org/html/2406.03966v1), [arXiv](https://arxiv.org/pdf/2411.07225) |
| Slic3r non-planar branch (Hamburg) | Old experimental fork, 2021 wiki warns of machine damage | Dated | [wiki](https://github.com/3D-Printing-Discord/wiki/wiki/Non-Planar-Printing) |
| **Bambu/Orca** | No native non-planar printing; Bambu forum request still open (Nov 2025). | Not available | [Bambu forum](https://forum.bambulab.com/c/bambu-lab-software/feature-requests/100?page=8) |

Hackaday notes there is still "no universal non-planar slicer". PancakeSlicer-style workflows are limited by nozzle-side clearance, which is why they only do top surfaces and overlays.

### 5.3 True multi-axis hardware
| Option | Facts | Fit for shoes |
|---|---|---|
| **Open5x** (Imperial College, CHI 2022) | Free plans: two rotary axes to replace the bed of a Prusa i3; Duet3D/RepRapFirmware; conformal slicing via Rhino Grasshopper (not fully open source). Adapted later to Voron and E3D toolchanger. Homing problems reported by hobbyists. | A build project, not a product. Nothing on TPU. [GitHub](https://github.com/FreddieHong19/Open5x), [arXiv](https://arxiv.org/abs/2202.11426v2) |
| **TOP.E R1** | Bed on three Z axes; tilt reported as 17° (Hackster) or up to 30° (other outlets, conflicting); 350×340×320 mm; $1,699 MSRP, $999 early-bird on Kickstarter; Printago says it is "three-axis with two partial axes". No shipping dates found. | Tilting bed only, cannot wrap a last. [Hackster](https://www.hackster.io/news/top-e-aims-to-boost-3d-print-quality-reduce-waste-with-the-five-axis-r1-fff-printer-dc88e544893f), [Printago](https://printago.io/blog/tope-r1-5-axis-printer) |
| **Unlayered3D** | Rotating plate plus tilting toolhead, OrcaSlicer-based software, US$999 target, built in Shenzhen. Fabbaloo (30 Nov 2026) says Kickstarter undecided; a Russian site reports a US$100 refundable pre-order. | Pre-product. Treat as unverified. [Fabbaloo](https://www.fabbaloo.com/news/unlayered3d-targets-affordable-five-axis-desktop-3d-printing) *(snippet)* |
| **6-axis robot arm FFF** | Papers in 2025–2026: Insero/Furlan/Giberti (J. Intell. Manuf. 2025), Southeastern Louisiana University support-free 5-axis robotic FFF (Mar 2026). Robot arms are "mandatory" for performance per the 2025 paper. | Best geometry freedom, high cost and complexity. [Fabbaloo](https://www.fabbaloo.com/news/southeastern-researchers-demo-support-free-five-axis-robotic-fff) |
| **Last-based robot printing** | A researcher blog shows a 6-axis arm printing the sole directly onto a lasted shoe; prior art includes On's LightSpray (sprayed shoes). A US spray-on footwear patent describes a robot applying fabric to a printed last. | Prior art; feasibility only. [Patent 9980535](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9980535) |

**Hard problems [inference]:** nozzle and heater-block collision with the last (a shoe last is a deep convex shape with a narrow heel, so approach angles are limited), RTCP kinematics, singularities, retraction with TPU, support-free overhangs on a closed upper, and a TPU filament path that must stay short and straight (Bowden is hard). I found **no published example of a TPU shoe upper printed onto a last with a multi-axis FDM machine.** A 5-axis printer still has to print a coherent thin shell on a convex, changing-curvature form; every layer's thickness and adhesion depend on a smooth, controlled approach angle.

### 5.4 Is it worth it for uppers?
No, not in 2026 for this project. For the cost (a robot arm, or about US$1–1.7k of tilting-bed machine that cannot wrap a last) the payoff on an upper is mostly surface finish, which fabric printing does not need. The payoff is much better on **sole top surfaces, orthotic shells and midsole-to-upper interfaces**, which are large, gently curved and carry real load. For these, PancakeSlicer-type top-surface smoothing on the existing multi-material printer is nearly free.

---

## 6. Hybrid paths ranked

| # | Path | How | Realism for one skilled maker (2026) | Risks |
|---|---|---|---|---|
| A | **Knit/mesh upper + printed TPU overlays printed flat on the fabric** (toe cap, heel counter, eyestay, lattice overlays) | Tension fabric on the bed, print thin lattice/skin at 15–30 mm/s with a small nozzle gap, then last and stitch/bond | High. Cheapest and validated by peel-strength research. | Wrinkling, fabric stretch mismatch, TPU 85A flexing under foot |
| B | **Lattice TPU cage on a textile bootie** | Printed exoskeleton bonded or thermally fused onto a stretch sock | Medium-high | Edge delamination, bulk at seams |
| C | **Printed upper in flat panels, then thermoformed or sewn over a last** | Print panels flat; stitch or ultrasonic-weld; set shape with heat | Medium. TPU 85A relaxes under heat | Seam strength, creep |
| D | **Whole-shoe lattice upper in one print** (Zellerfeld/PollyFab style) | Single multi-day print, PLA supports on H2D | Medium for lifestyle wear, low for 600 km | Layer-line cracking at the toe crease, debris ingress, days per shoe |
| E | **Print on a soluble or breakaway last** | Print onto a dissolvable form | Low; no evidence found | Support interface, shape stability |
| F | **TPU overmoulding / silicone** | Mold-based | Medium, requires tooling | Out of scope for pure printing |
| G | **5/6-axis conformal printing on a last** | Robot or 5-axis | Research only | See section 5.3 |

**Comfort items to design for [inference, based on how mesh and TPU behave]:** skin contact (soften edges with a fabric lining or sock), sweat and odour (printed TPU is hydrophobic and cleans easily; a textile lining adds wicking), abrasion zones (use a harder TPU, 95A, with a woven or nonwoven backing), toe-box stiffness (a rigid toe cap shortens flex length, so protect the toe crease with a straight-sided flex zone), heel hold (a printed heel counter on knit does well).

---

## 7. Recommendation for a custom multi-material shoe maker targeting 600 km

1. **Do not make a fully printed upper the 600 km product.** No source demonstrates it. Make a **hybrid**: engineered knit or mesh upper, with printed TPU overlays and a printed heel counter, eyestay and toe cap (path A, with B as a variant).
2. **Spend printer time where loads are**: midsole zones, outsole wear patches, and the sole's top surface. This matches every major brand's actual practice (4D, Brooks, NB all print the sole).
3. **Printer hub:** a dual-nozzle or toolchanger machine with an enclosed, direct-drive TPU path and PLA/PETG supports. The Bambu H2D is documented for TPU 85A/90A plus PLA supports (right nozzle, manual loading, High-Flow Kit). That answers the multi-material question for this track. Other platforms are covered in the printer track.
4. **Skip 5-axis for now.** Revisit if Open5x-style bed rotation or a robot arm becomes available, or when a vendor demonstrates TPU on a last. Use PancakeSlicer-style non-planar top surfaces instead.
5. **Avoid:** printing at the nozzle's thermal edge to chase adhesion (PolyU's best TPU-knit result was at 260°C, above recommended), thin unprotected lattice at the toe crease, and 95A TPU for a soft upper.
6. **Evidence you must generate yourself:** a flex-cycle and abrasion test (see ladder), because there is no published 600 km data for printed uppers.

### Experiment ladder
| Step | Experiment | Pass criterion |
|---|---|---|
| 1 | Print TPU 85A and 90A lattice coupons on flat nylon/elastane knit; T-peel test dry, wet, and after 5 washes | Peel at or above about 20 N/cm (my threshold [inference]) with no wash loss |
| 2 | Flex-fatigue rig: 100k cycles at 45° over a bar for printed-only vs fabric-backed coupons | No cracks at 100k; then extend to 300–400k (a 600 km estimate) |
| 3 | Taber-style abrasion on printed skin vs knit | Printed skin wear below knit's |
| 4 | Print a heel counter + toe cap onto a knit sock; try on, 20 km walk | No hot spots, no edge peeling |
| 5 | Full hybrid shoe, 100 km walk, then 200 km, with weekly inspection | No delamination or strobel failure |
| 6 | Optional: whole-lattice TPU upper (path D) for a casual pair, to learn print time and fatigue | Track toe-crease cracks |
| 7 | Optional: non-planar top-surface pass on sole and orthotic shell | Measurable smoother surface, no added failure |

---

## Key takeaways
- Zellerfeld proves whole-shoe TPU lattice printing at retail (about US$160–250, EUR 229 for a loafer) with scan-based fit via Volumental (June 2026), but independent durability data is absent and some buyers report cracking.
- Every major brand prints midsoles, not uppers; Flyprint (2018) remained an elite one-off.
- FDM printed shoes are slow (a TPU+PLA example: about 41 h, 704 g), need 15–30 mm/s, and expose layer-line weakness at flex points.
- TPU printed on synthetic knit bonds well (about 29–32 N/cm in published tests), making printed overlays on fabric the most credible route.
- Non-planar slicing is usable for smooth top surfaces on 3-axis printers (PancakeSlicer, Nov 2026) but not for whole closed uppers.
- True 5-axis desktop machines (TOP.E R1, Unlayered3D) are tilting-bed, pre-launch or unverified, and do not wrap a shoe last.
- No published example of a conformal-printed TPU upper on a last was found.
- Best use of multi-axis effort is sole top surfaces and orthotic shells.

## Open questions
- Zellerfeld's actual printer type, nozzle size, TPU grade and the flex-cycle durability data. Zellerfeld's own pages were not fully checked.
- Real fatigue life of FDM TPU lattices at 300–400k flex cycles.
- Peel strength of TPU overlays on *wet, flexed* fabric (published tests are static).
- Whether a Bambu H2D TPU High-Flow Kit changes bonding to fabric.
- Whether any robot-based TPU upper printing on a last has been demonstrated since the sources I found.
- Status of Syntilay, Fused Footwear, Feetz, Wiivv, Holo (not found).

## Sources
- Zellerfeld TREX: https://www.zellerfeld.com/products/trex
- GreyB Zellerfeld patents: https://insights.greyb.com/zellerfeld-patents-3d-printed-footwear/
- Fabbaloo continuous infill patent (snippet): https://www.fabbaloo.com/news/zellerfeld-patent-smooths-shoe-textures-with-continuous-infill
- WearTesters: https://weartesters.com/zellerfeld-3d-printed-footwear
- 3DPI OD Easy PZ: https://3dprintingindustry.com/news/zellerfeld-and-baron-davis-launch-the-od-easy-pz-a-3d-printed-sneaker-born-from-the-culture-251800/
- 3DPI relaunch (ZellerFIT, subscription): https://3dprintingindustry.com/news/zellerfeld-relaunches-marketplace-with-live-creator-rankings-and-persistent-fit-profiles-253553/
- 3DPrint.com Zellerfeld x Volumental: https://3dprint.com/327582/zellerfeld-partners-with-volumental-to-advance-custom-fit-3d-printed-shoes/
- Volumental blog: https://volumental.com/blog/zellerfeld-volumental-partnership
- Textilwirtschaft HUGO loafer: https://www.textilwirtschaft.de/fashion-management/footwear-to-watch-hugo-laesst-mit-zellerfeld-loafer-aus-dem-3d-drucker-85486
- Trustpilot Zellerfeld: https://nz.trustpilot.com/review/zellerfeld.com?page=7
- NY Sun: https://nysun.com/article/dont-buy-zellerfeld-shoes
- FinSMEs seed round: https://finsmes.com/2023/02/zellerfeld-raises-15m-in-seed-funding.html
- Nike Flyprint: https://www.nike.com/launch/t/vaporfly-elite-flyprint-future-3d ; https://3dprint.com/210460/nike-flyprint-running-shoes/
- Highsnobiety Air Max 1000: https://www.highsnobiety.com/p/nike-air-max-1000-oat/
- Carbon 4DFWD: https://www.carbon3d.com/resources/case-study/introducing-adidas-4dfwd-the-worlds-first-3d-printed-anisotropic-lattice-midsole-designed-to-move-you-forward
- 3DPrint.com Adidas one-year: https://3dprint.com/303434/how-do-adidas-3d-printed-midsoles-hold-up-after-a-year-of-use/
- Under Armour Architech (Dezeen): https://www.dezeen.com/2016/03/19/under-armour-3d-printed-architect-trainers-design-sportswear/amp/
- New Balance (PopSci): https://www.popsci.com/new-balance-fuelcell-echo-triple-3d-printed-sneakers/
- Brooks Exhilarate-BL: https://www.digitalengineering247.com/article/running-shoe-hits-its-stride-with-3d-printing/Additive-Manufacturing
- PollyFab All3DP: https://all3dp.com/4/are-fully-3d-printed-shoes-ready-for-everyday-wear-a-hands-on-pollyfab-review/
- PollyFab Gear Diary: https://geardiary.com/2026/06/10/pollyfab-3d-printed-shoes-review/
- PollyFab 3DWithUs: https://3dwithus.com/pollyfab-3d-printed-shoes-comfort-design-and-durability-test
- Hilos: https://3dprint.com/320258/from-idea-to-footprint-hilos-and-3d-printed-shoes/
- Vivobarefoot: https://3dprinting.com/news/vivobarefoot-introduces-3d-printed-hybrid-wing-shoes
- Sculpteo TPU01: https://sculpteo.com/en/materials/jet-fusion-material/tpu01/
- HP Podomesh: https://reinvent.hp.com/us-en-3dprint-podomesh-insoles
- Snapmaker shoe guide: https://www.snapmaker.com/blog/how-to-3d-print-shoes/
- Creality TPU wiki: https://wiki.creality.com/en/k2-flagship-series/k2-plus/print-tpu-filament
- MakerWorld TPU shoes: https://makerworld.com/en/models/3029489 ; https://www.makerworld.com/en/models/2408254
- All3DP Bambu office shoes: https://all3dp.com/4/i-3d-printed-my-own-office-shoes-with-bambu-lab-heres-why-im-not-ready-to-commit/
- Bambu H2D TPU guide: https://wiki.bambulab.com/en/h2/h2d-tpu-printing-guide
- All3DP Presq shoes: https://all3dp.com/4/bambu-lab-collaborates-with-presq-to-bring-new-h2d-printable-shoes-to-makerworld/
- Frontiers auxetic TPU soles: https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2024.1412518/pdf
- Iowa State TPU on fabric: https://iastatedigitalpress.com/itaa/article/15769/galley/14544/view
- PolyU peel strength: https://research.polyu.edu.hk/en/publications/evaluation-of-the-influence-of-three-dimensional-printing-conditi/
- Han & Yun 2024: https://doi.org/10.1186/s40691-024-00405-8
- CDATP textile printing papers: https://cdatp.journals.qucosa.de/cdatp/article/download/45/35
- SenFabric preprint: https://arxiv.org/pdf/2611.29016
- Hackaday PancakeSlicer: https://hackaday.com/2026-11-15/printing-smooth-upper-surfaces-with-a-non-planar-slicer/
- Tom's Hardware PancakeSlicer: https://www.tomshardware.com/uk/3d-printing/3d-printing-developer-creates-self-hostable-non-planar-printing-slicer-pancakeslicer-makes-non-planar-3d-printing-accessible-potentially-leading-to-rapid-community-development
- CurviSlicer: https://mfx.loria.fr/software/2020/03/23/curvislicer.html
- QuickCurve: https://arxiv.org/html/2406.03966v1 ; mixed slicer: https://arxiv.org/pdf/2411.07225
- Non-planar wiki: https://github.com/3D-Printing-Discord/wiki/wiki/Non-Planar-Printing
- Bambu forum non-planar request: https://forum.bambulab.com/c/bambu-lab-software/feature-requests/100?page=8
- Open5x: https://github.com/FreddieHong19/Open5x ; https://arxiv.org/abs/2202.11426v2
- TOP.E R1: https://www.hackster.io/news/top-e-aims-to-boost-3d-print-quality-reduce-waste-with-the-five-axis-r1-fff-printer-dc88e544893f ; https://printago.io/blog/tope-r1-5-axis-printer
- Unlayered3D: https://www.fabbaloo.com/news/unlayered3d-targets-affordable-five-axis-desktop-3d-printing
- Southeastern 5-axis robotic FFF: https://www.fabbaloo.com/news/southeastern-researchers-demo-support-free-five-axis-robotic-fff
- Spray-on footwear patent: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9980535
