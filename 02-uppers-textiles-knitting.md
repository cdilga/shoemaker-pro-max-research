# Track 02 — Shoe uppers: materials, fabrics, knitting machines, construction

**Prepared:** 21 Dec 2026 · **Scope:** non-printed (or hybrid) uppers for a custom, multi-material 3D-printed-sole shoe targeting ~600 km life.
**Evidence key:** **[S]** = read/seen in a cited source this session; **[S-vendor]** = vendor/marketplace claim, unverified; **[K]** = my general industry knowledge, *not* verified by search today — treat as a hypothesis to confirm. Prices are as listed, in the currency stated; many marketplace prices are unverified asking prices.

---

## 1. Bottom line (read this first)

1. **A flat-bed or whole-garment knit upper is not a sensible first path.** Real shoe-upper knitters (Shima Seiki WHOLEGARMENT, Stoll ADF) are industrial, quote-only machines (a used 2017 Shima Seiki SWG041n2 was listed at **€35,500** [S] on Exapro). The only new "desktop" machine, the **Kniterate, is now listed at "$25,999"** (currency not stated; shipping/duty extra) [S], versus a **US$7,499** retail price quoted in the Kickstarter era [S]. It is coarse (7 gauge, 3.63 mm needle pitch), has 6 yarn carriers, no sinkers, and limited tubular shaping [S] — poor for a shaped, supportive running upper.
2. **Recommended primary route: cut-and-bond/sew hybrid upper.** Engineered or warp-knit spacer mesh body + TPU hot-melt-film/welded overlays in high-wear zones + a separate stretch/bootie lining, lasted onto a **printed TPU sole that has stitch/lace holes or a stitched-in "strobel" board**. Everything is sourceable in small quantities, patternable from a 3D-scanned last, and repairable.
3. **Cheap knitting experiment track:** a second-hand Brother KH-940/930 + AYAB (~US$1,000–1,900 asking for machines on eBay [S], interface from third parties) lets you prototype knitted *panels* (tongue, collar, sock liner, stretch gussets) but not a one-piece upper.
4. **Durability benchmark:** Brooks says its fabrics are designed for **300–500 miles (~480–800 km)** and treats holes at that point as normal wear [S]. So 600 km is *at the median life of a commercial upper*; the toe-box crease/big-toe zone is the first failure site. Design the toe box, medial forefoot and heel collar for wear first, not the rest.
5. **Biggest hidden problem is the sole↔upper joint**, not the fabric. Printed TPU soles + textile uppers fail at the glue line or at lasting-allowance edges; plan mechanical retention (holes/posts + stitching) plus adhesive.

---

## 2. Upper anatomy and what each zone must do (600 km lens)

| Zone | Job | Typical failure at ~600 km | Material direction |
|---|---|---|---|
| Toe box / toe bumper | Volume, toenail clearance, abrasion, toe-off crease | Hole where big toe lifts/creases; Brooks cites toe lift as a cause [S]; mesh at toe box wears out before outsole/midsole [S] | Reinforced mesh, TPU overlay or film-bonded layer, thicker lining; size volume generously (retailers advise ½–1 size up/thumb-width past toe [S]) |
| Forefoot flex zone | Flex 600 km × ~1,200 strides/km ≈ 700k+ cycles [K, arithmetic] | Mesh yarn fatigue, bonded-film delamination | Elastic mesh with film bonded only where it doesn't cross the flex line, or a gap in the overlay |
| Vamp / medial & lateral | Containment, breathability, lacing load transfer | Mesh stretch-out, loose fit | Warp-knit/engineered mesh, low-stretch bonded overlays or cage |
| Eyestay / lacing | Take lace tension (hundreds of N) | Eyelet tear-out, stitch pull-through | Webbing/TPU/woven nylon reinforcement, bar-tacked or welded loops; avoid lacing straight through soft mesh |
| Heel counter / collar | Heel lock, rear-foot stability | Collapse, rubbing, lining wear-through | Thermoformed/printed TPU or EVA counter, cushion collar foam + abrasion-resistant lining (this is also where Hackaday's DIY shoe failed: no stable heel counter → loose foot [S]) |
| Tongue | Pressure relief, gusseting | Slip, bunching | Spacer mesh + foam, gusseted/attached to vamp |
| Lining / sock liner | Moisture, friction, blister control | Lining hole through at heel, forefoot | Knit or spacer lining; seamless where possible |
| Lasting allowance / strobel | Join to sole | Debond, hand-feel ridge | Strobel board or direct-stitched bag (see §6) |

Requirements to specify (numbers are targets for you to confirm in test, **not** industry-quoted values): ISO 12947-2 Martindale abrasion — Intertek's footwear mark uses a **3,000-cycle** pass for fabric with unabraded coating [S]; tear/seam strength and flex cycles should be tested at the sample level. Martindale is a fabric test only; it doesn't capture toe-crease, seam or bond failure [S]. Treat the "50,000–80,000 rubs for 160D Cordura" figure from a fabric-supplier blog as unreliable [S-vendor].

---

## 3. Materials

### 3.1 Textile families

| Material | Pros | Cons / failure modes | Sourcing & indicative price |
|---|---|---|---|
| **Warp-knit spacer / 3D air mesh** (poly) | Breathable, cushioned, cuts cleanly, tolerates bonding; widely used in shoes | Cheap grades abrade/pill, thick versions are hot and bulky, bond-film can clog pores | Alibaba-style bulk: ~**US$1–3/m** (230 gsm, 58–60", MOQ 500 m), **US$1.2–2/m** (300 gsm, 3 mm, MOQ 500 m), ~US$2–2.8/kg [S-vendor]; small retail: **£9.99/m ex VAT** (UK), **~US$24–25/m** on eBay [S] |
| **Engineered mesh / mono-mesh (warp-knit)** | Zoned openings, light, ubiquitous in running shoes | Needs film/overlay protection at toe & lace zones | Trade rolls mostly via Chinese mills; small buys via eBay/AliExpress; ask suppliers for ISO 12947-2 reports |
| **Flat-knit (Flyknit/Primeknit-style)** | Zoned stretch/support, one-piece, low waste; Nike's Flyknit uses lightweight polyester yarn, mixed elasticity/strength per zone, then thermoformed [S] | Stretches over time, poor heel fit without structure [S patents], reinforcement yarns compete for limited yarn feeders [S patents] | Industrial machines only (§4) |
| **Circular-knit sock/tubular** (Santoni/Lonati) | Fast: Santoni–Lonati "X Machine" claims **5–7 min/upper**, 4 feeds, eyelets + 3D zones [S, vendor, 2018] | Needs six-figure industrial hardware (price not found) | Not accessible |
| **Woven ripstop / Cordura nylon** | Excellent abrasion/tear; Cordura AFT is a nylon 6,6 mesh incl. 3D spacer options aimed at footwear [S, vendor] | Stiff, hot, no stretch; needs darts/seams for 3D shape | AU: Spotlight sells 148–160 cm nylon ripstop/outdoor canvas [S]; eBay AU lists Cordura 1000D waterproof at **AU$22.50** and PU/PVC 420D at **AU$12.20** [S-vendor] |
| **Dyneema/UHMWPE** | Very high strength-to-weight, near-zero stretch | DCF is a laminate (not woven); **~US$21–28 per half-yard** [S]; hard to bond, cold-creeps, expensive; hybrid DCF with woven polyester face is more shoe-like | ripstopbytheroll / reach.dog [S]. Use only as a lace-load cage or reinforcement strip, not whole upper |
| **TPU-coated fabrics / TPU film** | Welds/bonds without sewing; abrasion shield | Reduces breathability, cracks if too stiff/cold | Chinese TPU hot-melt film: 0.1 mm rolls ~**US$1.00–3.80/yard** (100-yd roll MOQ) and ~**CN¥11–15/m²** at 0.05–0.15 mm [S-vendor]; activation ~77–116 °C [S-vendor] |
| **Leather / synthetic** | Durable, formable | Heavy, wet-weather problems, needs skiving | Leffler (AU), local tanneries |
| **Waterproof membranes (Gore-Tex Surround/footwear bootie, eVent)** | Real waterproofing | Gore sells through brand partners; no small-quantity pricing found [S]. Bootie construction adds a lining step and heat/moisture issues | Probably impractical; use PU-coated or TPU-film "bootie" instead, or accept non-waterproof |
| **Recycled PET** | Sustainability story | Same performance as virgin poly in most cases [K] | Many mesh vendors offer rPET |
| **Foams (collar, tongue, lining 5 mm foam-backed mesh)** | Comfort | Compression set | Shoemakers Academy lists 5 mm foam-backed polyester lining mesh and 15 mm collar foam [S]; OPC Health (AU) lists Plastazote/impression foam [S] |

### 3.2 Yarn notes (if you knit anything)
- **Fusible/"low-melt" yarns** bond a knit into a stiff/structured zone when steamed or pressed. Patents describe fusible yarns melting below ~140 °C (e.g., EMS Grilon KE60 type), TPU-sheath/polyester-core fusible yarn, and a three-tier melt hierarchy: hot-melt yarn < TPU yarn < polyester yarn, steamed then hot-pressed [S patents]. Fusible yarn at ~60 °C can partly melt during steam lasting [S patents].
- Practical choice for a hobby setup: polyester/nylon multifilament + a little elastane/spandex core for stretch; Nm6–7 cone yarn is what the Kniterate expects [S]. Fine yarns needed for shoe-quality gauges are not what these machines run [K].

### 3.3 Adhesives & bonding
- **TPU-film/hot-melt bonding:** one non-sewn-upper patent describes pressing at ~**140 °C**, **50–60 kg/cm²**, with hot-melt film or primer between layers; TPU hot-melt typically melts ~80–120 °C [S patents]. Your press needs controlled temperature and *pressure*; a clothes iron will not give production-grade bonds [K].
- **Sole↔upper cement:** PU-based shoe adhesives with rough-up and primer applied ~5–10 min before adhesive [S patents]; chlorination/halogen primers are old practice with health/regulatory issues [S patents]. No current Bostik/Henkel/Loctite datasheet was retrievable here — **get TDS and do peel tests on your TPU (not guesswork)**. Covestro also describes a **printable TPU adhesive** for sole bonding [S].
- Direct printing onto textile can adhere well; the nozzle-to-fabric gap (Z distance) is the key parameter and adhesion often survives washing/abrasion [S] — useful for hybrid uppers and for a printed sole-to-upper "weld" (§6).

---

## 4. Knitting machines — what's real

### 4.1 Industrial (for context)

| Machine | What it is | Facts [S] | Accessibility |
|---|---|---|---|
| **Shima Seiki SWG-X / SWG-XR (WHOLEGARMENT)** | 4-bed flat, SlideNeedle seamless; 8–15 gauge options; 68" max on a spec sheet | Used SWG041n2 (2017): **€35,500** Exapro; most used listings "price on request" | Used only via brokers; needs DesignScope-type CAD and a skilled programmer [K] |
| **Stoll ADF 330-32 ki BcW** (shoe version) | Flat, individually driven yarn carriers | Stoll×DESMA 2021 shoe solution knits the upper with all components integrated [S]; ADF 530 has 24–32 carriers, E2.5–9.2 gauges [S] | New: quote only; used possible |
| **Santoni/Lonati X Machine** | Single-cylinder, 4-feed intarsia circular | 5–7 min/upper, eyelets + 3D areas, toe-closing option [S, 2018] | Not for a small shop |
| **Lonati/Santoni sock machines** | Seamless sock/bootie | Used Lonati GK615S/GL615 listed at Exapro (price on request) [S] | Possible second-hand but heavy, needs service/air/room |

### 4.2 Desktop/DIY

| Option | Status / price (as of 21 Dec 2026) | Capability | Verdict for shoes |
|---|---|---|---|
| **Kniterate** | Site shows **"$25,999"** (currency unstated), ex-shipping/duty; banner "Shipping Now", but product page says "contact us to order / request a quote" [S]. Ships from Spain; software browser-based with SD K-code; blog active (Dec 2026 posts) [S] | 7 gauge, 252 needles/bed, 6 carriers, ~36"/29" width (spec/FAQ conflict), Nm6–7 yarn; max 6 yarns per piece/row; floats ≤6–7 stitches [S]; tubes possible but "shaping operations are limited", no sinkers [S]; "shoe uppers" listed on homepage [S] | Fabric panels, collar/tongue/lining yes; a precisely shaped upper with heel cup is a stretch. **Price now ≈3.5× the original quoted US$7,499 [S]** — not justified for this project |
| **Brother KH-930/940/950i/965i + AYAB** | KH-940 reconditioned **~US/AU$1,877**, KH-965i sold **US$1,850**, KH-970 for parts **$645** (US eBay asking) [S]. AYAB 1.0.0 desktop supports KH-900/910/930/940/950/965 and KH-270; **KH-970 not supported** [S]; EMSL interface no longer made; shield v1.4 + Arduino Uno R3 [S] | 200-needle image width, 2-colour single-bed + double-bed jacquard modes [S]; standard Brother gauge pitch 4.5 mm [K] | Prototype panels / liner; too coarse for dense Flyknit-like surfaces |
| **KH-970 alternative** | **Img2Track** supports KH-930/940/950i/965i/970 [S] | Memory-load patterns | Alternative where AYAB can't |
| **Silver Reed SK280/SK840** | SK280 ~**£947–£1,136 (UK)**, **US$1,425** + $52 shipping; still in production per a guide [S]. No Australian price found | Standard gauge, punchcard/mylar | Similar; has new-machine support |
| **Vintage circular sock machines (Gearhart, Creelman, Erlbacher)** | Erlbacher parts are listed (ribber dial **~US$230–240**) [S]; machine prices not found | Tubes only, hand-cranked, need oiling [S] | Plausible bootie/sock liner; high effort |
| **OpenKnit** | Open-source Wally120 machine [S] | DIY | Research curiosity, not production |

### 4.3 Design software
Designaknit, Kniterate's browser software/Customist (new Dec 2026 "Studio 3.0") [S], AYAB's PNG workflow (width ≤200 px indexed colours, DesignAKnit .pat/.stp import) [S], Img2Track, Stitch Fiddle, GIMP/Photoshop→PNG [K]. For flat-bed hobby machines you must provide the shaping (panels), so Rhino/Grasshopper→Kniterate plugin (Oct 2025 post) [S] is a possible route.

### 4.4 Feasibility verdict for a custom knitted upper
- **Industrial path:** needs capital, programming and yarn MOQs; skip. Alternatively **outsource** small runs to a knit-to-shape contract factory or a seamless-garment maker — costs not found, treat as an open question.
- **Hobby path (Brother+AYAB):** feasible for panels/stretch collars; each additional zone needs a different stitch structure and manual shaping; strength of knit alone is below what a toe box needs.
- **Knit + printed TPU cage hybrid:** the realistic knitted option. Knit a stretchy sock bootie (pattern from the foot scan), then print or heat-bond a TPU cage/overlay on top; TPU printed onto textile can adhere well if the Z gap is tuned [S]. Another sensible variant: use a 2-layer "sock inside, mesh/cage outside" design.

---

## 5. Cut-and-sew / bonded construction (recommended path)

### 5.1 From scan to pattern
1. Scan foot → generate a custom last (other track).
2. **Last taping:** wrap last in masking tape, mark design lines, peel and flatten (low-tech, works). Or use CAD flattening: Delcam/Autodesk **CRISPIN** claims auto 3D→2D pattern flattening (vendor marketing) [S-vendor], Shoemaster, RhinoFoot, Autodesk Fusion for footwear [S]. For a 1-person lab, **Rhino/Grasshopper UV-flatten + manual tuning is the budget option** [K].
3. **Compensate for stretch:** mesh patterns are cut smaller than the last circumference (negative ease) [K]; test with a dummy last print.

### 5.2 Cutting
Laser (nylon/poly fumes and melted edges — a *feature* for sealing but ventilation is mandatory) [K]; CNC drag knife / rotary cutters; pinking shears or craft die-cut for prototypes; hot-knife sealing for mesh edges [K].

### 5.3 Joining

| Method | Notes |
|---|---|
| **Sewing** | Industrial flatbed/post-bed machine, bonded nylon/poly thread (#69–#138) [K]; domestic machines struggle past ~4–5 mm layer stacks; seams on mesh need reinforcement tape |
| **Bonded/no-sew** | Hot-melt film between layers, pressed at ~140 °C/50–60 kg/cm² [S patents]; TPU overlays welded afterwards and trimmed [S patents]; pore blocking and delamination at flex are the failure modes |
| **Heat-press with hot-melt film** | Cheap flat press can bond flat panels; 3D bonding needs a form/mould |
| **Vacuum-formed TPU or printed last** | A printed last can be a **mould for vacuum-forming or heat-forming** TPU film/sheet over a lasted upper [K] — worth a prototype; Nike FlyPrint prints TPU onto surfaces [S] |

### 5.4 Lasting and attachment to the 3D-printed sole
- **Strobel (sock-bag) lasting:** sew the upper bottom to a strobel board and then cement the board to the sole. Printed midsole can host a **stitch channel/perimeter holes**.
- **Printed holes + cord/thread:** an Instructables-style build prints eyelets in the sole edge and weaves the upper through them; leather squeaked against printed TPU, requiring trimming of lasting allowance [S]. Etsy sells printed soles with edge holes for elastic cord and knit uppers [S].
- Patents describe reinforced holes in printed soles for securing an upper without adhesive, and printed platforms with internal string channels [S]; Nike patents describe lasting to a printed platform, printing an insole over protrusions, and printing a TPU adhesive layer during the FDM step so the upper bonds in the same print [S].
- **Stitchdown/cupsole:** cupsole = the sole forms a wall (printable); the upper's lasting allowance is cemented into the cup with PU adhesive/pressure — easiest for a printed sole.
- **Recommendation:** use a *mechanical + chemical* joint: printed pillars or perimeter holes (heat-staked or stitched) **and** PU cement over a roughed, primed surface; test peel in a flexed and wet state.

### 5.5 Skills and learning resources
- Online: **Shoemakers Academy** (starter ~$99; All-Access ~$999 — currency not stated; lessons apply to sneakers) [S]; **Shoemakingcoursesonline.com** (Sneakers course €357, 20 lessons ~25 h; full library €1,387) [S].
- Australia: **RMIT Certificate IV in Custom-Made Footwear** (only dedicated certificate of its kind) and Melbourne beginner workshops (£394/14 h; 5-day intensive) listed on Emagister [S]; supplies via **Leffler** (online AU) [S], Shoe Products Australia (wholesale via Faire) [S], OPC Health for foams [S], Shoemakers Academy for lasts/outsoles/linings (check shipping) [S]. Local lasts are hard; Etsy sellers exist (rubber sole AU$56 example) [S].
- Community: Instructables ("Making Sneakers From Scratch", "How to Make Leather Sneakers", "Modular Shoe") [S]; Hackaday "Can You Homebrew A Running Shoe?" (Oct 2024; hand-made nylon upper from a duct-tape/cling-film foot pattern, glued to a printed sole, **no heel counter → loose heel, short test**) [S].

---

## 6. Hybrid options ranked for this project

| Rank | Option | Why | Risk |
|---|---|---|---|
| 1 | **Engineered/spacer mesh + TPU film overlays/cage + strobel board, stitched/pinned to printed sole with PU cement** | Sourceable, repeatable, repairable, supports measured last | Skill in pattern/lasting; pore-blocking; seam durability |
| 2 | **Knit bootie (KH-940+AYAB or purchased sock) + printed/bonded TPU cage + printed heel counter** | Great step-in fit, custom volume, low sewing | Knit coarseness, stretch creep, upper ↔ sole joint |
| 3 | **Woven/Cordura upper (boot/trail-oriented)** | Max toughness | Heavy, hot, no give — poor running feel |
| 4 | **Outsourced knit upper** (contract seamless knitter) | Best fit/aesthetic | Cost/MOQ unknown — enquire |
| 5 | **Direct printed upper** | Other agent's track | — |

---

## 7. Recommendation for a custom multi-material shoe maker targeting 600 km

**Buy/build (in order):**
1. **Hot-press** (clamshell, ≥300 × 380 mm, 0–200 °C, adjustable pressure) + TPU hot-melt film samples (0.05–0.15 mm) — this is the single most useful upper-bonding investment [K for press spec].
2. **Heavy-duty walking-foot or post-bed sewing machine** + bonded nylon thread; cutting mat, rotary/drag-knife cutter; hot-knife.
3. **Spacer/engineered mesh + Cordura/ripstop** small-quantity samples (eBay/Alibaba/AliExpress/Spotlight) for **abrasion and flex trials first**.
4. **Cheap trial:** one second-hand Brother KH-940/930 (~US$1.2–1.9k asking [S]) + AYAB shield to make test knitted liners — **only if** a knit sock-bootie is wanted. Do not buy a Kniterate.

**Design rules:**
- Toe box: ≥ thumb-width clearance [S], reinforced with TPU film or printed bumper; avoid mesh creasing exactly at the flex line.
- Heel: **printed/thermoformed counter plus a padded collar**; DIY heel-slip is the failure that sank the "homebrew shoe" example [S].
- Lace load: webbing/TPU loops or a printed lace cage; never rely on bare mesh.
- Keep lasting allowance flat and trim to avoid squeak/ridges on printed TPU [S].
- Make every wear part replaceable if possible (insole, liner, laces; maybe a snap-in upper).

**Test plan (600 km proxy):** ISO 12947-2 Martindale on every fabric; bond peel tests wet/cold/flexed; bench flex of the forefoot (≥700k cycles, [K]); a field mileage log with weekly photos of toe box, heel and lacing eyelets.

**Avoid:** relying on a household iron for TPU bonding; sewing through printed TPU without reinforced holes; buying machines on marketplace "price on request" hype; assuming Gore-Tex membranes are obtainable in small lots.

---

## 8. Key takeaways
1. Kniterate is **US$25,999-ish** now, 7-gauge, 6 carriers, limited shaping — not a shoe upper maker for this project [S].
2. Industrial whole-garment/upper machines are €30k+ used, quote-only new, and need specialist programming [S].
3. Brother KH-940/930 + AYAB is the only affordable knit route; KH-970 is **not** AYAB-supported (use Img2Track) [S].
4. Commercial uppers are designed for ~300–500 miles (480–800 km); 600 km is realistic only with a reinforced toe box and heel [S].
5. Toe-box crease/big-toe lift is the dominant upper failure [S].
6. Hot-melt film bonding at ~140 °C and 50–60 kg/cm² is the established no-sew process [S patents].
7. Fusible/TPU yarns and TPU overlays offer shape-setting for knitted uppers [S patents].
8. TPU printed directly onto textile can bond well; tune the nozzle Z gap [S].
9. Mechanical retention (holes/posts/stitch channels) + PU cement is more robust than cement alone for printed soles [S].
10. A stable heel counter is non-negotiable (DIY example failed without one) [S].

## 9. Open questions
- What yarn/knit gauge and structure would match Flyknit-like toe/vamp zoning, and could a contract knitter make 1–10 pairs? (Costs not found.)
- Real AUD prices/availability of KH-940/970, Silver Reed, and AU TPU film suppliers — not found by search.
- Which PU adhesive/primer is best for **TPU-to-TPU/TPU-to-textile** — current datasheets not retrieved.
- Gore-Tex/eVent small-run availability — likely not feasible; alternatives (TPU-film bootie) unvalidated.
- Hot-press and sewing-machine models/prices in AU (not researched).
- Durability data in km for engineered mesh vs ripstop/Cordura — none found; must test.
- Kniterate's real order process: homepage "Shipping Now" but product page "request a quote"; FAQ and spec table disagree (width, weight, speed).
- Precise flattening workflow in Rhino/Grasshopper vs commercial CAD.

---

## Sources
- Kniterate site, product page, blog (read 21 Dec 2026): https://www.kniterate.com/ · https://www.kniterate.com/product/kniterate-the-digital-knitting-machine/ · https://www.kniterate.com/blog/
- Kniterate machine limitations: https://support.kniterate.com/hc/en-us/articles/360010783278-Machine-limitations
- Kniterate Kickstarter-era pricing: https://www.fibre2fashion.com/interviews/face2face/gerard-rubio/kniterate/1773-1 · https://www.core77.com/projects/64866/Kniterate-The-Digital-Desktop-Knitting-Machine · https://crunchbase.com/organization/kniterate
- Stoll ADF: https://www.stoll.com/en/products-and-solutions/machines/adf-family/ · https://www.stoll.com/ecomaXL/files/ADF-Family-specifications.pdf · https://www.textileworld.com/textile-world/knitting-apparel/2021/06/stoll-helping-customers-on-their-way-with-a-new-highly-efficient-shoe-solution/
- Santoni/Lonati X Machine: https://apparelresources.com/technology-news/manufacturing-tech/santoni-joins-hand-lonati-create-innovative-x-machine-intarsia-seamless-uppers/ · https://www.textileworld.com/textile-world/the-rupp-report/2014/12/the-rupp-report-santoni-a-seamless-success/
- Shima Seiki SWG: https://www.knittingindustry.com/shima-seiki-swg-x · https://directindustry.com/prod/shima-seiki/product-172504-2582526.html · https://www.exapro.com/shima-seiki-swg041n2-p240221371/
- Used sock machines: https://www.exapro.com/lonati-gk615s-p250618264 · https://spaco.org/csm.htm · https://erlbacherknitting.com/product-tag/speedster
- AYAB: https://manual.ayab-knitting.com/1.0/whats-new-in-1.0/ · https://manual.ayab-knitting.com/1.0/pattern_image_creation/ · https://ayab-knitting.com/supported-devices · https://ayab-knitting.com/ayab-hardware · https://ayab-knitting.com/ayab-shield/ · https://shop.evilmadscientist.com/emsl.us/835 · https://github.com/AllYarnsAreBeautiful/ayab-desktop
- Brother/Silver Reed pricing listings: https://www.ebay.com/p/1410924650 · https://www.ebay.com/itm/226867422248 · https://www.hobbycraft.co.uk/silver-reed-sk-280-knitting-machine/640047-1000 · https://yarn-store.com/silver-reed-sk280-knitting-machine/ · https://www.skool.com/machine-knitting-hub-6392/silver-reed-sk280-vs-vintage-brother-kh881-which-is-right-for-you
- Img2Track/KH-970: https://www.hackster.io/etiberlin/ayab-hack-for-brother-computer-knitting-machines-9c16f5 · https://textilemakerspace.stanford.edu/tutorials/brother-kh940-ayab
- Flyknit: https://about.nike.com/en/newsroom/releases/next-generation-flyknit-footwear-official-images · https://www.core77.com/posts/21801/In-Search-of-Sock-Sneaker-Hybrid-Nike-Develops-Flyknit
- Knit/fusible-yarn/bonding patents: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11589651 · https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9611571 · https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9771673 · https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11168416 · https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9763494 · https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12268278 · https://patents.justia.com/patent/20190184629 · https://patents.google.com/patent/US11617423
- Durability/wear: https://support.brooksrunning.com/hc/en-us/articles/360016417492-How-do-I-avoid-holes-in-the-shoe-fabric · https://marathonhandbook.com/toe-holes-in-your-shoes/ · https://runrepeat.com/guides/running-shoe-upper-how-to-choose-the-best-one-for-your-needs
- Abrasion/test: https://store.astm.org/d4966-12r16.html · https://cdn.intertek.com/mail/files/GSLHL/HPMark/Descriptor/Intertek%20Standard%20of%20HP%20Mark%20for%20Footwear%20%28International%20Market%29_Durable_%28HP-IN-FW_V2_0323E%29.pdf · https://cordura.com/airflow-fabric
- Fabrics: https://www.alibaba.com/product-introduction/Polyester-Spandex-Knitted-Warp-3d-Spacer_1600717492877.html · https://www.fabricuk.com/fabrics/2163-warp-knitted-soft-spacer-fabric.html · https://ripstopbytheroll.com/products/1-43-oz-dyneema-composite-fabric · https://spotlightstores.com/sewing-fabrics/dress-apparel-fabrics/specialty-apparel/specialty-utility-fabrics/plain-2-148-cm-nylon-ripstop-fabric/BP80566761
- TPU film/adhesive: https://solutions.covestro.com/en/highlights/articles/stories/2021/tpu-film-for-efficient-textile-bonding · https://solutions.covestro.com/en/highlights/articles/theme/applications/shoes_footwear · https://dongshengqy.en.alibaba.com/product/1600985018508-802955658/Tpu_Polyurethane_Heat_Activated_Film_Hot_Melt_Adhesive_For_Textile_Fabric.html
- Gore: https://www.gore-tex.com/blog/gore-tex-invisible-fit-vs-footwear-vs-surround · https://gearjunkie.com/footwear/gore-tex-surround-footwear/
- Printed TPU on textile: https://www.centexbel.be/sites/default/files/2025-04/testing-thermoplastics-shu-article.pdf
- DIY shoemaking: https://hackaday.com/2024/10/25/can-you-homebrew-a-running-shoe · https://www.instructables.com/Making-sneakers-from-scratch · https://www.instructables.com/Bespoke-Shoes · https://www.core77.com/posts/145025/Partially-3D-Printed-DIY-Footwear
- Courses/suppliers: https://shoemakersacademy.com/shoemaking-tools-supplies/ · https://www.shoemakingcoursesonline.com/on-line-courses/ · https://www.rmit.edu.au/study-with-us/levels-of-study/vocational-study/certificates/c4389.html · https://leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/rubber-heeling-soling/rubber-soling-sheets/ · https://opchealth.com.au/felts-foams · https://www.autodesk.com/uk/industry/manufacturing/consumer-products/shoe-design-software
