# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-25*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. Baseline Selection and Scoring Rules Affect Measured Gains in Spatial Crop Evaluation
**Authors:** Xizhe Zhang, Fan Shi, Mianzhao Wang, Jiangpeng Zheng, Xu Cheng, Shengyong Chen

**Summary:** A visual crop can raise multiple-choice accuracy substantially while yielding a much smaller gain in exact directional accuracy, and even its sign can shift when the baseline changes. On 996 ViewSpatial-Bench camera-orientation items (exploratory), cropping gave Qwen2.5-VL-7B-Instruct 49 more multiple-choice hits than a marked full-image retry yet only 11 more exact direction matches; across all 1,838 two-task items, it achieved a net gain of 61 answers over retrying with no clear advantage over keeping its initial answer. We audit how baselines and scoring rules shape measured crop gains across full 1,838-item panels for Qwen3.5-Flash and Qwen2.5-VL-7B-Instruct and 567 paired second-pass items for DeepSeek-V4.1-Flash, forking one option-free first pass into parallel retry and crop arms. Holding predicted directions fixed, we derive a closed-form contrast for excluding adjacent distractors. On a shared 208-item panel selected using historical DeepSeek outcomes and answer choices, DeepSeek and Qwen2.5-VL-7B tied on exact retry accuracy (26 matches each), yet excluding adjacent distractors compressed DeepSeek's gain, amplified 7B's exploratory gain, and left the contrast near zero for Qwen3.5-Flash, while tie order, parser fallbacks, and coordinate interpretation further shifted conclusions. These findings motivate reporting gains over the initial answer alongside angular errors and distractor, tie-breaking, and validity audits.

[📄 Read PDF](https://arxiv.org/pdf/2612.40812v1)

---

## 2. Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs
**Authors:** Guilong Li, Qionghua Liao, Yihong Tang, Junlin He, Binyu Yang, Chunyu Wei, Yuhuan Lu, Lijun Sun, Wei Ma

**Summary:** Even with recent advances in reasoning capabilities, large language models (LLMs) often exhibit greedy behavior when faced with the exploration$\unicode{x2013}$exploitation (EE) dilemma, prematurely committing to the option with the highest estimated value despite substantial remaining uncertainty. To investigate the underlying mechanisms, we adapt a computational model to quantify LLM choice behavior across three bandit settings with human reference. Across ten LLMs, we find that markedly greater sensitivity to value is what most distinguishes LLMs from humans, who engage in exploration more frequently. Moreover, native reasoning (i.e., Thinking mode) is generally found to give rise to or exacerbate this difference, suggesting that humans and LLMs differ substantially in their cognitive and decision-making processes. We therefore conduct further analysis of reasoning traces, revealing that LLMs frequently translate value comparisons directly into choices. This ``value-to-action'' shortcut suggests insufficient engagement in metacognition$\unicode{x2014}$evaluating the reliability of one's own judgments and regulating the extent to which they guide choice$\unicode{x2014}$which has been linked to exploration in humans. Motivated by this finding, we introduce lightweight prompts to scaffold metacognitive monitoring (e.g., assessing confidence) and control within LLMs' own reasoning. Experiments show that these prompts trigger metacognitive processes and systematically reshape LLMs' EE behavior. Specifically, LLMs engage in early uncertainty-directed exploration and adaptively shift to better-informed exploitation as uncertainty declines and the potential gains from further exploration diminish. This adaptive strategy persists in the tested four- and five-arm tasks and, over these longer horizons, yields substantial gains in optimal-arm selection rates and cumulative reward.

[📄 Read PDF](https://arxiv.org/pdf/2612.40806v1)

---

## 3. Manushya-7B: Full-Duplex Spoken Dialogue in Hindi
**Authors:** Indrayudh Mandal, Vandan Raval, Mayank Singh

**Summary:** Full-duplex speech models listen while they speak, but building one for a new language has so far required thousands of hours of natively recorded two-channel conversation. We show that speaker-separated web audio can serve as the main training source instead. Our curation pipeline turns Creative Commons-licensed YouTube recordings into 16,503 hours of speaker-separated, word-aligned Hindi dialogue in 477,387 clips. On this corpus we train Manushya-7B, a 7.7 billion-parameter Moshi-based model with a 32,000-token Hindi vocabulary, pretrained for one epoch (about 6.7 billion supervised tokens) and finetuned on 150 hours of native two-channel IndicVoices conversation, in about 600 H200 GPU-hours on a single node. In a paired comparison under identical inputs, decoding and streaming harness with Human-1, the public Hindi model trained on about 26,000 hours of native recordings, Manushya-7B lets the user keep the floor in 95.0\% of backchannel tests against 55.0% (exact McNemar p = 0.00014). It also scores higher on pause handling and on judged reply quality in scripted Hindi service calls. We release the model weights, SAIL, a 1,000-hour subset of the training corpus, and the curation pipeline.

[📄 Read PDF](https://arxiv.org/pdf/2612.40799v1)

---

## 4. ORIGIN-0: Embracing Action-Centric Physical AI Pretraining
**Authors:** Zikang Zhou, Chantong Wang, Hongxin Chen, Liang Zhong, Yangxin Wu, Yiming Wan, Bin Zhang, Ruixiang Sun, Yi Sun, Kai Liang, Ruoyu Chen, Hua Hu, Xingtai Gui, Chuangrong Chen, Jianming Li, Hao Sun, Haokun Wang, Linjunhao Xiao, Lu Zhang, Wei Zhang, Zhaoyuan Zou, Zichao Guo, Peiliang Li, Xiaozhi Chen

**Summary:** While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action models, world-action models, and action-conditioned world models. Beneath this fragmentation lies a foundational question: what learning objective and architecture make Physical AI scalable? Just as language-centric next-token prediction underpins MLLMs, this research explores the same rationale for physical intelligence, i.e., action-centric learning. Through self-supervised next-latent prediction over physical interaction sequences while decoding actions alone without pixel generation, a self-contained objective unifies representation learning, world modeling, and policy pretraining in latent space---a paradigm we term Representation-Action-World (RAW) learning. Realizing this principle demands a physics-native architecture beyond the abstractions of Digital AI. We introduce World Transformer (WoT), a space-time-action backbone featuring native 4D modeling across arbitrary sensors, ViT-free multimodal latent fusion towards scalable encoding, and arbitrary-dimensional, variable-length action chunk generation for heterogeneous embodiments. Together, they give rise to ORIGIN-0, the first physics-native foundation model pretrained in a truly end-to-end regime---entirely from scratch, without knowledge distillation, and in a single stage---powered by a universal data engine unifying 28,000 hours of driving, manipulation, navigation, and egocentric data. At a compact 1B-parameter scale, ORIGIN-0 transfers seamlessly across autonomous driving and embodied applications. To our knowledge, it is the first end-to-end Joint-Embedding Predictive Architecture (JEPA) to achieve frontier performance on non-toy, multi-domain Physical AI benchmarks, establishing a shared foundation across diverse tasks and embodiments.

[📄 Read PDF](https://arxiv.org/pdf/2612.40796v1)

---

## 5. Reference-guided Video Camouflaged Object Detection
**Authors:** Xin Zhang, Keren Fu, Qijun Zhao

**Summary:** Video camouflaged object detection (VCOD) is severely challenged by the extreme similarity between targets and background, where existing methods relying solely on appearance and motion cues often suffer from ambiguous target definition and limited discriminability. To explicitly address this issue, we formulate a new task termed Reference-guided Video Camouflaged Object Detection (Ref-VCOD), which aims to segment a specified camouflaged object with the aid of a small set of referring images providing explicit target semantics. To support this task, we construct a large-scale benchmark dataset RVC5K, comprising 129 video sequences across 42 object categories in real-world scenes. Moreover, we propose a unified and efficient framework, named RMNet, which tightly integrates referring information, motion modeling, and appearance segmentation. Specifically, a referring information generation module produces target-aware guidance features, a reference-guided motion modeling module captures cross-frame motion dependencies under referring supervision, and a reference-motion guided appearance segmentation module jointly exploits both cues for accurate segmentation. Extensive experiments demonstrate that the proposed Ref-VCOD framework consistently outperforms existing VCOD methods in segmenting specified camouflaged objects and preserving complete target structures, proving that reference information may still be needed beyond existing VCOD methods. Meanwhile, our method maintains fast inference speed, making it well-suited for real-world deployment. The dataset and source code will be publicly available at https://github.com/zhangxin06/RefVCOD.

[📄 Read PDF](https://arxiv.org/pdf/2612.40792v1)

---

## 6. When Object Replacement Fails: Imaging-Aware Reference Editing for X-ray Security Images
**Authors:** Naixin Zhang, Dongliang Chang, Yuqi Yang, Yueying Gao, Zhanyu Ma

**Summary:** Conventional reference-based image editing treats object insertion primarily as content replacement, an assumption that breaks down in X-ray imaging due to material-dependent superposition. Consequently, inserting a visually plausible object can distort existing background structures and produce implausible overlaps. We address this mismatch by reformulating X-ray security image synthesis as an imaging-aware reference editing problem, which requires determining both where to insert an object and how to preserve its interaction with existing contents. To this end, we propose XrayDoor, a unified framework that combines a Box Location Module (BLM) for context-aware object placement with category-specific geometric priors and a Physics-inspired Adaptive Fusion (PAF) module for attenuation-inspired diffusion guidance. Specifically, PAF leverages pixel-wise relative fusion priorities to adaptively integrate reference appearance and background structures, moving beyond conventional content replacement. We further introduce the X-ray Region-aware Consistency Score (XRCS) to jointly evaluate reference-object consistency and background preservation. Extensive experiments demonstrate that XrayDoor produces more plausible object-background overlaps, achieves stronger region-aware consistency and higher human preference than representative reference-based editors, and improves downstream prohibited-item detection.

[📄 Read PDF](https://arxiv.org/pdf/2612.40782v1)

---

## 7. Distribution-Aware Feature Response Explanations
**Authors:** Javier Paris-Uhryn, Gonzalo Martínez-Muñoz, Carlos M. Alaíz

**Summary:** Understanding the predictions of a machine learning model can be critical in areas where accountability and transparency are required. Many techniques aim to explain the predictions of black-box models. One family is that of model-agnostic, post-hoc feature response profiles, which describe how the model output changes with the input features, with well-known techniques such as the partial dependence plot (PDP) or the individual conditional expectation (ICE). However, when features are correlated, PDP evaluates the model on out-of-distribution points, which can make the explanations misleading. This work proposes the local partial dependence plot (l-PDP), a novel technique that uses kernel density estimation to generate a distribution-aware locality. % which yields explanations that better reflect the predictions of the model. Combined with existing feature response profile techniques, this approach provides more realistic and reliable feature explanations. It avoids some previous limitations such as feature dependence, and enables studying the feature response as a statistical distribution rather than a single summary value. Extensions are also proposed to handle classification tasks and to visualize categorical features for PDP and l-PDP. This paper discusses the theoretical strengths and limitations of PDP and l-PDP. Experiments on simulated and real-world datasets illustrate how the proposed approach improves clarity and reliability over previous methods.

[📄 Read PDF](https://arxiv.org/pdf/2612.40779v1)

---

## 8. PlantTaxa: An Intelligent Context-Aware Plant Disease Diagnosis and Agricultural Advisory Framework Using Deep Learning and Environmental Intelligence
**Authors:** Meh Jabeen, Kinza Sardar, Daniyal Sabir, Usama Bin Khalid, Ali Umair, Ahmad Din, Tianjun Ma

**Summary:** Plant diseases pose a serious threat to agricultural productivity, highlighting the necessity of accurate disease detection and easily accessible decision-support resources. This study presents PlantTaxa, an AI-powered platform that combines plant disease categorization, environmental context, and agricultural decision assistance. The proposed technique comprises three complementary feature-learning components: ResNet50 for visual feature extraction, persistent homology (PH) for topological representation, and a graph neural network (GNN) for learning spatial correlations in image data. The model predicts plant disease classes by fusing the obtained representations. In addition to classifying images, PlantTaxa incorporates meteorological data and AI-assisted plant care recommendations to facilitate context-aware decision-making. The framework aims to assess classification performance, computational cost, and system functioning, in addition to the individual and combined contributions of its feature extraction branches using ablation experiments. PlantTaxa provides a unified platform for investigating hybrid visual learning and context-aware agricultural support.

[📄 Read PDF](https://arxiv.org/pdf/2612.40773v1)

---

## 9. All Gates Green: What Automated Checks Catch and Miss in an LLM Engine for Early-Stage Product Innovation
**Authors:** Yiwu Qiu

**Summary:** Multi-step LLM systems now research a market, generate product concepts, rank them and write the report with little supervision. Their builders add automated gates between steps, and a run in which every gate passes is easily read as a run whose conclusions hold. We examine that reading in a working engine for early-stage product innovation, using its logs, two of its finished reports and fault injection. Across six runs the gates returned results 765 times and sent work back 81 times, mostly for missing or malformed items. We then audited two reports that had passed every blocking gate that ran. Two LLM auditors flagged 59 claims. A second LLM checked each flag against the run's own records and confirmed 46 errors, 17 of them serious enough to change what a reader would do. In the injection study the deployed gates caught 629 of 691 faults of form or existence, such as an altered quotation or an unknown source identifier in the evidence records. They caught 3 of 2,862 faults of meaning, such as a wrong unit, a reversed comparison or a real source attached to the wrong claim. Three gates were weaker than their authors believed: one compared the report with an allow-list that included the report itself, one missed the very incident it had been written to prevent, and one confirmed that novelty searches had been run without noticing that many concerned a different kind of robot. Stricter deterministic gates caught 43% of the injected report faults but only 2 of the 46 real errors. Each auditor used under 1% of the tokens of the run it audited. We conclude that a gate should be named for what it compares, tested on inputs known to be bad, and never reported as evidence that a conclusion is right.

[📄 Read PDF](https://arxiv.org/pdf/2612.40769v1)

---

## 10. A Tropical Linear Approximation Framework and the Tropical Inversion Problem
**Authors:** Ioannis Kordonis, Petros Maragos

**Summary:** This paper presents a unified framework for several approximation problems involving data described by tropical mappings, viewed as vectors of tropical polynomials. At the center of the framework is the Tropical Inversion Problem (TIP). We first derive necessary conditions for exact solvability and identify several classes for which sufficient conditions can be established. We then show that a number of important problems can be reduced to TIP, including Bellman equations arising in dynamic programming, Tropical Matrix Factorization (TMF), and convex piecewise-linear fitting.
  After establishing that TIP is NP-hard, we develop several algorithms for approximate inversion. Numerical examples illustrate the theoretical results and the behavior of the proposed methods. Finally, we present some applications in latent road-network state estimation from noisy shortest-path measurements and recommendation systems.

[📄 Read PDF](https://arxiv.org/pdf/2612.40768v1)

---

