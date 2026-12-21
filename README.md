# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-21*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. ChronoSync: Recovering Long-Horizon Coupled Dynamics via Cross-Field Synchronization of Decoupled Diffusion Models
**Authors:** Somayajulu L. N. Dhulipala, Nicholas J. Forman, Purna Vindhya Kota, Himanshu Sharma, Deep Ray

**Summary:** Long-horizon prediction of coupled multiphysics PDEs is challenging even when fully coupled trajectories are available for training. We study a harder setting in which the target joint dynamics are unavailable during training and only decoupled conditional trajectories for individual physical fields are observed. We introduce ChronoSync, an inference algorithm that recovers coupled dynamics by synchronizing independently trained conditional Elucidated Rolling Diffusion Models. ChronoSync sequentially composes field-wise probability flows within each denoising step using operator splitting, while a rolling temporal window propagates the synchronized state over long PDE time horizons. We characterize the local composition perturbation through Lie brackets and derive a recursive bound for its propagation across rollouts. Under a mixed regime which allows for varying degrees of local rollout stability in the perturbations, we show that the long-horizon splitting error can remain bounded. We evaluate ChronoSync on FitzHugh-Nagumo, viscous Burgers, Darcy transport, and Rayleigh-Bénard convection, spanning increasingly complex multiphysics interactions from bidirectional linear coupling to nonlinear transport, density-driven flow, and buoyancy-advection feedback under incompressibility. Across these case studies, ChronoSync recovers close to 90% of the conditional to joint oracle error gap on average and is generally the best decoupled data method, substantially approaching models trained directly on coupled trajectories. ChronoSync additionally recovers physically meaningful coupled observables, closely tracking solute transport in Darcy flow and convective heat transport in Rayleigh-Bénard convection.

[📄 Read PDF](https://arxiv.org/pdf/2612.30031v1)

---

## 2. Measuring Solution Convergence in AI-Assisted Programming: Author-Controlled Validation and Cross-Context Evidence
**Authors:** Daniel M. Muepu, Yutaka Watanobe, Md Faizul Ibne Amin, Kenta Nanaumi, Misaka Kuryu

**Summary:** Do programmers who use AI assistants submit solutions that are more alike? Programmers reuse templates, so a similarity measure can respond to the author instead of the solution. On an author-controlled validation task, standard measures reach AUCs of 0.515 to 0.625, while a contrastively fine-tuned code embedding reaches 0.961 and barely responds to a shared unused template. On 589 problems of a public online judge, before and after ChatGPT, measures that respond to authors or templates report convergence, whereas the fine-tuned measure shows a median change near zero (challenge: +0.001, 95% CI [-0.004, +0.006]). In a four-hour AI-permitted session with every AI request logged (21 participants, 217 first accepted solutions), accepted solutions are more alike than pre-AI solutions of the same origin (+0.113, 95% CI [+0.084, +0.141]), and 82.1% of first accepted submissions that followed an AI code answer are token-identical to it. Fresh model answers are already more alike than pre-AI solutions, and on problems that single requests solved, accepted submissions are not detectably more alike than correct model answers. Solutions are thus markedly more alike where AI use is pervasive and observed, and apparent convergence depends on the measure.

[📄 Read PDF](https://arxiv.org/pdf/2612.30028v1)

---

## 3. pvDiT: A Plasma-Guided Vertex-Level Diffusion Transformer for Longitudinal Tau PET Synthesis
**Authors:** Teng Zhang, Boxiao Yu, Wei Shao, Yi Su, Kuang Gong, for the Alzheimer's Disease Neuroimaging Initiative

**Summary:** Longitudinal tau positron emission tomography (PET) enables the assessment of regional changes in tau burden in Alzheimer's disease. However, repeated PET scans are costly and expose participants to additional ionizing radiation. In this work, we investigated whether baseline tau PET images and longitudinal measures of plasma phosphorylated tau at threonine 217 (p-tau217) could be used to synthesize follow-up cortical tau PET maps. We developed a plasma-guided vertex-level diffusion Transformer (pvDiT) that operates directly on cortical surface vertices. The model is conditioned on the baseline tau PET surface, plasma p-tau217 concentrations at baseline and follow-up, and the time interval between PET scans. A self-attention mechanism is employed to capture long-range spatial dependencies across cortical regions. The study included 210 longitudinal tau PET scan pairs from 113 participants in the Alzheimer's Disease Neuroimaging Initiative (ADNI). For the whole-cortex mean standardized uptake value ratio (SUVR), pvDiT achieved a normalized root-mean-square error (NRMSE) of 0.118 on the test set, compared with 0.138 for Transformer-based regression and 0.124 for linear regression. It also achieved the lowest error in all five cortical regions evaluated and the highest structural similarity in four. Greater increases in plasma p-tau217 concentrations were associated with greater predicted cortical tau accumulation. The proposed framework demonstrates the potential of integrating longitudinal plasma p-tau217 measurements with baseline tau PET imaging to estimate regional changes in cortical tau burden and augment research datasets when follow-up tau PET scans are unavailable.

[📄 Read PDF](https://arxiv.org/pdf/2612.30026v1)

---

## 4. Can JPEG Suppress Prompt Backdoors in Medical Vision-Language Classifiers?
**Authors:** Johnpaul Ogah

**Summary:** Can lossy image compression weaken a backdoor while preserving accuracy on clean medical images? We test 15 combinations of vision-language classifiers and datasets in pathology and chest radiography. We test compression with the Joint Photographic Experts Group standard. We compare a baseline prompt backdoor with an adaptive variant trained to anticipate compression. For each of three runs, we record the highest tested quality at which the trigger elicits the target label on fewer than half of images from other classes. We select the median quality if all three runs qualify and the lower quality if only two do. A pair passes if at least two runs qualify and mean clean accuracy across all three at the selected quality drops by at most five percentage points from its uncompressed value. With 4:2:0 chroma subsampling, 6 of the 15 model-dataset pairs met both criteria for reducing attack success and preserving clean accuracy against the baseline backdoor. None met both when the backdoor was trained to anticipate compression. In two of the six, mean attack success still exceeds 50% at the selected quality. At the six baseline settings, mean adaptive attack success ranges from 78.7% to 100%. On the Kather colorectal tissue dataset at the highest quality, baseline attack success falls by 10.9 to 25.3 percentage points with reduced color resolution and changes by less than 0.1 percentage points with full color resolution. We select and evaluate quality on the same test images. Compression alone offers limited protection against this adaptive backdoor.

[📄 Read PDF](https://arxiv.org/pdf/2612.30024v1)

---

## 5. FutureBench: Temporal Generalization and Encoding Sensitivity in AI-Generated Image Detection
**Authors:** Xinghui Zhou, Heng Huang, Ming Mao, Weiming Zhang

**Summary:** Do AI-generated image detectors remain reliable on recent uploads? A fixed DDA detector flags 3.4% of Flickr photographs uploaded in 2018 and 6.5% in 2025 as synthetic. These cohorts of 1,000 photographs each share a resolution mix but differ in cameras and content. We introduce FutureBench, a benchmark of 10,000 Flickr photographs uploaded after the latest weight release among the visual backbones we surveyed. Validation and evaluation share no uploader accounts. We pair 5,000 evaluation photographs with reconstructions from six variational autoencoders (VAEs) and compare two encodings: lossless PNG (Raw) and JPEG with matched quantization tables and chroma sampling (Aligned). All 14 detector configurations have lower mean balanced accuracy on Aligned across the six VAEs. The overall mean falls from 67.49% to 57.65%, almost entirely because detectors miss more reconstructions. Yet the Aligned ranking agrees more closely with the ranking across eight historical benchmarks (Spearman $ρ= 0.749$ vs. $0.204$ for Raw). In two text-to-image studies of 1,000 photographs each, mean balanced accuracy across detectors falls on Aligned for all nine generators. We recommend reporting both class recalls, upload dates, and encoding settings.

[📄 Read PDF](https://arxiv.org/pdf/2612.30021v1)

---

## 6. AnchorPoint: Approach, Verify, and Commit for Zero-Shot Goal Navigation
**Authors:** Jimmy Chiun, Taowen Liu, Yujie Xie, Xiaoxu Zheng, Derek Ming Siang Tan, Yifeng Zhang, Guillaume Adrien Sartoretti

**Summary:** In zero-shot goal navigation, incomplete observations can leave an agent uncertain whether it has found the intended target, risking premature stopping or missed goals. Resolving this uncertainty requires active information gathering through approach and re-observation to obtain sufficient evidence for goal verification. To address this ambiguity, we present AnchorPoint, a training-free framework for multimodal goal navigation that separates approach, verification, and stopping across object, image, and text goals. Our agent actively gathers evidence for verification by approaching potential goal objects and seeking further observations when the available view is inconclusive, while a tri-state verifier distinguishes confirmed matches, visible contradictions, and insufficient evidence. For image goals, depth-supported two-view consensus provides geometric confirmation and localizes the reference viewpoint. Verification outcomes remain anchored to their supporting observations, and stopping requires geometric arrival at the same verified target. An entropy-based search policy adapts frontier ranking to category-to-room distributions and guides floor transitions. In our baseline comparisons, AnchorPoint achieves the highest zero-shot SR and SPL on HM3D instance ImageNav (87.8%/39.0%) and TextNav (46.8%/20.6%), and the highest zero-shot ObjectNav SPL on HM3D v1, HM3D v2, and RoboTHOR. Ablations show that verification reduces premature stopping, directed acquisition improves completion after reaching the goal region, and adaptive search improves path efficiency. Deployment on a Unitree Go2 quadruped achieves 26 successes in 30 real-world trials across all three goal modalities.

[📄 Read PDF](https://arxiv.org/pdf/2612.30018v1)

---

## 7. StreamRefine: Learning When to Stop by Occasionally Continuing in Medical Image Translation
**Authors:** Junkai Liu, Xiyuan Wang, Anghong Du, Le Zhang

**Summary:** 3D medical image translation synthesizes a target modality while preserving patient anatomy. Iterative refinement can improve predictions, but useful refinement varies across modality pairs and cases, motivating learned stopping. However, when stopping also truncates training trajectories, it hides the outcomes of later refinements and removes their direct supervision. Poorly trained later refinements can then reinforce premature stopping. In this work, we propose StreamRefine, which learns when to stop without stopping refinement learning. It models translation as an autoregressive stream of 3D refinement states conditioned on the source and preceding model predictions. Our Continue-to-Check training occasionally continues beyond proposed stops. These continuations train otherwise skipped refinements and teach a lightweight head whether further refinement is still worthwhile, balancing translation improvement, anatomical drift, and computation cost. At inference, the head decides when to stop without additional checks or ground truth targets. We evaluate StreamRefine across diverse 3D medical translation tasks for translation quality, anatomy-related performance, and computational efficiency. Further analyses show that occasional continuation strengthens later refinements, contributing to translation quality gains and better stopping decisions.

[📄 Read PDF](https://arxiv.org/pdf/2612.30016v1)

---

## 8. DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents
**Authors:** Wenxin Xu, Chen Jason Zhang, Xiao-Yong Wei, Yuanfeng Song

**Summary:** The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is difficult because the policy and harness control separate strategies, yet each update changes the problem faced by the other. In this paper, we cast their interaction as a common-payoff game in which each side is improved against the other's current configuration. The idealized fixed point of this coupling is a mutual best response, a Nash equilibrium of this game. We therefore introduce DuetHarness, which implements this coupling by alternating learned updates analogous to approximate best-response steps. With the policy frozen, the editor learns to revise the harness from rollout feedback; with the harness fixed, the policy adapts to it by training against both the current and historical harnesses. Across three agent benchmarks with Qwen3.5-9B, DuetHarness consistently outperforms the corresponding vanilla agent and strong baselines. Ablations show that these gains rely on the alternating co-optimization rather than simply optimizing both sides. Our code is available at https://github.com/wxxv/DuetHarness.

[📄 Read PDF](https://arxiv.org/pdf/2612.30014v1)

---

## 9. Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning
**Authors:** Zhijie Lin, Shimao Chen, Duanchu Wang, Di Wang

**Summary:** Understanding a 3D scene alone does not tell an embodied agent what it can safely do. Such judgments require interpreting geometric quantities relative to the agent's pose and, where relevant, its physical attributes. Existing evaluations cover quantitative scene geometry and qualitative relations from a given pose, leaving quantitative judgments grounded in the agent's configuration insufficiently examined. We introduce Embodied Situated Question Answering (ESQA), a benchmark of 170,251 questions in ScanNet scenes, with eleven tasks spanning situated perception, metric reasoning, and action-oriented geometric assessment. Each question specifies a numerical agent pose and, where needed, physical attributes, so that judgments depend on the agent's configuration as well as the scene. To support this reasoning, we address the separation between object-level visual features and the agent's pose, which is typically supplied as text for subsequent language-model reasoning. We propose SelfRel-a2o, which learns agent-object geometric representations through self-supervised consistency under joint scene-agent transformations and pose-conditioned reconstruction, then uses them for query-wise modulation of the corresponding visual features. On ESQA, our model improves pose-dependent measurement and action judgments, reaching relative-angle and relative-position threshold accuracies of 39.93% and 52.10%, 23.53 and 25.34 percentage points above the respective strongest competitors. SelfRel-a2o also consistently improves multiple object-level backbones on established situated question answering benchmarks and retains its benefits on robot-captured scenes without target-domain fine-tuning.

[📄 Read PDF](https://arxiv.org/pdf/2612.30012v1)

---

## 10. Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering
**Authors:** Guoxi Huang, Ge Gao, Zipeng Qi, Haoran Wang, Zeke Xie, Nantheera Anantrasirichai

**Summary:** Capturing view- and time-dependent appearance with explicit Gaussian models can be costly when every primitive receives a full angular-temporal basis. Gaussians contribute unequally to rendered images, and their needs for directional and temporal variation differ. Uniform allocation therefore devotes storage and computation to capacity that may do little for reconstruction. Useful extensions are hard to identify before fitting them, because motion and residual magnitude are indirect cues, and updates to different Gaussians can interact. We introduce Flash4DGS, which activates appearance capacity only after verifying that a concrete joint update improves rendering. Starting from base color, we probe candidate four-dimensional spherical-harmonic (4DSH) bands with zero coefficients, preserving the current rendering. Cross-observation gradient agreement yields bounded coefficient updates, accepted only if they jointly lower the rendering loss on two disjoint sets of sampled observations not used to construct them. We evaluate on Neural 3D Video, MeetRoom, Technicolor light-field, and VRU Basketball. On Neural 3D Video, after the same 7k iterations on the same backbone, our method improves PSNR over Uniform 4DSH by 0.86 dB with 6.4% of non-DC coefficient rows active and 4.8x smaller models, while rendering at 1841 FPS. Code and pretrained weights are available at https://github.com/BinCVER/Flash4DGS.

[📄 Read PDF](https://arxiv.org/pdf/2612.30011v1)

---

