# REVIEW COPY — One Bad Die: Why Testing Chips Before Stacking Them Is Getting Harder

## SEO Metadata
- Slug: known-good-die-testing-3d-stacking-hbm-hybrid-bonding
- Meta Description: Known-good die testing in 3D stacking: HBM yield challenges, probe damage risks, hybrid bonding hurdles, and the shift to post-bond repair. Technical deep dive.
- Focus Keyword: known-good die testing
---
---
title: "Known-Good Die Testing in 3D Stacking: HBM Yield, Probe Damage, and Hybrid Bonding Challenges"
slug: "known-good-die-testing-3d-stacking-hbm-hybrid-bonding"
metaDescription: "Known-good die testing in 3D stacking: HBM yield challenges, probe damage risks, hybrid bonding hurdles, and the shift to post-bond repair. Technical deep dive."
focusKeyword: "known-good die testing"
secondaryKeywords: ["HBM stack yield", "hybrid bonding test", "probe damage semiconductor", "chiplet test repair", "IEEE 1838 standard"]
suggestedInternalLinks: ["/chiplets-uice-standard", "/memory-goes-underneath", "/cooling-inside-silicon", "/wafer-scale-chips-yield-problem"]
---

# One Bad Die: Why Testing Chips Before Stacking Them Is Getting Harder

## At a Glance

- **The multiplier:** A high-bandwidth memory (HBM) stack is 12 memory dies on a logic base die, soon 16. A typical GPU package carries eight stacks. One bad die can scrap a stack, and one bad stack can scrap the whole package.
- **The stakes:** HBM is "nearly half the cost of AI chips," according to Semiconductor Engineering's reporting. A Synopsys product director says hyperscaler data puts HBM failures as the number one cause of GPU failures in data centers.
- **The response:** Test is moving earlier in the flow. Memory wafers now get burn-in, hot and cold test, and repair before stacking. Partial stacks get tested again as dies are added, with 3 to 12 test insertions for a 12-high stack.
- **The paradox:** Probing a die to prove it's good can damage it. Needles punch through pads and flatten bumps. On hybrid-bonding surfaces, as a UMC director puts it, "Testing is a particle source."
- **The fallback:** Since no test is perfect, chip interfaces now carry spare connections. HBM and UCIe let a bad lane be swapped for a spare after bonding, and new standards are designed around clusters of failures.

---

Our coverage of **"Chiplets and the UCIe Standard"** described how a large chip can be split into smaller dies and reconnected in a package. **"Memory Goes Underneath"** and **"Cooling From Inside the Silicon"** covered what happens when those dies are stacked vertically.

Each of those articles assumed the dies going into the package work. This article is about how manufacturers make sure of that, and why it's getting harder. The industry term is **known-good die (KGD)**: a bare, unpackaged die that has been tested well enough to trust in an assembly that can't be taken apart.

## Why One Die Matters So Much

### Yield multiplies

A single packaged chip that fails final test costs one chip. A die inside a stack is different. Once bonded, it can't be removed, so its defect takes every other die in the stack with it.

Some simple arithmetic of our own shows the effect. It assumes defects are independent and nothing can be repaired, which real flows improve on, as later sections show:

| Per-die yield | One stack (1 base + 16 memory dies) | Package with 8 such stacks (136 dies) |
|---|---|---|
| 99% | 84.3% | 25.5% |
| 99.9% | 98.3% | 87.3% |
| 99.99% | 99.8% | 98.6% |

A 99% die yield sounds excellent, but in a package with 136 stacked dies it would lose three packages out of four. The number of undetected bad dies has to fall by orders of magnitude, not by a few percent.

### Stacks are getting taller and more expensive

[Semiconductor Testing Handbook](https://www.amazon.com/s?k=Semiconductor%20Testing%20Handbook%20by%20Erik%20Jan%20Marinissen&tag=isocline-20) on HBM testing, by test specialist Anne Meixner, lays out the trend:

- HBM stacks have grown from **2 dies to 12** over the past decade and will soon reach **16**.
- The number of HBM stacks in an AI package has grown from **4 to 8**.
- HBM accounts for "nearly half the cost of AI chips."

The base logic die carries extra weight. "Consider the stacked die — one base logic, and then 8 to 16 HBM," said Vernon Rodgers of Aehr Test Systems. "If it's bad, 16 dies get thrown away. So it's a huge multiplier in the yield curve."

Hanh Lai of Teradyne described the view from companies like Nvidia and AMD: "In the typical GPU package, a GPU is surrounded by eight HBM stacks. One defective HBM stack becomes very costly at that particular point."

### Stacking creates new defects

Testing dies before stacking isn't enough on its own, because stacking itself can damage them. According to Semiconductor Engineering's reporting:

- Through-silicon vias (TSVs), the vertical wires through each die, must align to microbumps within microns.
- Thinning wafers (memory dies are now 30 to 50 µm thick) and sawing them apart "can exacerbate existing cracks, slips, and scratches."
- Thermal compression bonding can cause opens, shorts, "head-in-pillow" joints where solder doesn't fully merge, and high-resistance connections.

## How HBM Gets Tested Today

Here's the standard flow, as described by Teradyne, Aehr, FormFactor, Amkor, and Synopsys engineers:

1. **Wafer test for both die types.** Memory and logic base-die wafers are tested separately. Memory dies run thousands of test patterns, 64 to 128 dies at a time. Built-in spare memory is used to repair failing cells.
2. **Wafer-level burn-in for memory.** Wafers are stressed at high temperature and voltage to make weak parts fail early. Rodgers explained that it finds weak devices, such as gate oxide problems, and stabilizes the stored charge in memory cells. "When you start stacking, you want to move left, and it's really what's driving [Wafer Level Burn-In Systems](https://www.amazon.com/s?k=Wafer%20Level%20Burn-In%20Test%20Systems%20by%20Aehr%20Test%20Systems&tag=isocline-20)."
3. **Hot and cold test, and repair.** Then the memory wafer is thinned, bumped, and cut into dies.
4. **Stacking on the logic wafer.** Memory dies are stacked onto base dies that are still part of a whole wafer.
5. **Intermediate stack tests.** Depending on the assembler, testing happens after each die is added, or after every 2 or 4. Testers reach the memory through the base die. Defective TSVs are repaired at each test insertion.
6. **Singulation and final test.** The stacked wafer is cut into individual stacks.

The number of test insertions for a 12-high stack ranges from **3 to 12**, depending on the assembly house's quality targets.

### What isn't done yet

Testing a stack after it's been cut from the wafer would check it in the exact form that goes into the GPU package, and it would allow active temperature control for each stack. Lai said "testing of singulated stacked dies is of interest, and prober companies are developing solutions." But it needs die carriers, handlers, and new thermal systems. The report concludes it "remains to be proven with unknown economic impact."

### Power and heat during test

Test equipment also has to power and cool the stack. Kevin Tran of FormFactor cited future HBM generations needing "power levels of up to **100 watts** per HBM stack" and data rates above 10 Gbps. Lai expects power to rise "more than 2X" from HBM3 to HBM4, on testers running up to 128 devices in parallel.

Rodgers compared a tall stack to a building: "The outside is cooled, but how do you get the heat out of the center?"

## The Test Paradox: Probing Can Break What It's Proving

### Force adds up

A probe card makes electrical contact with a die through thousands of fine needles. A January 2026 Semiconductor Engineering report by Gregory Haley describes how that step has become "one of the most mechanically aggressive and least forgiving steps in the entire flow."

- Each needle applies only one to a few grams of force.
- AI chips have I/O counts in the tens of thousands, so total force on large devices reaches **tens of kilograms**, and in extreme cases **200 to 300 kg**.
- That force lands on thin silicon or bonded structures that are rarely flat. Uneven surfaces concentrate stress in unpredictable places.

Jeorge Hurtarte of Teradyne noted that engineers may now be probing "an interposer or a chip-on-wafer module that's 100 mm x 100 mm or larger."

### Damage that passes the test

The damage takes two main forms:

- **Punch-through:** "The probe needle penetrates the aluminum pad and exposes the oxide underneath," said Woo Young Han of Onto Innovation.
- **Bump deformation:** Vertical probes can compress bumps during contact, changing their height and shape.

The second kind is harder to catch. A die can pass every electrical test while its connections have lost mechanical margin they'll need during assembly or years of thermal cycling. "A lot of the concern isn't whether the device passes probe," said Dan Campion of Cohu. "It's whether you've consumed mechanical margin that the device needs later."

The window is narrow. Too little force gives unreliable contact resistance. Too much damages the pad. Brent Bullock of Advantest added that weak contacts can hide during test: "Contact resistance issues often don't show up until you're at operating current."

The result is a shift in how KGD is defined. "Customers are asking us to detect punch-through and probe damage across the entire wafer," said Han. "That tells you they no longer trust electrical results alone to define a known good die."

### Ways around it

Manufacturers are touching the real connections less:

- **Sacrificial test pads.** The JEDEC HBM layout reserves space for larger test pads among the microbumps. Probing those instead of the bumps protects the real connections. According to Rodgers, it also makes probe cards far cheaper: "You don't need to go spend **$500,000** on a probe card. They can save up to **80%** on the cost of a probe card."
- **Built-in test.** On-die test circuits like memory built-in self-test (MBiST) let testers reach the stack through a few pads. "If you have good DFT coverage, you don't need to touch every I/O," said Campion.
- **Post-probe inspection.** Wafers are measured before and after probing to see what the probe physically did.

## Hybrid Bonding Makes It Harder

### No bumps, no margin for particles

HBM today uses microbumps, tiny solder connections between dies. The next step is **hybrid bonding**, where copper pads and surrounding dielectric bond directly with no solder. That allows thinner stacks and much finer pitch. It also requires a surface that's flat and clean at the nanometer scale.

That's a problem for testing. A January 2026 Semiconductor Engineering report by Bryon Moyer quoted Pax Wang of UMC:

> "With microbumps, we can test the memory layers before soldering the microbumps together, but if we change to hybrid bonding, the testing flow will be very difficult."

> "Hybrid bonding requires a very clean surface because no particles are allowed on the bonding interface. Testing is a particle source."

UMC's solution is to test first, then repair the surface: "We use surface planarization to repair the overall interface before bonding."

### Postponed, not solved

For now, the HBM industry has avoided the problem. JEDEC raised the maximum module height from **720 µm to 775 µm**, leaving enough room for 16-high HBM4 stacks with microbumps. Microbump pitch is moving from about 40 µm toward **10 µm** for HBM4.

Hybrid bonding is now expected with **HBM5**, around the end of the decade.

Elsewhere in the industry, hybrid bonding is moving to even finer pitches. Onto Innovation's Damon Tsai told Semiconductor Engineering that customers are pushing "down to 6µm, 5µm, and even smaller pitches." At those dimensions, direct probing of the real bonding pads isn't practical, so pre-bond test has to rely on sacrificial pads, built-in test, or both.

## When Testing Can't Be Perfect: Repair After Bonding

### Spare lanes

Since some defects will get through, and bonding creates new ones, chip interfaces are being designed to repair themselves. An August 2025 Semiconductor Engineering report by Meixner describes the approach:

- HBM and UCIe interfaces include **spare lanes**. When a lane (one signal connection between dies) fails, a spare takes its place.
- Repair can happen at wafer test, after bonding, or in the field.
- Repair results are stored in on-chip fuses so they persist.

Sreejit Chakravarty of Ampere, who chairs the IEEE working group on chiplet interconnect test and repair, gave an example: "Let's say we have 30 lanes and 2 spares." Built-in test finds lane 17 bad, swaps in a spare, and reruns to confirm.

### Failure patterns depend on the bonding method

Chakravarty explained that each assembly technology fails differently:

| Technology | Typical pitch | Dominant failure |
|---|---|---|
| Intel EMIB bridge | 25 µm | Opens, mostly single lanes |
| Microbumps on silicon interposer | As small as 25 µm | Shorts from merged solder, often two adjacent lanes |
| Hybrid bonding | 5–10 µm | Clusters: a particle ruins "a whole bunch of connections" around it |

That last row changes how spares are arranged. According to the report, UCIe Consortium chairman Debendra Das Sharma noted that a single defect may affect a **5 × 5** area of pads. The UCIe 3D approach groups I/O into modules that can be swapped as a unit, rather than spare lanes scattered one at a time.

### Matching repaired dies

Repair creates a new logistics problem. Ken Lanier of Teradyne pointed out that if a die has used spare lanes, "the packaging process needs to ensure that whatever die that repaired die is connected to has a matching set of working lanes." A die is no longer just good or bad. It carries a record of what's been repaired.

## Standards for Testing Through a Stack

Two IEEE standards address how to test dies that can't be reached directly once stacked:

- **IEEE Std 1838-2019**, published in March 2020 after about eight years of work, defines test features each die includes so a stack can be tested "in both pre-stacking and post-stacking situations." It adds a die wrapper around each die's boundary, a serial control path, and an optional high-speed parallel port for passing test data up and down the stack. It focuses on TSV-connected stacks and builds on earlier board-level and SoC test standards (IEEE 1149.1 and 1500).
- **IEEE P3405**, still in development, targets chiplet interconnect test and repair between dies from different designers. Its working group presented it at the 2024 VLSI Test Symposium.

## What Changes Next

**Speculation:** "Known-good die" will increasingly mean a data record, not a pass/fail result. The pieces are already appearing. Customers want probe-damage metrology across whole wafers, repaired dies have to be matched by their lane maps, and yield tools trace every die in a stack back to its wafer lot and burn-in history. A die's value in a stack will depend on that record.

**Speculation:** Hybrid-bonded HBM will push the industry further toward repair than toward perfect pre-bond test. The trend is visible in the cluster-aware repair design in UCIe 3D and P3405. Direct probing of 5–10 µm hybrid-bond pads isn't practical, and every probe contact risks contaminating the bond surface. Designing stacks that tolerate some bad connections looks cheaper than proving every connection before bonding.

**Speculation:** Testing singulated stacks will arrive when stacks get expensive enough to pay for it. With 16-high stacks, up to 100 W per stack in test, and eight stacks per GPU package, the cost of a bad stack found at final package test keeps climbing. At some point the handlers and thermal systems will cost less than the scrap.

---

*This article connects to "Chiplets and the UCIe Standard," "Memory Goes Underneath," "Cooling From Inside the Silicon," and "Wafer-Scale Chips and the Yield Problem," which covers assembling pre-tested chiplets across a full wafer. A natural follow-up is the inspection side: the optical, acoustic, and electrical methods used to find voids and misalignment in hybrid bonds before they become field failures.*

---

**Stay in the loop.**
Project Isocline publishes deep-dive technical analysis on AI infrastructure, energy systems, and the engineering decisions shaping the next decade of compute. No noise. No fluff.

[Subscribe to the newsletter →](https://isocline.kit.com)

*You can unsubscribe at any time.*