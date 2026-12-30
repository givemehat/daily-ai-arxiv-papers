# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-30*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. DCR-360: Geometry-Aware and Transferable Correction for Compressed Omnidirectional Super-Resolution
**Authors:** Jintong Hu, Zhenyu Hu, Jiayue Liu, Xiaoyue Wang, Guo Wang

**Summary:** Panoramic images and videos have two distinctive geometric properties under equirectangular projection (ERP). Horizontal periodicity connects the left and right image boundaries, while latitude-dependent distortion changes the apparent shape of local structures. Together, these properties make fine details difficult to match and recover. How can we exploit this geometry while preserving the reconstruction ability of existing super-resolution (SR) models? We introduce DCR-360, a lightweight, plug-and-play adapter for compressed omnidirectional SR. Given a model's RGB prediction and three decoded frames, DCR-360 uses periodic ERP to match details across the seam and local tangent views to reduce distortion. It retains both matches and samples two additional points along the shorter wrapped path between them. A shared network compares the resulting observations with the RGB prediction to estimate a correction specific to that output. The adapter requires no access to the model's internal features or weights. With fewer than 0.15M additional trainable parameters, DCR-360 improves Y-PSNR by 0.221--0.376 dB across all 48 image SR settings on ODVista20 and OpenSAL100. At each compression level, the adapter trained on SwinIR transfers to four video SR models without retraining, yielding gains of 0.221--0.334 dB on short temporal windows.

[📄 Read PDF](https://arxiv.org/pdf/2612.46459v1)

---

## 2. MotionVIC: Privacy-Enhanced Video Individual Counting with Edge and Motion Vector Sensing
**Authors:** Shang-Fu Chen, Tsung-Han Lin, Wen-Huang Cheng, Kai-Lung Hua

**Summary:** Video Individual Counting (VIC) aims to count the total number of unique pedestrians appearing in a video. Existing VIC datasets, however, rely on photometric imagery that retains identifiable appearance. We introduce MVCrowd, to our knowledge the first appearance-free VIC dataset and benchmark, consisting only of sparse edge maps and 2D motion-vector (MV) fields. It contains 34.5K frames and 306K pedestrian annotations across 18 indoor and outdoor scenes. Benchmarking representative MOT and VIC methods on MVCrowd reveals a core challenge, which we term cross-frame association ambiguity: without photometric appearance, pedestrian correspondence becomes substantially more difficult. To address this challenge, we propose MotionVIC, a motion-driven VIC framework that explicitly exploits the retained MV field for cross-frame association. Motion-Guided Deformable Cross-Attention (MG-DCA) guides cross-frame feature sampling toward motion-projected locations. A Motion-Aware Descriptor Encoder (MADE) then encodes MV direction and magnitude into pedestrian descriptors, while Geometry-Aware Flow Reasoning (GAFR) incorporates motion-derived geometry into optimal-transport matching. Together, these components exploit motion at the feature, descriptor, and matching levels. MotionVIC outperforms all evaluated MOT and VIC methods across all three counting metrics, demonstrating that sensor-observed motion can support reliable VIC without photometric appearance. Project page: https://shangfuu.github.io/MotionVIC/

[📄 Read PDF](https://arxiv.org/pdf/2612.46454v1)

---

## 3. Obstacle Shape Optimization with Differentiable Voronoi Mesher
**Authors:** Nikolay Yavich, Viacheslav Naumov, Alexander Ryabov, Evgeny Burnaev, Vladimir Vanovskiy

**Summary:** We present a fully differentiable framework for obstacle shape optimization in fluid flow, integrating mesh generation, discrete system assembly, sparse linear solving, and drag evaluation into an end-to-end differentiable pipeline. Coupling this architecture with Voronoi meshes, finite-volume discretization, and L-BFGS optimization yields a highly reliable solver. Numerical experiments with Stokes flow confirm that the method converges consistently for different shape initializations.

[📄 Read PDF](https://arxiv.org/pdf/2612.46453v1)

---

## 4. AniRefine: Anime Matting as Contour Estimation and Analytic Coverage Rendering
**Authors:** Yikang Qiao, Haoyang Luo, Pan Luo, Xiang Gong, Yong Liu, Duan Huang, Ling Zhang

**Summary:** Extracting alpha mattes is a common task in anime production and editing. Existing methods typically estimate alpha directly using large networks, overlooking the distinctive structure of anime mattes. Analysis of ground-truth alpha mattes reveals a cel-coverage law: anime alpha can be largely characterised by a binary silhouette and a narrow coverage transition governed by the signed distance to the contour. This relationship is substantially stronger in anime images than in natural photographs. We propose AniRefine, which estimates contours, renders alpha analytically, accepts alpha estimates from local colours when reconstruction residuals are small, and selectively refines uncertain regions under a coverage budget. On ToonOut, AniRefine achieves Boundary SAD of 0.1414, Boundary IoU of 0.7928, and MAD of 0.00941 with 5.16 million parameters. Boundary SAD changes by only 2% on an independent collection created by artists. These results highlight the value of modelling coverage for efficient anime matting.

[📄 Read PDF](https://arxiv.org/pdf/2612.46445v1)

---

## 5. RelaySpec: Adapting Frozen Speculative Drafters With Linear Maps
**Authors:** Aryama V Murthy, Yashas Kotre, Mukund Hebbar, Maneesh Kumar Singh, Priyesh Shukla

**Summary:** Speculative decoding accelerates autoregressive LLM inference by using a lightweight drafter to propose tokens that the target verifies in parallel. Recent high-performance drafters improve proposal quality by conditioning on intermediate features from the target model. This coupling, however, makes the drafter difficult to reuse when the target changes. LoRA adaptation shifts these features, and replacing the target can even change their dimensionality. We introduce RelaySpec, a method that adapts a pretrained drafter to a new target by learning a linear transformation of the new target's features, while keeping the drafter's transformer frozen. When transferring a Qwen3-4B drafter to Qwen3-8B with in-domain fitting data, the adapted drafter reaches 94--100\% of native-drafter throughput across math, code, and chat. The reverse transfer, from Qwen3-8B to Qwen3-4B, reaches 88--97\%. A single fit on mixed data reaches 99.4\% of native throughput on Spec-Bench, and across model families, the Qwen3-4B drafter adapted to Llama3.1-8B is 1.83$\times$ faster than autoregressive decoding. On five LoRA-fine-tuned targets, RelaySpec speeds up the unadapted DFlash drafter by 1.40$\times$ on average, and by up to 2.42$\times$ on two further targets. In vLLM serving, one frozen drafter serves Qwen3-4B, a LoRA fine-tune of it and Qwen3-8B together, with 2.91--3.83$\times$ the throughput of autoregressive decoding. RelaySpec also generalizes to EAGLE-3, improving throughput by up to 105\% over the unadapted drafter across three LoRA-fine-tuned targets. RelaySpec adapts an existing drafter with thousands of target-generated trajectories instead of training a new one from scratch, which for DFlash takes roughly 800,000 examples.

[📄 Read PDF](https://arxiv.org/pdf/2612.46444v1)

---

## 6. Query-Based Flow Matching for Text-Guided Crowd Velocity Field Generation
**Authors:** Ziyi Chang, Julien Pettre

**Summary:** Animating crowds requires tools that allow designers to specify collective behavior quickly when given different scene layouts. Natural language is a promising control interface for this setting because it can express route-level intent at different granularities, from moving between regions to passing landmarks or changing flow near local scene structures. We study language-guided generation of group-level crowd velocity fields, which provide compact simulator-ready control signals. Existing text-driven methods commonly optimize such fields as dense two-channel images, but the dense objective does not explicitly prioritize spatially informative locations such as turns, bottlenecks, and obstacle-adjacent transitions. Our empirical analysis reveals that crowd velocity fields are locally coherent but spatially heterogeneous. Motivated by such findings, we present complexity-aware local flow matching, a query-based generative framework that predicts the velocity at each grid position from a textual description. A target-derived complexity-aware query distribution allocates additional training queries to spatially informative locations. Experiments show that our method achieves superior performance over other methods. Specifically, its ATD reductions reach $62.9\%$ in obstacle-rich scenes and $13.1\%$ in multi-group scenes, respectively, demonstrating particularly strong overall performance in these challenging settings.

[📄 Read PDF](https://arxiv.org/pdf/2612.46439v1)

---

## 7. Augmented Satellite Image Change Detection with Disentangled Invertible Networks
**Authors:** Hichem Sahbi

**Summary:** This paper introduces a label-efficient data augmentation framework for satellite image change detection based on disentangled invertible neural networks. To maximize the utility of scarce labeled data, our framework projects bi-temporal imagery from an input (ambient) space into a structured latent space decomposed into three distinct subspaces: relevant changes, irrelevant variations, and invariant scene content. Leveraging exact invertibility and causal conditioning, we introduce two targeted augmentation operators strictly within the change subspaces while preserving the intrinsic scene content: (i) adversarial perturbation, which synthesizes hard samples to refine the learned change detection criteria, and (ii) crossover, which swaps invariant scene representations across samples to transfer observed changes onto new bi-temporal scenes. Mapping these augmented latent representations back into the ambient space substantially enriches the training distribution while preserving ground-truth labels. Extensive experiments on challenging change detection data demonstrate that our approach outperforms baselines and related methods.

[📄 Read PDF](https://arxiv.org/pdf/2612.46438v1)

---

## 8. Scaling General Architectures and Optimizers with Automatic Parameterization
**Authors:** Shikai Qiu, Martin Marek, Zixi Chen, Andres Potapczynski, Andrew Gordon Wilson

**Summary:** How should the initialization, learning rate, and other hyperparameters of a neural network scale with its width, depth, context length, or batch size? Existing answers have each been derived for a specific architecture, optimizer, and scaling axis, as in $μ$P for width, Depth-$μ$P and CompleteP for depth, and SDE models of stochastic gradient training for batch size. We show that these rules follow from a single principle: as the scaled sizes grow, the training program should approach a limit that is still the same program. Concretely, we require maximal balance, i.e., that no contribution to the input of a nonlinear instruction, whether from the initial weights, their updates, or constants such as Adam's $ε$, becomes negligible in the limit, a single condition that also ensures stability. We develop automatic parameterization (AutoP), a general formulation that turns the principle into inequalities on the exponents of all hyperparameters and solves them. AutoP recovers $μ$P, the depth scalings, and the SDE batch-size rules across architectures and optimizers. It also finds rules that transfer hyperparameters in settings without an accepted scaling rule, such as a learning rate that is linear in the batch size for Lion and decays as the inverse square root of the width for Hyperball. Applied without modification to all 35 Flax model families in the HuggingFace Transformers library, AutoP finds a unique scaling rule for each, under which the optimal learning rate transfers across widths for all twelve families we train. Its rules also transfer the optimal learning rate for seventeen optimizers. Much as automatic differentiation replaced the error-prone derivation of gradients, AutoP replaces the error-prone derivation and implementation of scaling rules, letting practitioners scale up new architectures and optimizers directly from their training code.

[📄 Read PDF](https://arxiv.org/pdf/2612.46437v1)

---

## 9. From Suppression to Navigation: Understanding and Designing for Situated LLM Sycophancy
**Authors:** Yuchen Wu, Yumeng Wang, Yi Evie Zhang, Ge Wang

**Summary:** Large language models (LLMs) exhibit sycophancy, prioritizing agreement with users over accurate or critical engagement. While prior work has identified diverse sycophancy subtypes and shown that user reception varies, how users differentially evaluate distinct subtypes and what factors shape their divergent judgments remain understudied. We address these gaps by synthesizing ML, NLP, and HCI research into a taxonomy of seven sycophancy subtypes. Grounded in this taxonomy, we conducted a two-stage study with 14 active LLM users, combining storyboard interviews with hands-on interaction and co-design. We find that users experience sycophancy not as a static defect, but as an interactive boundary renegotiated across contexts by situated expectations. Beyond suppression, we identify design opportunities for navigating sycophancy by making model dispositions transparent, enabling actionable plurality, and supporting continuous behavioral calibration. Finally, we argue that these mechanisms should look beyond momentary user preferences, fostering critical reflection and preserving human agency in ongoing decisions.

[📄 Read PDF](https://arxiv.org/pdf/2612.46433v1)

---

## 10. VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming Causal Vision-Speech Rollout
**Authors:** Kuang Wang, Yunxin Li, Zhaokai Sun, Zhenyu Liu, Yitian Rong, Longteng Zhao, Taihua Chen, Xuanyu Zhang, Yunrong Ma, Shuhan Zhang, Zhengjun Yue, Baotian Hu, Min Zhang, Haizhou Li

**Summary:** Multimodal assistants are evolving toward full-duplex, omni interaction--seeing, listening, and speaking concurrently. Yet large-scale open datasets that capture the continuous alignment between ongoing speech and evolving visual scenes remain scarce. To bridge this gap, we introduce VisualFD, a scalable framework for synthesizing audio-visual full-duplex dialogue from real-world videos. We curate videos suitable for sustained interaction from 1.7 million source videos and leverage 620K user personas to construct role-specific hierarchical visual contexts. Streaming Causal Vision-Speech Rollout then combines these contexts with synthesized speech timing to synchronize dialogue with the unfolding video, grounding each participant's decisions in what they have seen and heard so far. The resulting VisualFD-27k comprises 27.3K hours of full-duplex interaction across nearly 600K dialogues grounded in 300K real-world videos, with balanced coverage of Chinese and English. Beyond scale, VisualFD-27k captures how visual events reshape ongoing dialogue through interruptions and mid-utterance self-revisions. These behaviors occur in 80.8% of dialogues, with 95.5% of interruptions visually grounded. To evaluate this capability, we introduce VisualFD-Bench, a benchmark for visually grounded full-duplex interaction, and fine-tune MiniCPM-o 4.5 on VisualFD-27k. On our benchmark, the fine-tuned model better tracks evolving user intent (70% to 81%), alongside improved real-time self-revision capabilities, with gains in both success rate (8.16% to 15.31%) and revision quality (1.94 to 2.21). Beyond our benchmark, the model demonstrates strong cross-task generalization, improving accuracy across all four streaming video benchmarks (gains of 16.89% on OVO-Bench) and raising the overall score for speech-only full-duplex interaction on HumDial-FDBench by an average of 11.00 points across both languages.

[📄 Read PDF](https://arxiv.org/pdf/2612.46430v1)

---

