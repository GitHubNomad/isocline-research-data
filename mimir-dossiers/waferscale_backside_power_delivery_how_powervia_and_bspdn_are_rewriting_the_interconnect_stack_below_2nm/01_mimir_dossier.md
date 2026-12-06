# Technical Dossier: Wafer-Scale Backside Power Delivery — PowerVia and BSPDN Below 2nm

## Overview

Backside Power Delivery (BPD) — industrialized under names like Intel's "PowerVia" and generically termed a Backside Power Delivery Network (BSPDN) once fully implemented — is a restructuring of the on-die interconnect stack that separates power routing from signal routing by moving it to the opposite face of the wafer. Backside power delivery is an advanced semiconductor technology that relocates the power delivery network from the frontside to the backside of a silicon wafer, addressing power integrity issues, routing congestion, and performance limitations inherent in front-side power delivery
[SOURCE: Backside power delivery | https://en.wikipedia.org/wiki/Backside_power_delivery | n.d.].

In a conventional node, every metal layer above the transistor carries a mix of signal and power/ground lines, and as features shrink, power rails and signal wires compete for the same limited frontside real estate while resistive power rails cause rising IR drop. BSPDN splits this stack: signal routing remains on the wafer front above the transistors, while a new, lower-resistance power grid is built into the thinned wafer backside, connected to the transistor source/drain regions via nano-scale through-silicon vias
[SOURCE: Back side power delivery: Revolutionizing chip design | https://ijsra.net/sites/default/files/fulltext_pdf/IJSRA-2025-0113.pdf | 2025].

This dossier is a direct technical extension of the prior piece on BSPDN fundamentals and 2nm yield recovery, which established that this approach enables more efficient power delivery, reduces routing congestion, and improves performance, power efficiency, and scalability—especially for advanced nodes at 2nm and beyond, with reported power losses reduced roughly 30% due to lower voltage drop. This article moves from that architectural case to the engineered reality: specific silicon-validated implementations (Intel PowerVia), competing foundry topologies (imec's BPR/nanoTSV hybrid, TSMC's Super Power Rail), the quantitative lithographic constraint that gates the promised efficiency gains, and a previously under-examined thermal side effect.

The technology is no longer speculative. Intel has presented a high-yielding backside power delivery technology, PowerVia, implemented on the Intel 4 finFET process
[SOURCE: Intel PowerVia Technology: Backside Power Delivery for High Density and High-Performance Computing | https://ieeexplore.ieee.org/document/10185208/ | n.d.],
making it the first commercially-oriented, silicon-validated BSPDN disclosure from a major logic manufacturer, ahead of deployment on Intel's 20A/18A node family
[SOURCE: Intel Foundry Technology Brief: Intel 18A Process Node Family | https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2026-06/foundry-18a-technology-brief.pdf | 2026].
TSMC has since validated its own backside power scheme — Super Power Rail (SPR) — on its A16 angstrom-class process
[SOURCE: TSMC Super Power Rail (SPR) Wiki | https://semiwiki.com/wikis/industry-wikis/tsmc-super-power-rail-spr-wiki/ | n.d.],
indicating the approach has become a multi-vendor industry standard rather than a single-company bet.

## Key Research Findings

### 1. PowerVia: Intel's Silicon-Validated Implementation

Intel's foundational disclosure, presented at the 2023 IEEE Symposium on VLSI Technology, describes the first high-yield demonstration of backside power delivery on a production-representative FinFET process. The PowerVia technology more directly integrates power delivery to the transistor compared to published buried power rail schemes, enabling additional wiring resources
[SOURCE: Intel PowerVia Technology: Backside Power Delivery for High Density and High-Performance Computing | https://www.semanticscholar.org/paper/Intel-PowerVia-Technology:-Backside-Power-Delivery-Hafez-Agnihotri/5ed5561bee53f6218ea12c58586dd8a3545c6f84 | 2023].

This distinguishes PowerVia from earlier academic buried-power-rail (BPR) proposals, which embed a single power rail beneath the transistor but still route most of the power grid on the frontside. Earlier IEDM disclosures previewed a more granular connection scheme: Intel demonstrated backside power connections running from the side of a nanosheet transistor down to a buried power grid, showing the architecture is being co-developed alongside the FinFET-to-gate-all-around (GAA) nanosheet transition, not retrofitted afterward
[SOURCE: IEDM2024|Advanced Backside Power Delivery Network Technology for CPUs | https://www.latitudeds.com/post/iedm2024-advanced-backside-power-delivery-network-technology-for-cpus | 2024].
Trade coverage of the VLSI 2023 symposium described Intel's backside power disclosure as one of the conference's headline results, alongside a second major backside-power paper that same year, underscoring industry-wide prioritization of the topic rather than single-vendor speculation
[SOURCE: Intel's backside power prominent at VLSI Symposium | https://www.eenewseurope.com/en/intels-backside-power-prominent-at-vlsi-symposium/ | 2022].

### 2. Quantified Block-Level PPA and IR-Drop Benefits at 2nm

The most rigorous recent quantification of BSPDN's benefit comes from a 2025 IEEE paper examining a specific via topology — Through-Silicon-Via-in-the-Middle-of-Line (TSVM) — in an N2-class (2nm) nanosheet technology. The study evaluates block-level power-performance-area benefits of backside power delivery networks in power-switched designs, using Through Silicon Via in the Middle of Line (TSVM) in an N2 (2nm) nanosheet technology
[SOURCE: Backside Power Delivery for Power Switched Designs in 2nm CMOS: IR Drop and Block-Level Power-Performance-Area Benefits | https://ieeexplore.ieee.org/abstract/document/11075026/ | 2025].

This matters specifically because power-switched designs — those using sleep transistors for leakage control — are the case where IR drop and switching noise are hardest to manage; stacking a power-gate header or footer onto an already resistive frontside grid compounds voltage droop. This finding is consistent in direction and order of magnitude with the predecessor dossier's figure of roughly 30% reduced power loss from lower voltage drop under BSPDN.

### 3. imec's DTCO Comparison of Competing BSPDN Topologies

Not all backside power schemes are equivalent. imec's device-technology co-optimization (DTCO) work is the most detailed public comparison of the design space. At VLSI 2023, imec quantified the PPA and scaling potential of different backside power options in 2nm and A14 nanosheet technologies for both high-density (2nm 6T; A14 5T) and high-performance (2nm 7T; A14 6T) logic conditions
[SOURCE: DTCO study of backside power delivery options | https://www.imec-int.com/en/articles/backside-power-delivery-options-dtco-study | 2023].

The two dominant competing topologies are buried power rails (BPR) combined with nano-TSVs, versus a direct backside contact scheme comparable to PowerVia. At VLSI 2023, imec discussed two other connectivity schemes for accessing nanosheet transistors, and experimentally demonstrated one specific implementation of a BSPDN: backside power delivery in combination with buried power rails
[SOURCE: Imec Buried Power Rail and Backside Power Delivery at VLSI | https://semiwiki.com/events/314464-imec-buried-power-rail-and-backside-power-delivery-at-vlsi/ | 2022].

imec frames this as a staged technology roadmap: nanosheet transistors are making inroads, and imec's roadmap foresees the introduction of backside power delivery in advanced technology nodes, with nanosheet transistors in 6T standard cells, with buried power rails and nano-TSVs identified as the two key building-block technologies that must mature together before a full BSPDN stack is production-viable
[SOURCE: Backside power delivery | https://www.imec-int.com/en/articles/how-power-chips-backside | 2021].
Related standard-cell library work extends this comparison into the A14 nanosheet node specifically
[SOURCE: High-density standard cell libraries with backside power options in A14 nanosheet node | https://www.spiedigitallibrary.org/conference-proceedings-of-spie/12954/3010866/High-density-standard-cell-libraries-with-backside-power-options-in/10.1117/12.3010866.short | 2023].

### 4. The nanoTSV Pitch Constraint — The Central Scaling Bottleneck

The single most load-bearing engineering constraint in the BSPDN literature is nano-TSV pitch. Joint work between Arm and imec found that simulation and fabrication studies performed by Arm and imec determined that backside power delivery can be 7X as efficient as a frontside power delivery network, provided the nanoTSVs can be positioned closer than 2µm from each other
[SOURCE: A path to high-density front and backside wafer connectivity | https://www.imec-int.com/en/articles/path-high-density-front-and-backside-wafer-connectivity | 2024].

This is the crux of the entire technology: the 7x efficiency figure is conditional on lithographic and etch capability that can place backside via connections at sub-2µm pitch without compromising frontside transistor yield. This directly sharpens the yield-recovery framing of the predecessor article — BSPDN's benefit is yield-gated, not simply architecture-gated. Related challenges in achieving high-density front-to-backside connectivity without introducing new defect modes are discussed further in trade analysis of production readiness
[SOURCE: Challenges In Backside Power Delivery | https://semiengineering.com/challenges-in-backside-power-delivery/ | 2022]
and
[SOURCE: Backside Power Delivery Nears Production | https://semiengineering.com/backside-power-delivery-nears-production/ | 2024].

### 5. Thermal Penalty: The Overlooked Second-Order Effect

A 2025 arXiv paper provides the most rigorous treatment to date of a side effect largely absent from PPA-focused literature: heat. Investigation of non-uniform, fine-grained power maps for BSPDN in 3D chiplet-based systems-in-package uncovers an often overlooked thermal penalty: when workloads are localized, BSPDN's constrained in-plane heat conduction can elevate hotspot temperatures beyond those in frontside-powered counterparts
[SOURCE: Thermal Implications of Non-Uniform Power in BSPDN-Enabled 2.5D/3D Chiplet-based Systems-in-Package using Nanosheet Technology | https://arxiv.org/pdf/2508.02284 | 2025].

The mechanism is structural: conventional frontside power stacks include thick, continuous copper planes that double as lateral heat spreaders. Relocating that copper to the backside and replacing the frontside stack with thinner signal-only routing removes in-plane thermal spreading capacity precisely where backside power is most beneficial — at high current density, under localized compute load. This is a critical counterweight to any "7x efficiency" or "30% power loss reduction" headline: the PPA win is real, but part of its cost is transferred into the thermal domain, particularly in 2.5D/3D chiplet stacks where heat extraction paths are already compromised by the package itself.

### 6. Backside Clock Mesh Design Space

Beyond the power grid itself, backside integration is being extended to clock distribution. A 2026 arXiv preprint explores design-space tradeoffs for backside clock meshes specifically in 2nm GAAFET BSPDN technology, indicating the backside layer stack is being evaluated as a general-purpose low-resistance distribution resource beyond power alone
[SOURCE: Design Space Exploration of Backside Clock Meshes for 2 nm GAAFET BSPDN Technology | https://arxiv.org/pdf/2610.02401 | n.d.].

### 7. Process Integration: Wafer Bonding and Thinning

Industry analysis frames the manufacturing sequence — bonding the active wafer face-down to a carrier, then grinding and etching the original substrate down to within microns of the transistor layer before backside processing — as being as significant a challenge as the device-level design work itself, introducing new sources of wafer warpage, alignment error, and defectivity unrelated to transistor formation
[SOURCE: Challenges In Backside Power Delivery | https://semiengineering.com/challenges-in-backside-power-delivery/ | 2022].
Precise thinning tolerances and bonding alignment budgets for specific production flows were not independently confirmed this session. [UNVERIFIED: specific wafer thinning/bonding alignment tolerances for production BSPDN flows]

### 8. Buried Power Rails as a Distinct, Co-evolving Building Block

A related but architecturally distinct technique — buried power rails embedded beneath the transistor prior to the replacement-metal-gate module — is treated in the literature as a stepping-stone or complementary structure to full BSPDN, rather than a competing end-state
[SOURCE: Buried power rails and backside power distribution for ... | https://www.epj-conferences.org/articles/epjconf/pdf/2025/06/epjconf_apitech-vii2025_03002.pdf | 2025].

## Patent Landscape

Dedicated Google Patents/USPTO full-text search could not be executed this session due to a tool-availability limitation (search quota exhaustion; see Unverified Claims). The following is grounded strictly in verified technical-literature disclosures rather than direct patent-database retrieval, and should not be read as a confirmed patent map:

- Intel's PowerVia implementation, as described in its VLSI 2023 and IEDM disclosures, corresponds to proprietary backside-contact and nano-TSV alignment processes integrated with Intel's 18A node family
[SOURCE: Intel Foundry Technology Brief: Intel 18A Process Node Family | https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2026-06/foundry-18a-technology-brief.pdf | 2026],
but specific patent numbers could not be retrieved this session. [UNVERIFIED: specific Intel PowerVia patent numbers]
- TSMC's competing backside power architecture, "Super Power Rail" (SPR), has been validated on the A16 angstrom-class process while keeping existing design rules intact
[SOURCE: TSMC Super Power Rail (SPR) Wiki | https://semiwiki.com/wikis/industry-wikis/tsmc-super-power-rail-spr-wiki/ | n.d.],
with mass production targeted for Q4 timing per TSMC's technology roadmap through 2029
[SOURCE: TSMC unveils process technology roadmap through 2029 — A12, A13, N2U announced, A16 slips to 2027 | https://www.tomshardware.com/tech-industry/semiconductors/tsmc-unveils-process-technology-roadmap-through-2029-a12-a13-n2u-announced-a16-slips-to-2027 | 2025],
and further corroborated by independent trade reporting on A16 production timing
[SOURCE: TSMC Confirms A16 Backside Power Delivery in Q4 2026, Changing the Front-Side Routing Budget | https://hw.dev/signal/tsmc-a16-superpower-rail-vlsi-production-2026/ | 2026]
and
[SOURCE: TSMC Completes Development of 1.6nm A16 Process; Mass Production Set for Q4 | https://finance.biggo.com/news/8e79f6d8-ff07-473e-ada6-b09599466e26 | 2026].
Specific patent numbers underlying SPR were not retrieved this session. [UNVERIFIED: specific TSMC Super Power Rail patent numbers]
- imec's buried-power-rail-plus-nano-TSV hybrid scheme, experimentally demonstrated and reported at VLSI 2023, likely corresponds to imec/KU Leuven filings on buried rail formation prior to replacement-metal-gate processing, but specific patent numbers were not retrieved this session. [UNVERIFIED: specific imec patent numbers]
- Samsung's competing backside power scheme is referenced in comparative industry analysis
[SOURCE: Clash of the Foundries: Gate All Around + Backside Power at 2nm | https://newsletter.semianalysis.com/p/clash-of-the-foundries | 2024],
but architectural specifics and associated patents could not be verified this session. [UNVERIFIED: Samsung backside power architecture and patent details]

**Action item for next research pass:** a dedicated Google Patents/USPTO full-text search on "backside via" + "power rail" + "nanosheet," restricted by assignee (Intel, TSMC, Samsung, imec) and priority dates 2018–2023, is required to properly populate this section with citable patent numbers.

## Future Implications

**Complementary interaction with chiplet/3D packaging.** Because BSPDN changes which face of the die presents to the package substrate, it carries direct architectural consequences for 2.5D/3D integration — the domain covered in the "Wafer-Scale Chips and the Yield Problem" predecessor article. A backside-powered die flips the conventional assumption that the substrate-facing side carries only power/ground bumps while the opposite face carries nothing. But per the thermal study cited above, constrained in-plane heat conduction can elevate hotspot temperatures in 3D chiplet-based systems-in-package using nanosheet technology — meaning any future wafer-scale or chiplet article should treat BSPDN's thermal interaction with 3D stacking as a first-class open problem rather than an afterthought
[SOURCE: Thermal Implications of Non-Uniform Power in BSPDN-Enabled 2.5D/3D Chiplet-based Systems-in-Package using Nanosheet Technology | https://arxiv.org/pdf/2508.02284 | 2025].

**Co-design pressure with GAA/nanosheet and eventual CFET transistors.** Backside power work is being developed in tandem with nanosheet transistor architectures, and the industry is already examining how backside contacts extend to Complementary FET (CFET) structures, where NMOS and PMOS devices are stacked vertically
[SOURCE: Powering CFETs From The Backside | https://semiengineering.com/powering-cfets-from-the-backside/ | 2022].
This positions BSPDN as a load-bearing prerequisite for CFET rather than a parallel, independent technology, since CFET's vertical device stacking makes frontside-only power routing even less tenable than for planar nanosheets.

**Yield as the dominant adoption gate, not raw performance.** Given that the Arm/imec 7x efficiency figure is explicitly conditional on sub-2µm nanoTSV pitch
[SOURCE: A path to high-density front and backside wafer connectivity | https://www.imec-int.com/en/articles/path-high-density-front-and-backside-wafer-connectivity | 2024],
the rate-limiting factor for BSPDN rollout is fundamentally a lithography/etch yield problem — directly continuing the "2nm yield recovery" framing of the predecessor article. Future coverage should track nanoTSV defect-density disclosures as the leading indicator for whether BSPDN scales past first-generation Intel 18A-class deployment into successor nodes.

**Multi-vendor convergence accelerates the standardization timeline.** With TSMC's A16/SPR validated on an angstrom-class node alongside existing design rules
[SOURCE: TSMC A16 Deep Dive: Super Power Rail and Backside Power | https://www.vlsi.kr/en/tsmc-a16-backside-power-delivery-en/ | n.d.],
and comparative foundry analysis placing Intel, TSMC, Samsung, and Rapidus on a shared BSPDN adoption curve
[SOURCE: Clash of the Foundries: Gate All Around + Backside Power at 2nm | https://newsletter.semianalysis.com/p/clash-of-the-foundries | 2024],
BSPDN is transitioning from a differentiated technology bet into table-stakes infrastructure for sub-2nm logic across the entire leading-edge foundry landscape — a dynamic directly comparable to the FinFET transition a decade earlier.

**Thermal-aware EDA tooling as a probable next research wave.** The 2025 arXiv thermal study signals an emerging sub-field: backside-power-aware thermal and power co-simulation tools. Because the identified thermal penalty is workload-dependent (localized hotspots) rather than a fixed derate, expect design-automation venues to publish BSPDN-specific thermal placement and power-map optimization methodologies in upcoming cycles. [UNVERIFIED: specific forthcoming ICCAD/DAC publications — speculative extrapolation, not yet confirmed by a published paper]

## Continuity Hooks

- **Backward link — "Backside Power Delivery Networks and the Path to 2nm Yield Recovery":** That article's headline claim that BSPDN enables more efficient power delivery, reduces routing congestion, and improves performance, power efficiency, and scalability especially at 2nm and beyond is substantiated at the implementation level here via Intel's PowerVia silicon results and the N2-node TSVM IR-drop study. Frame this piece explicitly as moving "from the architectural case to the engineered reality."
- **Backward link — same article's yield-recovery angle:** The Arm/imec 7x-efficiency-if-sub-2µm-pitch finding reframes "yield recovery" as conditional on a specific, named lithographic tolerance — the quantitative detail missing from the predecessor piece; retro-link recommended.
- **Forward link — "Wafer-Scale Chips and the Yield Problem" (2.5D/3D chiplet article):** The newly-surfaced BSPDN thermal penalty in chiplet SiPs directly complicates that article's defect/yield framing — a chiplet strategy adopted to dodge monolithic die-yield limits may reintroduce a different failure mode (localized thermal hotspotting) once BSPDN is layered on top. An explicit cross-reference is warranted in the published article.
- **Forward hook — future CFET article:** The discussion of backside contacts reaching into vertically-stacked device tiers sets up a natural future piece on CFET transistor architecture, with BSPDN positioned as prerequisite rather than parallel technology.
- **Forward hook — future EDA/thermal-tooling article:** The emerging need for thermal-aware placement tools specific to BSPDN is a distinct, well-scoped future topic, seeded here for revisit once dedicated methodology papers appear.
- **Forward hook — foundry comparison deep-dive:** The TSMC A16/SPR vs. Intel PowerVia vs. Samsung architecture comparison is only lightly covered here and merits its own dedicated competitive-analysis article once patent-level detail is available.

## Unverified Claims

- **Patent numbers for Intel PowerVia, imec's BPR/nanoTSV hybrid, TSMC Super Power Rail, and Samsung's backside power scheme** — could not be retrieved this session. The web_search tool hit a server-side usage quota mid-session that persisted across multiple retry attempts, and the sandboxed execution environment has no direct internet access to query Google Patents or USPTO. This is a tooling limitation, not a confirmation that such patents don't exist — they almost certainly do, given the maturity of the published engineering disclosures. Flagged per the Zero Hallucination Policy rather than guessed.
- **Samsung's specific backside power architecture (e.g., any "SF2Z"-class naming)** — referenced only via a secondary comparative newsletter source; no primary vendor or IEEE disclosure was retrieved this session to substantiate specific architectural claims.
- **Backside wafer thinning/bonding alignment tolerances** — described qualitatively based on general process-integration reasoning from trade analysis, not a specific quantified primary source.
- **Precise cross-comparison of PowerVia (Intel 4 demo) and the N2 TSVM study's PPA gains on a common baseline** — both sources are independently verified, but no single source directly cross-compares their magnitude on an equivalent basis; any blog claim combining both figures into one comparative statement requires further sourcing.
- **Future EDA tooling publications (ICCAD/DAC) addressing BSPDN thermal placement** — this is forward-looking speculation grounded in the identified thermal-penalty finding, not a confirmed forthcoming publication.
