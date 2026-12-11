# REVIEW COPY — Inspecting a Bond You Can't See: The Metrology Gap in Hybrid Bonding

## SEO Metadata
- Slug: hybrid-bonding-metrology-gap-inspection-limits
- Meta Description: Hybrid bonding demands nanometer precision but inspection tools see microns. Why the metrology gap threatens HBM yields and how fabs are adapting.
- Focus Keyword: hybrid bonding metrology gap
---
---
title: "The Hybrid Bonding Metrology Gap: Why Nanometer Tolerances Outpace Micron Inspection"
slug: "hybrid-bonding-metrology-gap-inspection-limits"
metaDescription: "Hybrid bonding demands nanometer precision but inspection tools see microns. Why the metrology gap threatens HBM yields and how fabs are adapting."
focusKeyword: "hybrid bonding metrology gap"
secondaryKeywords: ["copper recess measurement", "hybrid bonding void detection", "die-to-wafer bonding yield", "scanning acoustic microscopy resolution", "HBM stacking inspection"]
suggestedInternalLinks: ["/one-bad-die", "/memory-goes-underneath", "/glass-under-the-chip"]
---

# Inspecting a Bond You Can't See: The Metrology Gap in Hybrid Bonding

## At a Glance

- **The process:** Hybrid bonding joins chips copper-to-copper with no solder. imec has shown die-to-wafer bonds at **2 µm** pitch and wafer-to-wafer bonds at **200 nm** pitch, with pads on the two wafers aligned within **40 nm** across every die.
- **The tolerances:** Copper pads must sit a few nanometers below the surrounding dielectric (imec specifies under **2.5 nm**). The dielectric surface must be smooth to about **0.1–0.2 nm** RMS, according to Bruker.
- **The particle problem:** A particle just **1 µm** thick can leave an unbonded void **hundreds of microns** across, according to a UCLA yield model.
- **The gap:** Standard acoustic microscopes resolve about **10–15 µm** in silicon. Vendor infrared tools claim voids down to **2 µm**. A missing bond on a single 2 µm pad sits at or below what non-destructive imaging can see.
- **The response:** Manufacturers are shifting effort upstream, controlling particles, recess, and alignment before bonding, and relying on electrical test structures to find what imaging can't.

---

**"One Bad Die"** covered how chips are electrically tested before they're stacked, and why probing the surfaces used for hybrid bonding is risky. This article covers the other half of quality control: physically inspecting those surfaces before bonding, and inspecting the bond after it's made.

Hybrid bonding is expected to carry high-bandwidth memory past 16-die stacks and to connect logic layers in future 3D chips. The problem is that its most important features are buried inside silicon at scales most inspection tools weren't built for.

## How Hybrid Bonding Works

Conventional stacking connects chips with solder microbumps. Hybrid bonding removes the solder:

1. **Polish:** Both surfaces are polished flat. The copper pads end up slightly recessed below a dielectric layer, such as silicon carbon nitride (SiCN).
2. **Align and contact:** The two surfaces are aligned and pressed together. The dielectric layers bond at room temperature.
3. **Anneal:** Heating expands the copper, closing the recess so the pads on both sides fuse.

Every step depends on geometry measured in nanometers. The dielectric has to be flat enough to bond everywhere. The copper recess has to be deep enough not to hold the dielectric apart, but shallow enough for expansion to close the gap. And the pads have to line up.

## The Targets

### What researchers have demonstrated

imec, the Belgian research center, has published two benchmarks:

| | Die-to-wafer (ECTC 2024) | Wafer-to-wafer with EV Group (ECTC 2026) |
|---|---|---|
| Pad pitch | 2 µm | 200 nm |
| Alignment | Under 350 nm overlay error | Post-bond overlay under 40 nm for 100% of dies on a 300 mm wafer |
| Copper recess | Under 2.5 nm | "A controlled few nanometers" |
| Electrical yield | Kelvin structures >85%, daisy chains >70% | Not stated in release |

imec's Eric Beyne noted that die-to-wafer bonding allows "stacking only known-good dies," while wafer-to-wafer bonding reaches much finer pitch. For the 200 nm result, imec's Zsolt Tokei credited polishing "optimized for high across-wafer uniformity," an improved pad design, and "pre-bond lithography corrections," which adjust pad placement ahead of time to compensate for predictable misalignment.

### Where industry is

Commercial pitches are coarser. Damon Tsai of Onto Innovation told Semiconductor Engineering in August 2025 that customers are "pushing for hybrid bonding down to 6µm, 5µm, and even smaller pitches."

## What Goes Wrong

A 2025 yield model from UCLA researchers Zhichao Chen and Puneet Gupta, called **YAP+**, groups the main failure mechanisms:

- **Overlay error:** Misaligned pads have less contact area, raising resistance. Severe misalignment can bring copper close to a neighboring pad and break down the dielectric.
- **Copper recess out of range:** Too deep, and expanding copper never meets its partner. Too shallow, and the copper pushes the dielectric apart, causing delamination.
- **Surface roughness:** Reduces effective contact area and increases delamination risk.
- **Particles:** The most dramatic failure. Particles come from dicing, grinding, polishing, and even the friction of picking up and placing dies.

The particle problem is about scale. According to the paper, "even a particle as small as 1 µm in thickness can cause a void with a diameter reaching hundreds of microns." By our arithmetic, a void 200 µm across at a 2 µm pad pitch would cover roughly 7,900 pads.

The model also finds that wafer-to-wafer bonding is more sensitive to particles than die-to-wafer. When two wafers bond, contact starts at the center and spreads outward as a wave, and a particle leaves a trailing void behind it. At a relaxed 1 µm pitch, particles were a major source of yield loss in the model. A **tenfold reduction** in particle density pushed defect-limited yield to about **99%** for both methods.

## Before Bonding: Measuring Nanometers

### Surface and recess

Bruker, which makes atomic force microscopes (AFMs), describes the targets in a 2025 application note:

- Copper recess "on the order of a few nanometers (1–5 nm)"
- Dielectric roughness of **0.1–0.2 nm** RMS

Those tolerances, the note says, "surpass the limits of conventional microscopy-based metrology." An AFM physically scans the surface with a sharp tip and can measure them. But it's slow, so it samples a few sites rather than every pad.

Faster optical methods fill in. Onto Innovation lists **optical critical dimension (OCD)** metrology, which infers dimensions from how light scatters off repeated patterns, for measuring recess in line. Fine pitch helps here: according to Semiconductor Engineering's reporting, more pads per unit area improves the scatterometry signal and makes recess easier to detect.

### Particles

Particle inspection before bonding looks not just for particles but for their **height**, since height determines void size. imec's die-to-wafer process used **plasma dicing** instead of a saw specifically to singulate dies "without particles and impact to the Cu/SiCN surface."

## During Bonding: Alignment

Overlay error below 100 nm matters once pitch drops under about 5 µm, according to Semiconductor Engineering's reporting. Wafers don't hold still for that. "They breathe, bow, and shrink during processing," the article notes, from thermal expansion, film stress, and chuck pressure.

Silicon is partly transparent to infrared light, so alignment marks buried at the bond interface can be imaged through the wafer after bonding. Some vendors integrate metrology into the bonder itself. imec's 40 nm result used EVG's bonder and was also helped by feeding measured errors forward into the lithography that patterns the pads.

## After Bonding: The Resolution Gap

Once two surfaces are bonded, the interface is buried under silicon. Two main non-destructive imaging methods look through it.

### Acoustic microscopy

Scanning acoustic microscopy (SAM) sends ultrasound through the stack and detects echoes from gaps, which reflect strongly. It's the industry standard for finding voids, cracks, and delamination. PVA TePla's Hari Polu told EDN in 2024 that SAM now supports "100% inspection of hybrid bonded packages."

The limit is resolution. A 2015 study by Infineon and Fraunhofer IWM compared two setups:

| Setup | Lateral resolution in silicon | Sample requirement |
|---|---|---|
| Conventional 300 MHz transducer | 10–15 µm | Silicon thinned below 200 µm |
| Ultra-high-frequency (up to ~1–2 GHz) | About 1 µm | "At most a few μm of Si" left on the back side |

Higher frequency gives finer resolution, but "acoustic attenuation increases exponentially with frequency," the authors write. At GHz frequencies, sound can't travel through meaningful thickness, so in their experiments they removed all the remaining silicon. That's a lab analysis method, not production inspection.

### Infrared imaging

Onto Innovation says high-speed infrared inspection allows "100% full wafer inspection" with "proven sensitivity down to voids as small as 2µm in dielectric layers." That's a vendor claim, but it's the finest full-wafer void sensitivity we found.

### The mismatch

Put the numbers side by side:

| Feature | Size |
|---|---|
| Dielectric roughness target | 0.1–0.2 nm |
| Copper recess target | 1–5 nm |
| Demonstrated wafer-to-wafer overlay | Under 40 nm |
| Demonstrated die-to-wafer pitch | 2 µm |
| Finest vendor-claimed full-wafer IR void detection | 2 µm |
| Conventional acoustic microscope resolution | 10–15 µm |
| Particle-induced void | Hundreds of µm |

Large particle voids are easy to catch. A single pad that didn't fuse, because its recess was slightly too deep, is not. Tsai described the challenge: "In hybrid bonding, you're not looking for big voids. You're looking for nanometer-sized gaps where bonding didn't happen, even though the surfaces looked clean." According to the article, IR, acoustic, and X-ray inspection "typically lack the resolution or contrast" for that.

## Measuring Electrically Instead

What imaging can't see, resistance can. Manufacturers build test structures into wafers:

- **Daisy chains** link many bonds in series, so one open breaks the chain. Scott DeBoer of Micron said at ITF World: "In our HBM development work, we use daisy chains to evaluate thousands of connections at once."
- **Kelvin structures** measure individual bond resistance precisely. imec's die-to-wafer yields above were measured this way.
- **Resistance mapping** measures many bonds individually. Jack Lewis of Modus Test said his company measures bond resistance "with sub-milliohm accuracy, which indirectly tells us a lot about co-planarity, warpage, and alignment." Mapping thousands of bonds independently finds "outliers traditional chained methods miss."

The catch is coverage. These structures are usually on test vehicles or in sampled locations, and, as the article notes, fabs are "reluctant to sacrifice even a single wafer" to destructive testing. Electrical data is increasingly used to calibrate faster optical tools, which then extrapolate across the wafer, often with machine-learning models picking where to look.

## What Changes Next

**Speculation:** Hybrid-bond quality control will be won upstream rather than at post-bond inspection. The resolution gap between nanometer tolerances and micron-scale void imaging isn't closing quickly, and acoustic physics limits how far SAM can go without removing silicon. It's cheaper to keep particles off the surface and hold recess in its window than to find every failed pad afterward. imec's use of plasma dicing and pre-bond lithography corrections already points this way.

**Speculation:** Feed-forward correction will spread. imec's 40 nm overlay came from measuring errors and correcting pad placement before bonding. As pitch drops below 200 nm, measuring each wafer's distortion and compensating for it will likely become standard, and metrology built into bonders makes that loop faster.

**Speculation:** Hybrid-bond inspection will need standards as HBM adopts it. Semiconductor Engineering reports "a lack of industry-wide benchmarks and standards for hybrid bonding inspection," with each fab setting its own tolerances. When memory makers and GPU vendors share responsibility for stacks that include hybrid bonds, they'll need common definitions of what counts as a defect.

---

*This article follows "One Bad Die," which covered electrical testing before stacking, and connects to "Memory Goes Underneath" and "Glass Under the Chip." A natural follow-up is reliability: how hybrid bonds that pass every inspection hold up over years of thermal cycling.*

---

**Stay in the loop.**
Project Isocline publishes deep-dive technical analysis on AI infrastructure, energy systems, and the engineering decisions shaping the next decade of compute. No noise. No fluff.

[Subscribe to the newsletter →](https://isocline.kit.com)

*You can unsubscribe at any time.*