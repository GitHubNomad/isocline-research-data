### STAT_ROW

- **The mismatch:** copper expands at about 17 ppm/°C, silicon at 2.6, silicon dioxide at 0.5 (Springer review, 2025)
- **What it produces:** for 50 µm TSVs, a 150 °C swing generates interfacial shear stress above 80 MPa (Springer review, 2025)
- **Test result:** composite-copper joints showed 3.1% resistance drift after 1,000 cycles between −16 °C and 160 °C, with electromigration lifetime 6.45× conventional copper (Small Methods, 2025)
- **Where cracks start:** in simulation, the SiCN-to-SiCN seam is the most vulnerable site on heating; 350 °C anneal carries significant crack risk, below 250 °C minimizes it (Micromachines, 2024)
- **Track record:** hybrid-bonded image sensors have shipped since 2016; production logic today uses 9 µm pitch (Semiconductor Engineering, 2020/2026)
- **The open case:** HBM hybrid bonding yield is estimated near 10% against a 60% commercial threshold; JEDEC is relaxing stack height from 775 µm to about 900 µm, deferring the need (36Kr, 2026)

### RISK_TABLE

- **CTE-driven copper protrusion and delamination** — Severity: High · Technical barrier: copper yields plastically under repeated cycling against dielectric that barely expands · Market barrier: none · Mitigation: SiO₂/SiCN dielectric choice, lower anneal, nanotwinned copper [SOURCE: Thermal Issues Related to Hybrid Bonding of 3D-Stacked HBM (Electronics) | https://www.mdpi.com/2079-9292/14/13/2682 | 2025]
- **Dielectric seam cracking** — Severity: Med · Technical barrier: SiCN–SiCN and SiCN–SiO₂ seams carry highest peeling stress on heating; low adhesion energy at SiCN–SiO₂ · Market barrier: none · Mitigation: anneal below 250 °C, dishing control [SOURCE: Assessment of the Risk of Crack Formation at a Hybrid Bonding Interface | https://www.mdpi.com/2072-666X/15/11/1332 | 2024]
- **Moisture at the interface** — Severity: Med · Technical barrier: queue time between CMP and bonding lets moisture weaken the bond and corrode pads · Market barrier: batch anneal economics for HBM · Mitigation: short queue times, protective layers, immediate bonding after activation [SOURCE: Making Hybrid Bonding Better (Semiconductor Engineering) | https://semiengineering.com/making-hybrid-bonding-better/ | 2026]
- **Stress accumulation in tall stacks** — Severity: High · Technical barrier: stacks beyond 12 layers accumulate heat and mechanical stress; one bad layer scraps the stack · Market barrier: yield near 10% vs 60% needed · Mitigation: staggered stacking, warpage control, thicker-die TCB as interim [SOURCE: Hybrid Bonding: Has the Inflection Point Arrived? (36Kr) | https://eu.36kr.com/en/p/3756077063209481 | 2026]

### TREND_PROJECTIONS

- **Near term — hybrid bonding in high-volume HBM slips to HBM4E/HBM5 (2028–2030), with microbumps kept for HBM4** | Confidence: Medium | [SOURCE: Making Hybrid Bonding Better (Semiconductor Engineering) | https://semiengineering.com/making-hybrid-bonding-better/ | 2026]

### VERIFIED_SOURCES

[SOURCE: Thermal Issues Related to Hybrid Bonding of 3D-Stacked HBM: A Comprehensive Review (Electronics, MDPI) | https://www.mdpi.com/2079-9292/14/13/2682 | 2025]
[SOURCE: Cu–Cu hybrid bonding technology: from physical mechanisms to system integration for 3D ICs (Springer) | https://link.springer.com/article/10.1007/s44275-025-00036-1 | 2025]
[SOURCE: Le & Choa, Assessment of the Risk of Crack Formation at a Hybrid Bonding Interface Using Numerical Analysis (Micromachines) | https://www.mdpi.com/2072-666X/15/11/1332 | 2024]
[SOURCE: Hsu et al., Failures of Cu-Cu Joints under Temperature Cycling Tests (Materials) | https://pmc.ncbi.nlm.nih.gov/articles/PMC9324419/ | 2022]
[SOURCE: Chen et al., Nanograin-Twin-Nanograin Alternating Composite Structure ... Cu–Cu Bonding at Low Thermal Budgets (Small Methods) | https://pubmed.ncbi.nlm.nih.gov/40685836/ | 2025]
[SOURCE: Cherman et al. (imec), Thermal, Mechanical and Reliability Assessment of Hybrid Bonded Wafers, Bonded at 2.5 µm Pitch (ECTC 2020) | https://doi.org/10.1109/ECTC32862.2020.00092 | 2020]
[SOURCE: Peters, Making Hybrid Bonding Better (Semiconductor Engineering) | https://semiengineering.com/making-hybrid-bonding-better/ | 2026]
[SOURCE: Peters, Hybrid Bonding Moves Into The Fast Lane (Semiconductor Engineering) | https://semiengineering.com/hybrid-bonding-moves-into-the-fast-lane/ | 2022]
[SOURCE: LaPedus, The Race To Much More Advanced Packaging (Semiconductor Engineering) | https://semiengineering.com/the-race-to-much-more-advanced-packages/ | 2020]
[SOURCE: Shao, Hybrid Bonding: Has the Inflection Point Arrived? (36Kr) | https://eu.36kr.com/en/p/3756077063209481 | 2026]
[SOURCE: Central Semiconductor, Package Qualification Summary citing JESD22-A104 | https://www.centralsemi.com/docs/QUALITY/PRD/PRD00001.PDF | n.d.]
