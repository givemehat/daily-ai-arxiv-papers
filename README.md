# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-23*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space
**Authors:** Yiyuan Liang, Changxin Gao, Nong Sang, Yang Xiao, Honglin Li, Tao Chen, Zhennan Wu

**Summary:** Collecting real driving data is costly. Video models offer an alternative by generating driving scenes from text and layouts, yet they control these layouts only in 2D space and cannot ensure consistent geometry across frames and views. Recent methods generate Gaussian scenes from generated videos or video latents, but the reconstructed geometry may not fully match the generated appearance. General-scene methods instead generate in feed-forward reconstruction state space to jointly model geometry and appearance. However, metric driving layouts require scene-specific scale and decoder FOVs. We introduce DriveReGen, which generates driving scenes in reconstruction space with scene-specific scale and decoder fields of view for metric layout conditioning. Our two-stage layout control first aligns content with projected HD maps and actor tracks, then uses decoded calibration to encode metric layouts as reconstruction rays and depths. To directly constrain decoded outputs, Hierarchical Decoding Supervision (HDS) backpropagates feature, geometry, and image errors through frozen decoding. Given text, calibrated cameras, and layouts, DriveReGen generates 3D Gaussians without target images or LiDAR. On Waymo, DriveReGen reduces FVD by 58.0% and improves lane F1 by 3.77 percentage points over InfiniCube. With physical-camera export, its road/actor LiDAR AbsRel is 17.0% lower than InfiniCube.

[📄 Read PDF](https://arxiv.org/pdf/2612.36641v1)

---

## 2. Simulate, Critique, Refine: VLM-Guided Physical Property Estimation for 3D Assets
**Authors:** Ruiping Chen, Wang Zhao, Ying Shan, Long Quan

**Summary:** Assigning plausible physical properties to 3D assets is essential for realistic simulation. Vision-language models (VLMs) can estimate material properties from appearance, but their one-shot predictions often lack physical grounding. We propose Simulate, Critique, Refine, a framework that uses simulation videos to refine physical property estimates. A VLM predicts the initial parameters and selects a physical probe, such as free fall, compression, or collision. It then reviews the resulting videos, revises the estimates under probe-specific update constraints, and selects the next probe. On 113 SOPHY assets with fixed contact friction, refinement reduces mean annotation errors for Young's modulus, density, and Poisson's ratio by 17.4%, 9.5%, and 9.7%, respectively, relative to the VLM's one-shot estimates. Refinement also reduces errors from random initializations. Eight rounds of text-only self-reflection improve none of the three mean errors.

[📄 Read PDF](https://arxiv.org/pdf/2612.36639v1)

---

## 3. Learning Layer-Specific Ternary Thresholds via Hypernetwork Meta-Optimization
**Authors:** Cornelius Maroa Masese, Ali Hussein, Ashery Mbilinyi

**Summary:** Ternary quantization restricts weights to {-1, 0, +1}, achieving up to 16x theoretical memory reduction, but its effectiveness hinges on choosing appropriate thresholds, a choice complicated by the orders-of-magnitude variation in per-layer weight distributions, gradient scales, and activation sparsity found in modern neural architectures. A single static threshold is too aggressive for concentrated-weight layers and too conservative for diffuse ones, a tension that grows with architectural heterogeneity. We address this by learning layer-specific thresholds adaptively. Our learned adaptive quantization policy is implemented as a compact 4,610-parameter hypernetwork that maps real-time per-layer activation and gradient statistics to asymmetric, layer-specific ternary thresholds. Training stability is achieved via a temperature-controlled differentiable quantizer that maintains smooth gradient flow, with the overall pipeline trained via bilevel meta-optimization decoupling weight adaptation from threshold-policy learning. On CIFAR-10, CIFAR-100, and ImageNet, our method achieves up to 93.9%, 72.4%, and 78.3% top-1 accuracy, outperforming all evaluated ternary quantization-aware training baselines. Gains over the strongest baseline, Learned Step Size Quantization (LSQ), range from +3.7% on uniform CNNs to +4.9% on ConvNeXt and +4.8% on Transformer architectures, compressing the ternary-to-full-precision accuracy gap by 3-4x. These gains come at modest cost: the hypernetwork adds less than 0.3% to parameter count and 1.06-1.10x memory overhead, with roughly 30% additional training time per epoch, reducible to approximately half with fewer inner-loop steps and minimal accuracy loss. Relative to this overhead, our method offers a favorable accuracy-efficiency tradeoff for ternary deployment.

[📄 Read PDF](https://arxiv.org/pdf/2612.36638v1)

---

## 4. Discovering Recurring Tasks in Language Model Agent Logs by Clustering Execution Traces
**Authors:** Jorge García-Carrasco, Alejandro Maté, Juan Trujillo

**Summary:** Agents based on large language models can carry out requests across software applications. When similar requests recur, however, the agent may repeatedly plan the same sequence of operations. Previous work has shown that compiling past executions into reusable programs can reduce cost and latency. This requires identifying which executions share a procedure in a log that also contains one-off tasks and failed attempts.
  This study examines how to identify recurring tasks and how accurately the resulting programs execute new requests. Using AppWorld, we compare 15 ways to represent execution traces and six clustering algorithms. Among 30 recurring task families, requests from the same template often share much of their wording. Weighting instruction terms by term frequency-inverse document frequency (TF-IDF) gave the highest mean grouping score. With average linkage, it achieved a family-averaged B-cubed F1 of 0.954 at all three proportions of one-off tasks.
  In a separate experiment with 40% one-off requests, average linkage over instruction embeddings covered 24 of the 30 families. Compiled programs passed 86.9% of held-out runs on these families, compared with 90.0% for traces grouped by their known family labels. Grouping quality and execution accuracy were positively correlated (Spearman 0.359). Yet in six of fourteen comparisons, choosing the method that best recovered the task families would have selected the less accurate programs.

[📄 Read PDF](https://arxiv.org/pdf/2612.36633v1)

---

## 5. Flattened or Caricatured? Grounding LLM Social Simulators in Cross-Event Behavioral Habitus
**Authors:** Zou Li, Jinzhi Liao, Hao Guo, Chengye Wang, Xiang Zhao

**Summary:** LLM social simulators are used to anticipate how an online crowd reacts to a rumour. In real rumour events, the share of doubting comments can snowball from low to high, a rise often started by habitual skeptics (users who doubted in earlier events). Compared with the same real users, LLMs given a profile flatten the doubt gap between habitual skeptics and others, while those reading past comments caricature it. Simulated crowds doubt too early, damping the snowball or overshooting it once official posts enter the stream. HabitusSim learns each user's habitus (a durable tendency to act) from past events, feeds it to an LLM agent as soft tokens and calibrates the agent to observed group doubt rates. On held-out events it beats LLM-agent and frontier simulators on all seven crowd metrics (trajectory error 0.165 against 0.276) and puts the doubt in the right agents. Replacing the 5% most skeptical agents lowers crowd doubt, unlike a random 5%, and at 10% the untouched agents doubt 6.7% less.

[📄 Read PDF](https://arxiv.org/pdf/2612.36631v1)

---

## 6. DeltaMap: Learning Node-Level Decisions from Physical Feedback with Selective Tree Search for Technology Mapping
**Authors:** Shukai Liu, Peiyu Wang, Siyuan Xu, Mingxuan Yuan, Qimin Xu, Cailian Chen

**Summary:** Technology mapping typically relies on synthesis-stage area and delay estimates, which do not consistently predict physical outcomes. Placement and routing provide direct physical feedback, but obtaining it is costly and requires complete mappings, making it difficult to search many coupled cut-cell decisions. We observe that revisiting only a small fraction of a default mapper's decisions can substantially improve placement wirelength. Motivated by this finding, we present DeltaMap, which selects structurally influential AIG nodes and learns alternative cut-cell choices from physical feedback. Circuit structure, partial-mapping features, recent decisions, and candidate-input geometry inform selective tree search. Terminal returns train state values, while root visit distributions and weighted sibling comparisons translate search outcomes into local action preferences. With limited placement evaluations, allowing changes at only 15% of AND nodes reduces geometric-mean post-placement half-perimeter wirelength (HPWL) by 9.49% across 16 EPFL designs relative to ABC's &nf mapper. On eight IWLS'05 designs, the HPWL-selected mappings also reduce geometric-mean routed worst negative slack (WNS) and total negative slack (TNS) violation magnitudes by 20.33% and 11.18%, respectively.

[📄 Read PDF](https://arxiv.org/pdf/2612.36630v1)

---

## 7. OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting
**Authors:** Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti

**Summary:** Radiance fields are a data modality where an object is stored as a function of space. Recent encoders read that function directly to perform classification, retrieval, segmentation, and language-based tasks. A radiance field is commonly stored in one of two formats: Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting (3DGS). These formats exhibit a different trade-off between memory footprint and rendering speed: NeRFs are memory-efficient but slow to render, whereas 3DGS enable fast rendering at a substantially higher memory cost. Existing encoders can process only one format, i.e., a model trained on NeRF weights does not read Gaussian primitives, and vice versa. Yet, the two formats can be trained on the same rendered views of an object. Thus, they differ in the representation used to model the object, not in the object they encode.
  OneField is an encoder that maps both formats into a common embedding space, aligned across formats by a contrastive objective, and with a shared decoder enforcing the object's field reconstruction. In this space, the format of the input no longer matters: in classification, part segmentation, and language tasks, a head trained on one format transfers to the other one, with little to no performance degradation. OneField remains competitive with format-specific encoders in all tasks. In addition, it enables retrieval from a unified gallery containing both formats, a task that no format-specific encoder can do, and retrieves the correct object at 88-90% recall at 1, 14-18 points above a CLIP baseline processing rendered views.

[📄 Read PDF](https://arxiv.org/pdf/2612.36625v1)

---

## 8. FoVDet3D: Multi-Camera 3D Object Detection from UAVs without a Fixed 3D Output Region
**Authors:** Sungjun Shin

**Summary:** In oblique aerial images, vehicles can remain visible well beyond the boundaries of a detector's 3D output region. We present FoVDet3D, a multi-camera detector for unmanned aerial vehicles (UAVs) that predicts 3D box centers without specifying this region in advance. Each query predicts the image projection of a box center in one camera and its height above a reference plane. Camera calibration, attitude, and height above the plane then determine the location of the center along the viewing ray. We use image coordinates and relative height for matching and regression. A final pass over higher-resolution features adjusts the image point and recomputes depth at the predicted height. On the official UAV3D task, our single-frame model achieves 0.684 validation mAP and 0.678 test mAP. Across the training and validation splits, 55% of cars meeting our visibility criterion lie outside the official label boundary. We therefore evaluate detection on all visible cars in the validation and test splits. On the visible-car test set, image-plane refinement improves single-frame mAP by 0.012 within 50 m and by 0.155 at 150-200 m. Switching from the official training labels to visible-car labels raises mAP outside the boundary from 0.000 to 0.607. Overall, our single-frame model achieves 0.733 mAP, compared with 0.409 for the official DETR3D implementation at twice its original horizontal range, its best setting on validation.

[📄 Read PDF](https://arxiv.org/pdf/2612.36624v1)

---

## 9. Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support
**Authors:** Jonathan Kuzmanko

**Summary:** Can better prompts compensate for missing information when managers consult large language models (LLMs) on decisions? Prompting advice has shifted toward context engineering, yet the relative weight of situational information, prompting techniques and model choice remains unclear for decisions without a single objectively correct answer. In a fully crossed experiment, three frontier LLMs (April 2026 versions) answered 20 expert-validated operational decision scenarios under three role framings, two levels of situational context and three prompting techniques. The 1,080 recommendations were coded for decision-process quality (PrOACT, 0-5), blind to model and technique, with 25% independently double-coded. Differences between scenarios accounted for more variance (28%) than all prompt and model choices combined (17%). About 95 added words of situational detail raised quality by 0.77 points, compared with 0.44 for a chain-of-thought instruction (difference 0.33, 95% CI [0.14, 0.52]), and improved the mean in 19 of 20 scenarios. A rich brief with a plain instruction outscored a basic brief with step-by-step reasoning (3.09 vs. 2.79). The context effect kept 92% of its size after adjustment for response length, whereas the difference between the two highest-scoring models became nonsignificant. Role framing and single-pass self-refinement produced no average gain. Selecting and communicating decision-specific information appears to be a central managerial contribution to LLM decision support.

[📄 Read PDF](https://arxiv.org/pdf/2612.36623v1)

---

## 10. ROOT: Trajectory-Guided RTL Optimization via Imitation Learning from Synthesis-Selected Rewriting
**Authors:** Kexin Chen, Yi Liu, Dongsheng Zuo, Xuhang Wang, Qiang Xu, Gang Chen

**Summary:** E-graph-based equality saturation has become a standard approach for RTL optimization by expanding the RTL design space via equivalence-preserving rewrites. However, performance estimation remains challenging, as static cost models are inaccurate while synthesis-based evaluation is expensive. In contrast, recent LLM-based RTL optimization methods directly generate optimized designs but still struggle to ensure correctness and performance. To address this limitation, we propose ROOT, a synthesis-guided rewrite trajectory learning framework for RTL optimization. ROOT reframes RTL optimization as a trajectory prediction problem, where high-quality rewrite sequences are extracted from the e-graph saturation process under synthesis feedback supervision and treated as expert demonstrations. These trajectories are used to learn reusable optimization policies that generalize to unseen RTL designs. We encode the recovered trajectories into position-aware RTL graph representations and train a heterogeneous graph neural network (HGNN) to predict node-level rewrite actions via a progressive multi-stage imitation learning scheme. At inference time, ROOT directly generates optimization trajectories without e-graph search or synthesis evaluation, and produces optimized RTL by executing predicted trajectories while preserving equivalence. Experiments on RTL benchmarks show that ROOT reduces end-to-end optimization runtime by over 90% compared with conventional e-graph-based workflows, while achieving quality of results (QoR) comparable to the best designs found under a bounded e-graph search budget.

[📄 Read PDF](https://arxiv.org/pdf/2612.36620v1)

---

