# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-29*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. Beyond Oracle Headroom: Evaluating Context Selection in Tabular Foundation Models
**Authors:** Hongyi Wu

**Summary:** How much can a tabular foundation model gain by choosing a different context for each query? On five development datasets, an oracle with access to query labels reduced log loss by 0.318 nats on average by choosing among sixteen contexts, relative to the mean loss of three reference candidates. We tested what selectors could recover without query labels across four TabPFN and TabICL backbones. Before inference, a geometric selector improved on a fixed reference more often than random choice on ten held-out datasets but chose the same rule for 99.22% of queries. We found no clear gain over applying that rule to every query. A learned router's apparent gain from query-specific features did not replicate on twelve further datasets. After inference, selecting the most central prediction reduced mean loss relative to a single-context baseline, yet increased loss on 54.71% of queries in a supplementary analysis. Selection by centrality and averaging the same predictions were equivalent within prespecified margins in classification at 3,072, 16,384, and 65,536 support rows ($\pm0.01$ nats) and in regression at 1,024, 4,096, and 16,384 rows (2% of the mean continuous ranked probability score for averaging). In a post hoc comparison, a learned selector that beat the average of a mixed bank on three backbones showed no clear advantage over averaging just its eight stratified random contexts. With complete support rows and synthetically masked queries, retaining only features observed for each query reduced log loss by 0.051 nats relative to full support. On thirteen naturally incomplete datasets, simpler methods met the non-inferiority criterion on both backbones tested.

[📄 Read PDF](https://arxiv.org/pdf/2612.43553v1)

---

## 2. Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers
**Authors:** Zikang Yu, Jiahai Wang, Jinbiao Chen, Zhanhong Fang, Junyi Luo, Yi Chen

**Summary:** Neural Combinatorial Optimization (NCO) for multi-task Vehicle Routing Problems (VRPs) often struggles to balance specialization and generalization, as multi-task learning may sacrifice specialized capabilities due to negative transfer. While model merging offers a retraining-free alternative to synthesize a unified generalist from diverse experts, existing methods rely on fixed merging rules that are ill-suited to perturbation-sensitive NCO models and single-role populations that may lose task-specific capabilities. To address this, we propose Large Language Model (LLM)-Empowered Co-Evolutionary Model Merging (CEMM), a framework that co-evolves merging algorithms and source models. For algorithm evolution, CEMM uses LLMs to generate merging programs tailored to evolving NCO models and selects them according to their task-wise marginal contributions. For model evolution, CEMM uses task-wise NCO objectives to maintain a dual-role population, preserving specialized capabilities while continuously improving the generalist. Experiments on five representative VRP variants across two NCO backbones demonstrate that CEMM outperforms multi-task learning, model-merging baselines, and even several task-specific experts. When combined with ensemble inference, its performance can be further enhanced. Code is available at https://github.com/yuzikang0/CEMM.

[📄 Read PDF](https://arxiv.org/pdf/2612.43551v1)

---

## 3. Quantum Heavy-Tailed Bandits: Improved Dimension Dependence and Lower Bounds
**Authors:** Yulian Wu, Vincent Y. F. Tan, Xuchuang Wang

**Summary:** We study stochastic multi-armed and linear bandits with heavy-tailed rewards under quantum access. The learner chooses one action at a time and accesses a quantum procedure representing that action's reward distribution, which it can run forwards and backwards to estimate the expected reward. Assume that the reward $Y_a$ associated with each action $a$ satisfies $\mathbb{E}|Y_a|^{1+α}\le 1$, where $α\in(0,1]$. For $K$ arms and a budget of $T$ oracle queries, with $T$ at least a constant multiple of $K$, we achieve regret $\widetilde O\!\left(K^{2α/(1+α)}T^{(1-α)/(1+α)}\right)$ and prove a lower bound matching up to logarithmic factors. This improves the linear dependence on $K$ in Wu et al. (2023) whenever $α<1$. For $d$-dimensional linear bandits with $T\ge d$, we obtain the same exponent in $T$, with dimension dependence $d^{1/2+α/(1+α)}$ for finite action sets and $d^{1/2+2α/(1+α)}$ for general compact action sets. The finite-action bound depends only logarithmically on the number of actions; the compact-action result assumes access to routines for experimental design and linear optimization. These results improve the quadratic dimension dependence of Wu et al. (2023) over their established range $α\in[1/3,1]$ and extend regret guarantees to the full range $α\in(0,1]$. The improvements come from jointly allocating estimation queries across actions and reconstructing linear rewards from a small set of representative actions. We also establish worst-case lower bounds for linear bandits and extend the analysis to bounded central moments. Numerical simulations illustrate the theoretical trade-offs.

[📄 Read PDF](https://arxiv.org/pdf/2612.43546v1)

---

## 4. Feasibility Before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization
**Authors:** Zikang Yu, Jinbiao Chen, Jiahai Wang, Jianpeng Zhou

**Summary:** In combinatorial optimization (CO), constraints determine whether a solution is valid, while the objective evaluates quality among valid solutions. Recent work applies Group Relative Policy Optimization (GRPO) to fine-tune large language models (LLMs) to directly generate CO solutions. GRPO derives advantages from rewards normalized within each sampled group, and these advantages largely determine whether sampled solutions are reinforced or suppressed during policy optimization. However, combining feasibility and objective quality into a single reward and normalizing it jointly over feasible and infeasible samples can produce misaligned updates: feasible solutions may receive negative advantages, whereas infeasible ones may receive positive advantages. We propose Feasibility-Aligned Policy Optimization (FAPO), which separates feasible and infeasible samples into two advantage channels. FAPO assigns positive advantages to feasible solutions and negative advantages to infeasible ones, with objective quality and constraint-violation severity controlling their respective magnitudes. For groups with no feasible samples, FAPO further introduces feasible target augmentation, which repairs parseable infeasible outputs into evaluator-verified feasible targets and weights their training losses by structural overlap with the source outputs. Experiments on five NP-hard CO problems using a 7B-parameter LLM show that FAPO improves greedy-decoding feasibility over a matched GRPO baseline on all problems and attains 100\% empirical feasibility on all five evaluated test sets under Best-of-8 decoding, while maintaining competitive objective quality. Code is available at https://github.com/yuzikang0/FAPO.

[📄 Read PDF](https://arxiv.org/pdf/2612.43545v1)

---

## 5. What Do Correct Answers Reveal About Multi-Hop Visual Reasoning? A Controlled Benchmark with Verifiable Intermediate States
**Authors:** Junhao Zhang

**Summary:** Two sequences of visual decisions can lead to the same answer. How often does a model answer correctly despite reporting a wrong intermediate value? We introduce a benchmark of 5,877 questions spanning photographs, Python screenshots and digital circuits. An executable graph lets us test which observations constrain the answer and verify intermediate values in a single response. For programs and circuits, we vary computational depth on a fixed image. We evaluate five models on 1,050 held-out questions. Of 4,406 responses with correct answers on the original images, 372 (8.4%) contain an explicit intermediate error. Final accuracy exceeds 90% on both Python and circuits. Requiring evidence for every specified intermediate value yields full-state accuracies of 92.8% and 79.3%, respectively. In both domains, the gap between final and full-state accuracy grows as questions about the same image become deeper.

[📄 Read PDF](https://arxiv.org/pdf/2612.43540v1)

---

## 6. Can Frozen Vision-Language Models Improve Their Own Image Quality Rankings?
**Authors:** Xiangjie Sui, Jiansheng Ruan, Baoliang Chen

**Summary:** A frozen vision-language model can assess image quality by comparing photographs with descriptions of good and poor quality, yet its scores may overlook quality differences that its visual features capture. Can the model recover this information from its own imperfect predictions? Our insight is to hold scene content constant and let the model rank versions of the same photograph separately for each distortion type. In SC^2, we take the visual feature difference between the highest- and lowest-scoring versions in each group and pool these differences across scenes to refine the scoring direction. Without training, human ratings or pristine references, SC^2 improves mean rank correlation with human judgments across five databases for all eight encoders. Providing the distortion order makes little difference on average, whereas mixing scenes removes over half the calibration gain. Code: https://github.com/xiangjieSui/SC2-IQA.

[📄 Read PDF](https://arxiv.org/pdf/2612.43536v1)

---

## 7. The Same Action in Every Country: Measuring Cultural Etiquette in Language Model Planners for Humanoid Robots
**Authors:** Huichan Seo

**Summary:** Language models increasingly plan the actions of robots, including humanoids that work in homes. There, the polite action depends on the country: a gift is usually opened in front of the giver in Germany and put aside in China. We test whether the country changes the action that a model selects for a robot. We collect 142 documented country-norm pairs in five families of etiquette and evaluate seven open-weight models with 7 to 8 billion parameters. We introduce country sensitivity, which measures how well a model's preference ranks countries with a documented norm above other countries (0.5 is chance). It is 0.69 on average when models are asked about a custom, but 0.41 when they select the next action. In 92% of the scenes, a model selects the same action for all 75 countries. Naming the country first in the prompt raises country sensitivity from 0.46 to 0.56 for the one wording tested, but the action still rarely changes. Stating the norm in the prompt raises the share of norm-consistent actions from 54.4% to 92.1%. Evaluations of robot planners should therefore vary the country and report whether the action changes.

[📄 Read PDF](https://arxiv.org/pdf/2612.43528v1)

---

## 8. Does Synthesized Audio Help Action Recognition Beyond Its Predicted Label?
**Authors:** Dongsik Yoon, Jongeun Kim, Bogyung Park, Sukyung Kim, Suntae Hwang

**Summary:** Pretrained generative models are increasingly used to support robot learning, but a downstream gain does not by itself identify which component of a generation pipeline provides the benefit. We study this attribution problem in a controlled human-action recognition setting. We synthesize audio for every clip of NTU RGB+D 60 with a quality-gated pipeline (Qwen3-VL prompting followed by MMAudio); an RGB+audio recognizer trained on it improves over a reproduced RGB-only baseline on X-Sub and loses accuracy significantly when its audio is removed (McNemar $p<10^{-7}$). However, a waveform-free control that directly provides the action label predicted by the vision-language model during synthesis achieves slightly higher accuracy (95.89% vs. 95.78% on X-Sub; 98.23% vs. 98.18% on X-View) with no statistically significant difference on either protocol ($p=0.43$ and $0.66$), and label smoothing without any audio performs comparably. We release the dataset and propose adaptations of this comparison for evaluating generative priors in robot learning, leaving their policy-level validation to future work.

[📄 Read PDF](https://arxiv.org/pdf/2612.43522v1)

---

## 9. Drift, Computation, and Prediction: Toward an Optimization Foundation for Continual Learning
**Authors:** Yury Demidovich, Peter Richtárik

**Summary:** Continual learning must choose which observations to retain and how much optimization to perform as their distribution changes. We study both choices in noisy regression with a drifting coefficient and an idealized optimizer: exact ball-proximal calls, whose radius is a step size times the gradient norm. With changing feature covariance and irregular arrivals, a window of recent batches attains the minimax prediction error up to conditioning factors. For isotropic regression we prove bounds that match up to constants when the weights, call counts, and step sizes ignore the labels. The optimal error is a statistical term, set by data age and noise, plus a delay term, set by the step-size bound and the call budget. At a fixed step size, the window needed to attain it depends on whether calls may be skipped. With smaller steps the current batch alone suffices. Below an explicit threshold window further calls can raise the error. Without a step-size bound, one exact call removes the delay. This separates statistical limits from restrictions on the optimizer. Experiments with a small neural network and on rotating MNIST show the same effect of the window outside these assumptions. We count calls, not their computational cost.

[📄 Read PDF](https://arxiv.org/pdf/2612.43520v1)

---

## 10. LEAP: LLM-Empowered Adaptive Portfolio Discovery for Instance-Aware MILP Configuration
**Authors:** Ruohong Liu, Xuan He, Yuxin Pan, Jack Umenberger

**Summary:** We study instance-aware solver configuration for mixed-integer linear programs (MILPs). Modern MILP solvers expose numerous tunable parameters, and different instances within the same problem family can benefit from different configurations. Portfolio-based approaches exploit this variation by discovering a set of complementary configurations in advance and selecting an appropriate configuration from this portfolio for each new instance. However, portfolio discovery requires expensive solver evaluations over large configuration spaces, while conventional configurators primarily rely on numerical performance feedback without directly leveraging solver parameter semantics or problem-family knowledge. To address this limitation, we propose LEAP (LLM-Empowered Adaptive Portfolio Discovery), which integrates semantic guidance into numerical search. An LLM Initializer proposes starting configurations using problem descriptions and parameter semantics, while an LLM Refiner uses portfolio performance and search feedback to adaptively focus or expand a working subspace within a fixed base configuration space, guiding an existing model-based configurator to search for configurations that improve the current portfolio. At deployment, a lightweight GNN selector, with no LLM calls or configuration search, selects the configuration with the lowest predicted solving cost for each incoming instance. Experiments on MILP benchmarks demonstrate solving-time reductions of up to 43.2% and 94.7% over the default SCIP and Gurobi configurations, respectively. Ablations demonstrate the benefits of knowledge-guided initialization and adaptive working-subspace refinement for discovering higher-quality configuration portfolios.

[📄 Read PDF](https://arxiv.org/pdf/2612.43510v1)

---

