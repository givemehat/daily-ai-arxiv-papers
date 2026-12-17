# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-17*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. Can LLM Agents Design Real Machines? A Reference-Free Benchmark for Mechanical Assemblies
**Authors:** Maximilian Leutschafft, Angela Dai

**Summary:** LLMs have become increasingly capable of generating 3D geometry, with frontier models now creating large multi-body assemblies, making mechanical design a natural next application. However, mechanical engineering extends beyond 3D modeling: a machine must work in reality, not only in virtual models. A feasible assembly order must exist, and the machine must operate under real manufacturing tolerances. Current benchmarks evaluate only the perfect, already-assembled model, omitting the design rules that ensure its practical feasibility. To close this gap, we introduce WatchYourSTEP, a benchmark comprising 20 open-ended design tasks, ranging from a hydraulic pump to a planetary drive, some with over 280 bodies. A deterministic validator judges each submission through 44 checks grounded in machine-design literature and standards, without needing a reference solution or an AI judge. We find that frontier agents are largely able to model mechanisms that work in principle but omit the engineering design rules that make designs work in reality: function categories pass in 63-86% of runs across four agents, design-rule categories only in 23-41%. A design-rule checklist raises design-rule pass rates from 42% to 73% for Claude Opus and from 32% to 44% for GPT-6 Astra, whereas higher reasoning effort and geometric tools barely help. We conclude that current agents can build machines that work in an idealized virtual setting but lack the engineering knowledge to produce designs that work in reality.

[📄 Read PDF](https://arxiv.org/pdf/2612.26367v1)

---

## 2. Beyond Blind Operators: Large Language Models as Semantic Guides in Evolutionary-Based Symbolic Regression
**Authors:** Jiří Kubalík, Erik Derner, Naďa Fučelová, Robert Babuška

**Summary:** Genetic programming (GP) and other evolutionary methods remain widely used for symbolic regression, but their operators and strategies typically remain unchanged throughout a run, and variation perturbs and recombines expressions at random. Large language models (LLMs) offer a way to make this search informed and dynamic. We investigate how much a low-cost, lightweight LLM can contribute when GP performs the search, which operations benefit most from its assistance, and at what token cost. To this end, we introduce SEER (Semantic Evolutionary Equation Regression), which delegates parent selection, variation, or survival to GPT-4.1 mini every fourth generation. We evaluate SEER on a synthetic parallel-resistor law and noisy laboratory data from a fermenter and a disc rotating under dry friction. In matched GP-run snapshots, LLM crossover/mutation gives the most consistent improvement to the validation front. In complete runs, it also enters the success region more often and earlier than GP on the friction problem, as does analysis-based generation on the resistor problem. No LLM configuration does so on the fermenter problem. Among runs that enter the region, a lower best test RMSE than GP appears only once, for analysis-based generation on the friction problem. The mechanisms also differ in cost: analysis-based generation has the lowest median input-token use per run, while LLM survival has the lowest recorded API charge.

[📄 Read PDF](https://arxiv.org/pdf/2612.26359v1)

---

## 3. LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models
**Authors:** Wenzhe Gu, Jiawei Liu, Shaokang Dong, Jingze Song, Longfei Liao, Hongwei Yuan, Shangge Liu, Yukun Chen, Minjin Xie, Ziting Li, Minghang Deng, Xiyang Du, Xianhui Lin, Qian Feng, Borui Kang, Weihong Lin, Peng Zhang

**Summary:** Direct decision models based on candidate matching operate over explicit answer options in the input. Information extraction under dynamic schemas poses a different problem: the model must determine whether the source text contains a match for a given target, and how many matching spans exist and where they occur. We introduce LingDT-Decision-Extract, which extends candidate matching to token-level membership prediction. We develop competitive and non-competitive decision heads: the former assigns each token to at most one target, while the latter accommodates overlapping spans across targets. Both recover source spans in a single backbone forward pass. We investigate whether sequence-level judgment and token-level localization benefit from jointly learning a decision-layer matching function. Under non-competitive inside-outside (IO) labeling, we compare UniDecision, which unifies query and key projections across granularities, with SepDecision, which uses task-specific decision heads. With extraction-only supervised fine-tuning, SepDecision attains higher extraction Macro-F1 on three of four backbones; sequence-level supervision reverses the ranking on all three. Averaged across the four backbones, UniDecision moves from a 1.88-point deficit to a 3.27-point advantage. We further propose Structured Decision Post-Training (SDPT), which first optimizes complete extraction predictions via reward-guided learning and then refines local membership decisions using a teacher's label distributions. Relative to joint supervised fine-tuning, SDPT improves extraction Macro-F1 and Micro-F1 by averages of 3.24 and 3.01 points across eight configurations of the 4B and Tiny backbones. Although both stages train exclusively on extraction data and select models by extraction performance, mean single-choice accuracy improves in all eight configurations, with an average gain of 0.57 points.

[📄 Read PDF](https://arxiv.org/pdf/2612.26357v1)

---

## 4. SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans
**Authors:** Dinh Nam Pham, Alexander Wißmann, Jasmin Riegel, Tobias Reichenbach, Dorothea Kolossa

**Summary:** Virtual humans are increasingly deployed across different platforms in several domains, yet little is known about how they influence the perception of audiovisual speech. We introduce SyDH, a large-scale corpus of audio-driven digital humans designed to address this gap. Our pipeline follows industry-standard workflows for 3D character creation, using Character Creator, facial animation with NVIDIA's Audio2Face, and real-time rendering in Unity, ensuring compatibility with practical deployment scenarios. The corpus comprises 27,200 video clips (22.6+ hours) from 12 digital humans, with a subset varying lighting, expressiveness, facial symmetry, and temporal smoothing. Quality metrics confirm high fidelity, and automatic audiovisual speech recognition experiments demonstrate audiovisual benefit under noise. SyDH enables researchers to investigate how talking digital humans shape human perception and communication, informing the design of more effective and naturalistic virtual avatars across multimedia applications. The complete Unity project and the SyDH corpus are released for non-commercial use.

[📄 Read PDF](https://arxiv.org/pdf/2612.26353v1)

---

## 5. Any CLUE Wheres WALDO?: Golden Circuit-Free Standard Cell Localization and Classification from Noisy IC SEM Images
**Authors:** Tishya Sarma Sarkar, Shivam Choudhury, Abhishek Chakraborty, Sarani Bhattacharya, Marc Stöttinger, Steffen Reith, Debdeep Mukhopadhyay

**Summary:** Fabless companies outsource IC fabrication to external foundries, exposing designs to malicious logic alterations, hardware Trojans, IP piracy, overproduction, counterfeiting and reverse engineering. Detecting such modifications in fabricated ICs with existing hardware reverse engineering (HRE) tools demands substantial domain expertise, since most modifications are dormant or structurally stealthy. These tools also rely largely on manually annotated images, which are costly and slow to produce, and SEM-based inspection further requires a golden GDSII file of original design. We propose CLUE for WALDO, an end-to-end pipeline that infers a fabricated IC's standard-cell map from SEM images alone, without GDSII or high-level functional details. It first localizes the repetitive power rails, reducing each image to bounded row strips, then localizes the cells within each strip by combining zero-shot segmentation with a heuristic mask-quality assessment, and finally classifies them, producing a standard-cell map and the corresponding GDSII-equivalent tile for each image. We demonstrate the pipeline on SEM images of three ICs designed with the open-source IHP 130nm and SkyWater 130nm PDKs, and show that power-rail and cell localization generalize to four further nodes: 28, 40, 65 and 90nm. Power rails are localized with a micro F1-score of 0.97. Against IHP-130nm ground-truth boxes, cell localization reaches 0.839 AP50, 0.813 mean IoU, 0.687 precision, 0.953 recall and 0.798 F1-score. Without manually labelled training data, a ConvNeXt-Base classifier achieves 80% top-1 accuracy (95% CI: 75.2-83.7%), 80.1% balanced accuracy and 0.802 macro-F1 on localized cells. To the best of our knowledge, this is the first work to localize, classify and infer the logic-cell map of an IC directly from noisy SEM images without a priori knowledge of the golden circuit.

[📄 Read PDF](https://arxiv.org/pdf/2612.26352v1)

---

## 6. LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language Models
**Authors:** Wenshuai Yao, Yuannuo Feng, Yizhe Chen, Wenyong Zhou

**Summary:** Looped Transformers increase effective depth by applying the same layers repeatedly to each token. A prediction from an early loop lets the model start processing the next token while later loops finish the current one. Predicting several tokens at once could hide more decoding latency, but an early error invalidates every subsequent prediction along the same path. We introduce LoopFlash, a self-speculative decoder that applies trained low-rank adapters only at temporary noise positions, enabling the target model's own shallow loops to predict multiple future tokens in parallel. When a suffix repeats, LoopFlash instead copies its earlier continuation from the request history. The frozen target verifies both types of draft at full depth. On Ouro-1.4B, when no history match is found, our shallow drafter correctly predicts an average of 4.56 consecutive tokens beyond the first prediction, out of seven additional tokens. Across five models and five benchmarks, LoopFlash achieves geometric mean speedups of $5.56$--$13.24\times$ over greedy autoregression and $2.03$--$2.51\times$ over dual-proposal LoopSpec.

[📄 Read PDF](https://arxiv.org/pdf/2612.26350v1)

---

## 7. Beyond Token Counts: Efficient Video Encoding Across Tasks
**Authors:** Michael Dorkenwald, Guillaume Le Moing, Chris Duvarney, Ignacio Rocco, Daniel Zoran, Mehdi S. M. Sajjadi

**Summary:** Video encoders devote substantial computation to temporally redundant observations, but processing fewer tokens changes the features available to downstream tasks. We study token selection, feature construction, and readout training using Selective Deep Processing (SDP), a simple baseline that applies deeper encoder layers only to selected tokens. We evaluate SDP on recognition, depth estimation, tracking, and mask propagation. In a jointly pretrained recurrent model, SDP reduces estimated model FLOPs by 40%, with a drop of 0.78 percentage points in SSv2 accuracy. In frozen VideoMAE and V-JEPA encoders, halving the token count reduces modeled encoder FLOPs by 55%, with a drop of 0.2 percentage points in SSv2 accuracy when readouts are trained on retained features alone. At 75% token removal, trained attention heads predict full depth maps from retained features alone, with 9-18% higher ScanNet depth error relative to dense encoding. Reusing earlier deep features lowers depth error for attention heads trained on dense features, but this advantage over zero filling largely disappears when heads are trained on reduced features. Trained grid-based linear heads continue to benefit from reuse. With temporal reuse at the same removal budget, random and feature-change selection yield similar recognition accuracy. Random selection gives lower mean depth error with attention heads, while feature-change selection gives higher DAVIS mask propagation scores. These findings motivate evaluating token reduction together with feature construction, readout training, and downstream task requirements.

[📄 Read PDF](https://arxiv.org/pdf/2612.26345v1)

---

## 8. Values Are Not Single Labels: Distributional Value Profiling Across Groups and Contexts
**Authors:** Woojin Kim, Jaeyoung Do

**Summary:** Human values are not single labels, but distributions: they vary across individuals, contexts, and their relationships with other values. Yet most alignment approaches still compress group-level values into scalar scores or single representative targets, obscuring within-group variation and context-dependent expression. We introduce Distributional Value Profiling, a framework for representing group-level value expression as distributions over expression modes, intensity, and inter-value relationships. Using large scale text corpora associated with cultural, political, and religious groups, we construct profiles that capture how values are expressed, how strongly they are emphasized, and how they relate to one another. We then model context-dependent shifts in these profiles using optimal transport, revealing structured redistributions of value expression across situations. To investigate how these profiles can support alignment, we use them as targets for prediction and activation-based steering. A lightweight profiling model predicts held-out expression distributions, intensity summaries, and contextual shift magnitudes within the constructed value and context space, while profile-derived steering improves average agreement with survey-response distributions at inference time across the evaluated benchmarks. Together, these results establish distributional value profiling as a concrete step toward pluralistic alignment, treating within-group diversity not as noise to be averaged away, but as structure to be measured, predicted, and used to guide model responses.

[📄 Read PDF](https://arxiv.org/pdf/2612.26341v1)

---

## 9. PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation
**Authors:** Jinrang Jia, Yifeng Shi, Zhenjia Li, Mingwei Xing, Xinliang Wang

**Summary:** Generating diverse, renderable, and editable 3D assets from sparse observations of a single home remains challenging. Synthesized scenes often lack the explicit spatial structure needed for editing and reuse. We present PanoWorld 2.0, a framework that closes the loop between whole-house reconstruction and generation. At its core is PanoWorld-Inverse, a room-centric feed-forward network that jointly reconstructs a renderable 3D Gaussian scene and its explicit spatial structure from sparse posed panoramas. Sparse panoramas leave parts of the home unobserved, and occlusions across rooms can make feature associations ambiguous during multiview fusion. To address these challenges, we organize spatial reasoning around rooms, which link local objects to the overall architecture. Predicted Gaussian centers anchor reconstruction and semantic features in a multiscale voxel pyramid. Entity-specific queries retrieve evidence from this pyramid, and room-centric relation attention uses predicted geometry to guide information exchange between room queries and queries for building elements and scene contents. From the recovered structure, we assemble an untextured white model that can be edited with PanoWorld-Edit. Conditioned on the resulting geometry and style references, PanoWorld synthesizes multiple whole-house panorama sequences. PanoWorld-Inverse reconstructs each sequence into a distinct 3D asset that can guide further generation. We introduce a benchmark of 3,118 homes furnished by professional designers. On 500 held-out homes, our fine-tuned model achieves an input-view PSNR of 30.37 dB. At an IoU threshold of 0.50, F1 scores are 87.47%, 53.69%, and 23.56% for room regions, building elements, and scene contents, respectively. An eight-round study on ten homes reveals cumulative geometric drift, particularly for building elements and major furnishings.

[📄 Read PDF](https://arxiv.org/pdf/2612.26339v1)

---

## 10. StreamReason: Observer-Centric Streaming Reasoning over Persistent Spatial Memory
**Authors:** Guangyu Chen, Qiwei Liang, Shaolong Zhu, Yifan Xie, Ruicheng Zhang, Wenhao Zhang, Renjing Xu, Wenbo Ding

**Summary:** Streaming spatial understanding requires models to accumulate scene information as video frames continuously arrive and to reason under changing observer viewpoints and temporal contexts. However, repeated observations increase redundancy in historical representations, while accumulated spatial information must be transformed into inputs suited to the current observer. We present StreamReason, a framework for streaming spatial understanding that combines persistent spatial storage in a world coordinate frame with observer- and time-conditioned readout. StreamReason uses 3D geometry to associate observations across frames, fuses visual semantics in a capacity-limited spatial map, and maintains compact records of observation and revisit times. Map updates proceed independently of the question. At each decision, StreamReason re-encodes all retained entries for the current viewpoint and temporal context, using the latest map to decide whether to continue observing or answer. StreamReason achieves state-of-the-art performance on Stream3D-Bench and competitive results on VSI-Bench while using approximately 81% fewer visual input tokens.

[📄 Read PDF](https://arxiv.org/pdf/2612.26331v1)

---

