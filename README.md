# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-24*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. When Should Gene Semantics Correct Graph-Based Perturbation Predictions?
**Authors:** Binrui Zhang, Chunchen Wang, Li Sun, Guangyu Wang, Philip S. Yu, Chuan Shi

**Summary:** Single-cell perturbation assays measure gene-expression responses to genetic interventions, but their condition space precludes exhaustive measurement. Prediction can therefore prioritize unmeasured conditions. Gene dependencies are naturally represented as graphs: coexpression and functional relations let graph models transfer observed effects, yet sparse training or graph support weakens extrapolation. Pretrained representations provide complementary knowledge, but may perturb reliable graph responses in the current context. Thus, for each unmeasured condition, the model must decide whether semantic information should correct the graph prediction and by how much without observing its response. We propose Graph-grounded Semantic Routing (GSR), a framework for single-cell perturbation prediction. GSR builds a topology-aware graph response, maps frozen text-derived semantics through a zero-initialized translator to a candidate perturbation-track residual, and uses a label-free Evidence Gate for bounded condition-wise admission. To our knowledge, GSR is the first perturbation-prediction framework to make graph-semantic reliability explicit, label-free, and auditable at the condition level. Across six benchmark datasets evaluated with Systema, GSR has the highest three-seed mean 20-DE correlation, with relative gains of up to 67.5% over the strongest non-GSR baseline. Analyses show that reliability varies by condition and that unconditional semantic admission can degrade prediction.

[📄 Read PDF](https://arxiv.org/pdf/2612.38866v1)

---

## 2. Automated 2D/3D Fluoroscopic Registration for Joint Kinematics Using Fluoroscopic-to-DRR Translation
**Authors:** Jinhao Wang, Xia Li, Raphael Surbeck, Saša Ćuković, William R. Taylor

**Summary:** The effectiveness of 2D/3D model-image registration in X-ray imaging depends on the quality of fluoroscopic images acquired from single- or dual-plane systems. Registration accuracy, robustness, and capture range are strongly affected by noise, artefacts (e.g., sensors and markers), and the similarity between the digitally reconstructed radiograph (DRR) generated from the 3D model and the target X-ray image. Since most fluoroscopic experiments contain unavoidable, patient-specific noise and artefact occlusions, reconstructing DRRs directly from fluoroscopic images have been shown to improve registration performance to the level of synthetic or phantom images without requiring realistic X-ray simulation. In this study, we reformulate fluoroscopic 2D/3D registration as a near mono-modal problem by translating fluoroscopic images to DRRs, hence enabling robust and fully automated registration, even under severe noise and artefact conditions. A deep learning-based initialization module further automates the 2D/3D registration of the knee joint. When applied to single-plane fluoroscopic images of five knee joints, our method achieved an in-plane translation accuracy of 0.23 mm (5.27 mm out-of-plane) and a geodesic rotation accuracy of 0.67 degrees, demonstrating improved robustness and initialization stability compared with the original X-ray images.

[📄 Read PDF](https://arxiv.org/pdf/2612.38864v1)

---

## 3. Matched Calendar Controls for State-Conditional Conformal Prediction in Periodic Time Series
**Authors:** Emanuele Nardone

**Summary:** Forecast errors often vary with time of day, so a learned state can improve prediction intervals simply by encoding the daily cycle. This study tests whether grouping forecasts by learned state yields lower Winkler scores than grouping them into the same number of calendar bins. Experiments compare calibrators for the Conformal Interval State-Space Network (CISSN) on identical forecast errors across six public datasets. Matched calendar bins scored lower in all 14 settings where daily error profiles stayed stable across the two calibration halves. Those settings spanned three series and included DLinear and PatchTST-lite forecasts. These findings are descriptive because the stability threshold followed inspection of the comparisons and the evaluation reused test splits. State clusters were also evaluated against flat conformal intervals of constant width for each lead and channel. At horizon H=336 and nominal coverage 0.90, relative score changes were -1.07% for Electricity Consuming Load (ECL) forecasts issued at the same hour each day and -23.1% for solar power (Solar) forecasts. Coverage fell from 0.894 to 0.890 on ECL and from 0.856 to 0.838 on Solar. For ECL forecasts issued across all hours at H=336, flat calibration over both calibration halves gave the lowest score. A quantile regret decomposition explains how encoding calendar phase alone can beat flat calibration.

[📄 Read PDF](https://arxiv.org/pdf/2612.38862v1)

---

## 4. The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses
**Authors:** Alejandro Flores Sepúlveda, Jean-Louis Reymond

**Summary:** Language-model systems for chemical synthesis planning typically wrap base models inside specialized chemistry harnesses built around search trees, reaction-template libraries, route retrieval databases and custom repair loops. Under the Bitter Lesson, general setups overtake specialized algorithms as models scale, yet it remains open whether this holds in retrosynthesis, a domain with no cheap local execution oracle. We compare Freehand, a minimal coding-agent shell with only Python, RDKit, stock lookup and no chemistry prompt or templates, and Freehand+MLP, which adds one single-step multilayer perceptron reaction predictor, against zero-tool prompting, classical search and two published LLM harnesses, AND-OR Tree Search (AOT*) and template-guided route repair (RetroGraft). We evaluate every planner on URSA-expert-2026, a benchmark of 100 previously unsynthesized drug-like molecules, and on an additional held-out set of 100 clinical candidates and agrochemicals. All planners run in network-isolated environments without evaluator access; routes are scored after planning finishes and cross-checked with two independent forward predictors. On strong models, Freehand beats AOT* by 16 to 29 percentage points on first-route plausibility (Solv-2@1) at fourfold lower estimated API spend, and matches or beats RetroGraft with shorter routes, higher stereochemical fidelity and stronger forward recovery while winning by 16 to 18 points on the additional set ($p < 0.001$). In our runs, AOT* rejected a passing GPT-6.3 Astra route on 10 of 100 targets and returned a failing one. By contrast, when we ran RetroGraft's template verifier on failing Freehand routes, it accepted 89% of them, explaining why RetroGraft stops repair early on flawed drafts. Only local classical search (RetroChimera-Retro*, 26% @1, 45% @10) still matches frontier minimal shells at zero API cost.

[📄 Read PDF](https://arxiv.org/pdf/2612.38860v1)

---

## 5. EvQuorum: Turning Detector Disagreement into Evidence for Event-Based Temporal Action Detection
**Authors:** Pablo Seijo García, Lorenzo Vaquero, Berkant Aksoy, Xosé M. Pardo, Antonio Rodríguez-Sánchez

**Summary:** Event cameras record brightness changes with microsecond resolution and a wide dynamic range, which makes them well suited to detecting actions. Yet temporal action detection (TAD) on events has advanced much less than on RGB video, partly because few benchmarks are recorded with a physical event camera. Detectors built on different encoders and temporal architectures tend to find the same actions but disagree on their boundaries and confidence. We introduce Calibrated Quorum Fusion (CQF), a novel fusion strategy for TAD, where detectors' temporal disagreement is turned into improved temporal confidence. CQF calibrates the scores of every detector to a common scale, merges overlapping detections of the same class and scores each fused interval by how many detectors support it. Built on CQF, EvQuorum fuses the outputs of several different detectors, in two fusion stages. To evaluate it on real events, we introduce THUMOS14-DVS, an event-based version of the widely used THUMOS14 benchmark, whose videos were replayed on a monitor and recorded with a DVXplorer event camera, and annotated with the THUMOS14 and the denser MultiTHUMOS labels. To pretrain EvQuorum encoders on actions, we build EvKinetics-400 and EvKinetics-700, event-based versions of Kinetics matched to our physical camera. Across six benchmarks and with the same backbone encoder, EvQuorum outperforms the best individual detector by 7.6 points of average mAP on THUMOS14-DVS. Code and datasets will be made public upon acceptance.

[📄 Read PDF](https://arxiv.org/pdf/2612.38857v1)

---

## 6. SymbolicLight V3: Native Activation-Sparse Dual-Path Language Modeling, Gaussian Sparsity Fixed Points, and Cross-Tier Hardware Execution
**Authors:** Ting Liu

**Summary:** Activation sparsity speeds up language decoding only when zero inputs are omitted from arithmetic and memory traffic while preserving model quality. SymbolicLight V1 (arXiv:2605.21333) trained at high sparsity but ran slower on dense GPUs, whereas SymbolicLight V2 (arXiv:2609.09772) lowered fixed-checkpoint FPGA/ARM energy while trailing a same-budget dense GPT-2 194M control by ~18% in perplexity. We present SymbolicLight V3 (197.45M parameters), a natively pre-trained three-site activation-sparse dual-path architecture addressing both gaps. UnitRMSNorm ($\mathbb{E}[γ_{\mathrm{eff}}^2]\equiv 1$) paired with continuous $2\times$ FirmShrink removes STE mismatch and large-signal bias while establishing an analytical Gaussian sparsity fixed point without $L_1$ penalties. Each block runs RoPE, QK-RMSNorm, and causal Softmax local attention ($W=256+4$ anchors) in parallel with causal $\mathrm{Conv1d}(k=4)$ and an output-gated Griffin RG-LRU in $O(1)$ state, covering 92.19% of backbone linear weights across 17 tied-embedding layers. Across 1.0B ablations, a 4.0B comparison, and 50.0B-token WSD pre-training plus 80M chat SFT on a shared 48K tokenizer, SymbolicLight V3 skips 59.94% of backbone weights at 50.0B (64.26 MB/token active INT8 read) and improves over a matched-recipe 50.0B dense GPT-2 194M baseline in 11-domain PPL (35.53 vs. 37.82), bits per byte (1.3612 vs. 1.3763), 12,450-item commonsense accuracy (39.25% vs. 38.88%), and 768-item procedural reasoning (35.81% vs. 32.55%), while limiting zero-calibration NVFP4 change at $253\times$ overtraining to +2.38% (vs. +308.63% in GPT-2 194M). Co-designed kernels reach 65.49 tok/s on ROCK 5T ARM (17.99 GB/s dense-equivalent), 419.7 INT8 / 494.7 FP4 tok/s on GTX 1060 ($4.50\times$ at 4K), and 1,806.6 GB/s (1.5B backbone) plus 1,400.7 tok/s ($9.26\times$ at 4K) on RTX 5090.

[📄 Read PDF](https://arxiv.org/pdf/2612.38845v1)

---

## 7. DG-BevGAN: Domain-Generalized BEV Image Synthesis via Multi-Task Adversarial Learning
**Authors:** Rania Benaissa, Antonyo Musabini, Rachid Benmokhtar, Philippe Xu, Xavier Perrotton

**Summary:** Bird Eye View (BEV) representations are widely used in autonomous driving for perception and driver assistance. While homography-based surround-view systems improve driving context awareness, they are limited by range and occlusions and suffer from geometric distortions. Learning-based BEV representations address these issues for perception tasks but typically do not generate a coherent visualization for the driver. In this work, we introduce a multi-task adversarial training framework for BEV image synthesis to bridge the gap between synthetic and real data. We propose two strategies: (1) Domain-Generalized-BevGAN (DG-BevGAN), which improves learned representations by incorporating an auxiliary task, and (2) Domain-Transfer-BevGAN (DT-BevGAN), a two-phase training scheme that first learns features from real data on auxiliary tasks from which the generative head is then trained to synthesize BEV images on synthetic data. Both approaches demonstrate the feasibility of GAN-based BEV image generation for real vehicles equipped with fisheye cameras, including unseen configurations. In particular, DT-BevGAN improves geometric layout consistency in certain real-world scenarios, while DG-BevGAN achieves the best overall perceptual and quantitative results on synthetic benchmarks, outperforming the baseline on four out of five metrics (improvement of 21% on LPIPS and on 15% on FID).

[📄 Read PDF](https://arxiv.org/pdf/2612.38838v1)

---

## 8. CONO: Chain of Neural Operators
**Authors:** Maosen Tang, Ning Wang, Zhengxin Zhang, Yifu Wang, Claire Cardie, Sainyam Galhotra, Alex Townsend

**Summary:** Neural operators learn the solution operators of partial differential equations (PDEs) from data. Adding layers could reduce underfitting but could also lead to overfitting. Prior work reduces overfitting by sharing weights across layers. However, a PDE is defined by differential operators, which depend on the direction in which the solution varies around each point. Shared layers do not preserve this direction. We prove that the angular error of this direction is positively correlated with the test error under certain conditions, which motivates us to investigate whether restoring this direction reduces the test error. We introduce Chain of Neural Operators (CONO), a plug-in method that lets shared layers use their intermediate predictions to restore this direction more accurately. CONO applies the same layers of a neural operator for several passes. After each pass, a convolutional checker captures the direction of the intermediate prediction, and a feedback map converts its output into updates to the inputs of the next pass. We evaluate CONO by plugging it into four neural operators on six PDEs, which cover steady-state solutions, solutions at a final time and autoregressive rollouts. CONO both improves the direction of their predictions and lowers their test error in 16 of 20 valid comparisons, and it lowers the test error by 10.0--94.0\% in 18 of them. An operator with CONO also achieves the lowest error on all of these PDEs. When we vary the checker, we observe a positive correlation between the angular error of this direction and the test error, in agreement with our theoretical analysis. CONO is also robust across neural operators of different depths. Each operator with CONO achieves these results with 25--71\% of its original parameters.

[📄 Read PDF](https://arxiv.org/pdf/2612.38825v1)

---

## 9. OpenProblemBench: Counterexample Benchmarking LLMs on Constructing Refutations for Frontier Mathematical Conjectures
**Authors:** Tianning Xiao, Zhiyi Li, Sihan Hu, Ruisi Wang, Youjin Deng, Kun Chen

**Summary:** Evaluating large language models (LLMs) on frontier scientific research requires moving beyond known-answer tests without prohibitive specialist review costs. Refuting open mathematical conjectures with counterexamples lets evaluation check specification, admissibility, and violation of the claimed conclusion once a witness and proof are supplied. We introduce OpenProblemBench: Counterexample (OPB-CE), with two splits. OPB-CE-Open evaluates counterexample discovery across 86 open conjectures associated with Fields Medalists and 100 randomly sampled open conjectures. Under single-attempt evaluation, GPT-6.1 Sol discovers 12 accepted counterexamples (14.0%) on the Fields-Medalist set; Qwen 4 Max, DeepSeek-V4.1-Flash-1017, and GLM-5.3 find 4 to 5 (4.7%-5.8%), all strict subsets of Sol's 12. On the sampled set Sol finds 31 (31.0%) versus 24 to 25 (24.0%-25.0%) for the other models (32 distinct conjectures combined). OPB-CE-30 provides a compact training metric with 12 Hard tasks from the Fields-Medalist set and 18 Medium tasks from the sampled set, across algebra, geometry, analysis, mathematical physics, and number theory. Over four independent attempts per task, GPT-6.1 Sol reaches 89.17% Avg@1 and 96.67% Best@4, while GLM-5.3, Qwen 4 Max, and DeepSeek-V4.1-Flash-1017 span 45.00%-55.83% Avg@1 and 70.00%-76.67% Best@4. Rejection fine-tuning on verified DeepSeek-V4.1-Flash-1017 trajectories from other open conjectures yields Gewu-W, lifting Hard-tier Best@4 from 58.33% to 83.33% and overall Best@4 from 70.00% to 86.67%. It generalizes out-of-domain to MathArena APEX 2025 (+10.42 pp Avg@1, 100% Best@4) and SciCode-Verified (+5.47 pp Avg@1).

[📄 Read PDF](https://arxiv.org/pdf/2612.38824v1)

---

## 10. Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering
**Authors:** Linyi Li, Zhenyuan Chen, Zitang Wang, Ming-Ming Cheng, Xiang Li

**Summary:** Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content. We introduce Raster-200k, a Chinese-English visually-rendered question-answering benchmark comprising 206,889 question records across six capabilities, for paired evaluation across languages, domains, and page layouts. Its pages combine text, formulas, diagrams, tables, and native images, supporting paired comparisons of question-text access and single-question versus multi-question layouts. Across thirteen proprietary and open-weight models, overall accuracy ranges from 28.05% to 87.46%. Providing the question text alongside the image improves accuracy by more than 15 percentage points across three representative models spanning distinct families and scales, while page-layout effects vary by task. We propose Modality-Privileged On-Policy Distillation (MP-OPD) to bridge this gap without answer labels. The student first processes question images through recurrent latent tokens; a frozen, text-privileged teacher supplies token-level reverse-KL supervision along student-generated prefixes. MP-OPD improves overall accuracy over the base model by 10.12 percentage points. The dataset is available on Hugging Face (https://huggingface.co/datasets/CNhow/Raster-200k) and the code on GitHub (https://github.com/HonokaLLY/MP-OPD).

[📄 Read PDF](https://arxiv.org/pdf/2612.38821v1)

---

