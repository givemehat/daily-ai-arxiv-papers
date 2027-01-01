# 🤖 Daily AI Research Papers

*Automatically fetched on 2027-01-01*

This repository automatically fetches the latest top research papers in Artificial Intelligence, Machine Learning, and Computer Vision from arXiv every day.

---

## 1. Non-Identifiability of Volatility and Stochasticity: Implications for Exploration and Its Interpretation
**Authors:** Yueyang Liu

**Summary:** In the classical stationary bandit model, where each arm's latent mean is fixed over time, the joint distribution of rewards uniquely determines their decomposition into latent means and zero-mean noise. In Gaussian and Bernoulli restless bandits, the same reward process can admit a continuum of decompositions that divide reward variability between volatility, changes in the latent mean, and stochasticity, the noise around it. We show that the choice of decomposition can affect how much and how often the latent mean changes, as well as the variance and shape of its posterior, while leaving its posterior mean unchanged. In two-armed Gaussian bandits with independent noise, changing the decomposition of the same reward process can make Thompson sampling explore more and an upper confidence bound (UCB) algorithm explore less. In Bernoulli bandits, even when each arm's noise variance is held fixed, the choice of decomposition can change the behavior of Thompson sampling alone, UCB alone, both, or neither. Conversely, different exploration rules under different decompositions can induce the same joint distribution of actions and observed rewards, limiting what researchers can infer about human exploration.

[📄 Read PDF](https://arxiv.org/pdf/2612.50958v1)

---

## 2. The Sample Complexity of Private PAC Learning
**Authors:** Prathamesh Dharangutte, Amartya Sanyal

**Summary:** We propose stable radius a new combinatorial measure for hypothesis classes that exactly characterises the sample complexity of approximate differentially private PAC learning. This resolves an open question asked in several prior works including Nissim et al. (2026).

[📄 Read PDF](https://arxiv.org/pdf/2612.50950v1)

---

## 3. Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks
**Authors:** Dingjie Song, Yaoyao Qian, Lichao Sun, Tianyu Shi, Eric Yang

**Summary:** A score on an agent benchmark is only as good as the verifier that decides whether each task was solved. Recent audits find verifiers that fail correct work or pass incorrect work, but each audit uses its own instrument, so it is unclear how far a report can be trusted and how benchmarks compare. We present Verifier$^2$, an audit agent that reads a task's statement, tests, reference solution and agent runs and reports grading flaws, which a second model then upholds or rejects. We first measure how many flaws it finds among those that maintainers and reviewers have already documented, so that its reports on other benchmarks can be interpreted. It finds 70% of the known flaws in our test split, against 51% for the same model with a one-sentence prompt. We then audit 15 benchmarks that AI labs cite in model releases. Depending on the benchmark, between 17% and 96% of tasks have an upheld serious flaw. On eight leaderboards, flipping the outcomes that our model judge considers misgraded would move average scores by -5.0 to +9.7 points. On three of them, re-grading the same submissions with a changed verifier changes 0.7% to 4.4% of outcomes but does not confirm these shifts. Removing the flagged tasks, a common robustness check, reorders models no more than removing random tasks in our main analysis. In simulations, however, this check reaches 80% power only once flaws cost half of the models 9 to 16 points on average, and on three of the eight boards it never does.

[📄 Read PDF](https://arxiv.org/pdf/2612.50941v1)

---

## 4. LoFaR: Understanding RoPE and Extending Models Far Beyond Their Training Length Efficiently
**Authors:** Yintao Tai, Weixian Waylon Li, Antonio Vergari, Frank Keller

**Summary:** Rotary position embedding (RoPE) rotates bands of query and key embeddings at frequencies spanning several orders of magnitude. In this work, we ask whether all bands in RoPE are always necessary. For each band and context distance, we analyze whether a model uses it to keep track of position or content, or does not use it at all. We find that for distant tokens, high- and mid-frequency bands can be omitted, and for near tokens, they mainly provide a static distance bias in attention. Building on these findings, we propose LoFaR (Low-Frequency Far-field RoPE), a position encoding that removes the disposable bands for distant tokens, calibrates attention with the sink tokens as a reference, and assumes a fixed distance for distant tokens. LoFaR can extend the context window of RoPE-based LLMs without any training, while reducing memory and compute. We evaluate our approach on six models with different training context lengths and architectures, including full-attention and hybrid models. Against seven training-free context-extension methods, LoFaR achieves the best average rank over seven long-context benchmarks for five of the six models. It achieves the highest multi-needle pass rate at the longest lengths for four models, and extends Llama-3-8B to 4M tokens on passkey retrieval, 512x its training window.

[📄 Read PDF](https://arxiv.org/pdf/2612.50938v1)

---

## 5. Reversed Action Effects in Driving World Models
**Authors:** Jewel Benny

**Summary:** World models for driving are typically trained on logs of expert drivers, and are then used to estimate the outcome of other actions. We show that such a model can learn the effect of an action with the wrong sign, which we refer to as a reversed action effect. A driver brakes when closing in on the car ahead, but a single frame only partly shows this closing speed. The model therefore attributes the effect of the speed to the action, and predicts that braking harder reduces the gap to the car ahead. In a highway simulator, the learned effect after one step is -14 times the true effect. It is also reversed in recorded driving, for a regression on nine datasets and for world models trained on five of them. In the simulator, noise on the actions alone does not correct the sign with a single frame, since the expert also reacts to the changes in speed that it causes. Visible motion alone is not reliable either, since the inputs that show it can reveal most of the next action. With sufficiently strong noise, both together correct the sign for models that predict latents (0.58 times the true effect) or generate images (1.05). This combination also corrects the sign when the noise is added to two of the recorded datasets in replay. Since the prediction error on expert driving does not reveal a reversed effect, world models should also be validated with varied actions. Code, models and data are available at https://github.com/jewelben/reversed-action-effects, and a project page at https://jewelben.vercel.app/reversed-action-effects.

[📄 Read PDF](https://arxiv.org/pdf/2612.50937v1)

---

## 6. Regular-to-Singular Transfer of Statistical Models: Which Statistics Should a Frozen Network Receive?
**Authors:** Yuyang Zhang, Siming Zhang, Li Wei Wang, Chunlin Ren, Weihan Xu, Xuehai Zhou, Qihuang Zhang

**Summary:** When a statistical model is refitted on new data, which few numbers should it export to update a frozen pretrained network without sharing raw observations? We formulate this problem, regular-to-singular transfer (R2S), in prediction space, because the parameters of the two models are not comparable. For a ridge-regularized linear update on a shared set of unlabeled inputs, we construct $r$ summary statistics that combine the variation of the source model with the sensitivity of the recipient features. We prove that no continuous $r$-number summary has a smaller worst-case excess loss relative to the update that uses every support prediction. For updates through a monotone nonlinear decoder, we show that matching every support prediction can leave predictions on new inputs undetermined, and we derive the minimum-norm edit that attains a given set of them. In RNA-protein regressions transferred into frozen scGPT features, fewer than half of the statistics needed to reproduce the full update recovered nearly all of its fidelity in three cohorts. That full update itself captured only a small part of the change in the source model. Therefore, the main limit was the frozen readout and not the number of values sent. The decoder update also installed each of three survival models into the same scGPT checkpoint, and the installed models retained prognostic information in an external breast cancer cohort. In Pythia language models from 70M to 2.8B parameters, 32 coarse next-token counts closed part of the loss gap between an empty embedding slot and the native representation of the word at every model size.

[📄 Read PDF](https://arxiv.org/pdf/2612.50934v1)

---

## 7. Impact of Attack-Contaminated Traffic History on Unsupervised IoT Intrusion Detection
**Authors:** Thi Thu Hang Nguyen, Chien Trinh Nguyen, Khac-Tuan Nguyen, Hai-Chau Le

**Summary:** Unsupervised intrusion detectors for the Internet of Things (IoT) often use the recent traffic history of a device to evaluate a new flow. In an infected device, attack flows contaminate this history. In this paper, we investigate the impact of this contamination and propose a context-free admission (CFA) rule, which stores a flow only if it looks benign without using the history. On 14 held-out captures of IoT-23, the contaminated history reduces the mean area under the ROC curve (AUROC) of a flow-matching detector from 0.694 without history to 0.398, and CFA removes this loss. A test on nine devices of CTU-SME-11, with hypotheses fixed in advance, confirms that previous attack flows hide later ones, with an AUROC loss of 0.144 compared with attack-free history (0.287 on IoT-23). However, it confirms neither the loss compared with no history nor the benefit of CFA. Hence, detectors with and without history should be compared on infected devices.

[📄 Read PDF](https://arxiv.org/pdf/2612.50930v1)

---

## 8. Forecasting Short-Budget Reasoning Accuracy: Grid Artifacts, Extrapolation Limits, and Readout Sensitivity
**Authors:** Haitian Zhong, Ziyang Xu

**Summary:** How far can early measurements predict reasoning accuracy? We evaluate 48,000 native thinking outputs from two Qwen checkpoints on MATH and GSM8K, with 500 questions per task and 3 seeds. With four short anchors in this setting, sigmoids outperform flat tails on MATH and logit gives the lowest mean error on GSM8K. We fit curves on short prefixes and test them on longer prefixes of the same questions. We rescore the same traces at each token cap. Without intervention, doubling the cap from 4096 to 8192 raises strict accuracy by 22.3 to 29.8 percentage points. At 4096, closing unfinished blocks and prompting for an answer adds 33.5 to 65.0 points over unassisted readout. On MBPP, changing how a sandbox treats self-tests reverses the sign of a budget gain on identical programs.

[📄 Read PDF](https://arxiv.org/pdf/2612.50924v1)

---

## 9. Conic Programming for Transformer Certification
**Authors:** Masoud Ataei

**Summary:** A transformer is certified when a quantity read from its output is provably bounded over all admissible perturbations of its inputs. Existing verifiers for transformers propagate bounds operation by operation and do not say how far the resulting bound on this quantity lies from the worst case. A failed certificate, therefore, cannot distinguish a fragile model from a loose verifier. This paper develops an accuracy theory for conic certificates of transformers of any depth, written as networks of softmax, quadratic and normalization relations. We prove that one moment relaxation of the whole network, a semidefinite program with exponential cones for the softmax, has a gap of second order in the perturbation radius through any depth. The constant of this gap is a sum of local defects weighted by adjoint sensitivities, and it equals the value of a semidefinite program at the nominal point, a value that is the same for every interval method that is exact to first order and explicit for one attention head. At any radius, the network evaluated at the solution of the relaxation bounds the gap, tightly to second order. Sparse relaxations that make whole layers tractable keep this order. On synthetic networks and on attention layers of GPT-2 small, the measured orders are those predicted, and with a fixed query, the joint relaxations of three GPT-2 layers lie within a third of a percent of their constants at small radii.

[📄 Read PDF](https://arxiv.org/pdf/2612.50919v1)

---

## 10. When Agents Make Sensitive Access Necessary: Credit Assignment for Least-Privilege Tool Use
**Authors:** Jun Zhang

**Summary:** An agent can make access to sensitive records necessary by taking an authorized action in the wrong order. Penalizing the eventual read can then discourage the very action needed to finish the task. We introduce EarliestBlame, which replays tool executions to identify when a way to finish without sensitive access was lost and constructs separate preferences for preventing that loss and recovering afterward. On 41 simulated workflows with a three-call solution using only aggregates, four of six models destroyed the source before saving the aggregate in at least 22 cases each. Across 173 tasks and three training seeds, the change in completion without avoidable access relative to trajectory preference learning was +9.8 percentage points on Qwen2.5-14B and -1.2 points on Ministral-3-8B. On Ministral, premature closures fell from 26 to zero in 123 runs per method, yet access stayed at 14 runs because the agent now opened records after acquiring sufficient evidence.

[📄 Read PDF](https://arxiv.org/pdf/2612.50914v1)

---

