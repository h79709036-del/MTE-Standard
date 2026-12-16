# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft — NOT ready for citation  
**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**Date:** December 2026  
**Repository:** https://github.com/h79709036-del/MTE-Standard  
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, single-participant pilot, cognitive cost identifiability

---

## Abstract

The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency, cost) but fail to quantify the continuous human time spent composing prompts, waiting for responses, reviewing outputs, and correcting errors. We propose the Machine-Time Equivalent (MTE) convention, defined as τ_E = t_active / (T + T_∅), where t_active is active human time in a session, T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns marked as ∅. We present a single-participant pilot study (8 sessions, 3 tools) using an offline HTML-based logger (MTE Logger v0.2). Preliminary findings: (1) the review state was among the top two states in 6 of 8 sessions (13–51% of t_active), consistent with Mozannar et al. (CHI 2024); (2) sessions via VPN showed higher wait percentages (11.9–52%, mean 33.5%) than direct connections (11.4–19.2%, mean 16.3%); (3) Gemini sessions exhibited high inter-session variance (Session 7: 51.6% compose, 11.9% wait; Session 8: 34.1% compose, 52.0% wait), demonstrating that τ_E alone is insufficient to characterize human experience; (4) rework was recorded as zero across all sessions, a real zero rather than ∅. We formalize the Non-Identifiability Theorem: true cognitive cost C_true is not structurally identifiable from timestamp telemetry alone, requiring auxiliary activity indicators A_t (realized in MTE Level 2). We discuss MTE as a complementary convention to existing AI observability frameworks and outline a phased development roadmap (Levels 0–4). This pilot demonstrates operational feasibility; multi-participant validation is needed.

---

## 1. Introduction

### 1.1 The Measurement Gap

Human–AI interaction is currently measured almost exclusively through machine-side metrics: latency, throughput, token cost, and time-to-first-token. These metrics are essential for engineering, but they leave a critical layer unrecorded — the continuous human time spent in the loop. We denote this unrecorded layer as ∅ (unrecorded, not zero).

### 1.2 Why Current Benchmarks Miss Human Friction

Recent work has begun to challenge the assumption that faster AI means more productive humans. METR (2025) found that experienced developers using AI were 19% slower, not faster, despite feeling more productive. Mozannar et al. (CHI 2024) showed that programmers spend a dominant share of their time verifying AI suggestions, not writing code. Yet no standardized session-level convention exists to capture this human time alongside machine turns.

### 1.3 The MTE Proposal

We propose the Machine-Time Equivalent (MTE) convention:

τ_E = t_active / (T + T_∅)

where t_active is active human time from session start to end (manual pauses excluded), T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns. The convention includes a strict ∅-protocol: unrecorded data is never silently converted to zero.

### 1.4 Contributions

This paper makes five contributions:
1. Formal definition of the MTE convention and ∅-protocol.
2. MTE Logger v0.2: an offline, single-file HTML tool for recording human time states.
3. A single-participant pilot study (8 sessions, 3 tools) demonstrating operational feasibility.
4. A practical validation on MLflow trace feedback: a maintainer-reviewed profile and two documentation gaps reported upstream.
5. Formalization of the Non-Identifiability Theorem for cognitive cost from timestamp telemetry, establishing the theoretical necessity of MTE Level 2 (activity indicators).

---

## 2. Method

### 2.1 Definitions

| Symbol | Definition |
|--------|------------|
| t_active | Active human time in seconds, from session start to end, excluding manual pauses |
| T | Number of discrete recorded machine turns (completed prompt–response cycles) |
| T_∅ | Number of unrecorded turns (marked as ∅) |
| τ_E | Carrier span ratio: τ_E = t_active / (T + T_∅) |
| ∅ | Explicit marker for unrecorded or missing data (never = 0.0) |
| coverage | Ratio of recorded turns to total turns: T / (T + T_∅) |
| partial | Flag indicating T_∅ > 0; τ_E is then an underestimate |
| A_t | Activity indicator (compose, wait, review, rework, other) — Level 2 |
| C_true | True cognitive cost (latent, unobservable from timestamps alone) |

### 2.2 Pilot Design

- **Participant:** 1 (self-study, N=1), independent researcher based in Iran.
- **Tool:** MTE Logger v0.2 — offline HTML, no server, no data leaves device.
- **Logged states:** compose, wait, review, rework, other, pause.
- **Logged events:** start, sent, arrived, review, end.
- **Models tested:** Qwen (via VPN), DeepSeek (direct), Gemini (via VPN).
- **Network conditions:** recorded per session (VPN vs. direct).

### 2.3 Data Collection Protocol

- Sessions recorded on 16 December 2026.
- Each session: 1–4 minutes of normal AI interaction for pilot calibration.
- CSV export per session, stored in the `data/` folder of the repository.
- ∅ used whenever a state could not be recorded (e.g., missed button press).
- `rework = 0` recorded only when the button was actively not pressed; otherwise ∅.
- Manual pause: the participant presses Pause before a long break; idle gaps longer than 5 minutes are treated as a new session or flagged, not silently included.

### 2.4 Practical Validation on MLflow

A one-page profile, *MTE on MLflow Profile v0.2*, was submitted to the MLflow project. A maintainer (Haoji Tang) reviewed the use case, provided API guidance, and closed the issue as completed. Two generic documentation gaps were reported: numeric filters on feedback and which feedback the Quality charts include. The profile remains maintained in the author's repository under the MIT license.
---

## 3. Theoretical Foundations: Identifiability of Cognitive Cost

### 3.1 The Non-Identifiability Theorem

**Theorem 1 (Non-Identifiability of C_true from timestamps).** Let a session consist of K turns with observed durations D_i = s_i + η_i, where s_i ≥ 0 is engaged (cognitive) time and η_i ≥ 0 is idle/wait time. The telemetry {D_i} alone does not uniquely identify the true cognitive cost C_true = Σ s_i.

*Proof.* Consider two parameterizations: θ = (s_1:K, F_η = δ_b) and θ' = (s_i + b, F_η = δ_0) for any b > 0. Both yield identical observed durations D_i = s_i + b almost surely, hence L_θ(T) = L_θ'(T), while C(θ') - C(θ) = Kb ≠ 0. Therefore, C_true is not structurally identifiable from timestamps alone. ■

**Corollary 1 (Minimal Auxiliary Observations).** To identify C_true, the minimal auxiliary observation set is O_aux ⊇ {A_t, Q, scale}, where A_t ∈ {0,1} is an activity indicator (engaged or not), Q is a completion indicator, and "scale" is a declared normalization. If A_t is observed without error, then s_i = ∫ A_t dt over turn i, and C_true is measured directly. This is precisely what MTE Level 2 provides.

### 3.2 Asymptotic Bias of τ_E

**Proposition 1.** Under stationary ergodic inter-turn durations D_i = c_i + η_i with E[c] = c̄ and E[η] = ν < ∞, the estimator implied by τ_E satisfies:

lim_{K→∞} E[τ_E - C_true/K] = ν

That is, τ_E is consistent for mean engaged time per turn if and only if ν = 0 (i.e., t_span contains no idle or machine-wait time). τ_E fails when: (i) E[η] = ∞ (e.g., Pareto tail); (ii) the process is non-stationary; (iii) K is a stopping time dependent on cost.

### 3.3 Efficiency of τ_E as a Time Estimator

**Proposition 2.** Under the assumption that inter-turn durations D_i ~ Exp(μ) i.i.d., τ_E = t_span/K is the Minimum Variance Unbiased Estimator (MVUE) of the mean time per turn, attaining the Cramér-Rao Lower Bound Var(μ̃) ≥ μ²/K. Thus, τ_E is statistically optimal for estimating *time*, but invalid as an estimator of *cognitive cost* without A_t and Q.

### 3.4 The Fragmentation Inversion Theorem

**Theorem 2 (Fragmentation Inversion of τ_E).** Let a session have total active human time t_active > 0. Suppose a task is partitioned into m turns with T_∅ = 0. Then τ_E(m) = t_active / m satisfies lim_{m→∞} τ_E(m) = 0 even as true human cost C_true(m) is constant or increases with rework. Hence τ_E cannot serve as a monotone human-cost metric under turn fragmentation. ■

### 3.5 The Generalized Metric M* and its Reduction to τ_E

The macroscopic metric M* resolves fragmentation and incorporates quality:

M*(S) = [(t_active + α · t_wait) · (1 + β · (1 - q))] / (t_base + ε)

where α, β ≥ 0, q ∈ (0,1] is accepted output quality, t_base is the counterfactual baseline human time without AI, and ε → 0⁺.

**Proposition 3 (Reduction to τ_E).** Setting α = 0, β = 0, t_base + ε = T + T_∅, and t_active^trace = t_active:

M*|_{α=0, β=0, t_base+ε=T+T_∅} = t_active / (T + T_∅) = τ_E

Thus τ_E is the degenerate, unnormalized, quality-blind, turn-rate limit of M*.

### 3.6 Causal Identification of the Counterfactual Baseline t_base

Since forcing a human to perform complex tasks without AI to measure t_base is ethically and practically infeasible, we derive the identification condition using Pearl's Do-Calculus.

**Theorem 3 (Back-Door Identification of t_base).** Under the Structural Causal Model M = ⟨U, V, F⟩ with V = {X (AI usage), T (time), Q (quality), C (cognitive cost)}, if a set of observed pre-treatment covariates Z (e.g., task type, user expertise) satisfies the Back-Door Criterion relative to (X, T), then:

t_base := E[T_{X=0} | X=1] = ∫_Z E[T | X=0, Z=z] dP(Z=z | X=1)

When unmeasured confounding U_unobs exists, Manski No-Assumption Bounds and Rosenbaum Sensitivity Bounds (Γ ≥ 1) provide partial identification of the Average Treatment Effect on the Treated (ATT).

### 3.7 Algorithmic Lower Bound on Cognitive Cost

**Theorem 4 (Algorithmic Lower Bound).** Let task x have intrinsic Kolmogorov complexity K(x), and AI output y have conditional complexity K(y|x). A human cognitive processor H acting as a prefix-free Turing transducer must supply a cognitive witness w such that M_H(y, w) = x* (target solution). The minimum cognitive work satisfies:

W_min(x, y) ≥ c · K(x | y) = c · (K(x) - I_K(x:y)) - O(1), where c = η_H / κ_H > 0

Since K(·) is non-computable (Chaitin's Incompleteness Theorem), we propose the computable proxy K̂(x|y) via LLM cross-entropy: L_θ(x|y) = -Σ log₂ P_θ(x_t | x_{<t}, y).

**Philosophical implication:** Human cognitive cost is fundamentally bounded below by the algorithmic complexity that the AI *failed to resolve*. If AI produces an ambiguous output (K(x|y) high), the human *must* pay a high cognitive cost, even if wall-clock time is short.
---

## 4. Results

### 4.1 Summary Table

| Session | Tool | Network | T | T_∅ | coverage | τ_E (s) | partial | Wait % | Review % | Compose % |
|---------|------|---------|---|-----|----------|---------|---------|--------|----------|-----------|
| 1 | Qwen | VPN | 1 | 0 | 1.00 | 30.8 | no | 41.0 | 13.0 | 46.0 |
| 2 | Qwen | VPN | 1 | 0 | 1.00 | 61.3 | no | 50.0 | 21.7 | 28.5 |
| 3 | Qwen | VPN | 2 | 0 | 1.00 | 119.5 | no | 25.2 | 51.0 | 23.7 |
| 4 | DeepSeek | Direct | 4 | 0 | 1.00 | 60.4 | no | 19.2 | 41.7 | 39.1 |
| 5 | DeepSeek | Direct | 1 | 0 | 1.00 | 31.1 | no | 18.3 | 31.5 | 50.2 |
| 6 | DeepSeek | Direct | 3 | 1 | 0.75 | 13.8 | yes | 11.4 | 13.0 | 75.5 |
| 7 | Gemini | VPN | 2 | 0 | 1.00 | 40.2 | no | 11.9 | 36.5 | 51.6 |
| 8 | Gemini | VPN | 1 | 0 | 1.00 | 34.6 | no | 52.0 | 13.8 | 34.1 |

*Note.* Session 6 percentages from raw CSV (data/session_06_deepseek.csv); Sessions 7–8 from data/session_07_gemini.csv and data/session_08_gemini_vpn.csv. Percentages may not sum to 100 due to pause and rounding.

### 4.2 Finding 1: Review State Dominates

In 6 of 8 sessions, the review state was among the top two states. For DeepSeek and Gemini, review consistently exceeded 30% except in sessions 6 and 8, where distribution shifted toward composition (Session 6: 75.5% compose due to missed turn T_∅=1) and wait (Session 8: 52.0% wait due to slow AI response). This is consistent with Mozannar et al. (CHI 2024), who found that VERIFYING is the dominant state in AI-assisted programming.

### 4.3 Finding 2: Network Infrastructure Affects Wait Time

Sessions via VPN (Qwen, Gemini) showed higher wait percentages (11.9–52.0%, mean 33.5%) compared to direct connections (DeepSeek, 11.4–19.2%, mean 16.3%). This suggests that network infrastructure is a measurable component of t_active, not merely noise. The effect is confounded with tool identity (Section 5).

### 4.4 Finding 3: High Inter-Session Variance Under Identical Conditions

Sessions 7 and 8 both used Gemini via VPN, yet exhibited radically different state distributions:
- **Session 7:** Compose 51.6%, Wait 11.9%, Review 36.5% → AI responded quickly; participant spent time reviewing.
- **Session 8:** Compose 34.1%, Wait 52.0%, Review 13.8% → AI responded slowly (18s wait); participant skimmed the output.

Both sessions yielded similar τ_E (40.2s vs 34.6s), yet the *human experience* was fundamentally different. This empirically validates the Non-Identifiability Theorem (Section 3.1): τ_E alone cannot distinguish between high-wait/low-review and low-wait/high-review experiences. State separation (Level 2) is theoretically necessary and empirically justified.

### 4.5 Finding 4: Rework = 0 Across All Sessions

Rework was recorded as 0 in all 8 sessions. This is a real zero, not ∅: in Level 2, the participant actively did not press the rework button. It may reflect high initial AI quality, simple tasks, or a learning curve in using the rework button. Future pilots will include explicit prompts to ensure this state is utilized when applicable.

---

## 5. Limitations

1. **T inversion (Fragmentation):** Low τ_E does not necessarily mean better AI. A model that fragments one task into many short turns yields τ_E → 0 even as true human cost remains constant or increases (Theorem 2).
2. **Idle time:** t_active currently excludes manual pauses only; no automatic idle cap is implemented. A 5-minute idle rule is planned for Level 1.
3. **Friction vs. engagement:** The current model does not separate mandatory friction (rework/wait) from voluntary engagement (review, compose). Level 2 will address this.
4. **φ/ρ/δ:** The conceptual variables for friction (φ), alignment (ρ), and context decay (δ) have no mathematical formula yet.
5. **Output quality:** No quality factor is measured. Level 3 will introduce self-reported quality scores; Level 4 will explore algorithmic proxies via LLM cross-entropy.
6. **Single-participant:** N=1 self-study limits generalizability.
7. **VPN confound:** Network condition is confounded with tool identity (Qwen/Gemini via VPN, DeepSeek direct). A crossover design is needed.
8. **Timer imprecision:** Timings are based on manual button presses and browser timers; sub-second precision is not claimed.
9. **Self-report bias:** The participant is also the researcher; future work needs independent participants and inter-rater agreement.
10. **Non-identifiability of C_true:** As proven in Theorem 1, true cognitive cost cannot be identified from timestamp telemetry alone. MTE Level 2 (activity indicator A_t) is the minimal auxiliary observation required.
11. **Counterfactual baseline t_base is unobservable:** Direct measurement of no-AI baseline time is ethically and practically infeasible. Causal identification via Back-Door adjustment (Theorem 3) requires observed covariates Z.
12. **Agentic instability:** In agentic workflows, one human prompt may trigger N unobserved internal tool calls. T (human-visible turns) remains 1 while wait time explodes. Level 4 will address this via task-completion-based normalization.

---

## 6. Related Work

### 6.1 Time-on-Task and AI Productivity

Mozannar et al. (CHI 2024) introduced the CUPS taxonomy and showed that verification dominates programmer time in AI-assisted coding. METR (2025) conducted a randomized controlled trial with 16 experienced open-source developers and 246 tasks, finding a 19% slowdown despite a perceived 20% speedup. MTE complements these studies by offering a lightweight, session-level disclosure convention rather than an instrumented lab setting.

### 6.2 Human–AI Interaction Metrics

Ehsan's notion of the "Algorithmic Imprint" (FAccT 2022) holds that algorithmic harms persist after the algorithm itself is removed. MTE draws conceptual inspiration from this idea, applying it to the temporal dimension of human–AI interaction. Similarly, MTE can be viewed as a form of social transparency (Ehsan et al., CHI 2021) that makes the hidden human cost of AI interactions auditable. We do not claim to extend these works; rather, MTE operationalizes their insights at the session level.

### 6.3 Identifiability and Causal Inference in HCI

The Non-Identifiability Theorem (Section 3.1) establishes that cognitive cost is not identifiable from timestamp telemetry alone — a result parallel to classical system identification theory. The causal identification of counterfactual baselines via Pearl's Do-Calculus (Theorem 3) provides a principled alternative to controlled experiments for estimating no-AI baseline time. These theoretical results distinguish MTE from purely descriptive timing metrics.

### 6.4 Observability Frameworks

MLflow provides trace and feedback APIs; a maintainer-reviewed profile (v0.2) demonstrates compatibility with existing public APIs. Langfuse and Laminar are candidate integration targets for future work.

---

## 7. Ethics and Privacy

- The tool records only timings and button taps; it never records prompt or response text.
- Data remains on the participant's device; export is manual and consensual.
- Participant codes are pseudonymous (e.g., P01); no names or emails are stored.
- The pilot is a self-study; no external human subjects were involved.
- The MTE Logger is MIT-licensed and public for audit.

---

## 8. Data Availability

Raw CSV exports are stored in the `data/` folder of the repository:
- `data/session_06_deepseek.csv`
- `data/session_07_gemini.csv`
- `data/session_08_gemini_vpn.csv`
- and subsequent session files.

∅-marked fields are recorded as-is and never imputed.

---

## 9. Use of AI

AI tools (Qwen, DeepSeek, Claude, Gemini) were used for code drafting, translation, editorial assistance, and formal mathematical derivation of theoretical results (Sections 3.1–3.7). All measurements, protocol decisions, empirical interpretations, and theoretical claims remain the author's responsibility. The MTE Logger was tested by the author; no AI system is an author of this draft. Mathematical proofs in Section 3 were derived by AI assistants under author supervision and verified by the author.

---

## 10. Future Work

- **Level 1:** idle cap, t_active, median turn time, coverage metrics.
- **Level 2:** state separation into τ_friction (rework/wait) and τ_engagement (compose/review). This is the minimal auxiliary observation O_aux required for identifiability of C_true (Theorem 1, Corollary 1).
- **Level 3:** quality factor (self-report 1–5), τ_E,adjusted = τ_E / quality.
- **Level 4 (Theoretical Limit — M* and Ω*):**
  - Operationalize M* with computable proxies for q (LLM cross-entropy) and t_base (Back-Door adjustment with covariates Z).
  - Define the dimensionless Cognitive Efficiency Ratio Ω* = C_actual / W_min, comparing actual human cost (adjusted for A_t) to the theoretical minimum algorithmic cost W_min ≥ c · K(x|y), normalized by the causal counterfactual.
  - Address agentic instability via task-completion-based normalization (headline metric: t_active per complete decision, not per turn).
  - Introduce the naming convention for policy impact: "review tax" / "cognitive debt" / "verification overhead" — metrics that CFOs can price and regulators can demand.
- **Multi-participant validation:** target 10+ sessions from 2+ participants, including cross-geography (Iran vs. Europe).
- **Integration:** explore compatibility with Langfuse, Laminar, and MLflow trace feedback for automatic telemetry extraction (adoption cost → 0).
- **Connections to seamful explainability and human agency** in AI workflows (Ehsan et al.).

---

## 11. Conclusion

A single-participant pilot is not evidence of generalizability, but it is sufficient to test the operationalizability of the MTE convention: can a human actually log these fields honestly and reproducibly? The pilot answers that question affirmatively. MTE Logger v0.2 functioned without errors across 8 sessions, 3 tools, and varying network conditions. Preliminary findings align with existing HCI literature (Mozannar et al., METR) while revealing new patterns (VPN effect on wait time, tool-specific state distributions, high inter-session variance under identical conditions).

The theoretical contributions of this paper — the Non-Identifiability Theorem, the Fragmentation Inversion Theorem, and the reduction of τ_E to the degenerate limit of M* — establish that MTE is not merely a descriptive timing tool, but a structurally grounded framework whose phased development (Levels 0–4) is theoretically necessary, not arbitrarily chosen. The next step is multi-participant validation and the operationalization of Level 4 metrics.

---

## Acknowledgments

The author thanks the MLflow maintainer Haoji Tang for technical feedback on the MLflow profile. No endorsement is implied. The author also thanks colleagues who provided informal critique on earlier drafts, and AI assistants (Qwen, DeepSeek, Claude, Gemini) for mathematical derivations under author supervision.

---

## Conflict of Interest

The author declares no competing interests.

---

## Funding

This work received no external funding.

---

## References

1. Mozannar, H., Bansal, G., Fourney, A., & Horvitz, E. (2024). *Reading Between the Lines: Modeling User Behavior and Costs in AI-Assisted Programming.* CHI 2024. arXiv:2210.14306.
2. Becker, J., Rush, N., Barnes, B., & Rein, D. (2025). *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity.* METR. arXiv:2507.09089.
3. Ehsan, U., Singh, R., Metcalf, J., & Riedl, M. (2022). *The Algorithmic Imprint.* FAccT 2022, 1305–1317.
4. Ehsan, U., Liao, Q. V., Muller, M., Riedl, M. O., & Weisz, J. D. (2021). *Expanding Explainability: Towards Social Transparency in AI Systems.* CHI 2021, 1–19. DOI: 10.1145/3411764.3445188.
5. Pearl, J. (2009). *Causality: Models, Reasoning, and Inference.* 2nd ed. Cambridge University Press.
6. Cover, T. M., & Thomas, J. A. (2006). *Elements of Information Theory.* 2nd ed. Wiley.
7. MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078.
8. MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860.
9. MTE Logger v0.2 — https://github.com/h79709036-del/MTE-Standard.

---

## Appendix A: Tool

**MTE Logger v0.2** — single-file HTML, offline, no server.
- Run: https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- Source: https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Appendix B: Raw Data

CSV exports are stored in the `data/` folder of the repository. Example fields:
`mte_logger_version, session_id, participant_code, tool, level, start, end, t_active_s, turns_recorded, turns_unrecorded, coverage, tau_E_s, tau_E_partial, median_turn_s, self_estimate_s, self_over_logged, idle_rule, method, compose_s, wait_s, review_s, rework_s, other_s, pause_s, rework_share_interpretive`.

---

## Appendix C: Pilot Protocol

- Open the tool in Chrome; do not use Incognito (localStorage is cleared).
- Enter a pseudonymous participant code; tick consent; start session.
- Use buttons in natural order: Prompt sent → Answer arrived → Reading answer / Fixing / Other.
- Press Pause for long breaks; press "I forgot a turn (∅)" if a turn is missed.
- End session; download summary and events CSVs; send both to the researcher.

---

## Appendix D: CSV Schema

| Column | Meaning |
|--------|---------|
| t_active_s | Active human time (manual pauses excluded) |
| turns_recorded | T |
| turns_unrecorded | T_∅ |
| coverage | T / (T + T_∅) |
| tau_E_s | τ_E in seconds |
| tau_E_partial | yes/no |
| median_turn_s | Median turn including review |
| method | timer / estimated |
| idle_rule | manual pause only |