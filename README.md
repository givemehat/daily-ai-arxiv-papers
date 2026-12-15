# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-15*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning
**Authors:** Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu, Qiayuan Liao, Koushil Sreenath

**Summary:** General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid motion tracking as a safety-constrained optimal control problem and solves its epigraph form via bilevel optimization. In the inner problem, we learn a budget-conditioned tracking policy through a differentiable world model. The budget specifies how much tracking performance may be sacrificed to ensure safety. In the outer problem, we search for the optimal budget. Our experiments show that the proposed method enables a single policy to track highly agile human motions on a physical humanoid robot while maintaining safety in dynamic environments. The demos are at https://supersafe-humanoid.github.io/

[📄 Read PDF](https://arxiv.org/pdf/2612.22962v1)

---

## 2. Jacobian-Based versus Unscented Nonlinear Recursive Input-Rejection Estimation: Joint Identification of Stiffness, Damping, and Bouc-Wen Hysteresis
**Authors:** Ibrahim Engin Taze, Martin Masanes Didyk, Yashar Eftekhar Azam

**Summary:** Output-only structural state-parameter identification is complicated by unknown excitation. This study develops an unscented realization of the nonlinear recursive input-rejection estimator (NRIRE), replacing first-order Jacobian moment propagation with two unscented transformations while preserving algebraic input rejection. Neither method requires an input evolution model or an explicit input estimate. The gain minimizes the posterior covariance within the retained input-free linear correction subspace under the adopted moment approximation. Numerical verification establishes the affine-limit equivalence and the input-cancellation identities. Two three-story shear-building benchmarks are investigated: a linear mechanical system with unknown stiffness and damping, and a system with first-story Bouc--Wen hysteresis in which the internal state and three shape parameters are additionally estimated. Both algorithms are independently tuned on training records and evaluated on four held-out realizations per damage and noise condition. All 64 held-out runs complete successfully. Stiffness identification is comparable, while the unscented method reduces the mean final joint parameter error from 13.025% to 10.696% in the damaged hysteretic benchmark under elevated noise. The Jacobian method performs better in the healthy hysteretic benchmark under baseline noise. These preliminary results demonstrate feasibility and scenario-dependent trade-offs, rather than universal superiority. The detailed derivation distinguishes exact input cancellation from approximate nonlinear statistical moments.

[📄 Read PDF](https://arxiv.org/pdf/2612.22960v1)

---

## 3. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots
**Authors:** Wenrui Bao, Anh Dao, Chetan Choudhary, Huanrui Yang, Di Wu, Yuzhang Shang

**Summary:** Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires precise control rather than reasoning, and that analytic primitives and the VLA have different strengths across atom types. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. An LLM planner translates the instruction into a task-level plan, each atom is executed by an analytic primitive or the frozen VLA according to their strengths, and an LLM agent is invoked only to recover from failures. Without task memory or fine-tuning, AtomHarness raises the success rate of a frozen $π_{0.5}$ by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0, and matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens.

[📄 Read PDF](https://arxiv.org/pdf/2612.22959v1)

---

## 4. Provenance Tracing for World Models: Was This Agent Trained in My World Model?
**Authors:** Bihe Zhao, Xun Wang, Franziska Boenisch, Adam Dziedzic

**Summary:** World models have become foundational environments for agent training, as training in imagination is more efficient than collecting expensive real-world interactions. However, no existing mechanism can verify whether a deployed agent originated from a specific world model. We propose DreamPrint, the first method to trace agents to the world model they were trained in. We watermark the world model by planting key-dependent signals into the policies of agents trained inside it. The watermark can later be recovered by querying the agent alone to determine whether the agent was trained in a given world model. To embed the watermark, the owner of a world model uses a secret key to select certain latent states, referred to as anchor latents, and pairs each anchor latent with an anchor action. The world model is then slightly biased whenever an agent takes the anchor action near an anchor latent. Through ordinary reinforcement learning, the agent absorbs a preference for the anchor actions near those latents. We evaluate our method across five state-of-the-art world models and obtain high detection rates at low false-positive rates, while retaining the task performance of the marked agents.

[📄 Read PDF](https://arxiv.org/pdf/2612.22953v1)

---

## 5. Silent Completion: What Language Models Do with Unstated Physical Premises
**Authors:** Arkan Kautsar, Shibo Jin

**Summary:** Physics problems often leave standard idealisations unstated, such as a frictionless ramp or a uniform rod, and a solver can match the reference key simply by filling in the usual convention. Final-answer grading cannot see that choice. We study this silent completion across four frontier language models by pairing each physics problem with two single-edit versions: one that deletes a physical premise and one that injects a physical contradiction. Across all four models, solvers catch nearly every contradiction yet leave deleted premises largely unflagged, even on open gaps that textbook conventions do not settle. Asking solvers to compare two explicit readings restores gap flagging without raising false alarms, and flagging drops away when the alternative reading does not change the physical answer. Asking models to state their assumptions before solving has a different effect: it makes the adopted premise visible in worked solutions far more often, yet raises false alarms on intact problems and does not improve gap detection. Recording assumption disclosure and gap flags alongside accuracy lets physics benchmarks see which physical choices a model makes, instead of grading only whether it shares an unstated convention.

[📄 Read PDF](https://arxiv.org/pdf/2612.22952v1)

---

## 6. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go
**Authors:** Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen

**Summary:** We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state to preserve such changes, whereas coding agents can build and update explicit worlds but cannot practically model every surface and motion in real time. Combining the two requires an interface that agents can construct fast enough to stay ahead of the user and video models can learn from, yet existing proxies such as coarse meshes are slow to build online and costly to pair with real videos for training. Our key insight is that agents only need to specify object-level spatial intent, leaving detailed geometry, appearance, and motion to video priors. Based on this insight, we propose JiT-World, an agentic world model that connects coding agents and a streaming video model through 2D boxes. Agents build 3D boxes and programs for NPCs on demand, and a world engine executes them and projects the boxes into 2D under the user's camera. The video model generates each clip from these 2D boxes together with past clips retrieved by camera pose. Because 2D boxes can be tracked from in-the-wild videos, the video model learns this without expensive 3D annotations or scene reconstruction. Experiments show that JiT-World brings on-demand world construction, persistent user and NPC interaction, and out-of-sight dynamics into one continuously explorable world, which neither video models nor coding agents achieve alone. By delegating world construction and behavior to coding agents and visual realization to video models, JiT-World can directly benefit from future progress in both, with stronger agents building richer and more interactive worlds and stronger video models rendering them more realistically.

[📄 Read PDF](https://arxiv.org/pdf/2612.22951v1)

---

## 7. Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy
**Authors:** Jini Yang, Chenglin Cui, Seungryong Kim, Changjae Oh

**Summary:** We present Track Action Model (TAM), which repurposes a pretrained video-diffusion 3D point tracker into a manipulation policy. From a single RGB-D observation and an instruction, TAM forecasts dense 3D scene motion anchored to the initial scene, and its action head reads these motion latents at task-relevant points to predict a complete sequence of robot poses and gripper commands. Trained only on synthetic data, TAM transfers zero-shot to real-world tasks with occlusion, distractors, and pouring, outperforming a video-generation pipeline and a simulation-trained VLM-based policy. With ten demonstrations, it learns new tasks and adapts to layouts where all baselines fail. Keeping dense track supervision during action learning improves both forecasting accuracy and task success.

[📄 Read PDF](https://arxiv.org/pdf/2612.22942v1)

---

## 8. The Metacognitive Anatomy of Multi-Turn Failures in LLMs
**Authors:** Gabrielle Kaili-May Liu, Ben Bogin, Shawn Xu, Dror Marcus, Shruthi Prabhakara, Avinatan Hassidim, Yossi Matias, Arman Cohan, Alon Jacovi, Mohit Agarwal

**Summary:** Multi-turn (MT) interactions are central to real-world LLM deployment, yet leading models continue to exhibit MT failures such as loss of context, self-contradiction, and failure to adapt. Such failures are increasingly linked to _metacognitive_ deficiencies such as poor calibration or faulty self-assessment of reasoning efficacy. However, how well LLMs monitor their own behavior across turns, and how such monitoring relates to the occurrence of MT failures, remains poorly understood. Existing diagnoses primarily rely on anecdotal or text-based analyses, revealing little about when or why such issues emerge. We present the first systematic study of how behavioral and internal signatures of metacognition and MT failures manifest and co-evolve across conversational trajectories. Adapting from established paradigms in psychology, we elicit 8 types of metacognitive judgments from LLMs in MT contexts, and relate these to models' internal representations and to the onset of specific MT failure modes. Across several models and MT tasks spanning 10+ domains, we find that: (a) LLMs' metacognitive judgments are weak and domain-bound from the very first turn, although the outcomes they concern can be linearly decoded from pre-judgment hidden states. Only a small fraction of this signal lies along directions models verbalize, suggesting a bottleneck in expression rather than an absence of monitoring-relevant information. (b) MT failure modes are likewise linearly decodable within domains, and their verbalizable signatures accumulate across post-failure turns. (c) MT failures can be preceded by degradation of the verbalizable metacognitive signal, though such coupling is failure mode-specific. Together, our findings challenge the sufficiency of behavioral evaluation for understanding MT failures and LLM metacognition, and identify internal geometries that present promising targets for improving both.

[📄 Read PDF](https://arxiv.org/pdf/2612.22939v1)

---

## 9. BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching
**Authors:** Nengneng Yu, Peiqing Chen, Yuchen You, Sixian Xiong, Yibo Zhao, Lin Yang, Zaoxing Liu

**Summary:** Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an interior batch size that shrinks as contexts grow, and existing engines miss it: serial execution forfeits up to 6.35x decode throughput, and datacenter-style continuous batching loses up to 1.86x. We present BigRabbit, an offloaded MoE serving engine that keeps the batch right-sized throughout serving. BigRabbit rests on three ideas: (1) a performance model that predicts expert misses from only two workload parameters and provably has a unique optimal batch size; (2) an online learner that tracks this optimum, which we prove approximates an offline clairvoyant schedule without knowing future arrivals or output lengths; and (3) a CUDA virtual-memory pool that moves GPU memory between request state and the expert cache without copying, with surplus requests paused to host memory instead of recomputed. Across three consumer GPUs and MoE models from 35B to 320B parameters, BigRabbit averages 1.4% more decode time than an offline schedule that knows request lengths in advance, delivers up to 1.75x the decode throughput of Strata, the fastest open-source baseline, and completes a multi-agent build 1.13x faster than tuned Strata and up to 6.58x faster than other local engines.

[📄 Read PDF](https://arxiv.org/pdf/2612.22935v1)

---

## 10. From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo
**Authors:** Haoyan Yang, Sai Akhil Kogilathota, Xiang Li, Solha Park, Tianming Sha, Jiawei Zhou

**Summary:** Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a continuous, feedback-driven process. Given a user-defined objective, Zevo coordinates the full lifecycle of model improvement, adapting experimental strategies across successive iterations based on validation feedback and accumulated execution experience. To systematically study autonomous model improvement, we introduce four levels of training autonomy and ZevoBench, a benchmark framework with reference training configurations and separate validation and held-out test suites. We evaluate Zevo on general-purpose instruction tuning of a 32B language model and domain-specific model improvement in math, medicine, and law, without imposing preset per-run time or compute budgets to emulate realistic model development. Across 14 runs involving 7 starting models and 50 evaluation sets, Zevo completes 139 training iterations using 3,224 GPU-hours. On independent held-out test sets, models evolved by Zevo and selected based on validation performance outperform their corresponding starting models and human-trained references by an average of 11.79 and 4.57 percentage points, respectively. Importantly, successive experimentation yields further improvements over the first trained checkpoint in all 14 runs, with an average gain of 5.12 percentage points on held-out tests. These results demonstrate the potential of autonomous multi-agent systems to sustain long-horizon experimentation and continuously improve language models beyond initial training. We open-source Zevo and provide an interactive research platform with complete experimental traces to facilitate accessible and reproducible autonomous language model development.

[📄 Read PDF](https://arxiv.org/pdf/2612.22933v1)

---

