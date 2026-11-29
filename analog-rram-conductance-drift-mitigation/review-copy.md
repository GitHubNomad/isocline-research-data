# REVIEW COPY — Weights That Won't Hold Still: How Analog RRAM Chips Fight Conductance Drift

## SEO Metadata
- Slug: analog-rram-conductance-drift-mitigation
- Meta Description: Programming waits, differential encoding, noise-robust training, and SRAM corrections keep analog RRAM inference accurate despite conductance drift.
- Focus Keyword: analog rram conductance drift
---
---
title: "Analog RRAM Conductance Drift: Programming, Encoding, and Runtime Fixes for Edge Inference"
slug: "analog-rram-conductance-drift-mitigation"
metaDescription: "Programming waits, differential encoding, noise-robust training, and SRAM corrections keep analog RRAM inference accurate despite conductance drift."
focusKeyword: "analog rram conductance drift"
secondaryKeywords: ["rram programming verify", "neuromorphic edge inference", "conductance drift compensation", "in-memory computing accuracy"]
suggestedInternalLinks: ["/analog-in-memory-computing-transformer-attention", "/sub-milliwatt-keyword-spotting", "/ferroelectric-hfo2-memory"]
---
# Weights That Won't Hold Still: How Analog RRAM Chips Fight Conductance Drift

## At a Glance

- **The problem:** Resistive RAM can store a neural-network weight as an analog conductance, but that conductance keeps moving after it's written. NeuRRAM's designers found most of the change happens within one second of programming. Other published results report an HfOx network losing 7 percentage points of accuracy in one second, and a tungsten-oxide network falling from 98% to 10% in four days.
- **Why the headline specs miss it:** Single-level RRAM reaches 10-year retention because its "0" and "1" sit far apart. Analog weights use many closely spaced levels, and CEA-Leti researchers note that the instability hides in the tails of arrays larger than several thousand devices, where small test samples don't reach.
- **Fix one — program smarter:** Adding a 5-second wait before each verify step, and re-programming cells that moved, kept a 130 nm RRAM classifier at 95% accuracy for more than two months. Without it, accuracy fell within hours. The price was about three times more program-and-verify iterations.
- **Fix two — compensate at runtime:** IBM's phase-change memory work shows what a well-behaved drift model allows. One global scale factor, plus refreshed batch-norm statistics, kept a ResNet-32 at 93.5% or better after a day. The same network fell to about 10% within roughly 1,000 seconds with no compensation.
- **Fix three — never rewrite the RRAM:** A 2025 simulation study stored small low-rank corrections in SRAM and brought a drifted ResNet-50 to 69.53% ImageNet accuracy (baseline 75.73%) using 10 calibration samples and 2.34% of the parameters.
- **Commercial status:** TetraMem reported first silicon of its 22 nm multi-level RRAM [In-Memory Computing: Circuits, Systems, and Applications](https://www.amazon.com/s?k=in-memory%20computing%20circuits%20systems%20applications&tag=isocline-20) TSMC, in May 2026, with evaluation sampling expected to begin in the second half of the year.

---

**"Analog In-Memory Computing for Transformer Attention: The Charge-Domain Revival"** argued that memory choice follows the workload. Charge-domain gain cells suit a key-value cache that changes every token. Resistive memories suit static weights that are written once and read billions of times.

That second half deserves a closer look, because "written once" is where the trouble begins. An analog resistive weight doesn't stay where it was put. This article is about how far it moves, why, and the layers of engineering that analog RRAM chips now use to keep inference accurate anyway.

## Why Analog Weights Are Harder Than Bits

RRAM stores information in a conductive filament formed inside a thin oxide, typically hafnium oxide. A voltage pulse of one polarity (SET) grows the filament and raises conductance. A pulse of the opposite polarity (RESET) partly dissolves it. In a crossbar array, each cell's conductance multiplies its input voltage (Ohm's law), and the currents sum along a column (Kirchhoff's law). That's a matrix-vector multiplication done by physics, without moving weights between memory and a processor.

For digital storage, RRAM only needs two states. A 2022 paper from CEA-Leti and CNRS researchers (Esmanhotto, Vianello and colleagues) puts the contrast directly: with two levels, instability "is not a major concern, as long the zero and one levels remain well separated, and 10 years retention can be obtained." For analog or multilevel use, it "is a major concern."

The paper adds a warning about how the problem gets missed. Instability "occurs at the tails of the conductance distribution of arrays exceeding several thousands of devices." Measure a handful of cells in the lab and the device looks stable. Program a real network and the outliers show up.

The results the paper collects from earlier studies show how serious this can be:

- An HfOx RRAM network trained on MNIST lost **7 percentage points of accuracy in one second** (Xi et al.).
- An Al:HfOx RRAM network was estimated to degrade from **99% to 93% in 23 days at 85 °C** (Zhao et al.).
- A tungsten-oxide network dropped from **98% to 10% in four days** (Lin et al.). The same group proposed compensation circuitry, which the CEA-Leti authors describe as having "a very high overhead cost" while still not eliminating the accuracy loss.

### What's moving inside the filament

The physical explanation is atomic. In [Resistive Switching Memories: Devices, Models, and Applications](https://www.amazon.com/s?k=resistive%20switching%20memories%20devices%20models&tag=isocline-20) made of oxygen vacancies and metal precipitates. Oxygen interstitials, scavenged by the titanium electrode layer, and vacancies diffusing randomly into or out of the filament make it unstable. Ab initio simulations by Clima and colleagues, cited in the paper, attribute the strongly relaxing tails to high-energy oxygen vacancies settling toward lower-energy positions.

Two features of this behavior shape every fix that follows:

1. **It's front-loaded.** The [Neuromorphic Computing: From Materials to Systems](https://www.amazon.com/s?k=neuromorphic%20computing%20hardware%20book&tag=isocline-20), *Nature*, 2022) found most of the change happens within one second of programming, and that "the initial conductance relaxation happens at a faster rate than longer term retention degradation."
2. **It's statistical, not a smooth curve.** NeuRRAM measured the resulting spread as roughly Gaussian, with an average standard deviation of about 2.8 μS. In a chip whose conductance window is only 1 to 40 μS, that's a lot of noise.

## Layer One: Screen Out Unstable Cells While Programming

If most instability shows up in the first seconds, the programming loop is the cheapest place to catch it.

### Iterate the write

NeuRRAM, a 48-core chip with 3 million RRAM devices, programs weights with incremental-pulse write–verify. Pulse, read, and repeat until the cell lands within ±1 μS of its target, which takes about 8.52 SET/RESET pulses per cell on average. Each weight uses two cells as a differential pair. Running three iterative programming passes cut the relaxation spread from about 2.8 μS to about 2 μS, a 29% reduction.

### Wait before you verify

The CEA-Leti team went further by changing *when* the verify happens. Their chip integrated RRAM into the back end of a 130 nm foundry CMOS process, with a TiN/HfO2/Ti/TiN stack using 5 nm of hafnium oxide and 10 nm of titanium. The modified loop adds a wait after each SET and before the verify read. Any cell that drifts during the wait fails verify and goes back into the queue, until it settles into a state with a more stable filament.

The details:

- **Wait length:** 5 seconds. Waits of 5 s and 30 s gave nearly the same distributions, so 5 s was enough to predict long-term stability.
- **Stability:** Conductance distributions matched when read at 60 seconds and at 12 hours.
- **Cost:** About three times more program-and-verify iterations per device, and longer total programming time.

The test system was a 32×32 in-memory computing array running a two-layer perceptron. It classified ECG recordings into normal heartbeats and four kinds of arrhythmia. Accuracy peaked at 95% with nine conductance levels per cell. Arrays programmed the conventional way lost accuracy within hours, a result repeated on three separate dies. Arrays programmed with the wait-and-verify loop held **95% for more than two months**.

One limit on that result matters for anyone deploying at the edge. The dies were stored at room temperature, unpackaged, in normal atmosphere. The 85 °C figure above suggests heat is a separate test that this demonstration didn't run.

The paper's conclusion is worth quoting for system designers: conventional programming "can be very effective over short-term periods," for example in learning accelerators that reprogram often, but "stable long-term inference requires specific efforts."

## Layer Two: Encode Weights So Errors Cancel

Programming can't make every cell perfect, so the next layer spreads a weight across more than one device.

**Differential pairs** are the baseline. NeuRRAM, the CEA-Leti array, and IBM's phase-change chips all store a weight as the difference between two conductances, so shifts common to both cells partly cancel.

**Multi-device weighted sums** push precision further. A 2024 *Science* paper from USC, TetraMem, UMass Amherst and the Air Force Research Laboratory (Song and colleagues) represents one number as a weighted sum of several devices. Each device programmed later compensates for the programming error left by the earlier ones, and the analog result is converted to digital only at the last step. The authors used this to let low-precision devices perform high-precision scientific computing on a memristor system-on-chip.

**More levels per device** reduce how much encoding is needed. A 2023 *Nature* paper (Rao and colleagues) reported **2,048 conductance levels** in individual memristors on 256×256 arrays integrated on CMOS in a commercial foundry. The authors identified the physics that had limited the number of levels and developed electrical operating protocols to get around it. Their stated goal is directly about deployment: download cloud-trained weights and program them straight into edge devices, which requires precise, repeatable programming.

**Decomposition around faults** is the newest variant. A *Nature Electronics* paper published in June 2026 (Xu and colleagues) stores a target matrix as the product of two adjustable submatrices on the hardware. An optimizer chooses their values to route around faulty devices, which also removes the need for differential pairs. The team reported better than 99.999% cosine similarity for a discrete Fourier transform matrix despite a **39% device fault rate**. Their benchmark was signal-processing matrices rather than neural-network weights. But the principle carries over: let math absorb device errors instead of demanding perfect cells.

## Layer Three: Train Networks to Expect Noise

A network trained on perfect digital weights is fragile when those weights turn noisy. The cheapest robustness is added before the chip is ever programmed.

NeuRRAM's team injected Gaussian noise, matched to measured device spread, into the weights during training. In the team's analysis, that raised CIFAR-10 accuracy under device noise from **25.34%** without noise injection to **85.99%** with it. A chip-in-the-loop step, which programs layers progressively and fine-tunes the remaining layers against the actual hardware, added another 1.99%. On the physical chip, the final accuracy was 85.7% on CIFAR-10, 99.0% on MNIST, and 84.7% on Google speech commands, comparable to 4-bit software models. The chip also achieved 1.6 to 2.3 times lower energy-delay product than earlier RRAM compute-in-memory chips.

The team also found that leaving out realistic non-idealities, such as wire voltage drop, relaxation, and ADC limits, gave over-optimistic accuracy predictions, by 2.32% in one comparison. Robustness training only works if the noise model is honest.

Tsinghua's earlier fully hardware memristor CNN (Yao and colleagues, *Nature*, 2020) took a similar hybrid approach. It used a hybrid-training method to adapt to device imperfections, and its five-layer CNN reached more than 96% on MNIST.

IBM has scaled this idea furthest. Its 2023 *Nature Communications* study (Rasch and colleagues) trains a network once with generic hardware noise, then deploys that same model to any chip. Five of eleven workloads reached accuracy within 1% of floating point even after an hour or more of drift. Recurrent networks and transformers stayed robust longer, while very deep CNNs such as DenseNet-121 suffered most (a 7.1% normalized accuracy drop after a simulated year without refresh). The study's device models were calibrated to phase-change memory. But the authors report their weight-noise model also outperformed alternatives when evaluated on a ReRAM model, and that noise on inputs and outputs hurt accuracy more than noise on weights.

## Layer Four: Correct Drift at Runtime

Everything above happens before deployment. Drift keeps going after it.

### What predictable drift allows: the PCM example

Phase-change memory, RRAM's closest analog competitor, has a helpful property. Its drift follows a power law, G(t) = G(t₀)(t/t₀)^−ν, with an average exponent ν of about 0.06 in IBM's devices. Because every cell decays in roughly the same proportional way, one correction can fix most of it.

IBM's 2020 *Nature Communications* paper (Joshi and colleagues) used two runtime corrections on a ResNet-32 programmed into 723,444 PCM devices:

- **Global drift compensation:** Periodically apply a calibration voltage, read the summed column current for a layer, and compute one scale factor that restores the layer's overall output level.
- **Adaptive batch-norm statistics:** Rerun representative data and update the network's batch normalization means and variances. The authors note this can also absorb conductance changes caused by ambient temperature.

The results show why runtime correction matters. Accuracy started at 93.75%. Without compensation it collapsed to about 10% within roughly 1,000 seconds. With global drift compensation it stayed at or above 92.6% after one day, and adding batch-norm updates kept it at or above 93.5%.

RRAM relaxation is less cooperative. It's a spread in random directions, concentrated in outlier cells, rather than a shared decay. A single global scale factor restores the average but can't pull outliers back. That's one reason RRAM work puts so much weight on programming-time screening and noise-robust training, while PCM work leans on runtime scaling.

### Recalibrate without writing: SRAM-side corrections

The obvious runtime fix, reprogramming or retraining the RRAM, runs into the device's weaknesses: write energy, write latency, and limited endurance. A 2025 arXiv paper from SUSTech and Kyoto University (Dong and colleagues) sidesteps writes entirely.

Their scheme leaves the RRAM weights alone and adds small correction matrices stored in SRAM, using weight-decomposed low-rank adaptation (DoRA), a variant of the LoRA fine-tuning technique. Calibration runs layer by layer, matching each layer's output features to a reference model.

In simulation, with drift set to 20% relative spread:

| Metric | Result |
|---|---|
| ResNet-50 ImageNet accuracy after calibration (10 samples) | 69.53% (baseline 75.73%) |
| Backpropagation with the same 10 samples | 65.79% |
| Share of parameters updated | 2.34% |
| ResNet-20 CIFAR-100, one sample | 45.05% → 58.44% |

The endurance argument is the interesting part. Assuming 10⁸ write cycles and 2,400 RRAM updates per backpropagation calibration, the authors estimate an array could survive 41,667 calibrations that way. The SRAM approach uses no RRAM writes at all.

These are simulations, not chip measurements, and a 6-point gap from baseline remains. But the design pattern is significant: digital memory absorbs the drift correction, so analog memory never has to be touched in the field.

## The Overhead Question

Every layer above costs something: programming time, extra devices, training effort, calibration data, SRAM area. A May 2026 *Nature Materials* review from Tsinghua researchers (Jiang, Tang and colleagues) names the tension. Analog compute-in-memory "typically struggles with achieving high accuracy," and many fixes "inadvertently incur a hardware or energy consumption overhead, undermining the core benefits of analogue CIM."

Put the pieces side by side and the trade-offs are clear:

| Layer | Example | Main cost | Needs RRAM writes in the field? |
|---|---|---|---|
| Programming | Wait-and-verify (5 s wait) | ~3× more iterations at programming time | No |
| Encoding | Differential pairs, multi-device sums, matrix decomposition | Extra devices or optimization | No |
| Training | Noise injection, hardware-aware training | Training compute; accuracy ceiling | No |
| Runtime, global | Scale factor, batch-norm statistics | Calibration reads and data | No |
| Runtime, local | SRAM low-rank correction | SRAM area and calibration compute | No |
| Runtime, rewrite | Reprogram or retrain RRAM | Energy, latency, endurance | Yes |

## Where the Hardware Stands

The technology is now leaving the lab. On May 16, 2026, TetraMem announced tape-out, manufacturing, and initial silicon validation of **MLX200**, a 22 nm multi-level RRAM analog in-memory computing SoC developed with foundry partner TSMC. It pairs RRAM arrays with mixed-signal compute engines, targets voice and audio, wearables, IoT, and always-on sensing. Evaluation sampling is expected to begin in the second half of 2026. TetraMem is also offering its multi-level RRAM as licensable memory IP.

The announcement claims "strong retention and endurance characteristics" but gives no figures for multilevel states. Given everything above, that's the specification to ask for.

**Speculation:** The first commercial analog RRAM products will likely combine several layers rather than relying on one. Expect factory programming with stability screening, noise-robust models, and a small digital calibration path, rather than periodic RRAM rewrites. The SRAM-side correction idea fits edge chips especially well, because those chips already carry SRAM and a digital controller.

**Speculation:** Temperature is the open question for edge deployment. The best long-term RRAM result here was measured at room temperature, while the 85 °C data point shows real degradation. Wearables, industrial sensors, and automotive modules run warm for years without service. Published retention data for multilevel states across temperature will do more to establish analog RRAM than another efficiency record.

**Speculation:** The workloads that tolerate drift best will get there first. IBM's finding that recurrent networks and transformers hold up better than very deep CNNs, together with the edge targets vendors are naming, points to keyword spotting, audio, and small sensor models as the early fit.

---

*This article is the static-weight companion to "Analog In-Memory Computing for Transformer Attention: The Charge-Domain Revival," and connects to our coverage of always-on edge inference in "Sub-Milliwatt Keyword Spotting" and of emerging embedded memory in "Ferroelectric HfO2 Memory." A natural follow-up is to compare how ferroelectric and resistive analog memories hold multilevel states at operating temperature.*

---

**Stay in the loop.**
Project Isocline publishes deep-dive technical analysis on AI infrastructure, energy systems, and the engineering decisions shaping the next decade of compute. No noise. No fluff.

[Subscribe to the newsletter →](https://isocline.kit.com)

*You can unsubscribe at any time.*