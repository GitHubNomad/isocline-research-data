# REVIEW COPY — Bonds That Age: How Hybrid-Bonded Chips Hold Up Over Years of Thermal Cycling

## SEO Metadata
- Slug: hybrid-bonding-thermal-cycling-reliability
- Meta Description: How hybrid-bonded chips survive years of thermal cycling. CTE mismatch, four failure modes, and why HBM stacks remain the hard case.
- Focus Keyword: hybrid bonding thermal cycling
---
---
title: "Bonds That Age: Hybrid-Bonded Chip Reliability Under Thermal Cycling"
slug: "hybrid-bonding-thermal-cycling-reliability"
metaDescription: "How hybrid-bonded chips survive years of thermal cycling. CTE mismatch, four failure modes, and why HBM stacks remain the hard case."
focusKeyword: "hybrid bonding thermal cycling"
secondaryKeywords: ["hybrid bond reliability", "copper CTE mismatch", "HBM hybrid bonding", "dielectric delamination", "copper protrusion"]
suggestedInternalLinks: ["/articles/hybrid-bonding-metrology-gap-inspection-limits/", "/articles/known-good-die-testing-3d-stacking-hbm-hybrid-bonding/", "/articles/memory-goes-underneath-3d-stacked-cache-cache-on-logic-thermal-price-bandwidth/", "/articles/microfluidic-cooling-3d-stacked-chips/"]
---

# Bonds That Age: How Hybrid-Bonded Chips Hold Up Over Years of Thermal Cycling

## At a Glance

- **The same physics that makes the bond stresses it:** Copper expands at about **17 ppm/°C**, silicon at 2.6, silicon dioxide at 0.5. At anneal, that mismatch pushes copper pads together and fuses them. Every temperature swing afterward pushes the copper against dielectric that barely moves.
- **Four ways it fails:** Copper protrusion when the pad yields plastically, delamination at dissimilar-material seams, cracks that grow from defects into open circuits, and voids that migrate along the interface under cycling stress.
- **Test results are encouraging at small scale:** Composite-copper joints showed **3.1%** resistance drift after **1,000** cycles between −16 °C and 160 °C. Ruthenium-passivated bonds passed cycling from −45 °C to 125 °C. In simulation, the copper interface is a low crack risk during cooling; the dielectric seams are the weak spots on heating.
- **The field record is real but narrow:** Hybrid-bonded image sensors have shipped since **2016**, and AMD was shipping CPUs with hybrid-bonded stacked cache by 2022. Those are small, cool, low-stack parts.
- **The hard case is still open:** 12- to 20-layer memory stacks accumulate stress with each layer, and industry estimates put hybrid-bonded HBM yield near **10%**. JEDEC's move to relax stack height defers the question by a generation.

---

**[Inspecting a Bond You Can't See](https://isocline.ai/articles/hybrid-bonding-metrology-gap-inspection-limits/)** covered how fabs measure a hybrid bond: recess to a nanometer, overlay to tens of nanometers, voids only down to a few microns. It ended with the question that inspection can't answer. A bond that passes every check on day one still has to survive years of heating and cooling in a package.

This article covers what thermal cycling does to a hybrid bond, where it fails, what the test data shows, and why the production record so far doesn't settle the question for AI hardware.

## Why Cycling Stresses a Hybrid Bond

### The mismatch

A hybrid bond joins two materials at once: copper pad to copper pad, and dielectric to dielectric, with no solder or underfill between them. The materials expand at very different rates. A 2025 Springer review of copper hybrid bonding gives copper at **17 ppm/°C** against silicon at **2.6 ppm/°C** and silicon dioxide at **0.5 ppm/°C**.

That mismatch is what makes the bond in the first place. After chemical mechanical polishing, the copper pads sit slightly below the dielectric surface. Semiconductor Engineering's 2026 process overview describes "slight copper dishing (several nm) below the planar feature. That minuscule gap will be filled when the copper expands upon annealing." Besi's Jonathan Abdilla says they "typically look at 5 nm dishing or below." The Springer review puts it the same way: the mismatch "causes the copper structure to expand radially when heated, resulting in solid-state diffusion bonding."

The anneal, at around 350 °C in the standard flow, also converts the dielectric's hydrogen bonds into covalent bonds. The stack is then cooled to room temperature and locked in.

### What cooling and cycling do

An MDPI review of hybrid bonding in stacked memory (Electronics, July 2025) states the consequence directly: "CTE mismatch is the fundamental cause of thermal stress that arises from different rates of expansion and contraction of each material under temperature changes." The stress scales with the copper's modulus, the mismatch, and the temperature drop from post-anneal to operation. It "can exceed the yield strength of electro-plated Cu and the interfacial strength of common underfills; when it does, Cu protrusion and interfacial delamination may occur."

For scale, the Springer review notes that for 50 µm through-silicon vias, the copper-to-silicon mismatch "generates interfacial shear stresses exceeding 80 MPa under thermal cycling conditions (ΔT = 150 °C)."

## Four Failure Modes

The MDPI review's failure table, and the cycling experiments below, describe four mechanisms:

| Mode | Driver | Result |
|---|---|---|
| Copper protrusion | "Plastic deformation of copper beyond yield strength during thermal cycling" | Stress on interfaces, delamination, cracks |
| Delamination | "Stress exceeding the critical threshold at dissimilar material interfaces" | Layer separation; "Increased defect risk with more layers" |
| Cracks | Thermal deformation or shock | "Propagation from defect sites" into open circuits |
| Void migration | Stress gradients along the bond interface | Voids collect at predictable locations and shorten lifetime |

The dielectric's own expansion rate matters, and not monotonically. The review cites simulation work showing that raising the dielectric's CTE from 0.32 to 10.2 ppm/°C increased copper protrusion from 15.9 nm to 16.4 nm and raised delamination stress by 1.2% in-plane and 14% out-of-plane. But it also warns that "when the CTE becomes too low, the risk of interlayer delamination actually increases." The review's conclusion is that the goal is an appropriate range, not a minimum.

A fifth factor is chemical rather than mechanical. Long queue times between polishing and bonding cause "moisture absorption, which weakens the bond interface and corrodes copper pads," per Semiconductor Engineering. The MDPI review lists "moisture residue" as one of hybrid bonding's two main limitations.

## Where Cracks Start

A 2024 simulation study from Seoul National University of Science and Technology (Le and Choa) modeled two common hybrid-bond structures with misalignment. The authors varied anneal temperature and copper dishing and compared the resulting peeling stress at each interface against that interface's bonding strength.

The results sort the interfaces by risk:

- **On heating**, "the SiCN-to-SiCN bonding interface was the most vulnerable cracking site with the highest peeling stress. An annealing temperature of 350 °C carries a significant risk of cracking. On the other hand, an annealing temperature lower than 250 °C will minimize the chance of cracking."
- **The SiCN-to-SiO₂ seam**, "which has the lowest adhesion energy and a large coefficient of thermal expansion (CTE) mismatch, was expected to be another possible cracking site."
- **On cooling**, "the SiCN-to-Cu bonding interface was the most vulnerable site with the highest stress. However, the simulated peeling stresses were lower than the adhesion strength of the bonded interface, indicating that the chance of cracking during the cooling process was very low."

The anneal is therefore a trade. Cooler is safer for cracks but leaves more of the interface unbonded: "To achieve a sufficient bonding area of more than 90%, the annealing temperature should be greater than 200 °C," and the unbonded area grows with larger dishing.

The MDPI review reaches the same compromise from the materials side. Low-temperature hybrid bonding below 200 °C "shortens heat paths and eases residual stress, yet reliable adhesion still requires a post-anneal at temperatures between 250 and 300 °C plus plasma activation and stringent moisture control." Nano-twinned copper, with its (111) grain orientation, bonds at 150–200 °C where standard copper needs 300 °C for a void-free joint.

## What the Cycling Tests Show

### Voids move

A 2022 study from National Yang Ming Chiao Tung University (Hsu, Shie, Tran, Tsou, and Chen) cycled copper-copper joints, 30 µm bonding area with an 18 µm opening, bonded at 300 °C and 90 MPa, between **−55 °C and 125 °C** for up to **1,000 cycles**.

The finding was that interfacial voids don't stay put. They "were forced to move in the direction from high stress regions to low stress ones" and accumulated where the surrounding dielectric structure dictated. With a polymer passivation stack (PBO, at 64.0 ppm/°C against copper's 16.8), defects collected at the joint center and lifetimes were shorter. The authors' recommendation: "choose SiO₂ because it has a smaller CTE mismatch with Cu."

### Engineered copper holds

A September 2025 paper in Small Methods (Chen and colleagues) reports a composite copper microstructure with alternating nanograin and nanotwin layers, designed for low-thermal-budget bonding. The joints reached **56.4 ± 3.6 MPa** shear strength (52% above coarse-grained copper), an electromigration lifetime of **258 hours** (6.45× conventional copper), and **3.1% resistance drift after 1,000 thermal cycles** between −16 °C and 160 °C.

The Springer review cites a related approach: a 6 nm ruthenium passivation layer that allows copper bonding at 200–300 °C, "validated for high reliability through temperature cycling tests ranging from −45 °C to 125 °C."

### At production pitch

Reliability data at fine pitch and full wafer scale is thinner in the open literature. imec's 2020 ECTC paper bonded 65 nm CMOS wafers wafer-to-wafer at **2.5 µm** pitch with dedicated test structures for interconnect yield, stress, and thermal mapping, and reports that "Various tests simulate thermo-mechanical stresses comparable to those in flip-chip assemblies."

Applied Materials engineers presented die-to-wafer results at ECTC 2025, as covered by Semiconductor Engineering: "Using thermal cycling and aging stress tests, engineers from Applied Materials assessed the electrical yield of 50 µm dies placed on wafers and singulated using plasma dicing." A sacrificial titanium nitride layer "maintained the copper dishing profile while eliminating die-edge delamination associated with thin die warpage. Kelvin contact resistance measurements at the die edges remained within specification when the TiN was used." The detail worth noting is where the failure was: at the die edge, driven by warpage of a thin die, not at the pads in the middle.

## The Track Record, and Its Limits

Hybrid bonding is not new in the field. Semiconductor Engineering reported in 2020 that "Starting in 2016, CMOS image sensor vendors began shipping products using a wafer-to-wafer hybrid bonding technology." Its 2026 overview says wafer-to-wafer bonding "has a proven track record of success" going back to Sony's first use of it in image sensors "more than a decade ago." AMD's Ryzen 7 5800X3D, built on TSMC's SoIC process, "delivered a 15% performance increase and 3X power reduction" by stacking cache with hybrid bonds. Production logic today uses **9 µm** copper connections.

Two things limit what that record proves. Image sensors are small, low-power, two-layer parts. Stacked cache is a single die on a CPU. Neither resembles a 16-high memory stack next to a kilowatt accelerator.

That is the case that matters. The MDPI review notes that "Real HBM stacks often exceed 12 layers, which leads to increased heat accumulation and mechanical stress," and that "The risk of cumulative stress increases in highly stacked structures." A 36Kr report from April 2026 cites an industry estimate that hybrid-bonded HBM yield "currently hovers around 10%" against a "60% threshold at least" for commercialization, and notes that in 16- to 20-layer stacks "Any mistake in one layer means the scrapping of the entire chip."

The industry's response has been to wait. Semiconductor Engineering expects that "the leading HBM makers — SK hynix, Micron, and Samsung — will likely remain with microbumps for HBM4," citing the thermal budget, cost, and "long queue times between steps that can introduce damaging moisture to the bond interface." JEDEC, per 36Kr, discussed relaxing the HBM package height standard from 775 µm to about 900 µm starting with HBM4E, which makes it "feasible to stack more layers on thicker chips using existing TC bonding equipment." Samsung is the exception, pursuing hybrid bonding on HBM4 directly and claiming a base-chip temperature reduction of more than 11% at 12 to 16 layers.

The thermal argument for hybrid bonding in memory is exactly what raises the reliability stakes. Removing the bumps shortens the heat path, but it also removes the compliant solder and underfill that absorbed mismatch in the old stack.

## What Changes Next

**Speculation:** Hybrid-bond qualification will center on the dielectric seams, not the copper. The simulation and cycling data both point the same way: copper interfaces are low risk during cooling, while SiCN-to-SiCN and SiCN-to-SiO₂ seams carry the highest peeling stress and lowest adhesion. Expect dielectric stack engineering, and its moisture control, to be where memory makers spend their reliability effort.

**Speculation:** Kelvin daisy chains at die edges will become standard reliability structures. [Inspecting a Bond You Can't See](https://isocline.ai/articles/hybrid-bonding-metrology-gap-inspection-limits/) showed that pad-level opens at 2 µm pitch are below the resolution of non-destructive imaging. The Applied Materials work found its failure at the die edge by electrical measurement. Qualification standards for hybrid-bonded stacks will need test structures designed for the failure locations cycling actually produces.

**Speculation:** The first meaningful field data for hybrid bonds under AI-class thermal loads will come from 16-high HBM4E or HBM5, not before 2028. The JEDEC height relaxation lets microbumps carry HBM4, so the volume reliability question moves out a generation. Samsung's early move on HBM4 is the exception to watch.

**Speculation:** Low-temperature bonding will win on stress but shift risk to bond area. Cooler anneals below 250 °C reduce cracking and residual stress, but leave more of the interface unbonded unless the copper microstructure compensates. Nano-twinned and composite copper are the enablers, and their cycling data is the evidence to track.

---

*This article follows [Inspecting a Bond You Can't See](https://isocline.ai/articles/hybrid-bonding-metrology-gap-inspection-limits/) and [One Bad Die](https://isocline.ai/articles/known-good-die-testing-3d-stacking-hbm-hybrid-bonding/), and connects to [Memory Goes Underneath](https://isocline.ai/articles/memory-goes-underneath-3d-stacked-cache-cache-on-logic-thermal-price-bandwidth/), [Cooling From Inside the Silicon](https://isocline.ai/articles/microfluidic-cooling-3d-stacked-chips/), and "Glass Under the Chip." A natural follow-up is electromigration in bumpless copper joints: how much current a 1 µm pad can carry for a decade.*

---

**Stay in the loop.**
Project Isocline publishes deep-dive technical analysis on AI infrastructure, energy systems, and the engineering decisions shaping the next decade of compute. No noise. No fluff.

[Subscribe to the newsletter →](https://isocline.kit.com)

*You can unsubscribe at any time.*