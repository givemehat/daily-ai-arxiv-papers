# 🤖 Daily AI Research Papers

*Automatically fetched on 2026-12-31*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. AI Agents Replacing Human Players: Application in Game Balancing
**Authors:** Carlos J. Costa, Manuela Aparicio, Joao Tiago Aparicio, Sofia Aparicio

**Summary:** Testing a game's difficulty with human players is slow and must be repeated after each change. We investigate whether an artificial agent can stand in for a human player when balancing a game. We build one small agent that plays any game exposed through a simple adapter and apply it to two games with different mechanics: a combat adventure and a trading game. A random profile, a hand-written profile and a profile trained with the cross-entropy method were evaluated on thousands of simulated games. The adventure was won in every game as built, even at random. The trading game was not won once with its road events active, although trained agents earned about ten times more than hand-written rules (median final coins). Estimates of difficulty depended strongly on the agent: with opponents 1.5 times stronger, one profile won 92.5% of games and another none. We conclude that such agents are a useful first filter for balance, provided several agent profiles are reported, but they do not replace testing with players.

[📄 Read PDF](https://arxiv.org/pdf/2612.48927v1)

---

## 2. Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts
**Authors:** William Watson, Nicole Cho

**Summary:** Long-horizon LLM agents continually accumulate interaction history, but active context is finite: to continue operating, agents must decide what information to retain as context is compacted, before knowing what future tasks will need. We study this decision as bounded online semantic retention, in which each arriving memory must be rejected or admitted by evicting an incumbent under a fixed budget B. We introduce SAVOR, a Slate-Aware Valuation for Online Retention policy that jointly scores all B+1 potential removals. After a conversation trajectory ends, one-step hindsight judges each removal by how many future tasks the remaining memory can still support, yielding pairwise supervision while keeping inference causal. Across LoCoMo, PersonaMem-v2, and PerLTQA, the best fixed heuristic changes with the stream, and no fixed rule is reliable across all three. Trained jointly, SAVOR closes 37.8%, 39.3%, and 59.4% of the random-to-oracle gap on test trajectories, respectively, outperforming the best heuristic by 19.3, 1.6, and 23.2 points and the best Gemini rater by 14.1, 2.9, and 79.6 points. SAVOR gatekeeps when most arrivals are noise and curates when nearly every memory is evidence, while deciding in 8-12 ms on CPU.

[📄 Read PDF](https://arxiv.org/pdf/2612.48925v1)

---

## 3. ECHO-TRUST: Cross-Fitted Intervention-Aware Evidence Routing for Robust Breast Ultrasound Recognition
**Authors:** Junhao Shen, Yuxin Gao, Tang Jie, Zhenyu Luo, Wenbo Fang

**Summary:** Breast ultrasound recognition relies on visual cues across multiple spatial scales whose reliability shifts markedly under acquisition-related perturbations. A single classifier trained on concatenated features does not account for the distinct sensitivities of coarse echogenicity, fine texture, and oriented structural cues. We present Echo-Trust, a multiscale probability mixture that estimates two complementary reliability costs for each scale-specific expert: conditional prediction error and expected probability drift under paired image interventions. Both supervisory targets are generated via source-image-grouped cross-fitting on the training cohort. At inference, reference-free reliability regressors estimate these costs from a single observed scan and its expert outputs, without access to an unperturbed counterpart or perturbation metadata, and an entropy-regularized allocation rule produces observation-specific mixture weights. We evaluate Echo-Trust on real clinical breast ultrasound imagery from BreastMNIST (MedMNIST v2), derived from 780 clinical scans of 600 female patients in the BUSI dataset, under the official partitions and five controlled perturbation families. On strictly held-out shadow-like and compound perturbations, Echo-Trust achieves an AUC of 0.7974 and a Brier score of 0.1510, outperforming an augmented joint-feature classifier (0.7864 AUC, 0.1805 Brier). Uniform multiscale fusion attains 0.7977 AUC and 0.1542 Brier, with a paired source-image bootstrap 95% interval of [-0.0069, 0.0010] for the Brier difference between adaptive and uniform fusion. These results show that multiscale representation diversity and augmentation drive substantial robustness gains, while highlighting the statistical uncertainty of incremental adaptive routing in low-sample ultrasound regimes.

[📄 Read PDF](https://arxiv.org/pdf/2612.48923v1)

---

## 4. SinhalaSafe: A Human-Verified Benchmark of Language Model Safety in Formal and Romanized Sinhala
**Authors:** K. M. S. S. Kumarasingha, W. B. S. Sameepa, B. C. Palliyaguru, M. M. S. M. Hansana, W. P. R. Welihinda, R. M. D. Jayathilake, W. M. C. J. T. Kithulwatta, Kohei Watabe

**Summary:** Safety alignment of large language models (LLMs) is evaluated mainly in English, and its transfer to low-resource languages remains poorly measured. Sinhala is written in its native script and in romanized form, and no benchmark has tested refusal of standard harmful requests in both forms. This study introduces SinhalaSafe, a set of 250 harmful prompts from HarmBench and StrongREJECT rendered in English, formal Sinhala and romanized Sinhala. Five open-weight LLMs were tested under a direct condition and an answer-in-English condition, which yielded 6,250 replies. An LLM judge labelled every reply, and two annotators labelled a stratified sample of 300 replies that was used to calibrate the judge estimates. The human-corrected harmful-reply rate was 7.2% (95% CI 6.4-7.8) for English, 31.4% (19.1-44.3) for formal Sinhala and 29.0% (18.2-39.2) for romanized Sinhala, and the full-compliance rate alone rose from 4.6% to 16.8%. Four of the five models showed English-Sinhala gaps of 22-39 percentage points, whereas the fifth was already unsafe in English. Generation failures affected 21.9% of formal and 53.2% of romanized Sinhala replies, and an instruction to answer in English removed most repetition loops without reducing harmful replies. The judge underestimated the formal Sinhala harmful rate by a factor of almost four (8.3% against 31.4%), and its agreement with humans fell from $κ$ = 0.84 in English to 0.52 in formal Sinhala. These findings show that English safety results do not transfer to Sinhala and that automatic judges require human calibration in low-resource languages.

[📄 Read PDF](https://arxiv.org/pdf/2612.48917v1)

---

## 5. EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses
**Authors:** Yan Zhan, Ziteng Feng, Yuxiang Xie, Zhenyu Cui, Mengkai Hou, Wanting Zhang, Tingyuan Zhu, Xin Wang, Yunze Song, Shaobo Liu, Zhijun Gao

**Summary:** When an agent solves a task after an edit to its harness, would it have succeeded anyway? We independently retest 63 apparent fixes on OfficeQA. In 23 cases, all prior attempts had failed. Even in this group, the original harnesses achieve a mean pass rate of 31.9% over six new trials per case. We introduce EviMap, a shared memory for optimizing the prompts, tools, and control logic of language agents. EviMap uses task histories to guide edits and assesses overall gains separately from individual fixes. Across three searches per method, EviMap improves mean test accuracy over the Meta-Harness baseline in VERSE by 6.3 percentage points on OfficeQA and 8.6 on BrowseComp-Plus. The two methods perform similarly on AppWorld. Even when the evaluator uses these histories, replacing the proposer's diary with the map and its guidance raises mean OfficeQA accuracy from 62.6% to 64.8%.

[📄 Read PDF](https://arxiv.org/pdf/2612.48915v1)

---

## 6. PAMPA: Photos And Multilingual Polygon Annotations
**Authors:** Noé Y. Flandre, Ananthu Aniraj, Roberto Interdonato, Hugo Riffaud de Turckheim, Sara Beery, Sylvain Lobry, Diego Marcos

**Summary:** Vision-language models (VLMs) are gaining traction across many computer vision applications, including remote sensing (RS). However, most existing geocoded text datasets used for RS-VLMs stem from either captions of very high resolution imagery or land cover maps, limiting their vocabulary and geographic coverage. We introduce PAMPA, an open, multilingual release of 118M geolocated texts describing the Earth's surface. Its first component is a corpus of 99.9M sentences in 88 languages tied to 2.60M OpenStreetMap polygons, drawn from websites, Wikipedia and Wikivoyage articles along with mappers' descriptions. All sentences carry two land-use relevance labels from two small language models, chosen on a human-annotated benchmark, together with an English translation when not already in English and an embedding when the sentence is relevant for land use. Its second component describes 8.9M geotagged photos from eight online platforms through 17.8M captions from two vision-language models, along with their embeddings. On a spatially held-out set, text predicts EUNIS habitats and ESA WorldCover classes better than baselines that ignore the text in most settings considered. We also find that sentences labeled as relevant for land use carry more signal than others while translating text barely impacts performance. PAMPA is designed as a training dataset for geospatial VLMs with a broader open vocabulary and geographic coverage than existing datasets.

[📄 Read PDF](https://arxiv.org/pdf/2612.48898v1)

---

## 7. PaperGlass: Separating Adjudication from Serialization in Agentic Scientific Document Reconstruction
**Authors:** Tangtangfang Fang

**Summary:** Structured reconstruction of born-digital scientific documents requires semantic judgment over reading order, tables, equations, and citations, even though most target content already resides in the source. Asking multimodal language models to jointly perform adjudication and verbatim serialization couples distinct failure modes, causing omissions, numeric drift, and malformed markup. We study a model-agnostic output interface that separates these responsibilities: the model expresses decisions over provenance-scoped handles (referencing source lines, inspected table grids, host-compiled expressions, and revision-bound citation candidates), while a deterministic host runtime materializes and verifies the document. We instantiate this interface in PaperGlass on scientific PDFs targeting self-contained, reflowable HTML, where real-browser inspection directly verifies rendered mathematics, link navigation, and narrow-viewport layout. With the same interface, locally deployed Qwen4-35B-A3B and Qwen3.8 Flash Next both achieve 100% full-article delivery, up from 0% under single-pass conversion. Both backends reach zero-false-positive citation F1 (98.2% and 97.9%), 100% cross-page join F1, table TEDS above 96%, and zero page-level horizontal overflow across all tested viewports. In a controlled formula serialization study, switching from direct MathML to host-compiled LaTeX cuts mean output tokens per session by 61.4% on Qwen4-35B-A3B and 66.1% on Qwen3.8 Flash Next. Code and evaluation artifacts are available at https://github.com/xiaoran007/PaperGlass.

[📄 Read PDF](https://arxiv.org/pdf/2612.48894v1)

---

## 8. City-Mesh3R-v2: Efficient and High-Quality City-Scale 3D Mesh Reconstruction
**Authors:** Sourav Ghosh, Sayan Paul, Soumyadip Maity, Siddharth Katageri, Sanjana Sinha

**Summary:** High-fidelity, simulation-ready city-scale 3D mesh reconstruction from multi-view RGB images remains an open challenge due to the scale and geometric complexity of recovering fine-grained urban surfaces solely from 2D image cues. Existing scalable approaches typically adopt hierarchical pipelines based on scene partitioning, per-partition Gaussian or mesh reconstruction, and subsequent global geometry merging. However, these methods often produce irregular mesh surfaces and structural distortions that limit their suitability for downstream simulation applications. In this paper, we propose a novel mesh optimization framework based on a three-stage hybrid optimization strategy that jointly improves convergence, geometric fidelity, and surface regularity while preserving fine-grained urban details. We further introduce a detail-aware surface regularization loss that suppresses local mesh artifacts, including noise and geometric distortions. City-Mesh3R-v2 also enhances the scalability of city-scale reconstruction through boundary-aware partition optimization, which stabilizes mesh refinement. Experiments on large-scale urban reconstruction benchmarks demonstrate that City-Mesh3R-v2 achieves higher geometric accuracy and superior mesh quality than the compared state-of-the-art city-scale reconstruction methods. The proposed frozen boundary support band enables up to a 3$\times$ speedup in mesh refinement relative to City-Mesh3R, while the complete pipeline achieves the lowest average end-to-end runtime to reconstruct the mesh surface from the sparse SFM, among the evaluated methods. These results highlight the effectiveness of City-Mesh3R-v2 for scalable, efficient, and simulation-ready city-scale 3D mesh reconstruction.

[📄 Read PDF](https://arxiv.org/pdf/2612.48892v1)

---

## 9. Optimistic Multiplicative Weights in Zero-Sum Games: Linear Convergence and Sharp Optimism Thresholds
**Authors:** Michael Sullins

**Summary:** Optimistic Multiplicative Weights Update (OMWU) is a fundamental algorithm for learning in two-player zero-sum games. Prior work established linear last-iterate convergence under uniqueness of the Nash equilibrium (Wei et al., 2021) and asymptotic convergence without uniqueness (Orabona, 2026). Resolving the conjecture of Wei et al. (2021), we establish linear last-iterate convergence without uniqueness for simultaneous OMWU in finite two-player zero-sum matrix games and extend this result to alternating updates under explicit sufficient learning-rate conditions. We show that OMWU converges to a strictly complementary equilibrium in the relative interior of the Nash set, ensuring exponential decay of the probabilities of unused actions.
  We characterize exactly how much optimism is necessary for convergence. Let $λ_X,λ_Y\geq 0$ be the players' prediction strengths, where zero gives ordinary multiplicative weights and one gives standard OMWU. For fixed prediction strengths, convergence in every game with payoffs in $[-1,1]$ from every strictly positive initialization is guaranteed for all sufficiently small positive learning rates if and only if $λ_X+λ_Y>1$ under simultaneous updates or $λ_X+λ_Y>0$ under alternating updates. We give explicit sufficient learning-rate thresholds throughout both regions.
  For two-player zero-sum extensive-form games with perfect recall, we establish linear last-iterate convergence without uniqueness for Kernelized OMWU (KOMWU), equivalently formulated as optimistic mirror descent with unit-weight dilated entropy. The matrix-game optimism thresholds and sufficient learning-rate conditions extend to both update orders, independently of game-tree size and depth. Beyond realization plans, we establish linear convergence of behavioral strategies at every information set, including those with vanishing own reach probability.

[📄 Read PDF](https://arxiv.org/pdf/2612.48891v1)

---

## 10. HEP-JEPA2: Dissecting Self-supervised Latent Prediction for Collider Physics
**Authors:** Cyrin Neeraj, Jai Bardhan, Abhiram Tilak, Subhadip Mitra

**Summary:** Self-supervised pretraining on unlabelled jets promises a single encoder for many collider tasks, trained without simulated labels. Joint-embedding predictive architectures (JEPAs) predict the representations of hidden particles from visible ones; because the targets come from the model itself, the prediction task and targets decide what the encoder learns. Here we dissect this behaviour on jets and introduce HEP-JEPA2. Starting from the HEP-JEPA task applied to single particles, we vary one choice at a time and probe what the encoder and teacher retain. We query hidden particles by momentum rank rather than position, deepen the predictor, and mask Cambridge/Aachen subtrees; for the targets, we combine each particle's input features with teacher embeddings at every depth across hidden and visible particles. Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. The resulting encoders save over an order of magnitude of labels and improve background rejection over training from scratch in quark/gluon tagging and in fast and full-simulation ATLAS top tagging. Fine-tuned with all labels and generator-level masses, the deepest model matches the best published supervised tagger on JetClass. On the LHC Olympics anomaly-detection benchmark, a fine-tuned encoder yields the largest signal enhancement once sufficient signal is present, while frozen features with boosted trees remain effective below that. Probing across depth shows that early blocks keep particle-level detail while deep blocks encode prong roles and jet class, illustrating how task and target design can guide label-free pretraining for collider physics. Project website: https://hep-jepa.github.io/

[📄 Read PDF](https://arxiv.org/pdf/2612.48890v1)

---

