# 08: Shoe build stack, Australia vs China (and US/EU where they are the real source)

**Prepared:** 21 Dec 2026. **Scope:** every layer of a custom shoe except knit uppers and live CNC/3D-print quotes, which other tracks cover. The layers are lasts, sole materials, moulds, non-knit upper materials, adhesives, assembly labour, China OEM, DIY equipment, scanning and orthotics, and Australian landed-cost rules. Volumes are 1, 10 and 100 pairs, built by one person in Australia.
**Machine-readable table:** `08-shoe-stack-au-vs-china.json`, 174 rows with the fields `{layer, item, region, supplier, price, currency, unit, moq, price_aud_est, date, source_url, notes}`.

**FX used** (ECB reference rates, 18 Dec 2026; [ECB](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html)):

| Currency | AUD per unit |
|---|---|
| 1 USD | **1.546** (AUD/USD 0.6468) |
| 1 CNY | **0.2306** |
| 1 EUR | **1.6548** |
| 1 GBP | **1.978** |
| 1 CAD | **1.11**, an unsourced assumption used for one row only |

FXStreet had AUD/USD at 0.6450 on 14 Dec 2026, a 13-month low ([FXStreet](https://www.fxstreet.com/news/australian-dollar-goes-through-065-to-a-13-month-low-202612142218)). A weak AUD makes every import about 5% dearer than it was in mid-2026.

**Evidence key:**
- **Fetched** means the page was opened and read.
- **snippet** means the number came from a search-result summary and the page itself was not opened. Treat it as indicative.
- **est.** is my engineering estimate, not a sourced number.

Australian retail prices include 10% GST. Foreign prices exclude Australian GST and usually exclude shipping. Every price was seen on 21 Dec 2026 unless another date is shown.

**Research limit:** the shared web-search budget (200 calls) ran out during this session. The gaps that remain are listed under open questions. Alibaba, made-in-china, AliExpress and Shoemakers Academy mostly blocked page fetches, so most China rows are snippets.

---

## 0. Bottom line

1. **Materials are not where the money goes.** Marginal materials for a complete custom pair (printed multi-material sole, cut-and-bond mesh upper, board, counters, adhesive, sockliner, laces, printed last) come to about **A$100–165 sourced in Australia**, or **A$75–125 with China filament and films**. Buying from China saves only about A$20–40 per pair, roughly 20–25%. The real costs are your labour (5–10 h hands-on, est.), 20–55 printer-hours per pair, and the **A$850–1,050 first-pair cash outlay**, which comes from whole spools, sheets and tins.
2. **China wins on finished goods and equipment, not on per-pair materials at 1–100 pairs.**
   - Equipment: lasting pliers cost A$200–283 at Leffler against about US$22 generic. A sole press costs A$3.7–5.4k in Australia against about US$855–940 from China.
   - Wholesale China fabric is cheap per metre (US$2.8–3.4/m mesh), but MOQs of 200 kg to 500 m make it uneconomic below about 500 pairs.
3. **A China OEM full build cannot do per-foot custom fit at 1–100 pairs.**
   - *Samples:* a one-off pair costs about A$800–1,800 in development and sample fees.
   - *Stock outsole, 100 pairs:* about **A$63–165 per pair landed**, but on graded stock lasts.
   - *Custom outsole moulds:* US$1.4–2.5k per size, which pushes 100 pairs to **A$236–474 per pair**. OEM only makes sense as a benchmark, or later for a non-custom "base" model.
4. **Australia has one real one-stop trade supplier: Leffler (West Melbourne).** It stocks Texon and insole board, Optiflex toe puff and counter sheet, Plastazote, EVA, rubber, Svig and Microcell soling, Foss and Bondura cements, lasting pliers, eyelet tools and SIATA sole presses, and runs Shoe School courses. Algeos is the Vibram source. **Gaps in Australia:** I found no current Australian last maker, no spacer-mesh retailer and no stockist of TPU hot-melt film.
5. **Landed-cost rules favour small, frequent orders under A$1,000.** Below that threshold there is no duty or border GST, only 10% GST at checkout. Above it, ChAFTA duty is still 0% with a Certificate of Origin, but fixed fees add up to about **A$200–420 per shipment** (IPC A$50, biosecurity FID A$48–71, broker A$100–300).
6. **Australian assembly labour is the expensive and unpublished part.** No Australian contract assembler publishes a per-pair price.
   - *Proxies:* resoles cost A$120–179; Wootten fit adjustments A$200–600; bespoke makers A$1,500–5,500.
   - *Award floor:* A$26.44–31.30/h (TCF Award, from 1 Jul 2026).
   - *Realistic outsourced lasting and cementing:* about A$100–560 per pair (est.), which is more than the whole materials bill. **DIY assembly is the plan; outsource only for benchmarking or learning.**

---

## 1. Lasts

| Option | Region | Price | Price in A$ | MOQ | Notes |
|---|---|---|---|---|---|
| Custom last from your foot scan, printed PETG | US, [Prevolve](https://prevolvefootwear.com/products/custom-engineered-last-minimalist-athletic-footwear) | US$295 per order | ~456 | 1 | Fetched. Pair vs single not stated. A snippet says it lasts 5–10 pairs. Free shipping in the US only |
| Bespoke last from scan, TPU or PETG | US, [CODE Footwear](https://www.codefootwear.com/store/p/standard-minimalist-last-y6jpb-m6x6g) | from US$595 | ~920 | 1 | TPU costs more |
| Last design, as a file or a print | US, [3DShoemaker](https://3dshoemaker.com/product/developed-mens-shoe-last/) | US$26–95 base + options | 40–147+ | 1 | snippet. Foot-scan input +$30, bespoke +$65, STL/IGES file +$20. **A cheap way to get a graded base last to morph** |
| Resized pair copied from your last | DE, [Shoemaker Craft](https://shop.shoemakercraft.com/products/shoe-last-3d-scan) | €247 per pair | ~409 | 1 | Scans a last, not a foot |
| Stock plastic last | CN, Alibaba ([1](https://www.alibaba.com/product-detail/plastic-shoe-last-good-price-women_62571262044.html), [2](https://www.alibaba.com/product-detail/plastic-shoe-lasts-full-sizes-wholesale_1600078032001.html), [3](https://www.alibaba.com/showroom/plastic-last-for-shoes.html)) | US$5–30 per pair; US$13–15 at 300+ | 8–46 | 1–300 | snippet. Graded, not custom. Freight extra |
| Sneaker last, retail | US, [Shoemakers Academy](https://shoemakersacademy.com/shoemaking-tools-supplies/) | US$79.99 per pair | ~124 | 1 | snippet. Made in China |
| Plastic barefoot last | Etsy, [listing](https://www.etsy.com/listing/4396101968) | ~$53.51 per pair | ~83 | 1 | snippet. Currency unclear |
| **DIY printed last (PLA/PETG)** | AU | 0.5–0.8 kg filament per pair at A$25–35/kg | **~15–30** | 1 | **est.** Plus 15–30 printer-hours (est.) |
| CNC-milled custom last | CN | No per-pair price found. A 4-axis last mill costs about US$3,000 and a last scanner about US$2,700 ([made-in-china](https://www.made-in-china.com/manufacturers/shoe-last-machine-price.html), snippet) | | | **Gap** |
| Australian last maker | AU | None operating found. The last one closed after 2010 ([blog](https://harrietoftheoldsouls.blogspot.com/2010/06/shoe-lasts-australia.html)) | | | |

**Verdict:** print your own lasts, roughly A$15–30 a pair in materials. Buy one graded stock last, or a 3DShoemaker file, as the morphing base. Wooden lasts imported from China trigger BICON timber biosecurity conditions ([DAFF](https://www.agriculture.gov.au/biosecurity-trade/import/goods/timber)); plastic and printed lasts do not.

---

## 2. Sole materials

### 2.1 TPU filament (per kg)

| Grade | Australian retail | China / AliExpress | EU |
|---|---|---|---|
| 95A | **Elegoo AU A$27.99** ([fetched](https://au.elegoo.com/products/tpu-filament-1-75mm-colored-1kg); free shipping over A$70); Inslogic/Flashforge A$39–42 (snippet, out of stock); Bambu 95A-HF A$64.98–69.80 ([Core](https://core-electronics.com.au/bambu-lab-tpu-95a-high-flow-flexibile-filament-with-spool-1kg.html), [PB Tech](https://www.pbtech.com/au/product/INKBAM0008/Bambu-Lab-TPU-95A-HF-Filament---Black-1kg---175mm)); Polymaker TPU95-HF A$64.95 | eSUN US$16.99 promo, US$35.70 list ([AliExpress](https://www.aliexpress.com/item/1005003408692506.html)); Geeetech US$11.99–19.98 with an AU warehouse option ([AliExpress](https://www.aliexpress.us/item/3256812214391023.html)); 10 kg pack about US$6.7/kg (Dec 2025 US promo). **About A$20–41/kg incl. GST.** All snippets | |
| 85A | Bambu A$68.99 ([Core, fetched](https://core-electronics.com.au/bambu-lab-light-cyan-85a-tpu-filament-with-spool-1kg.html)); A$77.87 at PB Tech | Bambu US from US$37.79 (~A$58) (snippet) | |
| Stiff TPU, about 64–68D | Bambu "TPU for AMS" (68D) A$59.95–64.55 (snippet) | Not found | |
| Foaming TPU | varioShore **A$129.95 per ~700 g spool, about A$185/kg** ([3D Printer Gear, fetched](https://www.3dprintergear.com.au/colorfabb-varioshore-red-tpu-55a-92a-1.75mm)); aeFlex TPU Aero A$62.95–69.95/kg, discontinued ([DREMC](https://store.dremc.com.au/products/phaetus-aeflex-tpu-aero-filament-1kg)) | Not found | varioShore 700 g about US$50.50 ex VAT; Recreus Filaflex Foamy about US$53.6/kg ex VAT ([3DJake](https://www.3djake.com/recreus/filaflex-foamy-natural), snippet) |

**Takeaway:** plain 95A from Elegoo AU already matches AliExpress landed prices. The China saving is real only against Bambu-branded spools. Foaming TPU costs 2–3× plain TPU everywhere, and Australian stock is thin. Buy several spools per order, because colour-batch hardness drift matters more than A$10/kg.

### 2.2 Sheet soling, EVA and unit soles

| Item | Australia | China | Notes |
|---|---|---|---|
| Rubber soling sheet 3 mm, 55×115 cm | **A$48.68**, club A$37.32 ([Leffler, fetched](https://leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/rubber-heeling-soling/rubber-soling-sheets/)) | Neolite/crepe-type US$0.4–2.5/kg FOB at 100–1,000 kg MOQ ([made-in-china](https://www.made-in-china.com/products-search/hot-china-products/Rubber_Soling_Sheet.html), snippet) | About 8–10 pairs of outsoles per sheet (est.), so **about A$5 per pair**. A cement-on rubber outsole over a printed midsole is the main wear-life hedge |
| Lugged Svig LA298 3 mm, 63×73 cm | A$110.62, club A$67.03 (Leffler) | | Trail lug pattern |
| Vibram sheet | Non-slip 3.5 mm 94×64 cm **A$146.88**; 1.8 mm A$92.08 ([Algeos, fetched](https://www.algeos.com.au/soling-and-footwear-materials/)); Etsy panels A$30–42 for about one pair | EU: Super Newflex 4 mm about €87 ([Extremtextil](https://www.extremtextil.de/en/vibram-rubber-sheet-supernewflex-8868-4mm-black.html)) | **About A$15 per pair** (est.) |
| EVA sheet (about 1.5×0.94 m) | 2 mm A$56–59; 5 mm **A$132–178**; 10 mm A$234–423 ([Leffler](https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/eva/)); Evalite A$41.43 (Algeos) | High-density EVA sheet US$0.7–2.9 per piece FOB, MOQ 500 (snippet) | Sockliners and midsole shims. About A$7–9 per pair at 5 mm (est.) |
| Microcell 6/10 mm | A$87.81 / A$152.96 (Leffler) | | |
| Ready-made outsole or unit sole | None found | US$1.5–3.8 per pair rubber at MOQ 500; EVA US$4 sample at MOQ 5,000; lowest MOQ found 100 pairs per colour per style ([Global Sources](https://www.globalsources.com/manufacturers/running-shoe-soles.html)). Industry benchmark US$2 (cupsole) to US$8–10 (running sole) per pair ([Shoemakers Academy](https://shoemakersacademy.com/outsole-design-for-footwear/)). All snippets | **They won't fit a custom last.** Useful only as a tread layer cut to shape |

---

## 3. The mould route, for comparison

| Item | China | Australia |
|---|---|---|
| Aluminium outsole mould, one size (L+R) | **US$350–500** (~A$540–775), 15–30 days ([Fujian Zero to One, fetched](https://fjshoesmould.en.made-in-china.com/product/cFZTOqzxfPWg/China-Sole-Mold-Customer-Size-Accepted-OEM-Aluminum-Shoe-Outsole-Mold.html)); vulcanised sneaker outsole US$800–1,000 per size | **No price found.** Rubbertec and similar firms quote only ([ensun](https://ensun.io/search/rubber-molding/australia)) |
| Rubber outsole mould 1-colour / 2-colour | US$740–840 / US$890–1,090 per mould ([DoingShoes, fetched](https://www.doingshoes.com/blog/how-much-does-it-cost-to-manufacture-shoes-in-china/)) | |
| Compression EVA / injection EVA | US$740–840 / US$1,440–2,220 per mould (DoingShoes) | |
| Cupsole tooling per size | US$1,400–2,500; about US$19.6k for 14 sizes; prototype test mould about US$350 ([Shoemakers Academy](https://shoemakersacademy.com/outsole-design-for-shoes/), snippet) | |
| Factory MOQ when you own the moulds | About 1,200 pairs per style (DoingShoes); a custom sole adds a 1,000-pair minimum ([NewBuyingAgent](https://www.newbuyingagent.com/resources/how-to-source-from-shoe-manufacturers-in-china-moq-lead-time-and-quality-expectations)) | |

**Verdict:** a full size run of moulds costs about US$7k–25k, or A$11k–39k. Spread over 100 pairs, that is A$110–390 per pair before any sole material, and a mould fits one size and one design, not one foot. **For 1–100 custom pairs, printing is cheaper and the only per-foot option.** The one niche worth pricing is a single US$350–500 aluminium mould for a generic rubber **tread sheet** (a flat or gently curved lug pattern), which you would cut and bond to printed midsoles.

---

## 4. Upper materials (non-knit), adhesives and components

| Item | Australia | China | US / EU / UK | Per pair (est.) |
|---|---|---|---|---|
| 3D spacer / engineered mesh | **No Australian retailer found** | Sandwich mesh US$3.41/m at MOQ 500 m; air mesh US$2.80/kg at MOQ 200 kg (snippets) | Extremtextil €12.90–46.90/m, incl. 19% VAT ([fetched](https://www.extremtextil.de/en/fabrics/spacer-fabrics/3d-mesh)); Fabric UK £11.99–19.99/m | About 0.3 m per pair: EU **A$6–23**, China bulk A$1.6 |
| TPU hot-melt film (overlays) | **Not found** | ¥11–18 per 1.4 m × 1 yd piece, about A$2.5–4.2 ([Yiwugo](https://en.yiwugo.com/product/detail/930862938.html), snippet); Alibaba sample rolls | Bemis fusible film C$25.50/m ([Farthingales](https://farthingalescorsetmakingsupplies.com/products/bemis-fusible-film)); Bemis Sewfree is quote-only | China under A$0.5; Bemis about A$8.5 |
| Synthetic leather / microfibre | | PU US$3.97–5.17/m, MOQ 1 m; microfibre US$3.8–5.5/m FOB, MOQ 50 m (snippets) | | Under A$1 |
| Leather (overlays, heel, collar) | Yearling side 14 sq ft A$126.50, about A$9/sq ft ([Leffler](https://www.leffler.com.au/shop/leather/)); goat about A$7–9/sq ft ([Mac-Lace](https://maclaceleather.com.au/product/chestnut-goat-leather-bargain/)); offcuts A$33/kg | Not captured | Kangaroo (Packer, AU-tanned) about US$27/sq ft at US retail ([David Morgan](https://davidmorgan.com/products/kangaroo-skin-greased-dyed-black-heavy)); Packer is trade-only in Australia | 2 sq ft, about A$14–18 |
| Collar / tongue foam | Plastazote LD45 3 mm 108×108 cm A$72.99, club A$44 (Leffler) | Not found | | About A$4 |
| Heel counter / toe puff | Optiflex heat-activated 0.8 mm, 145×100 cm, A$57.68; pre-cut leather counters A$4.20–4.64 per pair (Leffler) | Not found | | A$2–5. Or print a PETG / TPU-CF counter |
| Strobel / insole board | Texon T2000 1.75 mm, 100×150 cm A$42.52; T97 1.8 mm A$55 ([Leffler](https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/fillers-stiffening-board/)) | Not found | | A$2–3 |
| Laces | A$3.29–5.60 per pair (Leffler) | Not found | | A$3–6 |
| Eyelets | Kit with setter A$22.77 (Leffler) | Not found | | A$1–2 (est.) |
| Contact / PU cement | Foss 12D 500 mL A$43.12, 1 L A$61, 4 L A$164.56; Foss AB708S 20 L A$649.88 (about A$32/L); Bondura 1 L A$59.84; Bostik 4 L A$141.63 ([Leffler](https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/adhesives-dyes-waxes/adhesives-solvents/)). Barge only as a US import, A$28 per 2 oz (snippet). Renia is listed but unpriced | Not found | Barge 2 oz US$7.59 (Ace) | 30–50 mL per pair, so **A$2–5** |

**Verdict:** Leffler covers everything except mesh and TPU film. Buy mesh from Extremtextil in 1–3 m lots; at about 0.3 m per pair, 3 m makes about 10 pairs. Buy TPU film from China through AliExpress, Taobao or an agent. China wholesale MOQs of 50–500 m do not pay off until a few hundred pairs.

---

## 5. Assembly labour and OEM

### 5.1 Australia

| Who | Price | Notes |
|---|---|---|
| Andrew McDonald, Sydney | Bespoke from A$4,200 (another page says A$3,600); made-to-order from A$2,600 ([site](https://andrewmcdonald.com.au/pages/custom-bespoke-made-to-order-shoes)) | 40+ h per pair; about 325–350 pairs a year (snippet) |
| Josef Selway, Brisbane | About A$5,000 + GST (snippet) ([site](https://www.josefselway.com/bespoke)) | |
| Wootten, Ballarat | Bespoke A$1,500–1,800 (on hold since 2021); **fit adjustments to a stock design A$200–600** ([site](https://wootten.com.au/cordwainer-services/custom-fit-bespoke-footwear/)) | |
| Brendan Dwyer Custom Footwear, Melbourne (Nicholas Building) | A$350 for one listed custom shoe ([shop](https://brendan-dwyer-custom.myshopify.com/)) | **Best lead to ask about contract lasting** |
| Pedorthic custom makers | Directory at the [Pedorthic Association of Australia](https://www.ahpa.com.au/pedorthist-custom-makers); NDIS orthopaedic footwear A$230–699; DVA custom medical-grade footwear about A$1,065–1,430 ex GST (older schedule, snippet) | They already last onto custom lasts. Ask for per-pair rates |
| Resole workshops (proxy for sole attachment) | SoleHeeled A$79–179 ([site](https://soleheeled.com.au/services/shoe-repair/sole-replacement)); climbing resole A$120–150 ([Climbing Shop](https://www.theclimbingshop.com.au/pages/resole-costs)) | Cement-on rubber is the same skill as bonding a printed outsole |
| Labour floor | TCF Award MA000017: A$26.44–31.30/h; casual A$32.18–39.13/h (from 1 Jul 2026) ([Rippling summary](https://www.rippling.com/en-AU/blog/overview-textile-clothing-footwear-and-associated-industries-award-ma000017); verify with FWO) | At a 2–3× charge-out and 2–6 h per pair, **about A$100–560 per pair (est.)** |
| Training | Shoe School @ Leffler: 3-day bootmaking A$1,450; 5-day A$2,200; 1-day sneaker workshop (price not listed) (snippets) | Probably the best A$1.5–2k you can spend |
| Small-batch Australian factories | Post Sole Studio (Melbourne) and Rossi (Adelaide) exist, but I found no evidence that either does contract or private-label work | |

### 5.2 China, Asia and Portugal OEM

| Item | Price | MOQ | Source |
|---|---|---|---|
| Sample pair | US$50–100 (Shoemakers Academy, Jian Er); US$80–250 (Lanci); **US$200–500 hand-built full custom** (TrailRun, Alibaba blog) | – | Vendor blogs and snippets |
| Development fee per style | US$300–600 excluding tooling; last copy or development US$100–200 | – | snippet |
| Whole development budget | US$5k–15k; development phase US$2–3k; agent package with 45 sample pairs about US$5k | – | [Shoemakers Academy](https://shoemakersacademy.com/how-much-does-it-cost-to-build-a-sneaker/) (snippet) |
| FOB running shoe | US$8–18 standard; US$15–35 mid; US$35–75+ premium | 300–1,000 per style and colour. **100–300 pairs adds 20–40%; 50–100 pairs adds 40–70%** | [Alibaba seller blog](https://seller.alibaba.com/blogs/2026/southeast-asia/footwear/low-moq-oem-running-shoes-guide-alibaba-b2b), [TrailRun](https://www.trailrunfootwear.com/blog/shoe-manufacturing-cost-china) |
| Customised stock sneaker, MOQ 1 | US$69 (1 pair), US$67 (100), US$65 (300) | 1 | [Pietra / Youwei](https://www.pietrastudio.com/sourcing/products/custom-sneakers-795m). Decorates a stock shoe; not custom fit |
| Vietnam | Mould and last development US$8k–25k per style | 500–3,000 | snippet |
| Portugal | Sample about €150 per style including last development; €25–45 per pair (2020 figures) | 15–50 | [Calla Shoes](https://www.callashoes.co.uk/blogs/news/things-i-have-learned-about-dealing-shoe-factory-portugal), [Treec](https://wonnda.com/suppliers/treec/) |
| Benchmark: Zellerfeld printed custom fit | US$189–199 per pair, about A$292–308 | 1 | [Zellerfeld](https://zellerfeld.com/products/prentis) |

---

## 6. DIY assembly equipment, Australia vs China

| Tool | Australia (Leffler unless noted) | China / generic | US |
|---|---|---|---|
| Lasting pliers | A$200–283 (club A$128–212) | About US$22 generic (eBay, snippet) | US$50–60 (Shoemakers Academy) |
| Eyelet setter / plier | A$134–176 | Not found | |
| Shoe / skiving knife | A$75 | Not found | |
| Skiving machine | Landis, price on call | Not found | |
| Sole press | SIATA A$3,712–5,363 (club A$2,849–4,111) | Pneumatic double-head US$855–890; hydraulic manual US$940 (snippets). Freight extra and heavy | |
| Glue activator | Heat gun (est. A$40–100, not sourced) | IR 7 kW US$1.8–1.9k; oven US$4.75–4.96k. Production-scale | |
| Post-bed sewing machine | Used Pfaff 1295 about A$2,500 (snippet). A new Juki PLC is quote-only, and one Australian owner says Juki costs about 2× the US price in Australia | HK-810 / GC8810: quote-only, no price visible | TechSew 810 new US$2,499.95; used Juki PLC-1760 about US$4,725 |
| Cylinder arm / walking foot | | | Tandy Class 26 US$2,799; Juki DU-1181N US$1,350–1,650 |

**Verdict:** for hand tools, buy generic pliers and knives cheaply from China or the US, and buy Leffler's for the ones you use daily. Skip the sole press at first. A vacuum bag or a hand-built press (est. A$100–300) is enough for 1–10 pairs. If you go to 100 pairs, a Chinese pneumatic press at about A$1.3–1.5k plus freight beats the SIATA at A$3.7k+. Buy a used post-bed machine locally, around A$2.5k.

---

## 7. Foot scanning and orthotics in Australia

These figures were not already in files 04 or 07.

| Item | Price | Source |
|---|---|---|
| Podiatry initial consult | A$90–140 (follow-up A$70–100) | [Back In Motion](https://backinmotion.com.au/blog/article/how-much-does-podiatry-cost-in-australia) |
| Consult / biomech assessment / 3D scan | A$130 / A$120 / A$110 | [Footpoint](https://www.footpointpodiatry.com.au/about-us/schedule-of-fees/) |
| Custom orthotics, per pair | A$580 (Footpoint; about A$1,150 all-in with fitting and review); A$500–700 + A$80 scan (ModPod, snippet); up to A$800 for fully custom 3D-printed (Canning, Jul 2026) | [Canning](https://www.canningpodiatrycentre.com.au/post/how-much-do-foot-orthotics-cost-in-australia-2026-price-guide) |
| Medicare | Item 10962 pays A$63.40 per consult (chronic condition plan, maximum 5 a year). **No rebate for orthotics** | [Podiatry Association of Australia](https://www.podiatry.org.au/news/apoda-advocacy-update-july-2026-239) |

**Implication:** a clinic-grade capture costs about A$230–350 a person. Custom orthotics run A$500–800. That is the price anchor for a custom-insole-plus-shoe offer.

---

## 8. Landed-cost rules for Australia, 2026

| Rule | Value | Source |
|---|---|---|
| Consignment ≤A$1,000 | **No duty or border GST.** Platforms collect 10% GST at checkout; not charged to a GST-registered business that quotes its ABN | [ATO](https://www.ato.gov.au/businesses-and-organisations/international-tax-for-business/gst-on-imported-goods-and-services/gst-on-low-value-imported-goods), [ABF](https://www.abf.gov.au/help-and-support-subsite/FactSheets/buying-internet.pdf) |
| Consignment >A$1,000 | 10% GST on customs value + duty + freight + insurance; IPC **A$50** (A$1k–10k, electronic) or A$152 (≥A$10k); biosecurity FID **A$48 air / A$71 sea** (from 1 Jul 2026); broker A$100–300 | [ABF IPC](https://www.abf.gov.au/importing-exporting-and-manufacturing/importing/cost-of-importing-goods/charges/import-processing-charge), [Customs Notice 2026/23](https://www.abf.gov.au/help-and-support-subsite/CustomsNotices/2026-23.pdf) |
| Duty, general rate | Footwear (Ch 64) and upper parts (6406.10) **5%**. ⚠️ Secondary or 2012 sources only; the ABF page was blocked. 497 "nuisance tariffs" were abolished from 1 Jul 2026 (line list not checked), with 86 more proposed for 1 Jul 2027 | [Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/05/australia-budget-bites-nuisance-tariffs-and-trusted-trader-program) |
| ChAFTA | **0% on China-origin goods** with a Certificate of Origin (or a Declaration of Origin under an Origin Advance Ruling) | [DFAT](https://www.dfat.gov.au/trade/agreements/in-force/chafta/doing-business-with-china/guide-to-using-chafta-to-export-or-import), [Customs Notice 2026/24](https://www.abf.gov.au/help-and-support-subsite/CustomsNotices/2026-24.pdf) |
| Biosecurity | Wooden lasts and timber need BICON conditions. Plastic, printed and aluminium items avoid this | [DAFF](https://www.agriculture.gov.au/biosecurity-trade/import/goods/timber) |
| Shipping | AliExpress Standard: usually built into the price, 15–30 business days. Express DHL at 15 kg: ¥44.70/kg, about A$10.3/kg (Mar 2026 quote; small parcels cost more per kg). Air freight US$3.8–9.5/kg. LCL sea US$60–280/CBM (A$93–433) plus destination fees, 30–45 days. AusPost domestic A$16–24.45 for up to 5 kg | [ecer](https://scm-en.ecer.com/inquiry/167627.html), [ExFreight](https://www.exfreight.com/shipping-from-china-to-australia/), [AusPost](https://auspost.com.au/disruptions-and-updates/pricing-updates/apr-pricing-update-2026) |

**How this changes the comparison:**
1. **Under A$1,000**, China and Australia carry the same 10% GST, so the comparison is item price plus freight.
2. **Over A$1,000**, the duty difference vanishes under ChAFTA, but about A$200–420 in fixed fees per shipment appears. That is negligible on a 100-pair OEM order (A$2–4 per pair) and painful on one materials order. **Split material buys into orders under A$1,000.**
3. **Register for GST** once revenue makes sense. GST is then recoverable on Australian and imported inputs alike, which removes the 10% from both columns.

---

## 9. Whole-shoe bill of materials per pair

### 9.1 Assumptions (est.)

- **Size:** a US men's 9–10 running shoe.
- **Sole:** 0.45 kg 95A TPU, 0.10 kg foaming TPU, 0.10 kg stiff TPU, and 0.1 kg PLA for supports, plus 40 g of PA-CF for the plate. The grams come from file 07 §2.3.
- **Last:** a printed PLA last, 0.5–0.8 kg.
- **Upper:** a cut-and-bond upper using 0.3 m of mesh, 0.15 m² of TPU film or 2 sq ft of leather overlays, foam, counter, strobel board and a 5 mm EVA sockliner.
- **Finishing:** laces, eyelets, 30–50 mL of cement and thread.
- **Exclusions:** labour, printer depreciation and electricity.

### 9.2 Line items, marginal cost per pair (A$, incl. GST)

| Line | (i) All-Australia | (ii) China materials, DIY in Australia |
|---|---|---|
| Sole TPU (95A + foaming + stiff + PLA) | 40–57 (Elegoo vs Bambu 95A; varioShore A$185/kg) | 27–36 (AliExpress 95A A$20–41/kg; EU Foamy about A$91/kg incl. GST; no China foaming source found) |
| Plate, PA-CF | 6 | 6 (China price not sourced) |
| Optional rubber outsole layer | +5 (Leffler) to +15 (Vibram) | +5 (Leffler); China MOQs too high |
| Printed last | 15–30 | 12–25 |
| Mesh | 6–23 (EU import; no Australian source) | 6–23 at 1–100 pairs (EU); 1.6 only at a 500 m MOQ |
| Overlays (TPU film or leather) | 8–18 | 0.5–1 (China film and microfibre) |
| Foam, counter, strobel board | 8–12 | 8–12 (Leffler; China not sourced) |
| Sockliner EVA 5 mm | 7–9 | 7–9 |
| Laces, eyelets, cement, thread | 9–15 | 8–14 |
| **Total materials, marginal** | **≈ A$100–170** | **≈ A$75–125** |

### 9.3 Summary by volume

All figures are A$ per pair unless stated.

| Scenario | 1 pair | 10 pairs | 100 pairs |
|---|---|---|---|
| **(i) All-Australia materials, DIY assembly** | Marginal A$100–170. **Cash outlay about A$850–1,050** (whole spools including PA-CF, a 1 m mesh lot, a film roll, Plastazote, Optiflex, Texon and EVA sheets, a cement tin, an eyelet kit and a leather side) | **A$105–170** (most sheets and tins last 10–20 pairs) | **A$90–150** (Leffler club 25–40% off, 20 L cement, Elegoo or bulk TPU) |
| (i-b) The same, with lasting and cementing outsourced in Australia | + A$100–560 (est.; no published rate) → **A$200–730** | + A$100–560 → A$205–730 | Negotiate: no source; maybe award-rate piecework |
| **(ii) China materials + DIY in Australia** | Marginal A$75–125, but the first-pair outlay is still about A$700–950, because Australian sheets and EU mesh are still needed | **A$80–130** | **A$75–125**. China wholesale mesh at a 500 m MOQ costs about A$2.6k (A$26 a pair at 100 pairs), so it is *not* cheaper than EU retail mesh |
| (ii) DIY labour (notional) | 5–10 h × A$28/h (TCF L3) ≈ A$140–280 (est.) | ≈ A$110–220 (est.) | ≈ A$85–170 at 3–6 h (est.) |
| (ii) Printer-hours | 20–55 h per pair (file 07) | 200–550 h | **2,000–5,500 h**: one printer at 16 h/day needs 125–345 days. You need 3–6 printers, or MJF soles |
| **(iii) China OEM full build** (graded lasts, **not per-foot custom**) | Development US$300–600 + sample US$200–500 + express freight ≈ **A$810–1,780** (freight est. A$40–80). Or a customised stock shoe, US$69 ≈ A$107 + freight | Development + 10 samples at US$80–500 ≈ A$170–870 a pair, plus about A$35–60 a pair in freight and A$1k+ fees. Or a MOQ-1 customised stock shoe ≈ A$105 + freight | FOB US$15–35 × 1.2–1.4 low-MOQ premium = A$28–76; plus development and samples US$2–5k (A$31–77 a pair); plus LCL freight and clearance (est. A$4–12 a pair). **Stock outsole: A$63–165. Custom outsole moulds (8 sizes × US$1.4–2.5k): A$236–474.** Duty 0% with a Certificate of Origin, otherwise about 5%. GST 10% |

**Reading the table:**
- At every volume the materials bill for a custom printed shoe is about A$75–170. The OEM route only gets cheaper at 100+ pairs, and only by giving up per-foot customisation.
- The real competitors for one person are Zellerfeld at about A$300 a pair, Australian bespoke at A$1,500–5,500, and custom orthotics at A$500–800. That leaves wide margin for custom pairs, provided the labour and printer time per pair is brought down.

---

## 10. Recommendations

1. **Source in Australia from Leffler for 1–20 pairs.** Board, counters, toe puff, foam, EVA, soling sheets, cement and laces cost A$25–40 a pair, and the Australian premium over China is small and avoids MOQs and waits. Join the Leffler club once you exceed about A$500 a year; it takes 25–40% off.
2. **Import only three things:** plain 95A TPU (Elegoo AU or AliExpress), spacer mesh (Extremtextil, 3–5 m at a time), and TPU hot-melt film (AliExpress or Taobao). Keep each consignment under A$1,000.
3. **Print your own lasts.** Buy one graded stock last, or a 3DShoemaker file, as the base. Do not pay US$295–595 for scan-to-last services, except perhaps one Prevolve last as a fit benchmark.
4. **Skip moulds.** If you want a production tread, price one US$350–500 aluminium tread-sheet mould from Jinjiang and cut the sheet to fit each sole. Otherwise use Leffler or Vibram sheet at A$5–15 a pair.
5. **Do DIY assembly, and train for it.** Shoe School @ Leffler costs A$1,450–2,200. Ask Brendan Dwyer, a Pedorthic Association custom maker, and SoleHeeled for a per-pair "last and cement from supplied parts" quote, as a fallback and to price your own time.
6. **Equipment:** buy generic Chinese lasting pliers, knives and eyelet tools (about 10× cheaper), a used local post-bed machine (about A$2.5k), and use a heat gun or vacuum press first. Buy a Chinese pneumatic sole press (about US$900) only when you reach about 50 pairs a year.
7. **Use China OEM only as a benchmark or a side line.** Order one development sample (about A$800–1,800) to see factory-grade bonding and finishing. A 100-pair stock-outsole run (about A$63–165 a pair) could suit a non-custom "base model", but it is not the custom product.
8. **Throughput is the scaling problem, not materials.** 100 pairs need 2,000–5,500 printer-hours. Plan for several printers, or for outsourced MJF midsoles (see the CNC and print-quote track).

---

## Key takeaways

- The marginal materials for a full custom pair are **A$100–170 from Australia** and **A$75–125 with China filament and films**. **The first-pair cash outlay is about A$850–1,050.**
- Plain 95A TPU from Elegoo AU (A$27.99/kg) already matches AliExpress. Foaming TPU costs about A$185/kg in Australia, 2–3× plain, and I found no China source.
- Leffler in West Melbourne is the Australian backbone. **Spacer mesh and TPU film have no Australian retail source.** Buy them from the EU and China.
- China moulds cost US$350–2,500 per size. With an MOQ of about 1,200 pairs, they are wrong for 1–100 custom pairs.
- China OEM costs about **A$63–165 a pair at 100 pairs with stock outsoles**, but it is not per-foot custom. A sample costs about A$800–1,800.
- Tools show the largest gap: lasting pliers cost **A$200–283 in Australia vs about US$22**, and a sole press **A$3.7–5.4k vs about US$900**.
- Under A$1,000 per consignment there is no duty and the same 10% GST as Australian retail. Over A$1,000, ChAFTA duty is still 0%, but fixed fees run **about A$200–420** per shipment.
- Australian labour is the hidden cost: the TCF Award is **A$26.44–31.30/h**, outsourced lasting and cementing would cost about **A$100–560 a pair (est.)**, and no Australian contract assembler publishes a price.
- Price anchors are Zellerfeld at about A$300, custom orthotics at A$500–800, and Australian bespoke at A$1,500–5,500.

## Open questions

1. **Australian contract assembly rates.** Get quotes from Brendan Dwyer, Pedorthic Association custom makers, SoleHeeled, Post Sole Studio and Shoe School/Leffler for lasting and cementing a pair from supplied parts.
2. **China prices left unsourced** when the search budget ran out:
   - small-quantity (AliExpress or Taobao) prices for mesh, laces, eyelets, collar foam, linings and counter sheet;
   - China foaming TPU (Siraya Air, eSun);
   - AliExpress tool prices;
   - PU or Renia cement prices.
3. **Exact 2026 tariff lines** for 6404, 6406, 4008, 3921 and 6005/6006 after the 1 Jul 2026 nuisance-tariff repeal. Check the ABF Schedule 3 directly.
4. **Small-parcel express rates** for 1–5 kg from China to Australia. The only quote found was for 15 kg.
5. **Whether a China factory would make lasted uppers only** (upper plus strobel on your supplied last or a graded last) for printed soles you fit in Australia. This hybrid could cut labour, but it was not researched.
6. **Measured cut yields**: pairs per Texon, EVA and soling sheet, and mesh per pair. The per-pair figures here are estimates.
7. The Prevolve and CODE last prices do not say whether they cover one last or a pair.

## Sources

All sources are cited inline above. The JSON file holds the full per-row `source_url` list (174 rows).

### Unique source URLs (from JSON, plus FX)

- https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html
- https://www.fxstreet.com/news/australian-dollar-goes-through-065-to-a-13-month-low-202612142218
- https://prevolvefootwear.com/products/custom-engineered-last-minimalist-athletic-footwear
- https://www.codefootwear.com/store/p/standard-minimalist-last-y6jpb-m6x6g
- https://3dshoemaker.com/product/developed-mens-shoe-last/
- https://shop.shoemakercraft.com/products/shoe-last-3d-scan
- https://www.alibaba.com/product-detail/plastic-shoe-last-good-price-women_62571262044.html
- https://www.alibaba.com/product-detail/plastic-shoe-lasts-full-sizes-wholesale_1600078032001.html
- https://www.alibaba.com/showroom/plastic-last-for-shoes.html
- https://shoemakersacademy.com/shoemaking-tools-supplies/
- https://www.etsy.com/listing/4396101968
- https://www.made-in-china.com/manufacturers/shoe-last-machine-price.html
- https://harrietoftheoldsouls.blogspot.com/2010/06/shoe-lasts-australia.html
- https://core-electronics.com.au/bambu-lab-tpu-95a-high-flow-flexibile-filament-with-spool-1kg.html
- https://www.pbtech.com/au/product/INKBAM0008/Bambu-Lab-TPU-95A-HF-Filament---Black-1kg---175mm
- https://core-electronics.com.au/bambu-lab-light-cyan-85a-tpu-filament-with-spool-1kg.html
- https://www.pbtech.com/au/product/INKBAM0167/Bambu-Lab-TPU-85A-Filament---Flesh-with-Reusable-S
- https://www.pbtech.com/au/product/INKBAM0178/Bambu-Lab-TPU-for-AMS-Filament---Gray-with-Reusabl
- https://us.store.bambulab.com/collections/tpu
- https://au.elegoo.com/products/tpu-filament-1-75mm-colored-1kg
- https://phaserfpv.com.au/products/inslogic-tpu-95a-filament-175mm-1kg
- https://au.element14.com/multicomp/mc011461/3d-printer-filament-tpu-1-75mm/dp/3021513
- https://phaserfpv.com.au/products/polymaker-polyflex-tpu95-hf-high-flow-1kg
- https://www.aliexpress.com/item/1005003408692506.html
- https://www.aliexpress.us/item/3256812214391023.html
- https://slickdeals.net/f/18524626-geeetech-95a-tpu-3d-printer-filament-10kg-pack-10x1kg-2-2lbs-spool-1-75mm-94-99
- https://www.aliexpress.com/w/wholesale-tpu-1.75mm-1kg.html
- https://www.3dprintergear.com.au/colorfabb-varioshore-red-tpu-55a-92a-1.75mm
- https://www.3djake.com/colorfabb/varioshore-tpu-blue
- https://www.3djake.com/recreus/filaflex-foamy-natural
- https://store.dremc.com.au/products/phaetus-aeflex-tpu-aero-filament-1kg
- https://leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/rubber-heeling-soling/rubber-soling-sheets/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/eva/
- https://www.algeos.com.au/soling-and-footwear-materials/
- https://www.etsy.com/listing/1143823972
- https://www.extremtextil.de/en/vibram-rubber-sheet-supernewflex-8868-4mm-black.html
- https://www.made-in-china.com/products-search/hot-china-products/Rubber_Soling_Sheet.html
- https://www.tradewheel.com/p/high-density-eva-sole-sheet-for-602264/
- https://www.alibaba.com/product-introduction/Two-Colors-Rubber-Labor-Protection-Shoe_1600369693786.html
- https://www.alibaba.com/product-detail/Custom-EVA-high-elastic-shock-absorption_1600454029825.html
- https://www.globalsources.com/manufacturers/running-shoe-soles.html
- https://shoemakersacademy.com/outsole-design-for-footwear/
- https://www.doingshoes.com/blog/how-much-does-it-cost-to-manufacture-shoes-in-china/
- https://fjshoesmould.en.made-in-china.com/product/cFZTOqzxfPWg/China-Sole-Mold-Customer-Size-Accepted-OEM-Aluminum-Shoe-Outsole-Mold.html
- https://fjshoesmould.en.made-in-china.com/product/gwafkJMZnHhX/China-Jinjiang-Fashion-Sneaker-Outsole-Mould-Ladies-Shoes-Mold-for-Vulcanized-Rubber-Molding-Machine.html
- https://shoemakersacademy.com/outsole-design-for-shoes/
- https://ensun.io/search/rubber-molding/australia
- https://www.extremtextil.de/en/fabrics/spacer-fabrics/3d-mesh
- https://www.extremtextil.de/en/3d-mesh-6mm-inelastic-780g-sqm-black/70539
- https://fabricuk.com/fabrics/1813-3d-spacer-mesh-fabric.html
- https://www.fabricuk.com/fabrics/2161-spacer-airtex-mesh.html
- https://china.org.ru/product/1600550657854
- https://www.alibaba.com/product-introduction/3D-Knitted-Air-Mesh-Fabric-for_60672991525.html
- https://paki.en.alibaba.com/product/1600132485445-801818584/rhombus_polyester_air_mesh_fabric_for_outdoor_backpack.html
- https://theremnantwarehouse.com/3d-honeycomb-sandwich-mesh-red-hot-6171.html
- https://en.yiwugo.com/product/detail/930862938.html
- https://greentpu.m.en.alibaba.com
- https://www.alibaba.com/product-detail/Low-temperature-hotmelt-no-sew-tpu_62178000299.html
- https://farthingalescorsetmakingsupplies.com/products/bemis-fusible-film
- https://www.can-dotape.com/product-category/products/bemis-tapes/sew-free-tapes/
- https://hongyunleather.en.alibaba.com
- https://m.made-in-china.com/hot-china-products/Leather.html
- https://seller.alibaba.com/blogs/2026/southeast-asia/fabric-textile/synthetic-leather-material-selection-guide-alibaba-b2b
- https://www.leffler.com.au/shop/leather/
- https://maclaceleather.com.au/product/chestnut-goat-leather-bargain/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/
- https://davidmorgan.com/products/kangaroo-skin-greased-dyed-black-heavy
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/shoe-bag-repair/fillers-stiffening-board/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/setters/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/adhesives-dyes-waxes/adhesives-solvents/
- https://www.u-buy.com.au/product/G0C0SHJPA-new-listing-barge-all-purpose-cement-2-oz-by-barge
- https://www.acehardware.com/departments/paint-and-supplies/tape-glues-and-adhesives/glues-and-epoxy/17338
- https://andrewmcdonald.com.au/pages/custom-bespoke-made-to-order-shoes
- https://www.josefselway.com/bespoke
- https://wootten.com.au/cordwainer-services/custom-fit-bespoke-footwear/
- https://brendan-dwyer-custom.myshopify.com/
- https://soleheeled.com.au/services/shoe-repair/sole-replacement
- https://www.theclimbingshop.com.au/pages/resole-costs
- https://ourguidelines.ndis.gov.au/would-we-fund-it/assistive-technologies/specialised-footwear
- https://www.dva.gov.au/sites/default/files/2026-10/mgf-fee-schedule_1-nov-2026.pdf
- https://www.ahpa.com.au/pedorthist-custom-makers
- https://www.rippling.com/en-AU/blog/overview-textile-clothing-footwear-and-associated-industries-award-ma000017
- https://www.payscale.com/research/AU/Job=Shoe_Repairer/Hourly_Rate
- https://www.eventbrite.com.au/e/shoe-school-3-day-introduction-to-bootmaking-tickets-1982485001005
- https://www.trybooking.com/au/event/1626897
- https://seller.alibaba.com/blogs/2026/southeast-asia/footwear/low-moq-oem-running-shoes-guide-alibaba-b2b
- https://www.trailrunfootwear.com/blog/shoe-manufacturing-cost-china
- https://shoemakersacademy.com/how-much-does-it-cost-to-build-a-sneaker/
- https://jingsourcing.com/p/china-sneaker-manufacturers/
- https://www.lancishoes.com/blog/top-custom-sneaker-manufacturers-in-china/
- https://www.jianersports.com/odm-sneaker-customized-tt-lc-jian-er-cn-fuj-bsci-best-website-buy-running-oem-mesh-casual-unisex-athletic-sport-shoes-product/
- https://www.lishangzishoes.com/custom-shoe-service/
- https://www.pietrastudio.com/sourcing/products/custom-sneakers-795m
- https://www.alibaba.com/price-comparison/the-running-factory-walker-rd
- https://www.newbuyingagent.com/resources/how-to-source-from-shoe-manufacturers-in-china-moq-lead-time-and-quality-expectations
- https://cosmosourcing.com/blog/how-to-find-shoe-manufacturers-in-vietnam-top-10-footwear-suppliers-and-factories-in-vietnam-list
- https://seller.alibaba.com/blogs/2026/southeast-asia/apparel/southeast-asia-apparel-sourcing-guide-alibaba-b2b
- https://www.callashoes.co.uk/blogs/news/things-i-have-learned-about-dealing-shoe-factory-portugal
- https://wonnda.com/suppliers/treec/
- https://www.poyter.com/pages/private-label-shoe-manufacturer-b2b-uk
- https://zellerfeld.com/products/prentis
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/pliers-pincers/
- https://shoemakersacademy.com/product/footwear-lasting-pliers/
- https://www.ebay.de/itm/166018638438
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/cutting-tools/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/skiving-machine/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/sole-press/
- https://china.org.ru/product/62520672623
- https://www.ebay.com/itm/315625602866
- https://china.org.ru/product/11000000933356
- https://www.alibaba.com/product-introduction/MT-188G-Fully-Automatic-Shoe-Making_1600930354574.html
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/finishing-machines/
- https://www.leffler.com.au/shop/shoecare-repair-orthopaedic/machinery-tools/
- https://leatherworker.net/forum/topic/104466-pfaff-1295-70635-heavy-duty-post-bed-compound-walking-foot-sewing-machine
- https://reach.dog/shop/forsewing/products/pre-owned-juki-plc-1760-double-needle-post-bed-walking-foot-sewing-machine
- https://college-sewing.co.uk/machinery/juki-sewing-machinery/juki-apparel-machinery/juki-post-bed-sewing-machines.html
- https://www.kingmaxsew.com/industrial-sewing-machines/shoes-sewing-machines/roller-foot-post-bed-sewing-machine-for-shoes.html
- https://allbrands.com/categories/807
- https://tandyleather.com/products/tandypro-class-26-sewing-machine
- https://meissnersewing.com/products/juki-du-1181n-walking-foot-industrial-sewing-machine-with-table-and-servo-motor-table-comes-assembled
- https://www.ato.gov.au/businesses-and-organisations/international-tax-for-business/gst-on-imported-goods-and-services/gst-on-low-value-imported-goods
- https://www.abf.gov.au/help-and-support-subsite/FactSheets/buying-internet.pdf
- https://www.abf.gov.au/importing-exporting-and-manufacturing/importing/cost-of-importing-goods/charges/import-processing-charge
- https://www.abf.gov.au/help-and-support-subsite/CustomsNotices/2026-23.pdf
- https://chinapurchasingagent.com/import-tariffs-from-china-to-australia/
- https://www.dhl.com/au-en/home/express/products-and-solutions/products-and-services-overview/customs-services.html
- https://www.fedex.com/fragments/ancillary/en-us/au
- https://www.abf.gov.au/tariff-classification-subsite/files/2012-tariff-classification/chapter-64-goods-2012.pdf
- https://www.abf.gov.au/tariff-classification-subsite/files/2012-tariff-classification/chapter-40-goods-2012.pdf
- https://www.bakermckenzie.com/en/insight/publications/2026/05/australia-budget-bites-nuisance-tariffs-and-trusted-trader-program
- https://www.dfat.gov.au/trade/agreements/in-force/chafta/doing-business-with-china/guide-to-using-chafta-to-export-or-import
- https://www.agriculture.gov.au/biosecurity-trade/import/goods/timber
- https://usadrop.com/aliexpress-standard-shipping/
- https://scm-en.ecer.com/inquiry/167627.html
- https://www.exfreight.com/shipping-from-china-to-australia/
- https://auspost.com.au/disruptions-and-updates/pricing-updates/apr-pricing-update-2026
- https://backinmotion.com.au/blog/article/how-much-does-podiatry-cost-in-australia
- https://www.footpointpodiatry.com.au/about-us/schedule-of-fees/
- https://www.modpodpodiatry.com.au/orthotics/
- https://www.pinnaclesportspodiatry.com.au/fees-2/
- https://www.canningpodiatrycentre.com.au/post/how-much-do-foot-orthotics-cost-in-australia-2026-price-guide
- https://www.podiatry.org.au/news/apoda-advocacy-update-july-2026-239
