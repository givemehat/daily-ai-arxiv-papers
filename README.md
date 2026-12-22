# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-22*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. A Graded Delegation Architecture for Agentic Commerce
**Authors:** Chi-Jen Wu, Yun-Chien Lin, Ying-Hsin Lu, Yi-Hsuan Wang

**Summary:** Consumer agentic commerce places an autonomous agent between a person and an irreversible payment. Deployments that differ widely in financial exposure are described with one word, although the difference that matters lies in what the surrounding system will let the model commit. We derive an architecture for graded delegation. A deployment is located by three observable axes: decision authority, execution autonomy, and exception authority. The axes order deployments only partially, so two configurations that delegate more control on different axes remain incomparable; six canonical profiles mark recognizable points in that space. We develop three results over this model. First, a policy layer can be built that binds the human principal as well as the agent: widening is allowed only on a governance channel with a deliberate delay and an out-of-band authenticator, which bounds what an adversary obtains by deceiving the principal for less than that delay. Second, a delegation level can be stated as a conjunction of predicates over an issued token and a decision record, so that an auditor decides a level claim by issuing requests, reading logs, and injecting a deviation, against an operator that runs the code it publishes. Third, exception authority bounds the remedies admissible after an irreversible commitment independently of the bound on ordinary action; no single autonomy parameter orders the two. The design is derived one constraint at a time, each stated with the requirement it satisfies and the quality attribute it degrades. A testbed implementing the design certifies level claims, injects outages and deviations, measures the cost of enforcement, and compares four agent arms under live models.

[📄 Read PDF](https://arxiv.org/pdf/2612.31368v1)

---

## 2. AwSAM: One-Shot Vocabulary-Free Segmentation of Anything with SAM-3
**Authors:** Deepank Kumar Singh, Anurag Nihal, Vedhus Hoskere

**Summary:** Promptable vision foundation models (VFMs) such as SAM-3 can segment targets from text or geometric prompts, but each input creates distinct limitations for domain-specific applications. Text prompts fail for concepts outside the model's learned semantic space, while geometric prompts incorporating points and boxes require specifying the target in every query image. Few-shot semantic segmentation (FSS) addresses this challenge by specifying a novel category at inference from a small set of annotated support examples. Existing FSS methods follow one of two routes: (i) converting support examples into geometric prompts by matching support and query patch features in a frozen VFM, which improves generalization but underperforms on fine-grained targets due to coarse patch features; or (ii) learning an explicit concept representation through meta-learning on base classes, tens of labeled images, or learned text-token conditioning, which improves performance but limits cross-domain generalization. We therefore ask whether a single annotated example can define a transferable concept directly, without meta-learning, additional annotated data, or a class name. We show that a frozen SAM-3 can hold such a concept in its prompt space, a shared token sequence into which its text, geometric, and visual-exemplar encoders write. Fitting concept tokens in this space bypasses the text encoder entirely, and thus the language prior that limits generalization. We introduce AwSAM, a vocabulary-free FSS framework that fits a set of concept tokens from a single annotated example by test-time optimization. We further study external localization cues by pairing the fitted tokens with point prompts from a simple closed-form discriminant on VFM features. AwSAM sets a new state-of-the-art in one-shot vocabulary-free FSS across 12 diverse benchmarks, outperforming the strongest prior method by 11.3 mIoU.

[📄 Read PDF](https://arxiv.org/pdf/2612.33114v1)

---

## 3. Stochastic Constraint Sampling for Energy-Based Constraint Satisfaction Problems: A Two-Stage Analysis
**Authors:** Nicolas Schuler, Vincenzo Scotti, Raffaela Mirandola

**Summary:** Constraint Satisfaction Problems (CSPs) can be formulated as discrete Energy-Based Models whose energy equals the number of violated constraints. Under this view, Markov Chain Monte Carlo methods such as single-site Gibbs sampling explore assignments with progressively fewer violations. Exact updates check every incident constraint across all candidate values. We introduce Stochastic Constraint Sampling (SCS), a plug-in strategy that estimates local violation counts from a minibatch of incident constraints via a Horvitz--Thompson estimator. Substituting this estimate into the Gibbs softmax biases the transition kernel, which we analyze in two stages. First, Bernstein concentration and softmax stability yield an explicit one-step conditional distortion bound. Second, we lift this local control to a stationary Wasserstein bias certificate under a computable Dobrushin-type contractivity proxy and derive an explicit sample-size scaling law in inverse temperature. We evaluate SCS in a controlled study against exact Gibbs sampling and six schedule ablations across four CSP benchmarks (phase-transition 3-Boolean Satisfiability, planted 3-coloring, Sudoku, and a pairwise non-attack $n$-Queens testbed) plus five-instance robustness checks. Shifting exact updates to late, high-$β$ sweeps reduces constraint checks by $6\%$-$79\%$ while maintaining quality parity with exact Gibbs, whereas constant-minibatch and front-loaded schedules degrade sharply.

[📄 Read PDF](https://arxiv.org/pdf/2612.33108v1)

---

## 4. Linguistic Continual Learning for Video Anomaly Detection
**Authors:** Zhanjie Wu, Mingpi Tan, Miaoqing Wang, Haowei Liu, Shuai Huang, Jiankang Zheng, Jiaxu Leng, Xinbo Gao

**Summary:** Existing video anomaly detection (VAD) methods are predominantly developed under static data distributions, limiting their ability to continually adapt to evolving scenes and anomaly patterns in real-world environments. Motivated by the potential of linguistic learning to explicitly extract transferable anomaly experiences, we introduce a Linguistic Continual Video Anomaly Detection (LCVAD) framework, which explores continual adaptation through the evolution of external linguistic knowledge without parameter updates or historical video replay. Specifically, our framework is based on discriminative principle induction and selective reflection. First, we develop a Discriminative Principle Induction Chain (DPIC) to derive transferable principles by identifying essential discriminative conditions, generalizing them with model priors, and assessing necessary applicability boundaries. Second, we introduce Discriminative Principle Reflection (DPR) to assess the sufficiency of discriminative conditions and the appropriateness of applicability boundaries, enabling targeted repair of deficient principles. We systematically evaluate LCVAD on four VAD datasets under two task orders to assess its continual adaptation and knowledge retention capabilities.

[📄 Read PDF](https://arxiv.org/pdf/2612.33103v1)

---

## 5. DNPMorph: Direct Noise-Path Optimization for Smooth and Consistent Diffusion Morphing
**Authors:** Harel Mendelman, Or Ronai, Ronen Talmon, Tomer Michaeli

**Summary:** Text-to-image diffusion models possess vast knowledge of our visual world, however unlocking this prior for the task of image morphing remains a significant challenge. Here, we introduce DNPMorph, a diffusion-based morphing method that utilizes a pretrained diffusion model and, unlike existing methods, directly optimizes the noise latents of a morph path so as to minimize smoothness objectives on the corresponding diffusion-generated frames. To make path-level optimization practical, we use a type of zero-order optimization strategy which does not require differentiating through the diffusion sampling process, essentially treating it as a black box. The path is initialized by spherical linear interpolation between the initial noises corresponding to the user-provided endpoint images, and is then refined in a coarse-to-fine manner. We provide a theoretical conditional descent analysis for our method, and empirically compare it to existing diffusion-based morphing methods on four benchmarks. DNPMorph outperforms competing methods on all datasets in terms of path-smoothness metrics and on three of four in terms of FID, establishing a new state-of-the-art for diffusion-based image morphing, albeit at a higher test-time compute budget.

[📄 Read PDF](https://arxiv.org/pdf/2612.33102v1)

---

## 6. ScenePress: Fast, Low-Cost, Simulation-Ready Indoor Worlds from Lightweight LLMs
**Authors:** Yi-Hua Huang, Yuting He, Ziyi Yang, Mingxian Lin, Zi-Xin Zou, Yan-Pei Cao, Xiaojuan Qi

**Summary:** Robot policies need varied indoor worlds for training and unfamiliar layouts for testing. For a kitchen retrieval task, each new layout must still have doors that open and shelves that hold graspable objects. The cost and time of building each world limit the range of settings a policy can encounter. To control scene-authoring costs, ScenePress supports lightweight language models through either low-cost APIs or self-hosted open-weight deployments. Both use the same harness to turn prompts into simulation-ready indoor scenes. The model chooses the furnishings and describes their appearance, supports and spatial relations in a high-level language. These relations narrow the search for poses so a CPU compiler can quickly lay out the room. When a placement fails a check, the compiler reports the violated rule and can return a tested edit at the responsible source line. In PartKit, a lightweight model turns an asset description into a retrieval query, selects a program and sets dimensions, style and part counts. The program builds the visible parts, joints and interior supports from these shared settings. We generate settings ranging from homes to pharmacies and robotics labs. On seven household prompts, median generation time was 7.5 minutes and mean online cost was $0.16 per scene. We further validate the generated scenes through robot task execution in simulation, demonstrating their utility as interactive environments for embodied agents. The source code is available at https://github.com/VAST-AI-Research/ScenePress.

[📄 Read PDF](https://arxiv.org/pdf/2612.33100v1)

---

## 7. Frontier vision-language models match specialised models on chest X-rays and locate findings better
**Authors:** Yijun Zhou, Torsten Hoefler, Benedikt Helgason

**Summary:** Frontier vision-language models (VLMs), such as GPT, Claude, and Gemini, now succeed in many fields, from mathematics and coding to science. They also process photographs, documents, and charts, reason about them, and write detailed reports. In contrast, artificial intelligence for analysing chest radiographs usually relies on specialised models, namely medical VLMs trained specifically on medical data and classifiers trained on labelled radiographs. Yet the latest frontier VLMs have not been compared with these specialised models on the same images, for detecting a finding as well as locating it. We therefore compare Claude Fable 5.2, GPT-6.2 Astra, and Gemini 4 Neon with 15 open medical VLMs, 16 open general VLMs, and two classifiers on 1,000 public chest radiographs. A short prompt asks for two probabilities, one for lung opacity consistent with pneumonia and one for pneumothorax. A long prompt with boxes also asks the model to locate findings. We compare the predicted boxes with expert annotations. In accuracy, Astra ranks first on three of the four classification tasks, with an AUROC of 0.866 on lung opacity, against 0.857 for the best open medical VLM and at most 0.742 for the classifiers. In localisation, all three frontier VLMs place boxes with a higher mean overlap on lung opacity than every open VLM we could score. Furthermore, their AUROCs change by at most 0.024 under the long prompt, whereas those of the open medical VLMs fall by a median of 0.064. Taken together, these results show that frontier VLMs can match or beat models trained specifically for medicine, not only in accuracy, but also in localisation and in robustness to the prompt. However, the best open VLM on lung opacity has only 4.3 billion parameters, so a hospital can run it on its own graphics card and keep the images on site.

[📄 Read PDF](https://arxiv.org/pdf/2612.33094v1)

---

## 8. Transformers Are Hard for Machines, Not Only for Circuits
**Authors:** Yaohui Lin, Dimitrios Myrsiotis

**Summary:** Saha, Xu, Ye, and Yu construct a transformer that no extended arithmetic circuit computes in fewer than $LH \cdot N^{ω- o(1)} - O(LH \cdot N^2)$ gates when $ω> 2$, and ask whether the bound survives in the Word-RAM model, whose algorithms branch on the values they compute. We prove one theorem, and a corollary answers their question for the numerically-branched algorithms defined next, with time lower bound $LH\cdot N^{ω-o(1)}$ for all $ω\ge2$.
  Call a Word-RAM algorithm numerically-branched if its operations on real cells come from $\{+, -, \times, /, \exp, \ln\}$ and a real value reaches word memory only in two ways. One is a comparison; the other is a read of its bits by a function whose level sets are countable unions of intervals. Rectified activations, argmax, threshold masking, and top-$k$ retrieval are all computed by numerically-branched algorithms.
  The theorem: if every extended arithmetic circuit agreeing with a function $f$ on some nonempty open subset of a region has size at least $s$, then every numerically-branched algorithm computing $f$ on the whole region takes time at least $s$. Every circuit lower bound whose reduction reads only local information therefore transfers. There is no hypothesis on $f$, because the proof works with the algorithm's own trace. On a region where every comparison and every bit-read has a fixed outcome, that trace is a fixed circuit, and the region is built by nested shrinking rather than by a genericity assumption. The theorem has four consequences, for the transformer of Saha et al., its sigmoid and gated-linear-unit variants, rectified-linear-unit variants on an open piece where every rectifier is active and the perceptron is the identity, and $N \times N$ real matrix multiplication.

[📄 Read PDF](https://arxiv.org/pdf/2612.33089v1)

---

## 9. Breaking the High-Frequency Transmission Bottleneck of SAM3 for Complex Scene Segmentation
**Authors:** Boyang Hou, Yubin Gu, Wenting Luo, Yijuan Ye, Yuan Meng, Jiayi Ji, Xiaoshuai Sun

**Summary:** Despite its strong generalization, SAM3 struggles with fine-grained boundaries in complex scenes, particularly for camouflaged and transparent objects. Yet, the factors underlying these difficulties remain underexplored. To fill this gap, we conduct a frequency-domain analysis of SAM3's feature propagation. Our analysis reveals that boundary-related high-frequency cues remain present in the pretrained encoder but are unevenly transmitted across SimpleFPN branches -- a phenomenon we term the high-frequency transmission bottleneck. We further observe anomalous background responses associated with high-norm tokens in pretrained Vision Transformers, suggesting that direct frequency compensation may amplify irrelevant activations. Guided by these findings, we propose Semantic-guided High-frequency Transmission Restoration, a parameter-efficient framework with complementary internal and external paths. The internal path extracts structural cues from shallow encoder features and injects semantically filtered responses into deep features before FPN projection. The external path leverages image-domain high-frequency priors to refine high-resolution FPN features. Both paths share a semantic-guided purification mechanism designed to preserve target-relevant structures while mitigating background textures, noise, and anomalous responses. Extensive experiments on camouflaged, glass, and transparent object segmentation datasets demonstrate that our method substantially improves SAM3's fine-grained segmentation and outperforms competitive baselines. The code is available at https://github.com/hby123123/SAM3-HFTR.

[📄 Read PDF](https://arxiv.org/pdf/2612.33088v1)

---

## 10. DiagMIL: Uncertainty-Gated Coarse-to-Fine Multi-Resolution MIL for WSI Diagnosis
**Authors:** Jiwon Jeong, Sungrae Hong, Donghee Han, Jisu Shin, Kyungeun Kim, Mun Yong Yi

**Summary:** Most advances in whole-slide image (WSI) classification have followed the multiple instance learning (MIL), with multi-resolution (MR) approaches gaining attention under the assumption that higher magnification provides richer evidence. However, high-resolution is not always beneficial: when low magnification already provides sufficient signal, high-magnification details can introduce noise and additional computational cost. This is also inconsistent with clinical practice, where high magnification is typically consulted when the low-magnification overview is inconclusive. Motivated by the coarse-to-fine diagnostic workflow of pathologists, we propose DiagMIL, which reframes MR-WSI analysis for multi-class diagnosis as deciding when to consult high-resolution information. DiagMIL performs low-resolution coarse screening with independent class-wise sigmoid evidence first, and our novel differentiable uncertainty-aware gate selectively activates a high-resolution softmax stage only when coarse evidence is uncertain. To support this decision making, DiagMIL leverages structure-aware graph representations with cross-resolution links and structure-level distillation. Extensive experiments show that DiagMIL consistently outperforms strong baselines. Comprehensive analyses validate our perspective on high-resolution integration, showing that selectively invoking fine-grained evidence is more effective and substantially reduces computational cost. Code is available at https://github.com/zzzzzioni/DiagMIL.

[📄 Read PDF](https://arxiv.org/pdf/2612.33087v1)

---

