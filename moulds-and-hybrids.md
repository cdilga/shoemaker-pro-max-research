# Moulds, cast materials & hybrid construction — beyond pure TPU printing

**Added 21 Dec 2026.** Scope: alternative sole/upper materials and hybrid routes that use moulds, formers or thermoforming made from (or with) your 3D printer. Complements `materials-filament-matrix.md`, `02-uppers-textiles-knitting.md` and `03-printed-uppers-nonplanar.md`. Planning notes are tagged as estimates; product names are examples, not endorsements. **Verify local availability, SDS, shore hardness and current prices before buying.**

## 1. When moulds/forming beat printing

3D printing wins on **graded lattices, one-off geometry and fit**; moulded/formed stock wins on **wet grip, seamless skins, foam economics and proven durability**:

| Need | Better tool | Why |
|---|---|---|
| Outsole tread / wet grip | Rubber sheet (cut & bond) or **cast polyurethane** in a printed mould | Rubber and 60–80A PU out-grip printed TPU when wet; cast PU gives custom lugs + a seamless dense skin. |
| Proven midsole cushioning | **EVA block/sheet** (carved, die-cut, stacked) or cast flexible PU foam | EVA is the benchmark foam for 500–800 km and cheap; foam densities 0.13–0.23 g/cm³ vs solid TPU ~1.1–1.2 g/cm³. |
| Heel counter, toe puff, orthotic shell | **Vacuum thermoformed sheet** (1–2.5 mm PP / TPU / EVA / counter board) over a printed last/former | Thin, stiff, lightweight; 15–30% lighter than moulded equivalents in one industry comparison; common counter board softens on lasting and stiffens on cooling. |
| Midsole unit with shell + foam core | **Thermoformed TPU/PU shell filled with cast PU foam** | Patent-described insole construction: printed/formed shell + cast water-blown PU foam + optional fabric top. |
| Torsion plate / shank | **Wet-layup carbon/glass composite** in a printed split mould or over a printed positive, vacuum bagged | Continuous fibres beat chopped-fibre filament (GPa vs a few GPa) at low mass. |
| Orthotic/footbed/hybrid walker | **EVA / Poron / Plastazote / cork** layers + printed TPU base | Mix materials by function: conformable top cover, resilient EVA, stiff TPU shell, cork for moisture/eco. |
| Upper overlay/panels | **TPU hot-melt laminate + heat press**; printed TPU cage on textile; thermoformed heel cup | Bonded/welded panels avoid stitching holes and delamination at seams. |

## 2. Materials you can cast or form at small scale

| Material | Examples (verify shore locally) | Process / tooling | Strengths | Watch-outs |
|---|---|---|---|---|
| **Two-part cast polyurethane elastomer** | Smooth-On ReoFlex 20/30/40/50, VytaFlex 20–60A, Alumilite Flex 80; generic 60–80A cast PU | Mix A+B, degas (vacuum or pressure pot ~60 psi), pour into printed/silicone mould, demould 1–24 h | Shore range ~20A–80A; good abrasion, tear, wet grip; bonds to roughened TPU/textile if cast against it; pigments | **Isocyanates** in hardener — A1P2 respirator, gloves, ventilation; moisture-sensitive (dry mould, sealed resin); density ~1.05–1.1 g/cm³ (heavier than foam); aromatic PU yellows in UV; degassing needed for bubble-free |
| **Cast flexible PU foam** | Smooth-On FlexFoam-iT! series (6–25), Alumilite Flex-Foam | Pour into sealed mould/thermoformed shell; expands 2–3×; cures in minutes–hours | Low density cushioning, fills complex shells, can bond to fabric placed in the mould | Exotherm + expansion pressure (use PETG/ABS mould, not thin PLA); dry mould; closed vs open cell; compression set/hydrolysis must be tested; same isocyanate PPE |
| **Silicone rubber** | Smooth-On Ecoflex / Skin Flex / Sorta-Clear; tin-cure OOMOO for moulds | Pour into printed master box or mould | Very stretchy, soft 00-20 to ~40A, skin-safe options, great grip pads/cushion pods/fit pads | Poor abrasion/tear for road outsoles; expensive; paints/glues poorly (mechanical interlock); use mainly for **moulds** and non-ground-contact pads |
| **Natural / SBR rubber sheet** | Vibram, Aortha, generic 3 mm soling sheet | Cut/die-cut, abrade, halogenate rubber, contact cement + press; custom vulcanised lugs need metal mould + heat press (outsource) | Best wet grip + abrasion; 3–4 mm replaceable pads | Adhesive prep critical; cutting/dust; custom treads need vulcanisation tooling |
| **EVA block & sheet** | 0.13–0.23 g/cm³ sheets/blocks, 2–10 mm; Asker C ~25–55 | Hot-wire CNC / CNC router / die-cut; laminate sheets with contact cement + press; compression-moulded EVA parts need heated tool | Cheap, light, proven cushioning; easy sanding/shaping; thermoformable for shells/insoles | Compression set/creep at high temp (hot car); UV/heat aging; dust when machining; bonding needs primer/flame treatment |
| **Expanded TPU/PEBA beads (eTPU, Infinergy-like)** | Industrial bead foams | Steam-chest moulding (not DIY); source moulded blanks or sheets | Light + springy + durable | Industrial tooling; bonding surfaces hard to prep |
| **Cork / cork-rubber / cork-latex** | Natural cork sheet 2–8 mm, cork-rubber soling, agglomerated cork | Cut, laminate, heat/pressure form over a last/former; sand | Eco, warm, moisture-tolerant, good for footbeds/walkers; cushioning | Less resilient and can crumble under high shear; seal/protect with TPU film or rubber outsole; thickness/compression set |
| **PU/Poron/Plastazote foams** | Poron (open-cell PU), Plastazote (cross-linked PE), memory foam | Die-cut/thermoform/stack | Orthotic top covers, heel pads, met pads, cushioning inserts | Thickness/compression set; cover against sweat/abrasion |
| **Thermoformable sheet for counters/shells** | PP sheet, TPU sheet, EVA, thermoplastic counter board (cellulose-impregnated), PETG | Heat 130–180°C over printed positive, vacuum/pressure form, cool, trim | Thin stiff heel counters, toe puffs, orthotic shells, cupsole "cups" | Thinning at draw corners (2.0 mm → ~1.3–1.4 mm deep draw); draft/radii needed; not all sheets are moisture-stable |
| **Carbon/glass composite** | 2×2 twill fabric + epoxy, vacuum bag; or pre-made CF/PA plate stock | Wet layup over printed former or in printed split mould; vacuum bag; cure; trim | Highest stiffness/weight for plates, shanks, heel plates | Epoxy sensitisation; sharp fibre edges; dust when cutting (wet-sand, PPE); cure time; mechanical capture inside TPU |
| **Leather / veg-tan / wood / crepe** | Traditional soling & welting | Cut, skive, hand-welt/stitchdown/laminate | Repairable classic walking/office/orthotic shoes, breathable uppers | Weight, wet performance, skill/time; use rubber/PU top-lift |

## 3. Making moulds & formers with your 3D printer

### Printed negative moulds for casting (PU treads, pods, heel blocks)
- **Material:** PETG, ABS/ASA, PC or rigid resin; **not thin PLA** if casting exothermic PU foam or using heat. Print 0.6–0.8 mm nozzle, 0.16–0.24 mm layers; walls 4–8 mm + ribs; solid/top-bottom for pressure.
- **Geometry:** split along a natural part line; 3–5° draft angles; registration keys/cones; bolt bosses/clamps; pour spout + vent; gate into thick sections; round internal edges; include the negative of tread lugs/sipes and a 2–4 mm base skin.
- **Finish:** sand layer lines (wet), filler primer or thin epoxy coat; dry thoroughly; release agent (e.g. Mann Ease Release 200 or manufacturer's). Layer lines transfer to the part — fine for tread underside, sand for visible sidewalls.
- **Casting:** weigh A/B accurately (mix by weight unless 1:1 volume), mix slowly, degas under vacuum 2–3 min **or** cure in a pressure pot ~60 psi; pour in a thin stream; cure per TDS; post-cure if specified. Silicone moulds (platinum/tin) made from a printed master are better for repeated castings (resin/print didn't need to survive demould); 3D-printed rigid moulds suit one-off or short runs and are the industry's rapid-tooling route for polyurethane sole prototypes (Forward AM/BASF: weeks → days vs aluminium).
- **Hybrid over a printed core:** print the graded TPU lattice core with **mechanical undercuts, ribs or perforations**; place it in the open printed mould; cast 60–80A PU (or foam) around it so the outsole skin locks onto the core — the printed lattice supplies cushioning/geometry, the cast PU supplies grip and a sealed skin. Roughen/prime the TPU mating surface; test peel after wet aging + flexing.

### Printed positive formers for thermoforming (lasts, heel counters, orthotic shells)
- Print a hollow former (2–4 mm wall, ribs, 0.5–1 mm air vents, 2–3° draft, no supports on the forming face), sand/epoxy-smooth; mount on a vacuum platen.
- Heat sheet (clamp in frame, oven/heat gun until pliable — PP/counter board ~130–180°C), drape over former, pull vacuum (~0.9 bar typical; pressure forming ~6.9 bar for sharper detail), cool in place, trim with a cut line modelled into the former.
- Works for heel counters, toe puffs, orthotic shells, a TPU/PU shell to fill with cast foam, or an EVA/footbed layer. For the vacuum bed, use a perforated pegboard platen and a shop vac for first tries.
- For a printed **last** used to thermoform or last an upper: PLA/PETG is fine at sheet temperature only briefly if you cool immediately; a more heat-resistant print (ABS/ASA/PC) or a thin aluminium/tooling-epoxy facing is safer for repeated forms.

### Printed masters → silicone moulds
- Print the positive shape, finish/sand, glue into a box, pour silicone (platinum will be inhibited by sulphur/contaminants — clean and seal the print; tin-cure is more forgiving), cut registration keys; cast PU from the silicone. Best when you'll make the same outsole pod/cushion insert more than ~5–10 times.

## 4. Hybrid constructions ranked for a 600 km custom shoe

| # | Construction | How | Best for | Effort / risk |
|---|---|---|---|---|
| 1 | **Printed TPU lattice midsole + replaceable rubber outsole pads + EVA/Poron footbed** | Print midsole/cupsole; cut/bond rubber at heel + forefoot; removable footbed | First durable walking/road shoes; all sizes 9–12 (diagonal fit) | Low–medium; glue prep + wet traction testing |
| 2 | **Printed lattice core + cast-PU outsole skin in a printed mould** | Print core with interlock keys; place in split printed mould; cast 60–80A PU tread/sidewall around it; trim; test peel | Custom tread + premium wet grip without rubber supply; 600 km wear when printed TPU fails | Medium–high; isocyanate PPE, degassing, mould finish, exotherm, peel validation |
| 3 | **EVA carved/stacked midsole + printed TPU outsole/arch + rubber heel/toe pods** | Hot-wire/CNC EVA block or laminate sheets; print TPU tread carrier/support; bond | Fast cushioning experiments, benchmark control vs printed lattice | Medium; EVA dust/mess, creep, delamination between layers |
| 4 | **Thermoformed heel counter / toe puff / orthotic shell over printed last** | Print former; vacuum form 1–2 mm PP/TPU/EVA/counter sheet; bond into upper or footbed | Every shoe: heel hold, toe protection, replaceable orthotic, lightweight shells | Low–medium; start with simple geometry, vent/draft rules |
| 5 | **Thermoformed TPU shell + cast flexible PU foam core (insoles/footbeds)** | Form TPU/PU film shell over printed footbed positive; fill 40% volume with cast PU foam, close with fabric top | Custom insole/orthotic or comfort midsole insert | Medium; foam density/compression set, bonding, isocyanates |
| 6 | **Cork-latex footbed + printed TPU support + rubber outsole + knit/leather upper** | Laminate cork/leather, thermoform cork over last; printed arch/spine | Commuter/walking/orthotic-friendly comfort shoe | Low–medium; seal cork, wet wear, thickness |
| 7 | **Continuous carbon/glass plate wet-laid in printed split mould, encapsulated in TPU** | Lay up fabric in mould, vacuum bag, cure; trim; key into printed midsole pocket | Race/tempo plate or stiff shank after unplated shoe validated | Medium–high; epoxy PPE, sharp edges, edge pressure |
| 8 | Whole cast-PU sole / vulcanised rubber outsole | Industrial tooling or specialist | Production runs | High; density/weight, tooling cost, process control |

**Recommended next experiments (cheap → committed):**
1. **Rubber-pad hybrid** on the existing printed midsole: cut 3 mm rubber heel + forefoot pads, bond with primer + contact cement, wet-ramp test and peel test. This probably gets most of the wet-grip benefit with almost no new tooling.
2. **Printed heel-counter former + vacuum-formed 1.5 mm PP/TPU shell**; thermoform two versions (simple vs winged), check weight, fit, heel hold, creep after 1000 flexes.
3. **Cast-PU outsole pod trial**: print a small split mould for a 60×40 mm tread coupon, cast ReoFlex 40/60 or VytaFlex 40/60 (degassed), compare Shore, abrasion (P80 drum mass loss), wet friction and 25 mm peel against rubber sheet and printed 95A TPU. Only scale to a full sole after the coupon beats both on wet grip and survives cyclic loading.
4. **EVA benchmark core**: carve or stack a 30/23 mm EVA midsole for the same last; it gives a proven control for cushioning tests and a fallback shoe while printed lattices are iterated.
5. **PU-foam-filled TPU insole shell** test coupon: form a 1.5 mm TPU shell, cast flexible foam, cover with 2 mm EVA/fabric; check compression set vs printed lattice insole.

## 5. Costs, tools & safety (indicative, verify locally)

- **Tools:** vacuum chamber + pump (A$100–300) or modified paint pressure pot (~60 psi); digital scale 0.1 g; mixing cups/sticks; release agent; clamps; heat gun/oven; shop vac + pegboard for thermoforming; respirator (A1P2 for isocyanates/solvents), nitrile gloves, eye protection.
- **Materials (indicative):** cast PU trial kit ~US$30–70/kg; flexible foam trial kit ~US$30–70; silicone for a mould ~US$30–80/kg; EVA sheet 5–10 mm ~A$10–30; rubber soling sheet ~A$10–30; cork sheet ~A$10–30; carbon fabric + epoxy ~A$40–120 per plate trial; TPU film ~A$10–30.
- **Safety:** cast PU hardeners are **isocyanates** — respiratory sensitisers; use ventilation/outdoor, gloves, eye protection, never in a bedroom. Foam expansion + exotherm can deform PLA moulds and pressurise sealed moulds (vents!). Epoxy is a sensitiser; carbon dust/edges need wet-sanding + PPE. Vacuum chambers can implode — use rated vessels. Moisture makes PU foam bubble/collapse — dry moulds and sealed resin.

## Sources / further reading
- Smooth-On materials selector & product families (VytaFlex, ReoFlex, FlexFoam-iT!, Ease Release 200): https://www.smooth-on.com/selector/
- Craig Corvin — casting heel blocks in urethane with a two-part mould + pressure pot: https://www.craigcorvin.com/blog/casting-heel-blocks
- Leatherworker.net thread — Alumilite Flex 80 sole + Smooth-On FlexFoam-iT + QuickSet mould (anecdotal): https://leatherworker.net/forum/topic/45575-a-decent-pair-please-critique/page/2/
- FabAcademy moulding & casting notes (compression-moulded EVA, PU midsole, two-part moulds, vacuum degas): https://fabacademy.org/2019/labs/dassault/students/aleza-epstein/assignments/week10/
- Forward AM / BASF — 3D-printed polyurethane moulds for footwear prototypes (weeks → days): https://forward-am.com/use-cases-and-whitepapers/accelerating-footwear-innovation-with-3d-printed-molds/
- Formlabs — low-volume thermoforming with 3D printed moulds (vents, draft angles, runners): https://formlabs.com/white-papers/low-volume-rapid-thermoforming-with-3d-printed-molds/
- FX Footwear — thermoformed vs moulded heel counters (sheet 1.0–2.5 mm, 130–180°C, thinning): https://fxfootwear.com/molded-vs-thermoformed-heel-counters/
- Patent US20050241186 — thermoformed film insole shell + cast flexible PU foam; patent US20150342296A1 — thermoforming footwear method.
