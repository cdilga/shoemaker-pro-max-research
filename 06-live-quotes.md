# 06 — Live instant quotes: Australia vs China vs global marketplaces

Collected 21 Dec 2026, 09:45 to 13:50 AEST, from Sydney NSW 2000, Australia. All 86 attempts are in
`research/06-live-quotes.json`, one row per platform, part, process, material and quantity. Each row
has a status, the price in the currency shown, shipping, lead time, notes, a timestamp and the URL.
The status counts are: quoted 56, not-offered 14, error 6, blocked 4, login-required 4 and
from-price-only 2.

## Method

- Chrome was driven by browser-harness, in a separate, signed-out profile. No accounts were created
  and no personal details were entered. Nothing was ordered.
- The delivery address was always Sydney NSW 2000, Australia. Where a site asked for an email to
  show a price, the platform is recorded as blocked or login-required and skipped.
- Each platform got about 8 minutes. A platform that could not be quoted in that time has an
  `error` row explaining why.
- **Craftcloud.** Quotes came from the public endpoints the Craftcloud web app itself calls
  (`/v5/multi-model-offer` with `currency=AUD, countryCode=AU`), at about 09:45. For each process,
  the table lists the cheapest vendor plus the cheapest Australian vendor. Shipping is the shipping
  price the UI displays. The API also returns a second `price` field about 1.86 times higher; which
  of the two is charged at checkout was not checked.
- **JLC3DP, JLCCNC, PCBWay, Treatstock and SendCutSend.** Quotes were read from each site's own
  instant-quote UI after uploading the files in `research/quote-test-parts/`.
- **"Landed AUD"** is the parts total plus shipping to AU, converted at the rates below. It does
  **not** include GST or import GST. Low-value imports (under A$1,000) are charged 10% GST at
  checkout by overseas marketplaces that are registered for GST. No site showed GST on these quotes
  except Core Electronics, whose prices are GST-inclusive.
- **Part C** is measured from the STL file: 76 × 60 × 45 mm, 15 cm³ (not the 90 mm width in the
  brief).

### FX rates used (AUD per unit)

| Currency | AUD | Source |
|---|---|---|
| USD | 1.548 | open.er-api.com, 20 Dec 2026 (1 USD = 1.548178 AUD); ECB/Frankfurter 18 Dec (1 AUD = 0.64685 USD) |
| CNY | 0.2306 | er-api (1 USD = 6.713517 CNY); Frankfurter (1 AUD = 4.3363 CNY) |
| EUR | 1.655 | ECB/Frankfurter 18 Dec |
| GBP | 1.978 | ECB/Frankfurter 18 Dec |
| NZD | 0.828 | ECB/Frankfurter 18 Dec |

### Flags used in the tables

- **ship = displayed price**: Craftcloud shipping as the UI shows it. This may be lower than what is
  charged at checkout (see the method note).
- **ship est. at qty 1**: the shipping estimate was taken at qty 1, and JLC's widget did not
  re-estimate for larger quantities. Treat landed cost as a lower bound.
- **indicative**: the site's price lagged behind changes to the form, so the number may belong to
  a neighbouring setting.
- **upper bound**: a qty-1 unit price multiplied by qty, because the quantity-discount price was
  not read.
- **no AU shipping**: the vendor does not ship to Australia.
- **n/a (parts X)**: no AU shipping figure was captured, so only the parts total is shown.

## Per-part comparison (sorted by qty, then landed AUD, cheapest first)


### Part A

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 1 | **82.25** | 57.85 AUD | 24.40 | Craftcloud / 3D For Me Studio [US] | FDM TPU / FDM TPU / Medium Hard (Shore A91-A100) / Blue | 6-8 days / est. delivery 2027-01-11 to 2027-01-27 | ship = displayed price |
| 1 | **119.43** | 65.34 USD | 11.81 | JLC3DP / JLC3DP (Shenzhen) [CN] | FDM TPU / TPU Plastic (Grey), no finish | Standard 3 days (build time) / 3-5 business days |  |
| 1 | **223.33** | 207.13 AUD | 16.20 | Craftcloud / N.E. Solution [AU] | FDM TPU / FDM TPU / Medium (Shore A81-A90) / White | 8-9 days / est. delivery 2027-01-04 to 2027-01-08 | ship = displayed price |
| 1 | **519.10** | 414.94 AUD | 104.16 | Craftcloud / 3iD [BE] | MJF/SLS TPU (powder bed) / HP® 3D HR TPU 01 / Standard / Solid Light Gray | 3-4 days / est. delivery 2026-12-29 to 2027-01-01 | ship = displayed price |
| 1 | **n/a (parts 59.95)** | 59.95 AUD | - | Core Electronics 3D printing service / Core Electronics [AU] | FDM (service, fixed price) / unspecified (requirements apply) |  | from-price-only |
| 2 | **130.09** | 51.21 AUD | 78.88 | Craftcloud / 3D-Solutions [BE] | FDM TPU / FDM TPU / Medium Hard (Shore A91-A100) / Orange | 3-7 days / est. delivery 2027-01-07 to 2027-01-18 | ship = displayed price |
| 2 | **220.57** | 130.68 USD | 11.81 | JLC3DP / JLC3DP (Shenzhen) [CN] | FDM TPU / TPU Plastic (Grey), no finish | Standard 3 days (build time) / 3-5 business days | ship est. at qty 1 |
| 2 | **385.00** | 375.00 AUD | 10.00 | Craftcloud / E-Jet 3D Printing [AU] | FDM TPU / FDM TPU / Medium Hard (Shore A91-A100) / Black | 7-10 days / est. delivery 2027-01-04 to 2027-01-11 | ship = displayed price |
| 2 | **931.27** | 827.11 AUD | 104.16 | Craftcloud / 3iD [BE] | MJF/SLS TPU (powder bed) / HP® 3D HR TPU 01 / Standard / Solid Light Gray | 3-4 days / est. delivery 2026-12-29 to 2027-01-01 | ship = displayed price |

### Part B

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 2 | **38.39** | 23.30 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | FDM TPU / TPU Plastic | Standard 3 days (build time) / 10-14 business days | indicative |

### Part C

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 2 | **13.99** | 7.54 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | SLS nylon / 3201PA-F Nylon (grayish black) | Standard 3 days (build time) / 10-14 business days |  |
| 2 | **17.68** | 9.92 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | FDM PA12-CF / PA12-CF | Standard 3 days (build time) / 10-14 business days |  |
| 2 | **18.36** | 10.36 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | MJF PA12 / PA12-HP Nylon, Natural Gray | Standard 3 days (build time) / 10-14 business days |  |
| 2 | **41.57** | 33.57 AUD | 8.00 | Craftcloud / ADDITIVEX3D [AU] | FDM PETG / PETG / Standard / Green | 4-6 days / est. delivery 2026-12-29 to 2027-01-01 | ship = displayed price |
| 2 | **67.63** | 26.97 AUD | 40.66 | Craftcloud / IN3DTEC [CN] | FDM Nylon / FDM Nylon / Standard / Natural | 4-6 days / est. delivery 2026-12-29 to 2027-01-01 | ship = displayed price |
| 2 | **77.27** | 36.61 AUD | 40.66 | Craftcloud / IN3DTEC [CN] | SLS/MJF PA12 / SLS Nylon PA12 / Standard / Dyed Black | 4-6 days / est. delivery 2026-12-29 to 2027-01-01 | ship = displayed price |
| 2 | **199.25** | 169.25 AUD | 30.00 | Craftcloud / 3DXPRESS [AU] | FDM Nylon / FDM Nylon / Standard / White | 3-5 days / est. delivery 2026-12-28 to 2027-01-01 | ship = displayed price |
| 20 | **110.73** | 78.20 AUD | 32.53 | Craftcloud / 3D For Me Studio [US] | FDM PETG / PETG / Standard / Translucent | 6-8 days / est. delivery 2027-01-11 to 2027-01-27 | ship = displayed price |
| 20 | **119.04** | 75.40 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | SLS nylon / 3201PA-F Nylon (grayish black) | Standard 3 days (build time) / 10-14 business days | ship est. at qty 1 |
| 20 | **155.88** | 99.20 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | FDM PA12-CF / PA12-CF | Standard 3 days (build time) / 10-14 business days | ship est. at qty 1 |
| 20 | **162.69** | 103.60 USD | 1.50 | JLC3DP / JLC3DP (Shenzhen) [CN] | MJF PA12 / PA12-HP Nylon, Natural Gray | Standard 3 days (build time) / 10-14 business days | ship est. at qty 1 |
| 20 | **217.19** | 192.79 AUD | 24.40 | Craftcloud / ProtoTi [CN] | SLS/MJF PA12 / SLS Nylon PA12 / Standard / Solid Anthracite | 4-7 days / est. delivery 2026-12-30 to 2027-01-06 | ship = displayed price |
| 20 | **298.58** | 290.58 AUD | 8.00 | Craftcloud / ADDITIVEX3D [AU] | FDM PETG / PETG / Standard / Green | 5-7 days / est. delivery 2026-12-30 to 2027-01-04 | ship = displayed price |

### Part D

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 1 | **13.50** | 0.32 USD | 8.40 | JLC3DP / JLC3DP (Shenzhen) [CN] | SLA resin / 9600 Resin (white), general sanding | Standard 3 days (build time) / 3-5 business days |  |
| 1 | **14.47** | 0.95 USD | 8.40 | JLC3DP / JLC3DP (Shenzhen) [CN] | MJF PA12 / PA12-HP Nylon, Natural Gray | Standard 3 days (build time) / 3-5 business days |  |
| 1 | **15.76** | 4.98 USD | 5.20 | PCBWay / PCBWay (Shenzhen) [CN] | SLA resin / Standard white material (UTR 8360), matte white | 2-3 business days / 5-10 business days (est. delivery 2026-1 |  |
| 1 | **31.16** | 14.93 USD | 5.20 | PCBWay / PCBWay (Shenzhen) [CN] | SLS PA12 / PA12 (SLS), white | 3-4 business days |  |
| 1 | **42.23** | 19.33 USD | 7.95 | Treatstock / Ripley Dynamics [AU] | SLS/MJF nylon powder / Nylon Powders (PA11/PA12, 'All') |  |  |
| 1 | **44.51** | 18.75 USD | 10.00 | Treatstock / MAX 3DPrinting [AU] | SLA/resin / Resin |  |  |
| 1 | **47.27** | 9.86 AUD | 37.41 | Craftcloud / Zelta 3D [SG] | SLS/MJF PA12 / SLS Nylon PA12 / Sandblasted / Painted Black | 7-13 days / est. delivery 2027-01-01 to 2027-01-12 | ship = displayed price |
| 1 | **49.15** | 18.75 USD | 13.00 | Treatstock / Dylan Tang's Artwork [HK] | SLA/resin / Resin |  |  |
| 1 | **72.76** | 17.87 AUD | 54.89 | Craftcloud / Aries Energy [AM Lab] [AE] | SLA standard resin / Standard Resin / Standard / Natural Off-White | 3-5 days / est. delivery 2026-12-30 to 2027-01-05 | ship = displayed price |
| 1 | **89.77** | 12.99 USD | 45.00 | Treatstock / Dongguan New Creation Technology [CN] | SLS/MJF nylon powder / Nylon Powders |  |  |
| 1 | **385.00** | 375.00 AUD | 10.00 | Craftcloud / E-Jet 3D Printing [AU] | SLA standard resin / Standard Resin / Standard / Natural Gray | 3-5 days / est. delivery 2026-12-29 to 2027-01-04 | ship = displayed price |
| 1 | **n/a (parts 19.95)** | 19.95 AUD | - | Core Electronics 3D printing service / Core Electronics [AU] | FDM (service, fixed price) / unspecified |  | from-price-only |
| 10 | **17.96** | 3.20 USD | 8.40 | JLC3DP / JLC3DP (Shenzhen) [CN] | SLA resin / 9600 Resin (white), general sanding | Standard 3 days (build time) / 3-5 business days | ship est. at qty 1 |
| 10 | **19.61** | 7.47 USD | 5.20 | PCBWay / PCBWay (Shenzhen) [CN] | SLS PA12 / PA12 (SLS), white | 3-4 business days | indicative |
| 10 | **27.71** | 9.50 USD | 8.40 | JLC3DP / JLC3DP (Shenzhen) [CN] | MJF PA12 / PA12-HP Nylon, Natural Gray | Standard 3 days (build time) / 3-5 business days | ship est. at qty 1 |
| 10 | **90.27** | 63.30 AUD | 26.97 | Craftcloud / szmake3d [CN] | SLS/MJF PA12 / HP® MJF Nylon PA12 / Standard / Solid Gray | 3-5 days / est. delivery 2026-12-25 to 2026-12-30 | ship = displayed price |
| 10 | **103.96** | 63.30 AUD | 40.66 | Craftcloud / IN3DTEC [CN] | SLA standard resin / Standard Resin / Standard / Natural White | 3-4 days / est. delivery 2026-12-28 to 2026-12-30 | ship = displayed price |
| 10 | **385.00** | 375.00 AUD | 10.00 | Craftcloud / E-Jet 3D Printing [AU] | SLA standard resin / Standard Resin / Standard / Natural Gray | 3-5 days / est. delivery 2026-12-29 to 2027-01-04 | ship = displayed price |
| 100 | **62.54** | 32.00 USD | 8.40 | JLC3DP / JLC3DP (Shenzhen) [CN] | SLA resin / 9600 Resin (white), general sanding | Standard 3 days (build time) / 3-5 business days | ship est. at qty 1 |
| 100 | **137.04** | 58.16 AUD | 78.88 | Craftcloud / 3D-Solutions [BE] | SLA standard resin / Standard Resin / Standard / Natural White | 8-10 days / est. delivery 2027-01-14 to 2027-01-21 | ship = displayed price |
| 100 | **160.06** | 95.00 USD | 8.40 | JLC3DP / JLC3DP (Shenzhen) [CN] | MJF PA12 / PA12-HP Nylon, Natural Gray | Standard 3 days (build time) / 3-5 business days | ship est. at qty 1 |
| 100 | **170.79** | 138.26 AUD | 32.53 | Craftcloud / Amuse 3D [IN] | SLS/MJF PA12 / HP® MJF Nylon PA12 / Standard / Solid Gray | 5-6 days / est. delivery 2026-12-30 to 2027-01-04 | ship = displayed price |
| 100 | **515.34** | 505.34 AUD | 10.00 | Craftcloud / E-Jet 3D Printing [AU] | SLA standard resin / Standard Resin / Standard / Natural Gray | 9-12 days / est. delivery 2027-01-06 to 2027-01-13 | ship = displayed price |
| 100 | **n/a (parts 73.82)** | 47.69 USD | - | PCBWay / PCBWay (Shenzhen) [CN] | SLS PA12 / PA12 (SLS), white | 3-4 business days | indicative |

### Part E

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 1 | **207.37** | 180.40 AUD | 26.97 | Craftcloud / szmake3d [CN] | CNC milling 6061/7075 / Aluminum 6061 (EN AW-6061) / Anodized / Natural Gray | 8-15 days / est. delivery 2027-01-01 to 2027-01-13 | ship = displayed price |
| 1 | **n/a (parts 38.19)** | 24.67 USD | - | JLCCNC / JLCCNC (Shenzhen) [CN] | CNC milling / Aluminum 6061, no surface finish (as machined), ISO 2768-m | Standard 6 days (Expedited 3 d / Economic 11 d also offered) |  |
| 10 | **578.84** | 509.40 AUD | 69.44 | Craftcloud / Arc Precision CNC [IN] | CNC milling 6061/7075 / Aluminum 7075 (EN AW-7075) / Standard (As Machined) / Gray | 15-25 days / est. delivery 2027-01-20 to 2027-02-04 | ship = displayed price |
| 10 | **n/a (parts 229.57)** | 148.30 USD | - | JLCCNC / JLCCNC (Shenzhen) [CN] | CNC milling / Aluminum 6061, no surface finish (as machined), ISO 2768-m | Standard 6 days (Expedited 3 d / Economic 11 d also offered) |  |

### Part F

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 1 | **508.55** | 439.11 AUD | 69.44 | Craftcloud / Arc Precision CNC [IN] | CNC milling 6061/7075 / Aluminum 7075 (EN AW-7075) / Standard (As Machined) / Gray | 15-25 days / est. delivery 2027-01-20 to 2027-02-04 | ship = displayed price |
| 1 | **n/a (parts 142.43)** | 92.01 USD | - | JLCCNC / JLCCNC (Shenzhen) [CN] | CNC milling / Aluminum 6061, bead blasting + natural anodizing (site defau | Standard 6 days (Expedited 3 d / Economic 11 d also offered) |  |

### Part G

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 2 | **n/a (parts 15.23)** | 9.84 USD | - | SendCutSend / SendCutSend [US] | laser cutting / Stainless Steel 304, .060 in (1.52 mm) | ships in 2-4 business days (US) | no AU shipping |
| 2 | **n/a (parts 71.21)** | 46.00 USD | - | SendCutSend / SendCutSend [US] | CNC routed composite / Carbon Fiber .063 in (1.6 mm) | ships in 2-4 business days (US) | no AU shipping |
| 20 | **n/a (parts 152.32)** | 98.40 USD | - | SendCutSend / SendCutSend [US] | laser cutting / Stainless Steel 304, .060 in (1.52 mm) | ships in 2-4 business days (US) | no AU shipping, upper bound |

### Part H

| Qty | Landed AUD | Parts total (orig) | Ship to AU (orig) | Platform / vendor [vendor country] | Process / material | Lead time | Status / notes |
|---|---|---|---|---|---|---|---|
| 10 | **n/a (parts 197.68)** | 127.70 USD | - | SendCutSend / SendCutSend [US] | laser cutting / Acrylic clear .118 in (3 mm) - fallback | ships in 2-4 business days (US) | no AU shipping, upper bound |
| 10 | **n/a (parts 68.27)** | 44.10 USD | - | SendCutSend / SendCutSend [US] | laser cutting / Clear polypropylene sheet 0.030 in (0.76 mm) | ships in 2-4 business days (US) | no AU shipping, upper bound |

### Parts with no instant price

| Part | What happened |
|---|---|
| B (outsole TPU) | Quoted only by JLC3DP. B was not put through Craftcloud in the first pass and was not re-run in the time available. |
| E, F (CNC) | JLCCNC gave part prices. Its quote dialog would not save, so AU shipping was not captured. The US-default shipping shown for E and F together (about 6 kg) was US$74.85. F as-machined is missing, so only the anodized price (US$92.01) is recorded. JLCCNC build-time options for E+F: Expedited US$159.59, Standard US$118.05, Economic US$110.26. |
| G (shank plate DXF) | JLCCNC sheet metal rejects a DXF on its own ("A 3D file must be included") and is quoted by hand in 2 to 4 hours. SendCutSend priced it: 304 SS 0.060" (1.52 mm) US$4.92 each; carbon fibre 0.063" US$23.00 and 0.079" US$25.28; 4130 0.063" US$11.20. Its spring steel comes only in 0.015" (0.38 mm), so 1.5 mm spring steel is not offered. **SendCutSend ships to the US and Canada only.** |
| H (vamp panel DXF) | Only SendCutSend priced it, with no AU shipping. Per piece: acrylic 3 mm US$12.77, clear PP 0.76 mm US$4.41, Mylar 0.010" US$9.11, nitrile 1.6 mm US$10.36, neoprene US$14.98. Ponoko and OSH Cut were not reached in the time available (error rows). |

## Platform coverage

| # | Platform (owner country) | Result | Parts | Why / notes |
|---|---|---|---|---|
| 1 | Craftcloud (DE marketplace) | quoted | A, C, D, E, F | No login needed. Prices are in AUD, shipping to AU is shown and GST is not. No AU vendor offers powder-bed PA12, powder-bed TPU or CNC. |
| 2 | JLC3DP (CN) | quoted | A, B, C, D | No login needed. Prices are in USD with UPS or Global Standard shipping to AU. No MJF/SLS TPU and no PETG. No minimum order fee seen. |
| 3 | JLCCNC (CN) | quoted (parts only) | E, F | AU shipping not captured. Sheet metal (G) needs a 3D file and manual quoting. |
| 4 | PCBWay (CN) | quoted, partly indicative | D | Shows "VAT and freight excluded", and the pre-quote is subject to manual review. AU shipping: Global Direct US$5.20, China Post US$7.09, FedEx US$20.32, DHL US$25.89. A and E not finished. |
| 5 | Treatstock (US marketplace) | quoted | D (q1) | Location set to Sydney. Shows AU vendors (Gold Coast, West Ryde). A US$12.99 minimum was seen. Could not remove files from the multi-file cart, so A and C were not quoted. |
| 6 | Xometry (US) | login-required | – | An email modal appears after upload, before any price. |
| 7 | Hubs / Protolabs Network (NL/US) | login-required | – | Asks for an email or sign-in after the export-control question. Its FAQ says AU customs duties are not covered. |
| 8 | RapidDirect (CN) | login-required | – | "Create an account to continue". |
| 8 | Unionfab, Justway, WeNext (CN) | blocked | – | Their `/quote` URLs returned 404, and no other instant-quote entry point was found in the time box. Unionfab does appear as a vendor inside Craftcloud. |
| 9 | Core Electronics (AU) | from-price-only | A, D | Fixed service SKUs: Small (<200 g) A$19.95 and Large (<1000 g) A$59.95, both GST-inclusive and both out of stock. |
| 9 | Forge Labs (AU) | not-offered | – | Contact form only. |
| 9 | Siddament (AU) | not-offered | – | Sells filament only; no print service. |
| 9 | Officeworks (AU) | not-offered | – | The 3D-printing service page no longer exists. |
| 9 | O'Brien Engineering (AU, laser/CNC) | login-required | – | The instant-quote page is an empty frame unless logged in. Closed until 13 Jan 2027. |
| 9 | Laser Cutting Experts (vercel.app) | error, legitimacy unverified | – | The vercel.app site is an SEO landing page that points to `laser-cutting-experts.tempustools.com`, whose quote tool stuck on "Loading store settings…". The site claims Botany NSW, 02 8105 6269 and lasercuttingexperts.com.au, but shows no ABN. Do not rely on it until an ABN is checked. |
| 10 | SendCutSend (US) | quoted, no AU shipping | G, H | Prices are qty-1 list prices. Ships to the US and Canada only. |
| 10 | Ponoko (NZ/US), OSH Cut (US) | error (not reached) | – | Out of time. |
| 11 | Shapeways, Sculpteo, i.materialise | not attempted | – | Out of time. |

## Observations

**Minimum order fees and floors**
- **E-Jet (AU) on Craftcloud** charges a flat **A$375** for qty 1 and qty 10 of the 1.8 cm³ clip, and A$375 for 2 midsoles. This looks like a minimum order value, not a per-part price.
- **Treatstock** showed a **US$12.99 minimum** per order line (Dongguan New Creation).
- **PCBWay** SLS PA12 cost more at qty 1 (US$14.93) than at qty 10 (US$7.47). That points to a per-line minimum, or to the form lag noted above.
- **JLC3DP** showed no minimum: a single resin clip cost US$0.32. JLC's low prices for tiny parts come from this lack of a floor.

**Shipping traps**
- **Shipping can cost more than the parts.**
  - JLC3DP: a single US$0.32 resin clip costs US$8.40 by UPS to AU.
  - Craftcloud, overseas vendors: A$24 to A$104 per order. 3iD Belgium charges A$104.16, and 3D-Solutions Belgium A$78.88.
  - Craftcloud, AU vendors: A$8 to A$30.
- **Combine parts into one order.** JLC3DP quoted A, B, C and D together (1.16 kg) at US$17.74 by UPS, about the same as two separate small shipments.
- **Craftcloud shipping is ambiguous.** The API returns two shipping figures, the displayed one and a `price` field about 1.86 times higher. The tables use the displayed one.
- **SendCutSend** does not ship to Australia (US and Canada only), so its G and H prices only work with a freight forwarder.
- **Hubs** says AU import duties are not covered.
- **JLC's shipping widget** did not re-estimate when qty went up. The qty-20 and qty-100 landed figures are lower bounds.

**DFM flags**
- JLC3DP gave Part B (FDM TPU outsole) a "Printing risk" warning, most likely because of thin features in flexible material.
- **Part C** is 76 × 60 × 45 mm in the STL, so check its scale before ordering.
- No platform offered **1.5 mm spring steel**. SendCutSend spring steel stops at 0.38 mm, so 304 SS 1.52 mm or carbon fibre 1.6 to 2.0 mm are the options with an instant price.

**Gap between AU and China** (landed AUD, cheapest AU vendor vs cheapest Chinese vendor; similar processes but not always the same one)
- A q1, FDM TPU: N.E. Solution A$223.33 vs JLC3DP A$119.43, so AU is **+87%**. The cheapest option overall was a US vendor at A$82.25.
- C q2: ADDITIVEX3D PETG A$41.57 vs JLC3DP SLS nylon A$13.99, **+197%**. With FDM nylon on both sides it is 3DXPRESS A$199.25 vs IN3DTEC A$67.63, **+195%**.
- C q20: ADDITIVEX3D PETG A$298.58 vs JLC3DP SLS A$119.04, **+151%**.
- D q1, nylon powder: Ripley Dynamics A$42.23 (on Treatstock) vs JLC3DP MJF A$14.47, **+192%**.
- D q1, resin: MAX 3DPrinting A$44.51 vs JLC3DP A$13.50, **+230%**.
- D q100, resin: E-Jet A$515.34 vs JLC3DP A$62.54, **+724%**.
- CNC (E, F): no AU instant-quote CNC was found on Craftcloud or by web search. O'Brien needs a login and is closed until 13 Jan 2027. Every CNC price came from CN or IN.

## Key takeaways

1. **For printed prototype parts, use JLC3DP.** A typical shoe set landed in AUD before GST:
   - C (heel counter, SLS nylon, ×2): A$14.
   - D (clip, resin or MJF, ×1): A$13 to A$15.
   - B (outsole, TPU, ×2): A$38.
   - A (midsole, FDM TPU): A$119.

   Put everything in one order to share the shipping.
2. **The cheapest midsole was a US FDM vendor on Craftcloud**, at A$82 for one. Powder-bed TPU (MJF/SLS) only came from 3iD in Belgium at A$519 for one, and no Chinese service on these platforms offered it. FDM TPU is the realistic midsole route, at roughly A$80 to A$120 a pair-half.
3. **AU instant-quote services cost about 1.5 to 3 times the China landed price** for printing, and far more at volume (E-Jet's floor). No AU vendor offers PA12 powder, TPU powder or CNC through an instant quote. AU vendors win only on speed, with 4 to 9 day delivery.
4. **For CNC, use JLCCNC.** Part E cost US$24.67 at qty 1 and US$14.83 each at qty 10; Part F anodized cost US$92.01. Add roughly US$75 of freight for both parts (the US-default figure; AU freight was not captured). Craftcloud CNC landed at A$207 to A$579.
5. **Sheet parts (G, H) have no workable instant quote for AU yet.** SendCutSend's prices are low (304 SS shank US$4.92 each) but it does not ship here. Next step: get a JLCCNC sheet-metal manual quote (needs a STEP file) or try Ponoko or OSH Cut.
6. **Western marketplaces gate prices behind an email address.** Xometry and Hubs wanted an email, and RapidDirect wanted an account, before showing any price, so they are absent from these tables.
7. **Add GST before comparing with AU prices.** Landed figures exclude GST, and imports from GST-registered marketplaces will add 10% at checkout.
