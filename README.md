# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-04*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. Agentic Geometric Perception
**Authors:** Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen

**Summary:** AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

[📄 Read PDF](https://arxiv.org/pdf/2612.06322v1)

---

## 2. EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture
**Authors:** Wataru Ikeda, Ryosuke Hori, Mariko Isogawa, Vladislav Golyanik

**Summary:** Egocentric 3D human motion capture is a fundamental and challenging problem. While RGB-based methods achieve high accuracy under favorable conditions, they degrade during fast movements, low-light conditions and severe occlusions. Alternative visual sensors like event cameras offer high temporal resolution and illumination robustness; however, visual-only modalities remain inherently vulnerable to occluded or out-of-frame body parts. Conversely, inertial measurement units (IMUs) provide motion cues independent of visibility but lack spatial visual context. To address these limitations, we propose EvEgoIMU for a sensing setting that combines a body-facing monocular event camera with sparse body-worn IMUs for egocentric 3D full-body pose estimation. To the best of our knowledge, this is the first human motion capture setting to combine event and IMU sensing for this task. Our fusion architecture processes event streams and IMU measurements through dedicated encoders, converting heterogeneous data into spatiotemporal tokens. Joint queries with temporal cross-attention then aggregate these complementary cues using joint and time-dependent weights. For evaluation, we construct two real-world event and IMU motion capture datasets: EIHP-FastMotion, focusing on highly dynamic actions, and EIHP-Visibility, targeting severe occlusions and challenging illumination. On EIHP-FastMotion, EvEgoIMU reduces MPJPE relative to EventEgo3D++ and E-3DPSM by 8.4% and 22.1%, respectively. On EIHP-Visibility, it achieves a 49.9% MPJPE reduction over GlobalPose, while outperforming event-only and IMU-only variants under severe occlusions. Our project page is available at https://wataru823.github.io/EvEgoIMU/.

[📄 Read PDF](https://arxiv.org/pdf/2612.06320v1)

---

## 3. Learning to Learn Experiential Knowledge
**Authors:** Tong Chen, Teng Xiao, Mohan Cao, Chuanyang Jin, Faeze Brahman, Akari Asai, Hannaneh Hajishirzi, Luke Zettlemoyer

**Summary:** Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workflows are effective, they are insufficient alone: models often fail to abstract rules or procedures that are salient for reuse, and instead record task-specific details that do not generalize to future tasks. We therefore propose to learn the memory update policy from outcomes on later tasks, using a minimal harness that leaves the model free to decide what to retain. Our method, NoteTaker, trains a notebook model that rewrites a persistent notebook after each task, in two stages: SFT on teacher-generated notebook updates, followed by RL on short task streams, where each update receives credit only from the rewards of subsequent tasks it can influence. On 40-task streams from AppWorld, ALFWorld, and MiniGrid, with Qwen3.5-9B solving the tasks, our trained 9B notebook model raises average held-out success from 33.6 to 53.8, outperforming prior memory harnesses paired with the untrained model, as well as several much larger notebook models. These gains also transfer to held-out tools and environments, to trajectories from other task models, to streams longer than those seen in training, and to other benchmarks in most cases. Our analysis shows that our causal accumulated reward learns more efficiently than the trajectory-outcome and next-task rewards used in prior work, since knowledge often pays off several tasks later.

[📄 Read PDF](https://arxiv.org/pdf/2612.06319v1)

---

## 4. LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration
**Authors:** Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang, Cheng-Kuan Lin, Yu-Chee Tseng, Yu-Lun Liu

**Summary:** Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: https://samynhn.github.io/LiteCa/

[📄 Read PDF](https://arxiv.org/pdf/2612.06318v1)

---

## 5. LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers
**Authors:** Haodi Weng, Bohan Li, Tong Zhao, Dongcheng Luo, Zhenxin Diao, Xiwu Chen, Feiyang Tan, Hangning Zhou, Hao Zhao

**Summary:** End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce model size and inference cost without sacrificing driving performance. Taking a strong Transformer-based driving architecture as our testbed, we systematically introduce looping into its perception, trajectory generation, and trajectory scoring modules. We find that looping is effective for perception and trajectory generation, reducing model size and computation while retaining competitive driving performance. Surprisingly, the same strategy does not help the trajectory scorer and slightly lowers driving performance. This asymmetry may reflect the nature of the underlying computation: perception and trajectory generation iteratively refine representations, whereas scoring involves several different judgments that a single shared block may not serve equally well. We further find that directly adapting a pretrained vision backbone to a looped architecture yields worse driving performance than distilling it first. We therefore adopt a two-stage training strategy: first distilling pretrained DINOv2 features into the looped encoder, then adapting it to driving with lightweight LoRA parameters while keeping the distilled backbone frozen. Together, these findings lead to LoopDrive, a compact end-to-end driving architecture with selectively looped Transformers that achieves a better model-size-compute-performance trade-off. Beyond model compression, our study reveals that the benefit of looping depends on each module's computational role, providing a practical principle for designing compact autonomous driving models.

[📄 Read PDF](https://arxiv.org/pdf/2612.06316v1)

---

## 6. ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation
**Authors:** Ziqi Ye, Zepeng Xin, Zhen Zou, Danfeng Li, Ziyang Gong, Hongruixuan Chen, Di Wang, Xiaoxing Hu, Dongshuo Yin, Zhihang Zhong, Yue Zhou, Xiangyong Cao, Xue Yang, Yansheng Li, Haifeng Li, Feng Xu, Haipeng Wang, Junchi Yan

**Summary:** Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer. Its Memory-Efficient Regional Hybrid Attention (MERHA) decouples unmasked global visual context from spatially restricted regional text access, fusing both branches exactly via online log-sum-exp partition statistics without materializing dense joint masks. We also construct ControlEarth-4K, a dataset of 161,012 $4096\times4096$ EO images paired with dense semantic maps. Against 26 competing methods, ControlEarth achieves the best results on 10 of 12 generation metrics. With fixed real training sets, adding four times as many synthetic images improves all six evaluated downstream tasks under both in-domain and few-shot settings, and improves segmentation across four domain transfer directions. These results establish controllable 4K synthesis as an effective data augmentation resource for Earth observation. Our project homepage is available at https://conquer997.github.io/ControlEarth/.

[📄 Read PDF](https://arxiv.org/pdf/2612.06315v1)

---

## 7. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?
**Authors:** Yusuf Dalva, Arpit Bansal, Ashwini Pokle, Peyman Milanfar, Mauricio Delbracio

**Summary:** Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch grid. Its Continuous Aspect-Aware Positional Embeddings (CAPE) crop a shared coordinate grid to each aspect ratio before interpolation, enabling us to compare fixed, square-root, and linear allocation while training a single tokenizer per configuration jointly across four ImageNet-1K geometries. To distinguish the capacity available inside the tokenizer from the visual budget passed to the generator, we vary the number of padded text positions while holding the class name and visual budget fixed. With a ViT-B/16 backbone, these additional positions improve reconstruction FID under fixed and square-root allocation at larger image sizes but worsen it under linear allocation, suggesting a register-like role when the visual budget is constrained. We show that the visual budget can grow with the square root of image area while retaining both reconstruction fidelity and generation quality. At 512x512 with 256 text-token positions, square-root allocation approaches linear reconstruction fidelity with half as many visual tokens and yields comparable generation FID at roughly half the estimated DiT-XL cost per denoising step.

[📄 Read PDF](https://arxiv.org/pdf/2612.06314v1)

---

## 8. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours
**Authors:** Jerry Xiong, Ying Shen, Ismini Lourentzou

**Summary:** Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry

[📄 Read PDF](https://arxiv.org/pdf/2612.06312v1)

---

## 9. Sphere Encoders for One-Step Text-to-Image Generation
**Authors:** Ruchit Rawal, Menglin Jia, Kaiyu Yue, Tom Goldstein

**Summary:** One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual encoder. To achieve strong single-pass performance, we introduce a new self-compression loss that trains the one-step prediction to match the model's current few-step generation from the same starting point, resulting in single-pass images that match the quality of a more expensive multi-step pipeline. Trained from scratch, our model achieves 0.82 on GenEval in a single forward pass without guidance. Operating on dense visual latents, the model also performs zero-shot edits on images by deleting, moving, rescaling a subject's tokens, remapping tokens to follow a painted layout, or shifting their latents along attribute directions--each in one forward pass without inversion. Interpolating captions or latents on the sphere produces coherent intermediate images. With brief fine-tuning, the same model handles one-step inpainting, outpainting, spatial control, and instruction-based editing in a single forward pass.

[📄 Read PDF](https://arxiv.org/pdf/2612.06311v1)

---

## 10. Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing
**Authors:** Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor

**Summary:** Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, finding that source features are more redundant than target features across both denoising steps and neighboring frames. Motivated by this observation, we introduce DnA, a training-free, role-aware acceleration framework that independently optimizes feature caching and temporal token reduction for source and target tokens under a given compute budget. Across diverse video editors, editing tasks, and acceleration methods, our approach consistently improves the quality-compute trade-off, preserving visual fidelity even at aggressive acceleration rates of up to 10x in FLOPs.

[📄 Read PDF](https://arxiv.org/pdf/2612.06310v1)

---

