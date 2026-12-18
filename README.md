# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-18*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. Can Contrast Modulation Reverse the Estimated Direction of Rightward Motion at Two Speeds? Correlation Detectors and the FlyVis Optic Flow Model
**Authors:** Vasilii Korolkov

**Summary:** A grating can drift steadily to the right while changes in contrast reverse a motion detector's estimate. If a different contrast waveform can reverse the estimate at each of two speeds, can one waveform reverse both? For a two-delay correlation detector we construct two such speeds and prove that every shared periodic gain with the specified positive floor and fixed mean leaves at least one normalized response at or above 72/121. This bound is attained. For a first-order temporal filter, individual reversals coexist with exclusion of a shared reversal throughout the retention interval 0.859-0.861 per frame. At retention 0.95 an explicit waveform reverses both. We then measured an internal horizontal motion signal in one connectome-constrained FlyVis network trained to estimate optic flow. At its configured 20-ms update, all 18 in-band sinusoidal modulations preserved direction at both starting phases. For the phase-mean responses, carrying forward the control amplitude gave a mean absolute error of 0.028 tuning peaks, compared with 0.090 for a quadratic rule based on the stimulus spectrum. In a separate apparent-motion test, an 80-ms gray interval reversed the population response at the configured update. At 2.5 ms the response was positive at both tested wavelengths. All measurements use checkpoint 000. The other 49 released networks were not measured. The benchmark provides the stimulus pixels, signed responses and exact certificate checks for reproducing these results.

[📄 Read PDF](https://arxiv.org/pdf/2612.27825v1)

---

## 2. PanoViT: Applying Spherical Geometry to Vision Transformers for Efficient 360° Panoramic Understanding
**Authors:** Eunji Chon, Inpyo Song, Jangwon Lee

**Summary:** Despite the strong generalizability of vision foundation models, they struggle to achieve comparable performance on panoramic images due to spatial distortion and horizontal boundary discontinuity. Existing methods attempt to mitigate distortion by replacing conventional square patches with tangent patches. However, they retain the original patch locations and strides, resulting in severe oversampling near the poles. This leads to computational redundancy and conflicts with the non-overlapping patch sampling used in Vision Transformers. To address these limitations, we propose PanoViT, which adjusts tangent patch sampling to reduce overlap from 81.5% to 1.3%. We further introduce a 3D RoPE that incorporates continuous spherical geometry into positional encoding while adapting to varying input resolutions. Experiments on panoramic depth estimation and semantic segmentation demonstrate that PanoViT outperforms directly finetuned vision foundation models and achieves competitive performance with state-of-the-art methods. Furthermore, PanoViT reduces the number of patches by 36.1%, significantly improving efficiency. PanoViT can be applied to various ViT architectures, addressing spatial distortion and boundary discontinuity while improving computational efficiency.

[📄 Read PDF](https://arxiv.org/pdf/2612.27824v1)

---

## 3. DAL-PCQA++: A Multi-Task Benchmark for Distortion-Level and Language-Driven Point Cloud Quality Assessment
**Authors:** Swarna Chakraborty, Gabriel De Castro Araújo, Marcelo M. Carvalho, Mylene C. Q. Farias

**Summary:** Point Cloud Quality Assessment (PCQA) methods traditionally focus on predicting overall perceptual quality scores, providing limited insight into the types and severity of individual distortions. Moving toward interpretable and explainable PCQA requires evaluating whether models can identify these distortions and describe them accurately. We introduce DAL-PCQA++, an extended distortion-aware, language-annotated benchmark comprising 3,542 point clouds from four established PCQA datasets. It covers eleven annotation categories with severity or texture-identifiability levels, overall quality labels, and structured natural-language descriptions. We construct 46,046 instruction-style question-answer pairs spanning distortion presence detection, severity estimation, dominant distortion identification, overall quality classification, and quality description. Evaluation of six multimodal large language models shows that task-specific fine-tuning improves performance across these tasks, while zero-shot performance remains limited under the evaluated protocol. Models using rendered views generally outperform the evaluated point-based models in severity estimation and overall quality prediction. However, rare geometric distortions remain difficult to detect, and fluent quality descriptions can contain incorrect distortion attributes, highlighting the gap between readable explanations and perceptual accuracy. DAL-PCQA++ advances the development and evaluation of interpretable quality assessment by measuring how accurately models identify and communicate specific perceptual degradations. The dataset is publicly available at https://github.com/swarna96/DAL-PCQA-PP.

[📄 Read PDF](https://arxiv.org/pdf/2612.27810v1)

---

## 4. Loghub-3.0: A Large-Scale SWE-Aligned Observability Benchmark for Agentic Cloud Systems
**Authors:** Shihao Weng, Jiongchi Yu, Yang Feng, Jinyang Liu, Zhihan Jiang, Xinfeng Li, Yang Liu, Michael R. Lyu

**Summary:** Cloud observability and AIOps pipelines are often evaluated on loud faults such as crashes, resource spikes, and packet drops. In agentic cloud systems, services can accept well-formed but unauthorized requests while containers stay healthy and resource usage remains flat. We present Loghub-3.0, an observability benchmark that links runtime telemetry to real software defects and the source revisions deployed before and after each fix. We reproduce 40 vulnerabilities across 410 runs on Atrium, an enterprise cloud platform integrating 27 unmodified open-source products. Running the same request on vulnerable and patched deployments lets us distinguish successful exploits from blocked attempts. Our monitoring pipeline detects 76.7% of injected faults (96.7% per service). Across 19 AIOps and security detectors, the best detection rate drops from 60.8% for attacks versus benign traffic to 6.7% for successful versus blocked attacks. Fusing logs, metrics, packets, execution traces, and security rules catches only 9 of 40 CVEs (1 of 16 quiet CVEs on consecutive patches), and 12 unmodified root-cause analysis methods achieve zero lift over blocked-run topology bias. Conventional telemetry records request syntax and resource impact while omitting security decisions, and 30 of 40 CVEs lack a check to log. Checking extracted action context externally against intended policy separates 12 of 30 quiet CVEs at zero false positives and transfers unchanged to all 3 wire-visible CVEs across 7 unseen AI products, motivating resource-sink spans for decision-plane observability.

[📄 Read PDF](https://arxiv.org/pdf/2612.27806v1)

---

## 5. Vector Graphics Generation: Structured Visual Program Synthesis, Editing, and Evaluations
**Authors:** Meng Lou, Linwei Chen, Qijia Tian, Yizhou Yu, Hong-Yu Zhou

**Summary:** Scalable Vector Graphics (SVG) and related vector formats encode images as editable, resolution-independent programs used across digital design, scientific communication, document authoring, and user interfaces. Generative models have changed how such programs are produced, from differentiable inverse rendering and diffusion-guided optimization to language models that write SVG code and agents that plan, render, inspect, and revise their own output. This survey treats SVG generation as structured visual program synthesis. A generated SVG is useful only if it parses, renders the intended content, keeps a compact and editable source, and meets the needs of its target domain. We classify the reviewed methods along four axes, namely task, generation mechanism, feedback loop, and application domain. Using this classification, we review the main method families across generation, recovery, editing, and animation, alongside the datasets and benchmarks of the field. We describe the evaluation metrics in current use together with what each can and cannot detect, and we organize recurring failure modes into a minimum reporting standard. We close with open problems in long-context SVG modeling, scientific figure generation, editability evaluation, and animation.

[📄 Read PDF](https://arxiv.org/pdf/2612.27804v1)

---

## 6. TerriFi: Territory Fields of the Earth
**Authors:** Maan Qraitem, Brian Wei, Daniel Cher, Eric Xing, Isaac Corley, Nathan Jacobs

**Summary:** Location encoders map geographic coordinates to representations summarizing local semantic information. However, most use a single network to represent a huge, constantly changing Earth. Fitting this into one model is difficult, and updating it as new data arrives is costly. Moreover, these models represent the Earth through scale-ambiguous points, whereas people understand geography through various regions, from cities to biomes. Building on this intuition, we propose TerriFi, which partitions the Earth into semantically coherent territories that can be fitted and updated independently, mirroring how geospatial data is natively stored. Each territory is represented by a compact local code that a shared decoder maps to a full embedding. This structure enables efficient, localized updates, as fitting to new imagery only requires updating the territories the new data covers, while additional modalities can be incorporated as independent layers. TerriFi also natively represents the Earth as a collection of regions instead of scale-ambiguous points, giving a native way to answer region and polygon queries: any area is a composition of the lightweight territories it overlaps with no expensive point sampling. Despite being one-third the size of the strongest published location encoder, TerriFi outperforms it on point and regional benchmarks. Compared with an implicit encoder trained on the same data, TerriFi is more accurate and faster, while supporting local updates and additional modalities without degrading performance.

[📄 Read PDF](https://arxiv.org/pdf/2612.27792v1)

---

## 7. CircuPlan: Circulation-First Language-to-Building Generation for Multi-Storey Public Architecture
**Authors:** Xuyou Yang, Immanuel Koh

**Summary:** Floor-plan generation in architecture has focused largely on single-storey houses and apartments. Language-driven generators built for robot navigation have extended it to multi-storey public buildings, yet a route a robot can traverse is not necessarily one that occupants would accept. Patients may have to pass through a staff restroom to reach a consultation room, and stairwells can be too small for their flights and landings. We present CircuPlan, a language-driven method that plans room access and vertical circulation together when generating multi-storey public buildings. From a text prompt, CircuPlan determines which space each room opens onto and reserves enough shared wall for the entrance. It aligns stair cores across storeys and sizes them according to floor height. As it subdivides each floor, it can revise earlier partitions to keep every room accessible and well proportioned. Across 100 briefs spanning ten building types and two to six storeys, CircuPlan completed 78 buildings with 306 floors. In these plans, none of the 2,865 audited rooms requires passing through an unrelated room, compared with 33\% of rooms (1,035 of 3,120) in buildings generated by the original pipeline for robot navigation. All 84 stair cores meet the minimum size required by their floor height. By designing circulation first and verifying it throughout, CircuPlan turns LLM-generated layouts from plausible pictures into editable, checkable starting points for multi-storey public building design.

[📄 Read PDF](https://arxiv.org/pdf/2612.27786v1)

---

## 8. What Does Topography Tell a Flood Map Downscaling Model? An Empirical Study of Topographic Guidance
**Authors:** Zihao Luo, Zhonghou Xu, Conrad Zorn, Emily M. Lane, Jingfeng Zhang

**Summary:** Simulating accurate, high-resolution flood maps with hydrodynamic models on fine grids is computationally expensive and time-consuming for large catchments. A cheaper and faster alternative is to simulate the flood on a coarse grid and then apply flood map downscaling, which refines the resulting flood maps onto a fine grid. To address the ill-posedness of the refinement, flood map downscaling should be formulated as a guided super-resolution problem, with the fine-grid topography as the guidance. However, most of the recent studies simply incorporate the fine-grid topography and fuse it with the coarse-grid flood map at a single scale. What the topography tells a flood map downscaling model remains poorly understood. Therefore, we conduct an empirical study of topographic guidance on a public benchmark. We first compare, to our knowledge, all open-source flood map downscaling models. With the strongest of them, the Topography-Guided Progressive Focused Transformer (TG-PFT), we remove and perturb the topographic features, vary the fusion strategy of the fine-grid topography, and evaluate the model under rainfall outside the training distribution and in an unseen catchment. Results show that topographic guidance improves the prediction of the flood extent and the water depths, with most of this improvement provided by the digital elevation model (DEM). Fusing the fine-grid topography at every scale from the coarse to the fine grid outperforms fusing it at a single scale or omitting it altogether. The advantage of this multi-scale topographic guidance over single-scale fusion increases with the downscaling factor. Furthermore, topographic guidance improves out-of-distribution generalization and cross-catchment transferability. Our code will be made publicly available.

[📄 Read PDF](https://arxiv.org/pdf/2612.27768v1)

---

## 9. Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression
**Authors:** Jun He, Deying Yu

**Summary:** Key-value (KV) cache compression is essential for long-context language model inference, yet preserving current attention outputs does not necessarily preserve future attention behavior. In softmax attention, discrepancies in historical partition mass can remain invisible to static compression objectives and become consequential when new tokens are appended. We develop a continuation-aware compression framework based on append-observational distortion (AOD), establishing representation limits for separable attention kernels, deriving compositional fidelity guarantees for quantized attention states, and showing that independently compressed historical blocks can be maintained without accumulating cross-block compression error. This analysis motivates mixed-precision allocation based on future observable distortion rather than current attention-output error alone. Controlled experiments on Qwen2.5-7B and Llama-3.1-8B under matched physical storage caps show that AOD-guided allocation reduces mean held-out next-token KL divergence by approximately 10%--12% relative to current-output-error allocation. The packed compression framework achieves a fourfold reduction in pre-decode KV storage, while offline profiling substantially reduces compression overhead. Together, these results demonstrate the practical value of continuation fidelity as an optimization principle for LLM memory management.

[📄 Read PDF](https://arxiv.org/pdf/2612.27765v1)

---

## 10. Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations
**Authors:** Farnaz Sadat Mirnezami, Heidar Davoudi, Ali Neshati

**Summary:** Smartwatches provide continuous longitudinal measurements of physiological and behavioral health, creating new opportunities for personalized health monitoring. However, translating an individual's anomalous wearable patterns into interpretable explanations of what may have contributed to those changes, and determining whether such relationships are supported by medical evidence, remains underexplored. To address this challenge, we present Causal Health Agent, a personalized framework that connects smartwatch anomalies with lag-aware temporal causal structure, ranks candidate upstream explanations, verifies the resulting pathways against medical evidence, and generates evidence-grounded health narratives. We evaluate the framework on longitudinal smartwatch data by assessing the performance of its individual components, comparing approaches for retrieving medical evidence, and evaluating the generated health narratives through automated assessment and physician evaluation.

[📄 Read PDF](https://arxiv.org/pdf/2612.27764v1)

---

