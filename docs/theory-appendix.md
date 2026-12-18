# Theoretical Appendix: Level-4 Constructs, Propositions, and Prospective Designs

**Status:** Companion appendix to MTE Pilot Paper Draft v2.7 — NOT validated in the pilot  
**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**Date:** December 2026  
**Repository:** https://github.com/h79709036-del/MTE-Standard

This appendix collects theoretical constructs moved out of the main paper to keep the feasibility pilot lean. None of the results below are empirically validated in the two-participant, 10-session pilot.

---

## A.1 Fragmentation Inversion Theorem

**Theorem 2 (Fragmentation Inversion of τ_E).** Let a session have total active human time t_active > 0. Suppose a task is partitioned into m turns with T_∅ = 0. Then τ_E(m) = t_active / m satisfies lim_{m→∞} τ_E(m) = 0 even as true human cost C_true(m) is constant or increases with rework. Hence τ_E cannot serve as a monotone human-cost metric under turn fragmentation. ■

*Main-paper status.* Mentioned only as a limitation (T inversion); not validated empirically.

---

## A.2 Asymptotic Bias of τ_E

**Proposition 1.** Under stationary ergodic inter-turn durations D_i = s_i + η_i with E[s] = s̄ and E[η] = ν < ∞:

lim_{K→∞} E[τ_E − C_true/K] = ν.

τ_E is consistent for mean engaged time per turn if and only if ν = 0. It fails when (i) E[η] = ∞ (e.g., Pareto tail), (ii) the process is non-stationary, or (iii) K is a cost-dependent stopping time.

---

## A.3 Exponential Benchmark Case (Conditional)

**Remark 1 (Exponential Benchmark Case).** Under the idealized assumption D_i ~ Exp(μ) i.i.d., τ_E = t_span/K attains the Cramér–Rao lower bound Var(μ̂) ≥ μ²/K as the Minimum Variance Unbiased Estimator of mean time per turn.

*Fence.* This result holds only under the exponential assumption. Empirical inter-turn durations in human–AI interaction are typically heavy-tailed (log-normal or Pareto); under those families the sample mean is not MVUE and estimator efficiency is family-dependent. Remark 1 is a benchmark case only.

---

## A.4 Generalized Metric M* and Reduction to τ_E

M*(S) = [(t_active + α·t_wait)·(1 + β·(1 − q))] / (t_base + ε)

where α, β ≥ 0, q ∈ (0,1] is accepted output quality, t_base is the counterfactual baseline human time without AI, and ε → 0⁺.

**Proposition 3 (Reduction to τ_E).** Setting α = 0, β = 0, t_base + ε = T + T_∅, and t_active^trace = t_active:

M*|_{α=0, β=0, t_base+ε=T+T_∅} = t_active / (T + T_∅) = τ_E.

Thus τ_E is the degenerate, unnormalized, quality-blind, turn-rate limit of M*. M* and Ω* are Level-4 theoretical constructs and are not computed on the pilot.

**Cognitive Efficiency Ratio (target).** Ω* = C_actual / W_min, a dimensionless ratio of actual human cost to a theoretical minimum, requiring W_min from A.6 and a causal counterfactual t_base.

---

## A.5 Prospective Causal Identification of t_base (Design Only)

> With N = 2 (10 sessions, including 8 self-study sessions), no causal identification is claimed. This subsection specifies a prospective design.

**Theorem 3 (Back-Door Identification of t_base — design condition).** Under a structural causal model with V = {X (AI usage), T (time), Q (quality), C (cognitive cost)}, if a set of observed pre-treatment covariates Z (e.g., task type, user expertise) satisfies the back-door criterion relative to (X, T), then:

t_base := E[T_{X=0} | X=1] = ∫_Z E[T | X=0, Z=z] dP(Z=z | X=1).

Identification additionally requires unconfoundedness and positivity. In human–AI interaction, X depends heavily on perceived task complexity and momentary user skill, which may be unobserved or nonlinear. Therefore Manski no-assumption bounds and Rosenbaum sensitivity bounds (Γ ≥ 1) are planned as sensitivity analysis. No causal estimate is reported in this pilot.

---

## A.6 Algorithmic Lower Bound on Cognitive Cost (Modeling Assumption)

> Idealized bound: K(x|y) is uncomputable (Chaitin); L_θ(x|y) is an empirical proxy, not the bound itself. The link between algorithmic complexity and human cognitive cost is a modeling assumption, not a proven theorem.

**Modeling Assumption 1 (Algorithmic Lower Bound on Cognitive Cost).** We model the minimum cognitive work as bounded below by the algorithmic complexity that the AI fails to resolve. Let task x have intrinsic Kolmogorov complexity K(x), and AI output y have conditional complexity K(y|x). A human cognitive processor H acting as a prefix-free Turing transducer must supply a cognitive witness w such that M_H(y, w) = x*. The minimum cognitive work satisfies:

W_min(x, y) ≥ c · K(x | y) = c · (K(x) − I_K(x:y)) − O(1), where c = η_H / κ_H > 0.

Since K(·) is non-computable, we propose the computable proxy K̂(x|y) via LLM cross-entropy:

L_θ(x|y) = −Σ log₂ P_θ(x_t | x_{<t}, y).

*Operational note.* Applying L_θ requires an explicit serialization and tokenization scheme for x and y. The cognitive witness w is a conceptual construct (minimal instructions/checks needed to resolve x given y), not a measured quantity in this pilot.

---

## A.7 Extended Limitations Moved from Main Text

1. Fragmentation inversion: low τ_E does not imply better AI (Theorem 2).
2. Idle implementation gap: protocol requires Pause for breaks > 5 min, but the tool has manual pause only and no automatic idle cap.
3. Friction vs engagement: mandatory friction (rework, wait) is not yet separated from voluntary engagement (compose, review).
4. φ/ρ/δ: conceptual variables for friction (φ), alignment (ρ), and context decay (δ) have no mathematical formula yet.
5. Timer imprecision: timings come from manual button presses and browser timers; sub-second precision is not claimed.
6. Self-report bias: participant and researcher are the same person for 8 of 10 sessions; independent participants and inter-rater agreement are needed.
7. Counterfactual baseline: t_base is not measured; Theorem 3 is a prospective design.
8. Algorithmic bound: Modeling Assumption 1 is an idealized assumption with an uncomputable K and a proxy L_θ. The link to human verification cost is ∅.
9. Agentic instability: in agentic workflows one human prompt may trigger N internal tool calls; T stays 1 while wait time grows. Level 4 addresses this via task-completion normalization.
10. Multi-task sessions: not tested; session_id/task_id separation deferred.

---

## A.8 Theory References

1. Pearl, J. (2009). Causality: Models, Reasoning, and Inference (2nd ed.). Cambridge University Press.
2. Cover, T. M., & Thomas, J. A. (2006). Elements of Information Theory (2nd ed.). Wiley.
3. Chaitin, G. J. (1974). Information-theoretic limitations of formal systems. Journal of the ACM, 21(3), 403–424.
4. Mozannar, H., Bansal, G., Fourney, A., & Horvitz, E. (2024). Reading Between the Lines. CHI 2024. arXiv:2210.14306.
5. Becker, J., Rush, N., Barnes, B., & Rein, D. (2025). Measuring the Impact of Early-2025 AI. METR. arXiv:2507.09089.
6. Ehsan, U., Singh, R., Metcalf, J., & Riedl, M. (2022). The Algorithmic Imprint. FAccT 2022.
7. Ehsan, U., Liao, Q. V., Muller, M., Riedl, M. O., & Weisz, J. D. (2021). Expanding Explainability: Towards Social Transparency in AI Systems. CHI 2021.