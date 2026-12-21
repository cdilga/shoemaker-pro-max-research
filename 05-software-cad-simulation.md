# 05 — Software & Simulation: foot scan → last → graded lattice sole → FEA → multi-material 3MF

**Track:** CAD pipeline, lattice/metamaterial design, force simulation/FEA
**Researched:** 21 Dec 2026 (web-verified where cited; prices USD/EUR ex-tax unless noted; "⚠" = unverified or my engineering estimate)

---

## 1. Bottom line (read this first)

- **No off-the-shelf tool does "foot scan + pressure map → custom last → graded multi-material lattice sole → validated FEA" for one person on a budget.** Footwear CAD suites (Shoemaster, Icad3D+, Romans CAD) are quote-only, pattern/upper-oriented, and built for factories. Lattice tools (nTop, Carbon Design Engine) are either enterprise-priced or brand-only. The open-source footwear projects are early-stage. **Plan to build a thin Python pipeline that glues free tools together.**
- **Recommended stack (free, scriptable, commercial-safe):** CloudCompare + PyMeshLab (scan cleanup) → **Blender 5.x + Python** (last morphing and zone bodies, plus Geometry Nodes SDF grids for lattices) → **Python implicit/SDF lattice generator** (numpy + scikit-image marching cubes) → **PrePoMax 2.4 / CalculiX** (hyperelastic/hyperfoam FEA) → **OrcaSlicer / Bambu Studio** with per-zone modifiers and multi-part 3MF.
- **For an MVP, start "slicer-native":** model solid zone bodies (outsole, heel unit, forefoot, medial post, plate) and let the slicer fill each one with gyroid/TPMS-D infill at a per-zone density and filament. It prints reliably in TPU, takes hours to set up rather than weeks, and makes it easier to separate print problems from design problems. Move to explicit graded lattices once the coupon test data exists.
- **Simulate homogenised, not full-resolution.** A full gyroid midsole mesh runs to tens of millions of elements and is impractical on a desktop. Homogenise each lattice cell type to an equivalent hyperfoam material, calibrated against **your own printed coupons**, and run the whole-sole model on that. Then sub-model a small 3×3×3-cell patch at full resolution to check local strains.
- **Measured coupon data is worth more than any material model.** Printed TPU is anisotropic, and its properties depend on print temperature, flow and line width. Build a lookup table of stiffness, energy return and fatigue drift against density × pattern × filament × orientation from compression tests, and let that drive design. FEA then interpolates between tested points.
- **600 km ≈ 250k compressions per shoe when running** (about 1.2 m per step, alternating feet) and **≈ 430k per shoe when walking** (about 0.7 m per step) ⚠ (my arithmetic). That gives a cyclic fatigue test target of roughly 250–450k cycles at representative load, or about 35–60 h per coupon at 2 Hz.

---

## 2. Pipeline overview

```
Foot scan (STL/OBJ/PLY) ─┐
Pressure map (CSV grid) ─┼─► [1] Clean + align ─► [2] Last (template morph + allowances)
Hand measurements ───────┘                          │
                                                    ▼
                [3] Sole envelope (footbed = last bottom; outline; stack/drop; rocker)
                                                    ▼
                [4] Zone + field definition (pressure → target stiffness → density field)
                                                    ▼
                [5] Lattice generation (slicer infill OR explicit TPMS/strut lattice)
                                                    ▼
                [6] FEA loop (homogenised hyperfoam; foot-shaped indenter; walk/run loads)
                        ▲                           │
                        └──── adjust field ◄────────┘  (3–5 iterations)
                                                    ▼
                [7] Export multi-part 3MF (one body per filament) → slicer → print
                                                    ▼
                [8] Validate: coupon + whole-sole compression, rebound, drop, cyclic fatigue
```

---

## 3. Scan processing and CAD tools

### 3.1 General-purpose tools

| Tool | Role in this project | Cost / licence (Dec 2026) | Verdict |
|---|---|---|---|
| **CloudCompare** | Point-cloud/mesh registration, cleanup, cloud-to-mesh distance (compare scan vs last, or left vs right foot; check last fit) | Free, GPL | **Use.** Best free tool for scan QA and fit-deviation heat maps. |
| **MeshLab / PyMeshLab** | Poisson reconstruction, hole filling, decimation, smoothing; scriptable from Python | Free, GPL | **Use** (PyMeshLab in the pipeline). |
| **Blender 5.x** | Last morphing (Shrinkwrap, Lattice/Mesh Deform, sculpt), remesh, zone bodies, Python (`bpy`) automation. **Blender 5.0 (Nov 2025) added volume-grid/SDF nodes to Geometry Nodes** (Mesh→SDF Grid, SDF Boolean, SDF Offset/Fillet, about 27 new nodes, now out of experimental) — useful for shelling, offsets and lattice booleans | Free, GPL | **Core tool.** Organic-mesh friendly, scriptable, and the SDF nodes make it a viable lattice host. |
| Blender add-ons | **OrthOpen** (free, open source orthosis-design add-on, OTA3D); **GoldFlow Insole Designer** (paid; STL/OBJ scan import, arch/heel-cup/heel-raise controls, uses trimesh); **OmniLast** (paid parametric last asset); **SoleShapper** (free procedural sole); **Anthromod Lattice Generator** (paid GN lattice node groups, supports the new SDF grid nodes); **threemf-io** (multi-material 3MF export with filament painting) | Free–tens of USD | GoldFlow and OmniLast are cheap shortcuts for a template last and insole. OrthOpen is worth studying. |
| **Autodesk Fusion** | Parametric solids, plates and jigs; Volumetric Lattice (requires the **Design Extension**; one lattice per component; additive setups only); Simulation Extension (nonlinear static; pricing opaque, tokens for cloud solves) | Personal: free, **non-commercial**, simulation and extensions restricted. Commercial: US$680/yr launch offer (regular US$1,150), US$85/mo | Good for rigid parts (plates, test fixtures). Poor for organic lasts. The Personal licence is out if you sell. |
| **SOLIDWORKS for Makers** | Parametric CAD | US$48/yr or US$15/mo, non-commercial | Cheap, but weak on meshes and lattices. Skip unless you already know it. |
| **Rhino 8/9 + Grasshopper** | NURBS + mesh + SubD; Grasshopper visual scripting; the plugin ecosystem is the main draw | Perpetual. Rhino 8 commercial about €995 (FR page); Rhino 9 promo €395 (DE page, to 1 Mar 2027); edu about €195 | **Best paid option for footwear geometry.** One-off cost, and the industry uses it for soles. |
| GH plugins | **Crystallon** (free, open source lattice clusters; V2.0 from 2019, targets Rhino 6/7; exports beams to Abaqus/CalculiX); **Karamba3D** (beam/shell FEA, paid); **Millipede** (free topology optimisation and isosurfaces, ageing); **LunchBox** (panelling/utilities); **Dendro** (OpenVDB volumes) | Mostly free | Crystallon and Dendro cover strut and volume lattices. Expect breakage on Rhino 8/9 ⚠. |
| **FreeCAD 1.0/1.1** | Parametric jigs and fixtures; FEM workbench → CalculiX (1.0 added 2D/axisymmetric, rigid-body constraints, kinematic hardening; 1.1 adds VTK export) | Free | Fine for fixtures. Weak for organic shapes. Use PrePoMax for FEA instead. |
| **Onshape** | Browser parametric CAD | Free plan = **all documents public** | Only if you're happy publishing designs. |
| **nTop (nTopology)** | Field-driven implicit modelling: graded lattices, TPMS, pressure/scalar fields → density, **homogenisation block (21-term Cij)**, 3MF beam-lattice export (beam lattices only; TPMS must go out as mesh) | Quote-only. Third-party listings say "from US$1,500/seat/yr" ⚠ (likely a floor). Free for students and educators only | **The best tool for this exact job**, if budget and commercial licensing allow. |
| Ansys Discovery/SpaceClaim, Abaqus/CAE, Creo, Siemens NX | Enterprise CAD/CAE | US$10k+/yr ⚠. **Ansys Student**: 128k nodes, education only. **Abaqus Learning Edition**: 1,000 nodes, non-commercial | Not justified for a solo maker. The free editions are too small or too restricted to matter for whole-sole work. |

### 3.2 Footwear-specific CAD

| Tool | What it is | Price | Fit for this project |
|---|---|---|---|
| **Shoemaster** (Torielli) | 2D pattern design and grading, 3D last flattening, 3D design | Quote only | Upper patterns; overkill otherwise. |
| **Icad3D+ / Icad Universe** (INESCOP, Elda, Spain) | Last editing (Icad Last), 3D sole/upper design, Substance integration | Quote only ("on request") | Professional last editing. Worth a demo if lasts become the bottleneck. |
| **Romans CAD** | 2D/3D shoe design and pattern CAD | Quote only | Upper-pattern focus. |
| **Delcam CRISPIN** (LastMaker, ShoeMaker, SoleEngineer) | Historic last/sole CAD (Delcam acquired by Autodesk in 2014) | Legacy; current status unclear ⚠ | Avoid as a new purchase. |
| **3DShoemaker** | Last and shoe CAD | Quote ⚠ | Alternative to Icad. |
| **Carbon Design Engine / Custom Production Software** | Lattice tuning for midsoles and insoles; maps scan/pressure data to custom lattices; used for adidas 4DFWD and Climacool (May 2025) | Brand partners on Carbon DLS printers only | Not accessible. Useful as the benchmark workflow. |
| **Synopsys Simpleware** | Image/scan → lattice (Footprint 3D used it for SLS TPU midsoles) | Enterprise | Reference only. |

### 3.3 Open-source footwear and orthotic projects

- **OpenShoeDesigner** (SourceForge, GPLv3): upper design projected onto a last-fitted deformed coordinate system. Its own page calls it "pretty useless in the current state", but the coordinate-mapping idea is worth borrowing for printed uppers.
- **OrthOpen** (GitHub, OTA3D): Blender add-on for orthoses. It's the closest open template for scan → orthotic geometry.
- **Gyrobot Gensole**: web tool that shapes the insole top surface to a foot scan (older).
- **other-realm/oshoe** (GitHub): documentation on automating custom orthotic shoe manufacture. Not code.
- **Academic parametric lasts**: MATEC 2019 parametric last system from measured last features, and automatic parametric shoe-last CAD construction papers. These are good algorithm references for a template-morph last generator.
- **Gap:** I found no open-source end-to-end foot-scan → last → sole pipeline. Writing that glue is the core IP of this project.

---

## 4. Lattice generation

### 4.1 Slicer infill vs true lattices

| Approach | Examples | Pros | Cons |
|---|---|---|---|
| **Slicer infill + modifiers** | OrcaSlicer: Gyroid, **TPMS-D**, **TPMS-FK**, 3D Honeycomb, Honeycomb, Lightning, Cubic, plus multiline infill. PrusaSlicer/Bambu Studio: similar sets | Zero modelling. Continuous, printer-optimised TPU toolpaths. Per-zone density and filament through modifier meshes or split parts | Density is **piecewise-constant per modifier**, not continuous. No skin/lattice fusion control. Hard to simulate. Bambu Studio has **no painted infill** or slope-based variable infill. Height-range modifiers sometimes silently fail to apply infill (forum reports), so always check the slice preview |
| **Explicit implicit/SDF lattice** | nTop; Python SDF + marching cubes; Blender 5 SDF grids; Fusion Volumetric Lattice; MSLattice (MATLAB, free for research); **ASLI** (open source graded TPMS infiller) | Continuous grading (wall thickness, cell size, hybrid TPMS). Geometry you own, mesh and simulate | Heavy meshes (often 5–50 M triangles). Slicer must print thin walls as perimeters. More design effort |
| **Strut/beam lattice** | Crystallon, IntraLattice (GH, older), nTop beams, Python (microgen) | Easy to make anisotropic or auxetic (re-entrant, chiral). Beam FEA is cheap | In FDM TPU, struts are bridges and overhangs: nodes blob, thin struts under-extrude. More fatigue-sensitive at nodes ⚠ |

**Practical FDM-TPU rules** (⚠ engineering judgement, validate with coupons):
- Prefer **TPMS sheet lattices** (gyroid, Schwarz-D) over struts. They are self-supporting, have no isolated nodes, and spread stress more evenly. The IJB 2021 midsole study found a diamond lattice gave the most uniform stress.
- Set **wall thickness to a whole number of extrusion widths** (for example 0.9 or 1.35 mm at a 0.45 mm line). The slicer then prints each wall as 2–3 perimeters instead of gap-fill. Cell sizes of roughly 8–15 mm suit midsoles.
- Grade by **wall thickness**, which changes relative density smoothly, rather than by cell size, which changes the topology at transitions.
- **Avoid Lightning infill for cushioning.** It only supports top skins and gives no through-thickness load path.
- **Anisotropy:** the z (layer) direction is weakest in tension and peel. Cushioning loads mostly compress along z, which is favourable, but shear at the forefoot during push-off loads layer interfaces.

### 4.2 Turning pressure and durometer maps into density fields

No published study I found converts a measured pressure map directly into a per-cell lattice density and then validates it. The closest work is gradient-lattice insoles (Adv. Mech. Eng. 2023: a non-uniform full-contact lattice reduced peak pressure most), the Fashion & Textiles 2024 three-density Voronoi midsoles, and an Oxford pressure-guided lattice/sensor co-optimisation. Proposed algorithm:

1. **Register** the 2D pressure grid (Footscan, insole sensors and similar) to the sole outline using landmarks: heel centre, MTH1, MTH5, hallux, and the 2nd toe axis. Use an affine or thin-plate-spline warp, then smooth with a Gaussian of about 5–10 mm.
2. **Choose the design intent per region.** "Equalise peaks" softens high-pressure zones. "Increase contact area" stiffens the arch/midfoot relative to its current load. Frontiers 2024 (auxetic TPU soles) found that **contact area in all regions correlated with comfort**, and peak pressure only in specific regions.
3. **Convert to a target local stiffness.** E_req(x) ≈ p_design(x) · h(x) / δ_target, where h is local lattice height and δ_target the allowed compression at peak (for example 25–40% strain before densification ⚠).
4. **Invert the lattice scaling law.** E*/E_s = C·ρⁿ, with n ≈ 2 for bending-dominated cells (gyroid is roughly 2–2.5 ⚠) and n ≈ 1 for stretch-dominated cells. Solve ρ = (E_req/(C·E_s))^(1/n). It's better to **interpolate your measured coupon table** than to trust a published C and n.
5. **Clamp** to the printable range (for example 12–45% relative density ⚠). Add a through-thickness gradient: denser near skins for bonding and stability, softer in the core.
6. **Iterate.** The pressure map was measured in a different shoe, and the new sole redistributes pressure. Re-measure with the printed prototype and update.

### 4.3 Overprinting TPU lattices on solid TPU, and multi-material interfaces

- TPU-to-TPU of different Shore hardness usually fuses well chemically ⚠ (same polymer family). The failure mode is **stress concentration at an abrupt stiffness step**, not poor adhesion. Use an interface zone of 2–3 mm with interpenetrating geometry or a density ramp. Cura has an "interlocking structure" feature for dual-material parts, and OrcaSlicer has a port of it ⚠ (verify the setting names).
- Keep the lattice-to-skin junction as a **fillet** (SDF Fillet in Blender 5, or smooth-min in a Python SDF) to cut peel stress at wall roots.
- **Foamed TPU** (active-foaming filaments) adds another grading lever, since density depends on nozzle temperature. Each temperature setting needs its own coupon calibration and its own material card in FEA.
- Export rule: **one closed body per filament, all sharing a single origin, in one 3MF object as separate parts.** Bambu Studio and OrcaSlicer then let you assign a filament and settings per part. The 3MF materials extension (per-triangle `pid`/`pindex`) works through lib3mf's Python bindings (BSD licence). nTop exports 3MF beam lattices only; TPMS must go out as mesh.

---

## 5. Simulation and FEA

### 5.1 Solver options

| Solver | Hyperelastic / foam | Viscoelastic / hysteresis | Explicit dynamics | Cost | Verdict |
|---|---|---|---|---|---|
| **CalculiX** (via **PrePoMax 2.4.0**, Oct 2025; source on GitLab) | `*HYPERELASTIC`: Neo-Hooke, Mooney-Rivlin, Yeoh, Ogden N=1–3, Arruda-Boyce, (reduced) polynomial. `*HYPERFOAM` N≤3 (example card in the docs) | Limited: no Prony series coupled to hyperelasticity ⚠ (verify) | Basic dynamics only | Free | **Primary free solver.** Implicit nonlinear static with contact is enough for stiffness and pressure distribution. |
| **FEBio** | Ogden, Mooney-Rivlin, uncoupled/coupled foams, rich biomech library | Yes (viscoelastic, biphasic) | Implicit dynamics | Free | **Best free tool for foot soft-tissue + sole contact** (Lankheet used FEBio for a simplified plantar-pressure foot model). Weaker CAD/meshing front-end. |
| **OpenRadioss** | Foam laws, hyperelastic | Yes | **Yes**: open source explicit solver | Free | For drop/impact and energy-return studies ⚠ (steeper learning curve). |
| **Code_Aster** (salome_meca) | Hyperelastic (limited set) | Some | Limited | Free | Powerful but steep. Not first choice. |
| **Elmer** | Weak for large-strain contact | — | — | Free | Skip for this use. |
| **OpenFOAM** | CFD only | — | — | Free | Irrelevant to cushioning. Maybe later for upper breathability/thermal work. |
| **Abaqus** (Standard/Explicit) | Full set, including **Hyperfoam** (Ogden–Storåkers), Mullins | Prony, PRF | Yes | Enterprise. Learning Edition capped at 1,000 nodes | Gold standard; most footwear papers use it. LE is too small. |
| **Ansys Mechanical / LS-DYNA** | Full | Full | Yes (LS-DYNA) | Enterprise. Student 128k nodes, education only | Good if you have access. |
| **SOLIDWORKS Simulation Premium / Fusion Simulation Ext.** | Mooney-Rivlin/Ogden (SW Premium); nonlinear static (Fusion) | Limited | Fusion event simulation ⚠ | US$ thousands/yr | Convenient, not cost-effective for this. |

### 5.2 Material models

| Material | Recommended model | Data needed | Notes |
|---|---|---|---|
| Solid printed TPU (85A–98A; outsole, skins, plate) | Ogden N=2–3 or Yeoh. Nearly incompressible (ν ≈ 0.48–0.49 ⚠) | Uniaxial compression and tension (+ planar if possible) on **printed** specimens in the print orientation | Printed TPU is **anisotropic** (UHU study fitted Ogden/Mooney-Rivlin well but behaviour depends on orientation). Mooney-Rivlin under-predicts beyond about 100% strain ⚠. |
| Homogenised lattice / foamed TPU / EVA-like foam | **Hyperfoam** (Ogden–Storåkers), ν_eff ≈ 0–0.1 | Uniaxial compression of coupons to about 70% strain, plus volumetric/lateral data if possible | Verdejo & Mills (2004) for EVA vs heel pad: initial shear modulus about 1050 kPa (foam) vs 100 kPa (heel pad); Ogden exponent 4 (foam) vs 30 (heel pad). |
| Rate dependence / energy return | Prony series (viscoelastic) over the hyperelastic base | Cyclic compression at 2–3 strain rates, or DMA | Needed to predict **hysteresis loss / energy return**. Free solvers are weak here, so measure it instead. |
| First-cycle softening | Mullins (Ogden–Roxburgh) | First 5–10 load cycles | TPU lattices show strong Mullins softening (HIT 2016 TPU lattice study). **Pre-condition coupons and soles before measuring.** |
| Foot soft tissue | Ogden N=1–2 (heel pad) over rigid bones, or a rigid scanned-foot indenter | Literature | Peak plantar pressure predictions are only moderately sensitive to tissue properties but **highly sensitive to foot orientation** (PMC5845092). Get the strike angle right. |

### 5.3 Meshing lattices: four strategies

| Strategy | Element count (whole midsole) ⚠ | Captures | Use for |
|---|---|---|---|
| **Full-resolution solid** (tets/hex on the TPMS walls, at least 2–3 elements through thickness) | about 10–50 M; hours to days; 128–512 GB RAM | Local strain, buckling, self-contact, densification | Only for 3×3×3-cell **sub-models** |
| **Shell elements** on the TPMS mid-surface | about 0.5–3 M | Wall bending and buckling; cheaper | Mid-fidelity checks of one zone |
| **Beam elements** (strut lattices; Crystallon → CalculiX/Abaqus; Karamba3D) | about 0.1–1 M | Global stiffness for strut lattices. Misses node blobs, densification, contact | Quick auxetic/strut screening |
| **Homogenised continuum** (RVE → equivalent material, graded per element) | about 0.1–0.5 M | Global deflection and pressure distribution | **Main design loop** |

Homogenisation facts:
- A **3×3×3-cell RVE** met a 3% convergence criterion at 40% relative density.
- TPMS homogenised stiffness is nearly isotropic (**<0.18% directional variation**), while strut lattices vary by **up to 51%**.
- Periodic boundary conditions are standard.
- nTop's Homogenize block applies 6 unit strains and returns the 21-term Cij, exportable to Ansys/Abaqus. It is **linear and assumes uniform periodic lattices**, so graded lattices and large strains need a hyperfoam fit to RVE (or coupon) compression curves at several densities, interpolated across density.

### 5.4 Loads, boundary conditions and analysis type

- **Indenter:** use the scanned foot as a rigid shell, or a rigid "bone" core plus a 10–20 mm Ogden heel pad for realistic heel-pad interaction. Use frictional contact with μ ≈ 0.5–0.8 ⚠ against the sole. Fix the outsole on a rigid ground plane, also frictional.
- **Load cases** (body weight = BW; ⚠ typical literature ranges):
  - Walking heel strike: about 1.1–1.3 BW at about 15–25° heel-strike angle.
  - Running rearfoot impact peak: about 1.5–2.5 BW.
  - Running active peak: about 2.5–3 BW, centred under the metatarsal heads at push-off.
  - Lateral cut: shear plus inversion, for the stability zones.
- **Gait data coupling:**
  - (a) Use measured GRF magnitude and direction plus foot angle, and **predict** plantar pressure. Validate by comparing the prediction with the measured in-shoe pressure map.
  - (b) Apply the registered pressure map directly as a distributed load on the footbed (sole-only model). This is quicker but loses the foot–sole interaction.
- **Static vs dynamic:** quasi-static implicit hyperelastic covers stiffness maps, pressure distribution and stability, and is about 90% of what you need. Explicit dynamics (OpenRadioss, LS-DYNA, Abaqus/Explicit) is for drop/impact simulations (ASTM F1976-style) and rebound. It only makes sense once a viscoelastic material card has been calibrated.
- **Topology optimisation:** classic compliance topology optimisation (Fusion generative, TOSCA, BESO scripts, Millipede) maximises stiffness. That is the wrong objective for cushioning. Instead, frame the problem as **parameter optimisation of the density field** to hit a target deflection or pressure map, using a few dozen homogenised CalculiX runs driven from Python (scipy.optimize or a simple fixed-point update). Use topology optimisation only for the **propulsion plate or heel counter**.

### 5.5 Compute requirements ⚠ (estimates)

| Job | Size | Hardware | Time |
|---|---|---|---|
| Homogenised whole-sole, nonlinear, contact, CalculiX | 100–300k elements | 8–16 cores, 32–64 GB RAM | minutes to about 1 h per load case |
| 3×3×3-cell full-res sub-model | 1–5 M tets | 16 cores, 64–128 GB | 1–6 h |
| Full-res whole midsole | 10–50 M | HPC / 256 GB+ | Not worth it |
| Explicit drop test, homogenised | 200k elements | 8–16 cores | hours |

The eris workstation (Linux, GPU) is the natural FEA box. CalculiX and FEBio are CPU-bound, so the GPU doesn't help, but core count and RAM do. Mac disk is constrained, so keep FEA scratch output on eris.

### 5.6 Validation tests

| Test | Standard / reference | Rig | What it calibrates |
|---|---|---|---|
| Quasi-static compression (coupons 40×40×20 mm and whole sole) | ASTM D3574-style; ISO 3386 (foams) ⚠ | Universal tester, or DIY: load cell + motorised ball-screw stage | Hyperfoam fit; density→stiffness table |
| Cyclic compression / hysteresis | Custom, 1–3 Hz | Same rig | Energy return %, Mullins pre-conditioning, Prony fit |
| Rebound resilience | ASTM D2632 (vertical rebound); ASTM D7121 (Schob pendulum) | Drop ball / pendulum | Quick energy-return screening |
| Impact attenuation (whole shoe) | **ASTM F1976** (athletic shoe impact attenuation; successor to the withdrawn F1614 ⚠); SATRA TM142 | Drop mass about 8.5 kg ⚠ with accelerometer | Explicit FEA validation; peak g |
| Fatigue / durability | Custom: **250–450k cycles** at running/walking peak load (the 600 km target) | Pneumatic or motor cycler | Stiffness drift. Verdejo & Mills saw **+100% peak plantar pressure after 500 km** in EVA (n=3); Hong et al. (ISBS) saw only **+4.8%** peak force at 500 km for EVA. Literature conflicts, so test your own material. |
| In-shoe pressure | Sensor insoles | — | Closes the design loop (Section 4.2 step 6) |

### 5.7 Published FEA and lattice-midsole findings

| Study | Method | Key finding |
|---|---|---|
| Verdejo & Mills 2004, *J Biomech* 37(9) | FEA heel pad + EVA midsole, validated with in-shoe pressure | Foam fatigue doubled peak plantar pressure after 500 km. Wrinkled cell faces and holes visible at 750 km |
| Zolfagharian et al. 2021, *Int J Bioprinting* 7(4) (PMC8600303) | Scan-based custom lattice midsole; FE with viscoelastic material | Diamond lattice gave the most uniform stress. Making the midsole thicker beyond a point does **not** reduce max stress |
| MDPI *Appl. Sci.* 14(12):5291 (2024) | FEA with 3D foot model; re-entrant auxetic TPU (FDM) | The 60° auxetic cut peak plantar pressure by 19.7–55.3% walking and 16.2–54.4% running vs the 90° (non-auxetic) design. About US$15 of material and **about 50 h print time** per midsole |
| Zhang et al. 2024, *Front. Public Health* | Pedobarography; auxetic 60°/75° vs 90° TPU lattice vs PU sole | Auxetic soles lowered regional peak pressure and raised contact area. Contact area correlated with comfort in all regions |
| Sun et al. 2024, *Materials & Design* | Static and dynamic FEA of chiral NPR midsoles plus wear trial | FEA-selected chiral design improved forefoot stress reduction |
| Li, Jung & Lee 2024, *Fashion & Textiles* | Three-density Voronoi TPU midsoles, plantar pressure (n=13) | Lower densities distributed midfoot/heel pressure better. Denser gave stability in jumping |
| PMC8433625 (2021) | TPU honeycomb vs gyroid lattices, static and dynamic | Honeycomb absorbed about 42% more energy than gyroid |
| PMC9654194 (2022) | Graded elastomeric lattices, low-velocity impact, Ogden N=3 | Third-order Ogden adequate for impact FEA of graded printed lattices |
| Frontiers Bioeng. 2022 (10.3389/fbioe.2022.959842) | CT foot + EVA midsole, Ansys | Heel-cup conformity and insole material significantly change peak heel pressure at landing |
| PMC5845092 | Subject-specific MRI foot FE | Peak pressure moderately sensitive to material properties and GRF; **highly sensitive to foot orientation** |
| Polimi thesis (2025) / LinkedIn claim | nTop + MATLAB custom energy-return unit cell; TPU and PEBA | Claimed 230 g midsole and 77% resilience. **Unverified** |

---

## 6. Proposed parametric workflow

### 6.1 Concrete stack and file flow

| Step | Free stack (recommended) | Paid alternative | Output |
|---|---|---|---|
| 1. Scan cleanup and alignment | PyMeshLab (Poisson → decimate to about 200k tris) + CloudCompare (QA, L/R compare); align heel centre → 2nd-toe axis in Python (trimesh) | Geomagic / Artec Studio | `foot_L.ply` in a canonical frame |
| 2. Last | Template last (OmniLast or a scanned commercial last) morphed to the scan with **RBF warp** (scipy `RBFInterpolator` on landmarks + girths) or Blender Shrinkwrap/Mesh Deform. Add allowances: toe allowance about 10–15 mm ⚠, girth ease, toe spring, heel pitch | Icad3D+ Last, Shoemaster | `last_L.stl` + parameters JSON |
| 3. Sole envelope | Python/Blender: footbed = last bottom; outline offset; stack (for example 32/24 mm → 8 mm drop ⚠), rocker curve | Rhino/GH | `envelope.stl` |
| 4. Zones and fields | numpy fields on the footbed (u,v): pressure → stiffness → density (Section 4.2); zone masks (outsole wear, heel unit, forefoot, medial post, plate) | nTop fields | `density_field.npy`, zone bodies |
| 5a. MVP lattice | **Slicer-native**: zone bodies as parts; per-part gyroid/TPMS-D infill % and filament in OrcaSlicer/Bambu Studio | — | `.3mf` project |
| 5b. Graded lattice | Python SDF: gyroid sheet with t(x) from the density field, intersected with the envelope and unioned with skins and smooth-min fillets; scikit-image marching cubes at about 0.15–0.25 mm voxels ⚠; or Blender 5 SDF grid nodes | nTop; Rhino + Crystallon/Dendro | `lattice_zoneX.stl` |
| 6. FEA loop | Python writes CalculiX `.inp` (homogenised hyperfoam per density bin) → `ccx` → read `.frd` → compare to targets → update field; PrePoMax for interactive setup and inspection | Abaqus / Ansys | Deflection and pressure maps |
| 7. Export | lib3mf (Python) or Blender threemf-io: one part per filament, shared origin | nTop 3MF | Print-ready 3MF |
| 8. Test → update | Coupon table (CSV) feeds steps 4 and 6 | — | Calibrated material DB |

### 6.2 Learning order (solo maker)

1. **Slicer modifiers and multi-part 3MF** in OrcaSlicer/Bambu Studio. About a day. Gets the MVP printing.
2. **Python mesh/SDF stack** (trimesh, PyMeshLab, numpy, scikit-image). About 1–2 weeks to a working lattice generator. This is the backbone and is fully automatable.
3. **Blender + bpy** for last morphing and visual QA. About 2–3 weeks to competence.
4. **PrePoMax/CalculiX** hyperelastic contact runs. About 2–4 weeks, including learning hyperfoam fitting. Start with a coupon model that reproduces your own compression test before trying a whole sole.
5. Optional: **Rhino + Grasshopper** (perpetual licence) if visual scripting suits you better than Python, or **nTop** if commercial budget exists (ask for a quote and startup pricing).
6. Optional later: FEBio (foot tissue), OpenRadioss (impact).

---

## 7. Recommendation for a custom multi-material shoe maker targeting 600 km life

1. **Own the pipeline in Python.** Commercial footwear CAD is quote-only and factory-oriented. Lattice software that fits (nTop) costs roughly US$1.5k+/seat/yr at minimum ⚠. A Python + Blender + CalculiX stack is free, commercial-safe (unlike Fusion Personal, SOLIDWORKS Makers, Abaqus LE, Ansys Student and nTop edu, which are all non-commercial) and fully automatable for per-customer generation.
2. **Phase 1 (weeks 1–4): slicer-native zones.** Use 4–6 solid zone bodies per sole, each with its own filament and gyroid/TPMS-D density. Print a **coupon matrix** (for example 3 filaments × 4 densities × 2 patterns, 40×40×20 mm) and measure compression, hysteresis and Mullins drift. This dataset is the most valuable asset in the whole project.
3. **Phase 2: explicit graded TPMS lattices** driven by the pressure→density algorithm (Section 4.2). Grade wall thickness, keep walls at whole multiples of the line width, and fillet the skin junctions.
4. **Phase 3: homogenised FEA loop** in CalculiX. Use hyperfoam cards fitted to coupon data per density bin and a rigid scanned-foot indenter, under walking and running heel-strike and forefoot push-off loads. Accept the design when predicted deflection and pressure spread hit targets and the full-res sub-model peak strain stays below the fatigue-safe limit you measured.
5. **Design for durability explicitly.** Run 250–450k-cycle fatigue on coupons and later whole soles. Design so the lattice works at **moderate strain (about 25–35% ⚠) at running peak load**, leaving margin before densification, because fatigue damage accelerates near densification. Use a solid, harder TPU (or rubber-like) **outsole wear layer** sized from abrasion data (other research tracks), not from FEA.
6. **Avoid:** Lightning infill for cushioning; strut lattices thinner than 2 line widths in FDM TPU; classic compliance topology optimisation for midsoles; trusting published TPU material constants without your own printed-coupon calibration; full-resolution whole-sole lattice FEA.

---

## 8. Key takeaways

- There is no affordable end-to-end tool. The glue code (scan → last → field → lattice → FEA → 3MF) is the project's core IP, and Python plus free tools can do all of it.
- Blender 5.0's SDF/volume grid nodes (Nov 2025) make Blender a credible free lattice and offset host alongside Python SDF scripts.
- nTop is the best-fit commercial tool (fields, TPMS, homogenisation, 3MF). Pricing is quote-only (about US$1,500/seat/yr floor per listings ⚠), and the free licences are education-only.
- Start with slicer-native per-zone infill, then move to explicit graded TPMS lattices. Grade wall thickness, not cell size.
- Simulate with homogenised hyperfoam continua calibrated from your own printed coupons, plus small full-res sub-models. CalculiX via PrePoMax handles hyperelastic and hyperfoam for free.
- Foot orientation at strike matters more to predicted pressure than tissue properties. Contact area correlates with comfort, so stiffening the arch/midfoot can matter as much as softening peaks.
- 600 km ≈ 250k (running) to 430k (walking) compressions per shoe ⚠. Fatigue-test to that count. Published EVA durability data conflicts (+100% vs +4.8% peak pressure at 500 km).
- Free FEA editions of commercial tools (Abaqus LE 1,000 nodes; Ansys Student 128k nodes) are either too small or non-commercial. Don't build the workflow on them.

## 9. Open questions

1. Will the shoes be sold? If yes, that rules out the Personal/Makers/Student/edu licences and makes Rhino (perpetual) or an nTop quote the main paid choices.
2. Which pressure-measurement system will be used? Its grid resolution and export format (CSV per frame?) determine the registration code.
3. Does the hardware track's printer choice support 4+ TPU grades reliably? That caps the number of zones and filaments.
4. Is a DIY compression/fatigue rig (load cell + ball screw/pneumatic, about A$500–1,500 ⚠) in scope, or will testing be outsourced (a university lab or SATRA)?
5. Can CalculiX's lack of coupled hyperelastic-viscoelastic (Prony) behaviour be worked around (FEBio or OpenRadioss), or is energy return measured empirically only? (Recommendation: empirical first.)
6. Should the last be a full parametric model (girth-based) or a morphed template? A template morph is faster. A parametric last scales better across customers.
7. Is there any open nTop pricing for startups or small makers? Ask nTop sales.

## 10. Sources

- Autodesk Fusion Personal vs commercial: https://www.autodesk.com/products/fusion-360/personal/compare ; https://www.autodesk.com/campaigns/fusion-plans ; https://autodesk.com/products/fusion-360/personal
- Fusion Volumetric Lattice: https://help.autodesk.com/cloudhelp/ENU/Fusion-Model/files/SLD-VOLUMETRIC-PROPERTIES.htm ; LindenTech Lattice Generator add-on: https://marketplace.autodesk.com/apps/e177b1d6-fae7-4728-84d7-acf30d0ed744
- Fusion Simulation Extension: https://www.autodesk.com/products/fusion-360/simulation-extension ; tokens: https://help.autodesk.com/cloudhelp/ENU/Fusion-CloudCredits/files/GUID-97268379-A0C4-4426-8929-2FB3F3FB439C.htm
- SOLIDWORKS for Makers: https://www.solidworks.com/solution/solidworks-makers ; https://www.3ds.com/store/faq/makers
- Rhino pricing: https://www.rhino3d.com/sales/europe/France ; https://www.rhino3d.com/sales/europe/Germany ; https://www.rhino3d.com/en/sales/europe/United_Kingdom/all/
- Crystallon: https://food4rhino.com/en/app/crystallon ; https://blog.rhino3d.com/2019/09/crystallon-version-2lattice-structures.html ; https://ghcrystallon.github.io/Crystallon/about
- Onshape free plan: https://cad.onshape.com/help/Content/plansfaqs.htm
- FreeCAD FEM 1.0 / 1.1: https://blog.freecad.org/2024/09/28/major-fem-workbench-improvements-for-freecad-1-0/ ; https://blog.freecad.org/2025/09/09/what-is-new-in-fem-for-freecad-1-1/
- Blender 5.0 Geometry Nodes (SDF/volume grids): https://developer.blender.org/docs/release_notes/5.0/geometry_nodes/ ; https://code.blender.org/2025/10/geometry-nodes-workshop-september-2025/ ; https://www.cgchannel.com/2025/11/blender-5-0-is-out-check-out-its-5-key-features
- Blender add-ons: https://ota3d.github.io/orthopen ; https://superhivemarket.com/products/goldflow-insole-designer ; https://superhivemarket.com/products/omnilast ; https://extensions.blender.org/add-ons/soleshapper/versions/ ; https://blendermarket.com/products/lattice-generator-for-3d-printing ; https://extensions.blender.org/add-ons/threemf-io/
- OpenShoeDesigner: https://sourceforge.net/projects/openshoedesigner ; oshoe: https://github.com/other-realm/oshoe ; Gensole: https://3dprint.com/140373/gensole-3d-printable-insoles/
- Footwear CAD: https://www.positioniseverything.net/tools/icad-universe/pricing/ ; https://www.digitalengineering247.com/article/delcam-crispin-launches-new-footwear-design-software/Additive-Manufacturing ; https://www.3dsourced.com/3d-software/best-shoe-design-software-free/
- nTop: https://www.ntop.com/resources/blog/designing-a-3d-printed-shoe-using-ntop-platform/ ; https://ntop.com/resources/videos/ntop-live-tpms-structures-for-custom-design ; homogenisation https://docs.ntop.com/lessons/lattice-structural-analysis/method-3-homogenization ; https://support.ntop.com/hc/en-us/articles/23019150935955-How-to-run-homogenization ; 3MF export https://3mf.io/blog/2022/12/how-to-export-a-mesh-lattice-3mf-from-ntopology/ ; pricing listing https://www.softwareadvice.com/3d-architecture/ntopology-profile/ ; https://www.capterra.com/p/240777/nTopology/ ; edu licence https://docs.ntop.com/help-articles/access-and-installation/accounts-and-licensing/how-can-i-request-an-educational-license.md
- Carbon: https://www.carbon3d.com/industries/consumer/footwear ; https://3dprint.com/317290/adidas-launches-3d-printed-climacool-slip-on-globally-today/
- Simpleware/Footprint: https://synopsys.com/simpleware/resources/case-studies/lattice-creation-footwear.html
- OrcaSlicer infill: https://www.orcaslicer.com/wiki/print_settings/strength/strength_settings_infill ; Prusa infill/modifiers: https://help.prusa3d.com/en/article/infill-patterns_177130 ; https://help.prusa3d.com/en/article/modifiers_1767 ; Bambu Studio parameters: https://wiki.bambulab.com/en/software/bambu-studio/how-to-set-slicing-parameters ; https://forum.bambulab.com/t/automatic-variable-infill-bambu-studio/213101 ; https://forum.bambulab.com/t/feature-request-face-based-slicing-modifiers-surface-face-painting-for-slice/260779
- Python/TPMS tools: https://github.com/kludda/TPMS ; https://nodtem66.github.io/Scaffolder/tutorial_2 ; https://github.com/mfkiwl/microgen ; ASLI https://github.com/tpms-lattice/ASLI ; MSLattice https://khazna.ku.ac.ae/en/publications/mslattice-a-free-software-for-generating-uniform-and-graded-latti/ ; lib3mf https://pypi.org/project/lib3mf/2.3.2
- PrePoMax: https://prepomax.fs.um.si/downloads/ ; manual https://prepomax.fs.um.si/wp-content/uploads/2025/10/PrePoMax-v2.4.0-manual.pdf
- CalculiX hyperfoam/hyperelastic: https://web.mit.edu/calculix_v2.7/CalculiX/ccx_2.7/doc/ccx/node212.html ; https://web.mit.edu/calculix_v2.7/CalculiX/ccx_2.7/doc/ccx/node116.html ; Abaqus hyperfoam: https://docs.software.vt.edu/abaqusv2025/English/SIMACAEMATRefMap/simamat-c-hyperfoam.htm
- Ansys Student: https://www.ansys.com/academic/students/ansys-student ; Abaqus LE: https://www.3ds.com/edu/education/students/solutions/abaqus-le
- Verdejo & Mills 2004: https://pubmed.ncbi.nlm.nih.gov/15275845/ ; Hong et al. EVA/PU durability: https://ojs.ub.uni-konstanz.de/cpa/article/view/3196
- Zolfagharian 2021: https://pmc.ncbi.nlm.nih.gov/articles/PMC8600303/
- Auxetic midsole FEA (Appl. Sci. 2024): https://mdpi.com/2076-3417/14/12/5291
- Zhang 2024 auxetic soles: https://www.frontiersin.org/articles/10.3389/fpubh.2024.1412518/full
- Sun 2024 chiral NPR midsole: https://doaj.org/article/d8252e1e96be44c9b42e85e2278e21e5
- Li 2024 Voronoi midsoles: https://fashionandtextiles.springeropen.com/articles/10.1186/s40691-024-00402-x
- TPU lattice honeycomb vs gyroid: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8433625/ ; graded elastomeric lattice impact: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9654194/ ; TPU lattice Mullins: https://scholar.hit.edu.cn/en/publications/energy-absorption-of-thermoplastic-polyurethane-lattice-structure/ ; printed TPU hyperelastic fits: https://ariasmontano.uhu.es/bitstreams/e4ce1209-ea70-42d6-a72d-bab5f209039d/download ; TPU auxetic Ogden: https://researchportal.uc3m.es/display/act576642
- Foot FE models: https://www.frontiersin.org/articles/10.3389/fbioe.2022.959842/full ; https://pmc.ncbi.nlm.nih.gov/articles/PMC5845092 ; FEBio simplified foot: https://1easychair-www.easychair.org/publications/paper/tCdM/open
- Homogenisation RVE/TPMS anisotropy: https://iris.polito.it/retrieve/handle/11583/2996988/785416 ; https://www.preprints.org/manuscript/202510.1641/v1
- Gradient/pressure-guided lattice insoles: https://doaj.org/article/6af21fd02a254db3ab5e204a9b3e7154 ; https://ora.ox.ac.uk/objects/uuid:a2c880e3-0a0b-48e6-a5dc-059232daa3c5/files/rjm214r852
- Polimi energy-return lattice thesis: https://www.politesi.polimi.it/handle/10589/251240
