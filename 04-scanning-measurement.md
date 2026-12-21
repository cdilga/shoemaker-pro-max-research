# 04 — Scanning, Measurement, Gait and Plantar Pressure

**Track:** how to scan and measure feet, gait and plantar pressure, from in-store machines to DIY setups.
**Date:** 21 Dec 2026. **Status:** web-verified where a URL is cited. Vendor claims are labelled as vendor claims. Prices are in USD or EUR as listed and are often third-party or undated; confirm before buying.
**Bottom line up front:** you can build a good, repeatable foot-shape capture for under AU$1,000. Plantar pressure is the harder part. Validated in-shoe pressure hardware costs thousands, and DIY Velostat is only good for relative comparisons. Use pressure data to decide zoning and to track wear over time, not as an absolute truth.

---

## 1. What running stores actually use

### 1.1 The Athlete's Foot (Australia) is Volumental, not Aetrex
- The Athlete's Foot AU markets "MyFit 3D", described as powered by Volumental ([theathletesfoot.com.au/myfit-3D](https://www.theathletesfoot.com.au/myfit-3D)). Volumental's case study says the 3D scan sits alongside an existing video gait-analysis system, so gait comes from video, not from the scan ([Volumental case study](https://volumental.com/blog/customer-story-the-athletes-foot-leverages-fit-technology-to-increase-sales-and-nps)).
- Aetrex Albert scanners are used by other chains. Stan's Shoes and Fit2Run (US) say they use the Albert 2 Pro ([stansshoes.com](https://stansshoes.com/pages/our-digital-foot-scanner), [fit2run.com](https://www.fit2run.com/blogs/news/find-your-running-shoe-fit-an-overview-of-the-fit2run-fit-process)). I could not confirm which, if any, Australian running stores use Aetrex, so ask in-store.
- Other store systems exist (Footscan pressure plates, FitStation, iQube). I did not verify their current retail deployment in Australia.

### 1.2 Store scanner comparison

| System | What it captures | Vendor accuracy claim | Pressure or gait? | Can you get the data? |
|---|---|---|---|---|
| **Volumental** (TAF "MyFit 3D") | 3D scan of both feet in about 5 s. Outputs length (heel to longest toe), width, arch height, instep height, plus ball girth and instep girth ([Volumental](https://volumental.com/3d-foot-scanner), [for insoles](https://volumental.com/foot-scanner-for-insoles)). | Company says 9 in 10 scans are within 3.2 mm (length) and 3.5 mm (ball width) versus calipers ([blog](https://volumental.com/blog/independent-research-shows-the-volumental-3d-foot-scanner-delivers-highly-consistent-results)). A Fast Company quote says about 1 mm; the two figures conflict. | No pressure. Some stores add a plate or video. | The Volumental knowledge base documents a manual download of **left.stl / right.stl** plus a measurements spreadsheet ([knowledge.volumental.com](https://knowledge.volumental.com/how-to-download-scan-data)). That is retailer-staff access, so a customer may need to ask the store. A custom `.bmf` format is also described ([Bourke](https://paulbourke.net/dataformats/bmf_2)). |
| **Aetrex Albert 2 Pro / 3DFit** | Both feet in about 20 s. Length, width, girth, instep, arch height to 1 mm. About 16 key measurements per foot. Marketing cites over 3.5M data points ([Aetrex](https://aetrex.com/albert-foot-scanner.html)). | "Up to 1 mm" is a vendor claim. I found no independent validation. | The scanner has a pressure plate (37 cm² listed area) giving a heat map, pronation degree and arch depth. Optional dynamic gait mode gives centre-of-gravity track ([Aetrex](https://aetrex.com/technology/tech-albert-pressure-scanner.html)). | Retailer dashboard exports foot data. Raw-mesh export is **not documented** in what I found ([Aetrex control panel](https://aetrex.com/cloud-analytics.html)). |
| **Materialise Footscan** (pressure plates, iQube scanner) | Plates from 0.5 m to 2 m. Entry, Advanced, High-End and Pro levels. Pro: up to 48,384 sensors, 3×3 mm sensors, 11.1 sensors/cm², up to 500 Hz. The iQube E100 is a 3D scanner for footwear makers ([Materialise](https://www.materialise.com/en/healthcare/footscan-pro-level-pressure-plate)). | Vendor spec only. | Yes, barefoot dynamic pressure. | Software export is typical; price is quote-only. |

### 1.3 What a store visit is worth
- It gets you a free or low-cost 3D scan, and possibly an STL. Ask for the **STL files and the measurement sheet**. Volumental's retailer tools offer both, but a store may not volunteer them.
- It gives you both-feet length, width, instep and arch numbers from a standing scan. That is a useful cross-check on your own scans.
- It does **not** give you reliable gait or pressure data. Store pressure plates are static or barefoot, and TAF's gait data is video.
- Reliability is decent. A Texas A&M San Antonio study found excellent reliability (above 0.90) for repeat Volumental scans. The authors said absolute accuracy against calipers was still untested ([poster](https://volumental.com/hubfs/TamayoCarlosPoster.pdf)). Treat store numbers as repeatable, not guaranteed accurate to 1 mm.

---

## 2. Commercial and DIY 3D foot scanning

### 2.1 Equipment options

| Option | Price (as found) | Strengths | Weaknesses for feet |
|---|---|---|---|
| **iPhone LiDAR / TrueDepth + apps** (Polycam, Scandy, Heges, KIRI, Qlone, Trnio) | App subscription; hardware you may already own | Zero capex, fast | LiDAR small-object accuracy is about ±1 cm in one study ([ISPRS](https://isprs-archives.copernicus.org/articles/XLIX-M-1-2026/1/2026/)). An iPhone 15 Pro lower-limb study found LiDAR accurate for leg circumference but weaker for the foot ([PMC12190992](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12190992/)). Polycam says Object mode (photogrammetry) gives better mesh quality than LiDAR ([Polycam](https://poly.cam/blog/lidar-vs-photogrammetry-which-3d-scanning-method-is-right-for-you)). I found no foot-specific mm validation of Polycam or Heges. |
| **Smartphone photogrammetry** | Free to about US$20/month | Polycam and Luma were adequate for residual-limb volume against an Artec Eva ([PLoS ONE 2024](https://doaj.org/article/2a19980e0bed4b19b75c8e4a0090649a)). Cast models scanned with smartphone photogrammetry showed about 0.89 mm error (2026 paper, via search summary). | Cast models are rigid; a live foot moves. A 2026 study found phone photos only suitable as a flat-foot screening aid ([PMC12840131](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12840131/)). |
| **Revopoint POP 3 / POP 3 Plus** | About US$619 for POP 3 Plus (2026 guides; [All3DP](https://all3dp.com/1/best-3d-scanner-diy-handheld-app-software/)) | Handheld structured light, 0.05 to 0.08 mm claimed precision, 150 to 400 mm working range | Capture takes tens of seconds, so a living foot drifts. Needs lots of reflective-target or feature help on a blank sole. |
| **Creality CR-Scan Ferret / Ferret Pro** | About US$329 / US$359 (third-party listings) | Cheap, colour capture | Reviewers rank it below the POP 3 for quality. |
| **Shining3D EinScan SE V2 / SP V2** | About US$1,199 / US$2,399 (third-party) | Turntable systems, good for casts or lasts | Not meant for a standing foot; use for scanning foam casts or finished lasts. |
| **Shining3D EinScan Pro HD** | About US$6,000 to US$8,000 (sources conflict) | Professional handheld | Overkill for one maker. |
| **Artec Eva** | About US$9,900 to US$19,800 (sources conflict); Artec ran a legacy trade-in in mid-2026 ([Artec](https://www.artec3d.com/eva-trade-in)) | Fast (frame-rate scanning), medical-grade, used in orthotic labs | Expensive. Don't buy new. |
| **OpenScan Mini + software** | About €203 to €232 ([openscan.eu](https://openscan.eu/collections/all)) | Open source, photogrammetry turntable | Capture volume is about 9 cm cube, so use it for **casts and small parts only**, not feet. |
| **Photogrammetry software** | RealityScan (ex-RealityCapture) is free below US$1M gross revenue ([Epic/RealityScan](https://www.realityscan.com/news/the-realitycapture-legacy-licensing-server-will-close-down-on-august-3), [Epic blog](https://www.unrealengine.com/en-US/blog/we-are-updating-unreal-engine-twinmotion-and-realitycapture-pricing-in-late-april)). Meshroom is free, MPL-2.0 (secondary source). Metashape: price not verified. | Free tier is enough for a one-person project | Needs a multi-camera rig or very careful capture for a living foot. |
| **Structure Sensor, Peel 3D** | Not verified | | I could not confirm current availability; do not plan around them. |

### 2.2 What actually works on feet
- **Problem 1: movement.** Anything that takes more than about 5 seconds blurs. Store machines scan in 5 to 20 seconds with fixed multi-camera or fixed-sensor rigs. A handheld scanner means someone is walking round a foot for 30+ seconds. A rigid foot rest (the transparent platform approach in the literature) helps.
- **Problem 2: the sole.** The underside is the most important surface for a sole design, and you can't scan through a floor. Store scanners use a glass platform. For DIY, either stand on a clear acrylic sheet and scan from below, or use a foam crush box (see §3).
- **Problem 3: skin and hair.** Dark or shiny skin and hair degrade structured-light and LiDAR scans. Matte talc or a thin sock pattern helps. This is general scanning knowledge; I found no foot-specific study, so test it.
- **Problem 4: no standard.** A 2023 scoping review of 78 foot-scan studies found large variation in scanners, standing conditions, number of scans and measurement definitions, and proposed a 16-item reporting checklist ([Allan et al., J Foot Ankle Res](https://link.springer.com/10.1186/s13047-023-00617-z)). So any comparison between your scan and someone else's needs the same protocol.
- **Weight-bearing matters.** An impression-casting study found full weight bearing, relative to non-weight-bearing, increased foot length about 3.4%, width about 6.0%, rear-foot width about 8.7% and reduced arch height about 20% ([PMC8942268](https://pmc.ncbi.nlm.nih.gov/articles/PMC8942268)). A different dataset of 347 feet found only about 1 mm width change from 50% to 100% load ([Karger](https://karger.com/view-large/15996737)). Together: capture **both**, with the loaded standing scan used for last width and arch height.

### 2.3 Foot scanning protocol (recommended)
1. Scan both feet, **standing relaxed, weight evenly on both feet, even weight bearing on a clear platform**, plus a **seated, non-loaded** scan. Repeat each three times and keep the median.
2. Use the same time of day, ideally late afternoon when feet are slightly swollen. Note the sock or bare-foot condition.
3. Place landmark stickers at the first and fifth metatarsal heads, navicular, heel centre and the longest toe. Also note the malleoli.
4. Fix the foot position: heel against a stop, second ray aligned with the platform axis, ankle at about 90 degrees.
5. Record scanner, settings, and the date so repeat measurements are comparable.
6. Always include a **calibration object** of known size (a 100 mm cube or a gauge block) in the scene.

---

## 3. Anthropometric measurements and DIY methods

### 3.1 What to measure

| Measurement | Why it matters for the shoe | Simple method |
|---|---|---|
| Foot length (heel to longest toe), both feet | Last length and toe allowance | Paper trace against a wall, or callipers |
| Ball width (1st to 5th metatarsal head) | Forefoot last width | Callipers or trace |
| Ball girth | Last forefoot circumference | Tape measure |
| Instep girth | Lacing/upper volume | Tape measure over the navicular |
| Heel width | Heel counter | Callipers |
| Arch height (navicular height) and arch index | Sole zoning, midfoot support | Navicular drop, or footprint arch index |
| Toe box shape and hallux angle | Toe-box width and shape | Trace, photo from above |
| Left/right asymmetry | Often 1 shoe size or more | Do **both** feet every time |
| Foot volume | Upper volume | Scan or water displacement |

### 3.2 Standards and sizing
- **Mondopoint (ISO 9407:2019)** describes size by foot length and width in millimetres, with length steps typically 5 mm. ISO confirmed it again in 2026 ([ISO 9407](https://www.iso.org/standard/71594.html)). Use millimetres throughout your own workflow.
- **Brannock device:** cheap and standard in shoe stores, but I found no published test-retest reliability for it. Studies use it as a sizing aid, and it was reasonably matched to scanned last dimensions in older adults ([PMC3903039](https://pmc.ncbi.nlm.nih.gov/articles/PMC3903039)). A patent describes its width measurement as weak, which is not empirical evidence. Use it as a sanity check only.
- **Arch index (AI):** area of the middle third of the footprint divided by the total footprint area. Published cut-offs differ: Cavanagh and Rodgers use 0.21 and 0.26, and Menz et al. 2012 use 0.21 and 0.28 ([PMC3388464](https://pmc.ncbi.nlm.nih.gov/articles/PMC3388464)). State which one you use. Reliability from photo-box images was good (ICC 0.90).

### 3.3 Cheap DIY ways to get repeatable numbers
- **Paper trace plus callipers.** Standing trace with a vertical pen. Repeatable to about 1 to 2 mm with practice (my estimate, not a cited figure).
- **Ink or paint footprint on paper**, giving contact area and arch index. Scan it flat and process with OpenCV.
- **Foam crush box** (the same method used clinically). A 3D scan of the foam impression was used to generate a printable insole in one study ([PMC9210925](https://pmc.ncbi.nlm.nih.gov/articles/PMC9210925)). It captures the sole shape under load and is easy to scan on a turntable.
- **Callipers** (digital, about AU$30 to AU$60) for length, width, heel width and navicular height.

### 3.4 From scan to last
- Three standard routes: pick the nearest from a library, design a last from scratch, or **deform a base last** to the foot and style ([Modena paper](https://iris.unimore.it/retrieve/e31e124d-c38f-987f-e053-3705fe0a095a/A10-CAD%26amp%3bA2011.pdf)). Deforming a base last is the practical approach for a maker.
- The back (waist and heel) governs fit and the toe region governs style ([SciTePress 2019](https://www.scitepress.org/Papers/2019/79493/79493.pdf)). Keep the heel and waist faithful to the scan, and design the toe separately.
- Match the foot's heel height to the last's before comparing.
- I did **not** find published numeric allowances (toe spring, heel pitch, girth ease). These are standard footwear-last know-how; get them from a last-making text or an experienced last maker. Treat them as open questions (§9).

---

## 4. Plantar pressure and force measurement

### 4.1 Commercial systems

| System | Type | Key specs | Price |
|---|---|---|---|
| **Novel Pedar** | In-shoe insole | 99 or 175 sensors per insole, up to 400 Hz, 32 GB storage ([Novel sheet](https://www.ot-world.com/files/otworld/products/3f595e67-2c0a-4392-8448-018521a95e23.pdf)) | Quote-only. One used listing: originally $27k, asking $10k, undated ([BIOMCH-L](https://biomch-l.isbweb.org/forum/biomch-l-forums/products-and-services/29454-novel-electronics-pedar-system-for-sale)). |
| **Novel loadsol** | Insole, capacitive | Single sensor covering the whole foot (loadsol pro has three), **vertical force only**, 100 or 200 Hz. Peak force ICC 0.78 to 0.97 at 100 Hz, 0.84 to 0.99 at 200 Hz in walking and running ([PMC6359506](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6359506/)). | Price not found. |
| **Moticon OpenGo** | Insole | 16 pressure sensors, 100 Hz max ([Moticon](https://www.moticon.de/insole3-specs/)) | €1,495 per pair plus licences, from a launch announcement of unknown date ([Moticon](https://www.moticon.de/moticon-launches-next-generation-opengo-sensor-insole)). |
| **Tekscan F-Scan / MatScan / MobileMat** | In-shoe film or pressure mat | Thin-film sensors; MobileMat HR is a high-resolution mat | Quote-only ([Tekscan](https://tekscan.com/products-solutions/systems)). |
| **Materialise Footscan** | Pressure plates | See §1.2 | Quote-only. |
| **Bertec, AMTI, Kistler** | Force plates (3D force and moment) | Research-grade | Quote-only. A competitor's guide says about US$10k to US$25k+ per plate (secondhand claim; [OVR](https://ovrperformance.com/blogs/news/force-plate-buyers-guide)). |
| **Stryd / Garmin Running Dynamics** | Wearable pod or watch | Cadence, ground contact time, vertical oscillation | Stryd about US$100 to US$200 range historically; current price not verified. |

**Rental and service:** I did not find published rental pricing. Practical routes are a university biomechanics lab, a podiatry or sports-science clinic with a pressure plate, or a running-shoe lab. Ask for raw export (CSV), not just PDF reports.

### 4.2 DIY and low-cost approaches

| Approach | Evidence | Verdict |
|---|---|---|
| **Velostat or FSR insole with Arduino/ESP32** | A Velostat insole with 8 FSRs of 3×1 cm over BLE was built and characterised ([PMC8272025](https://pmc.ncbi.nlm.nih.gov/articles/PMC8272025/)). A diabetic-care Velostat design was validated against Pedar and reported hysteresis of 25.8% and 6% drift in 5 minutes (2026; found through search summary, not checked against the paper). | Good for relative zone comparisons and timing. **Not** for absolute kPa. Calibrate against a known load before and after every session. |
| **Capacitive 3D-printed insole** | A 16-sensor prototype separated gait phases ([PubMed 36560095](https://pubmed.ncbi.nlm.nih.gov/36560095/)) | Research-grade project, not a quick build. |
| **Wii Balance Board as a force plate** | Fine for low-resolution COP work, but should not replace laboratory plates ([Bartlett 2014](https://scholarblogs.emory.edu/neuromechanicslab/files/2024/06/Bartlett-et-al-2014.pdf)). Concurrent validity against a lab plate was excellent in a 2024 balance study, but test-retest reliability was poor to moderate ([PeerJ](https://peerj.com/articles/18299)). Vertical force only. | Useful for static weight distribution between feet. Too slow and too coarse for running impact. |
| **Load-cell plate + HX711 + Arduino/Raspberry Pi** | General practice; I found no validation study in this search | Total force and COP, if you use four cells and a rigid top. Check sampling rate (HX711 is typically 10 or 80 Hz, my knowledge, not sourced). Too slow for running. |
| **Ink or paint footprint, pressure mat** | See §3 | Contact area and arch index only. |

### 4.3 Reliability and validity caveats
- **Platforms and in-shoe systems are not interchangeable.** A 2025 study of three platform and two in-shoe systems in walking found they differed on contact area, force, peak pressure and contact time ([Ulster 2025](https://pure.ulster.ac.uk/ws/files/224216816/1-s2.0-S0958259225000355-main.pdf)).
- Rigid platforms are the reference for barefoot work. Running needs in-shoe systems, which typically have lower sampling rate and spatial resolution ([review](https://pubmed.ncbi.nlm.nih.gov/40743570/)).
- **Sampling rate matters:** the loadsol study found loading rate and impulse in running may need 200 Hz ([PMC6359506](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6359506/)).
- **Barefoot pressure is not in-shoe pressure.** The sole, foam and upper redistribute load. Don't zone a shoe from barefoot data alone.

---

## 5. Gait: video, wearables and apps

- **Video (smartphone slow motion):** lateral-view 2D video was validated against 240 Hz motion capture for foot-strike pattern in 20 runners and 4,800 footfalls ([Mo et al. 2025](https://researchcommons.waikato.ac.nz/items/0e18df8c-b9fe-4b6c-8e44-896aab2fa187)). Visual assessment of foot strike is accurate; visual assessment of pronation between assessors is **not** reliable ([PMC9485551](https://pmc.ncbi.nlm.nih.gov/articles/PMC9485551)). I did not find validation specific to OnForm, Coach's Eye with 240 fps, or Kinovea. Kinovea (free) is a sensible tool for angles and frame-counting.
- **Garmin Running Dynamics and Stryd:** ground contact time is not well validated in absolute terms. A running-in-place test with the Garmin pod found significant differences from the force plate ([Drobnič 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10459607/)). A 2025 HRM-Pro study agreed with optical and video systems ([PMC12431186](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12431186/)), but did not use a force plate. A third-party guide says no wrist-versus-force-plate validation existed as of early 2026 (unverified). **Use these for trends** (cadence, GCT balance, shoe A versus shoe B), not absolute numbers.
- **Cadence, stride and contact time:** a treadmill and a phone at 240 fps will give you cadence and strike pattern for free.

---

## 6. Turning measurements into shoe design

### 6.1 What each measurement drives

| Measurement | Design decision |
|---|---|
| Foot length, ball width, girths, heel width | Last dimensions, upper volume, sizing |
| Standing 3D scan (sole surface) | Contoured footbed, arch support geometry |
| Arch index / arch height | Midfoot support stiffness and height |
| Peak-pressure regions (heel, 1st to 5th metatarsal heads, hallux) | Softer, thicker TPU or foamed zones under those regions |
| Centre-of-pressure (COP) path | Where stiffness transitions go: lateral heel strike to medial forefoot push-off |
| Foot-strike pattern | Heel vs forefoot cushion thickness, rocker and toe-spring |
| Left/right asymmetry | Two different lasts and soles. Don't mirror one foot |
| Cadence and contact time | Foam response, midsole mass |

### 6.2 Pressure-informed design evidence
- Combining shape with pressure data in custom insole design reduced peak pressure by about 30% and reduced ulcer recurrence versus shape-only insoles (patent and CAD/CAM literature through search summary; see [Justia patent](https://patents.justia.com/patent/20230281346) and [PMC6528551](https://pmc.ncbi.nlm.nih.gov/articles/PMC6528551)). Sample sizes are small.
- A flatfoot study found custom 3D-printed insoles lowered metatarsal pressure but raised midfoot pressure, i.e. load moved rather than disappeared ([PMC9210925](https://pmc.ncbi.nlm.nih.gov/articles/PMC9210925)). Check for load displacement when you design a correction.

### 6.3 Reference numbers (running, in-shoe)
- Forefoot peak pressure in recreational runners at 2.78 m/s was about 313 ± 69 kPa in a neutral orthosis and about 281 ± 80 kPa with forefoot cushioning (Pedar-x; [PMC5112690](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5112690/)).
- Foot-strike pattern influenced more plantar-pressure variables than shoe condition (15 of 18 variables versus 7 of 18) in 12 male runners ([JSSM](https://www.jssm.org/jssm-15-254.xml-abst)).

### 6.4 Using pressure to test the 600 km target
- A longitudinal study of 33 recreational runners measured plantar pressure at the start, 350 km and 700 km. Midfoot mean peak pressure rose significantly (387, 450 and 590 kPa; [PMC7084282](https://pmc.ncbi.nlm.nih.gov/articles/PMC7084282)). A secondary source cites a 100% rise in peak pressure after 500 km. **That is a ready-made wear-test protocol:** record in-shoe pressure at 0, 300 and 600 km and compare zone by zone.

### 6.5 Data processing tools
- **Python:** NumPy, SciPy, OpenCV (footprints), matplotlib, pandas, trimesh, Open3D.
- **Mesh tools:** CloudCompare (mesh-to-mesh distance, registration), MeshLab (cleaning, alignment, hole filling), Blender (last deformation, sculpting, boolean).
- **Typical formats:** STL or OBJ for meshes; CSV for pressure frames; `.bmf` for Volumental/FleetFeet ([Bourke](https://paulbourke.net/dataformats/bmf_2)).

---

## 7. Failure modes (summary)
1. Scanning a moving foot with a slow handheld scanner gives distorted width and a soft arch.
2. Non-weight-bearing scans understate width and overstate arch height; confirm with a standing scan.
3. LiDAR phone scans can be off by about 1 cm on small objects, which is more than a shoe-size step (5 mm).
4. Barefoot plate data transferred to a shod running design.
5. Treating Velostat output as absolute pressure (hysteresis and drift).
6. Comparing different pressure systems with each other.
7. Using wearable GCT as absolute truth.
8. Mirroring a left foot to make the right.

---

## 8. Recommendation for a custom multi-material shoe maker targeting 600 km life

### 8.1 Minimum viable stack by budget

| Budget (approx.) | Stack | What you get |
|---|---|---|
| **A$0 to 150** | Paper trace, ink footprint, digital callipers, tape, phone 240 fps video, Kinovea, free store scan (ask for STL) | Length, width, girths, arch index, strike pattern, a second-opinion scan |
| **A$500 to 1,500** | Above plus a foam crush box, a rigid clear platform, a phone photogrammetry workflow (RealityScan free tier), a Revopoint POP 3 Plus or similar for casts, a Wii Balance Board or four-cell load plate, a Velostat insole as a relative pressure tool | Repeatable standing scan and cast scan, weight distribution, relative pressure zones |
| **A$3,000 to 8,000** | Moticon OpenGo (about €1,495 plus licences, check current) or loadsol, a handheld scanner, Stryd or Garmin pod | Validated in-shoe force over the 0 / 300 / 600 km wear test |
| **A$10,000+ or rented time** | Pedar, Tekscan or Footscan session at a lab or clinic, a force plate | Reference-grade data to calibrate your cheap tools |

### 8.2 What I'd do
1. **Scan:** use a standing scan on a clear platform as the primary scan (phone photogrammetry with a rigid foot position, or a hired or borrowed handheld scanner), plus a foam crush box scanned on a turntable. Cross-check length and width against callipers and a store Volumental scan. Aim for under ±2 mm on length and width; if you can't reach that, do not cut a last from it.
2. **Capture both feet separately.** Design left and right independently.
3. **Pressure, in two stages:** a barefoot plate session at a clinic to find peak regions and COP path, then in-shoe pressure on a prototype to confirm. Don't design a running sole from barefoot data alone.
4. **Gait:** 240 fps lateral video for strike pattern, a wearable for cadence and GCT trends only.
5. **Last:** deform a base last to the scanned foot. Keep heel and waist true to the scan. Get toe spring and allowance values from an experienced last maker.
6. **Validate:** repeat in-shoe pressure at 0, 300 and 600 km and track zone-by-zone peak pressure and midsole hardness, with a Shore A hardness check on a sacrificial sample. Combine with FEA (covered in other tracks).
7. **Avoid:** buying an Artec-class scanner, relying on iPhone LiDAR for last dimensions, treating Velostat output as absolute kPa, and trusting vendor "1 mm" claims without a calliper check.

---

## 9. Key takeaways
1. **The Athlete's Foot Australia uses Volumental (MyFit 3D)**, not Aetrex. The scan has no pressure data. Gait there is video-based.
2. **Ask the store for the STL files.** Volumental documents left/right STL download plus a measurements sheet, but it is staff-side. Aetrex raw-mesh export is undocumented.
3. **Vendor accuracy claims conflict** (1 mm versus 3.2 to 3.5 mm for Volumental) and none was independently validated against callipers. Verify with callipers.
4. **Standing and seated feet differ** (width up about 1 to 6%, arch down about 15 to 20% in one casting study), so capture both.
5. **iPhone LiDAR is not good enough** for last dimensions (about ±1 cm for small objects). Photogrammetry or a structured-light scanner is better, and the foot must be held still.
6. **Wii Board and load-cell plates** are fine for weight distribution, not for running impact.
7. **Velostat insoles** are relative-only (25.8% hysteresis, 6% drift reported in one design). Calibrate each session.
8. **Barefoot plate data and in-shoe data are not interchangeable.** Use in-shoe data for running design.
9. **Strike pattern changes pressure more than shoe choice**, so record it before zoning a sole.
10. **Plantar pressure rises with shoe wear** (midfoot 387 to 590 kPa between start and 700 km in one study). That gives you a built-in 600 km test protocol.

## 10. Open questions
- Does any Australian running store let you take home the raw mesh (STL) from Volumental or Aetrex? Test with your local TAF.
- What are the **current prices** for Pedar, loadsol, Tekscan, Footscan and Stryd in AUD? All quote-only or undated here.
- What is the real **repeatability (in mm)** of a DIY phone-photogrammetry or POP 3 foot scan against callipers and a store scan? Run your own study with 3 repeats.
- What toe spring, heel pitch and girth allowances should the last use for a multi-material sole with a 600 km life? Not found in sources; ask a last maker.
- Is a **rental or service option** available locally (university biomechanics lab, podiatrist)? Not researched.
- Can a calibrated Velostat insole be validated against a loadsol on a shared walking trial to make it good enough for zone-ranking?
- Metashape current price, Structure Sensor and Peel 3D availability were not verified.

---

## 11. Sources
**Store and commercial scanners**
- The Athlete's Foot AU MyFit 3D: https://www.theathletesfoot.com.au/myfit-3D
- Volumental case study (TAF): https://volumental.com/blog/customer-story-the-athletes-foot-leverages-fit-technology-to-increase-sales-and-nps
- Volumental 3D foot scanner: https://volumental.com/3d-foot-scanner
- Volumental for insoles: https://volumental.com/foot-scanner-for-insoles
- Volumental reliability blog: https://volumental.com/blog/independent-research-shows-the-volumental-3d-foot-scanner-delivers-highly-consistent-results
- Volumental poster (Texas A&M SA): https://volumental.com/hubfs/TamayoCarlosPoster.pdf
- Volumental scan download: https://knowledge.volumental.com/how-to-download-scan-data
- BMF format: https://paulbourke.net/dataformats/bmf_2
- Aetrex Albert 2 Pro: https://aetrex.com/albert-foot-scanner.html
- Aetrex pressure scanner: https://aetrex.com/technology/tech-albert-pressure-scanner.html
- Aetrex control panel and data: https://aetrex.com/cloud-analytics.html
- Stan's Shoes: https://stansshoes.com/pages/our-digital-foot-scanner
- Fit2Run: https://www.fit2run.com/blogs/news/find-your-running-shoe-fit-an-overview-of-the-fit2run-fit-process
- Materialise Footscan Pro: https://www.materialise.com/en/healthcare/footscan-pro-level-pressure-plate

**Scanning methods and software**
- Scoping review of 3D foot scanning (Allan 2023): https://link.springer.com/10.1186/s13047-023-00617-z
- Smartphone residual limb study (PLoS ONE 2024): https://doaj.org/article/2a19980e0bed4b19b75c8e4a0090649a
- iPhone LiDAR lower limb: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12190992/
- Smartphone photogrammetry pes planus: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12840131/
- ISPRS 2026 phone-scan apps: https://isprs-archives.copernicus.org/articles/XLIX-M-1-2026/1/2026/
- Polycam LiDAR vs photogrammetry: https://poly.cam/blog/lidar-vs-photogrammetry-which-3d-scanning-method-is-right-for-you
- All3DP best 3D scanners 2026: https://all3dp.com/1/best-3d-scanner-diy-handheld-app-software/
- OpenScan: https://openscan.eu/collections/all
- Artec Eva trade-in: https://www.artec3d.com/eva-trade-in
- RealityScan: https://www.realityscan.com/news/the-realitycapture-legacy-licensing-server-will-close-down-on-august-3
- Epic pricing update: https://www.unrealengine.com/en-US/blog/we-are-updating-unreal-engine-twinmotion-and-realitycapture-pricing-in-late-april
- Weight-bearing casting study: https://pmc.ncbi.nlm.nih.gov/articles/PMC8942268
- Weight-bearing dataset (Karger): https://karger.com/view-large/15996737

**Measurement and sizing**
- ISO 9407:2019: https://www.iso.org/standard/71594.html
- Brannock study: https://pmc.ncbi.nlm.nih.gov/articles/PMC3903039
- Arch index cut-offs: https://pmc.ncbi.nlm.nih.gov/articles/PMC3388464
- Foam crush-box insole workflow: https://pmc.ncbi.nlm.nih.gov/articles/PMC9210925
- Last from scan (Modena): https://iris.unimore.it/retrieve/e31e124d-c38f-987f-e053-3705fe0a095a/A10-CAD%26amp%3bA2011.pdf
- Last from scan (SciTePress): https://www.scitepress.org/Papers/2019/79493/79493.pdf

**Pressure and force**
- Novel Pedar sheet: https://www.ot-world.com/files/otworld/products/3f595e67-2c0a-4392-8448-018521a95e23.pdf
- Pedar used listing: https://biomch-l.isbweb.org/forum/biomch-l-forums/products-and-services/29454-novel-electronics-pedar-system-for-sale
- loadsol validity: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6359506/
- Moticon Insole3 specs: https://www.moticon.de/insole3-specs/
- Moticon launch / price: https://www.moticon.de/moticon-launches-next-generation-opengo-sensor-insole
- Tekscan systems: https://tekscan.com/products-solutions/systems
- Force plate buyer's guide (OVR): https://ovrperformance.com/blogs/news/force-plate-buyers-guide
- Velostat insole (Sensors 2021): https://pmc.ncbi.nlm.nih.gov/articles/PMC8272025/
- Capacitive 3D-printed insole: https://pubmed.ncbi.nlm.nih.gov/36560095/
- Wii Balance Board (Bartlett 2014): https://scholarblogs.emory.edu/neuromechanicslab/files/2024/06/Bartlett-et-al-2014.pdf
- Wii Balance Board (PeerJ 2024): https://peerj.com/articles/18299
- Platform vs in-shoe comparison: https://pure.ulster.ac.uk/ws/files/224216816/1-s2.0-S0958259225000355-main.pdf
- Plantar pressure review: https://pubmed.ncbi.nlm.nih.gov/40743570/

**Gait and design evidence**
- Foot-strike video (Mo 2025): https://researchcommons.waikato.ac.nz/items/0e18df8c-b9fe-4b6c-8e44-896aab2fa187
- Visual assessment of foot strike: https://pmc.ncbi.nlm.nih.gov/articles/PMC9485551
- Garmin pod GCT validity: https://pmc.ncbi.nlm.nih.gov/articles/PMC10459607/
- Garmin HRM-Pro validity: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12431186/
- Forefoot cushioning in running: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5112690/
- Strike pattern vs shoe pressure: https://www.jssm.org/jssm-15-254.xml-abst
- Plantar pressure and shoe wear: https://pmc.ncbi.nlm.nih.gov/articles/PMC7084282
- Pressure-informed insole design (patent): https://patents.justia.com/patent/20230281346
- 3D-printed insole study: https://pmc.ncbi.nlm.nih.gov/articles/PMC6528551

**Caveat on sources:** I ran standard web searches and read result summaries, not the full text of most papers. Where a figure comes from a search summary and not a page I opened, treat it as a lead to verify. Prices marked "third-party" or "undated" may be stale.
