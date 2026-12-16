# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft v2.1 — NOT ready for citation
**Author:** Mahmoud Reza Abdi (Independent Researcher)
**Date:** December 2026
**Repository:** https://github.com/h79709036-del/MTE-Standard
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, single-participant pilot, cognitive cost identifiability

---

## Abstract

The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency, cost) but fail to quantify the continuous human time spent composing prompts, waiting for responses, reviewing outputs, and correcting errors. We propose the Machine-Time Equivalent (MTE) convention, τ_E = t_active / (T + T_∅), where t_active is active human time in a session, T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns marked as ∅ (unrecorded, not zero).

We prove a Non-Identifiability Theorem: true cognitive cost C_true is not structurally identifiable from timestamp telemetry alone, requiring auxiliary activity indicators A_t (realized in MTE Level 2). We present a single-participant pilot study (8 sessions, 3 tools) using an offline HTML logger (MTE Logger v0.2). Central illustrative evidence: two sessions with the same tool and network (Gemini via VPN) and nearly identical τ_E (40.2 s vs 34.6 s) show inverted state distributions (Session 7: 51.6% compose / 11.9% wait / 36.5% review; Session 8: 34.1% compose / 52.0% wait / 13.8% review) — a single ratio hides opposite human experiences.

Additional findings: (1) no single state dominates across sessions (aggregate means: compose 43.6%, wait 28.6%, review 27.7%; ranges: review 13.0–51.0%, compose 23.7–75.5%, wait 11.4–52.0%); (2) VPN sessions showed higher wait shares (mean 36.0%) than direct connections (mean 16.3%), confounded with tool identity; (3) rework was recorded as a real zero (not ∅) across all sessions. Theoretical statements are fenced: the algorithmic lower bound (Theorem 4) is an idealized modeling assumption with an uncomputable K(x|y) and a computable proxy; the causal baseline (Theorem 3) is a prospective design, not a result at N=8. This pilot demonstrates operational feasibility; multi-participant validation is required.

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

1. Formal definition of the MTE convention and ∅-protocol.
2. MTE Logger v0.2: an offline, single-file HTML tool for recording human time states.
3. A single-participant pilot study (8 sessions, 3 tools) demonstrating operational feasibility.
4. Practical validation on MLflow trace feedback: a maintainer-reviewed profile and two documentation gaps reported upstream.
5. Formalization of the Non-Identifiability Theorem, establishing the theoretical necessity of MTE Level 2 (activity indicators).

---

## 2. Method

### 2.1 Definitions

| Symbol | Definition |
|--------|------------|
| t_active | Active human time in seconds, session start to end, excluding manual pauses |
| T | Number of discrete recorded machine turns (completed prompt–response cycles) |
| T_∅ | Number of unrecorded turns (marked as ∅) |
| τ_E | Carrier span ratio: τ_E = t_active / (T + T_∅) |
| ∅ | Explicit marker for unrecorded or missing data (never = 0.0) |
| coverage | Ratio of recorded turns to total turns: T / (T + T_∅) |
| partial | Flag indicating T_∅ > 0; τ_E is then an underestimate |
| A_t | Activity indicator (compose, wait, review, rework, other) — Level 2 |
| C_true | True cognitive cost (latent; not identifiable from timestamps alone) |

### 2.2 Pilot Design

- **Participant:** 1 (self-study, N=1), independent researcher based in Iran.
- **Tool:** MTE Logger v0.2 — offline HTML, no server, no data leaves device.
- **Logged states:** compose, wait, review, rework, other, pause.
- **Logged events:** start, sent, arrived, review, end.
- **Models tested:** Qwen (via VPN), DeepSeek (direct), Gemini (via VPN).
- **Network conditions:** recorded per session (VPN vs. direct).

### 2.3 Data Collection Protocol

- Sessions recorded on 16 December 2026.
- Each session: 1–4 minutes of normal AI interaction (pilot calibration).
- CSV export per session, stored in the `data/` folder of the repository.
- ∅ used whenever a state could not be recorded (e.g., missed button press).
- `rework = 0` recorded only when the button was actively not pressed; otherwise ∅.
- Manual pause: participant presses Pause before a long break; idle gaps longer than 5 minutes are treated as a new session or flagged, not silently included.

### 2.4 Practical Validation on MLflow

A one-page profile, *MTE on MLflow Profile v0.2*, was submitted to the MLflow project. A maintainer (Haoji Tang) reviewed the use case, provided API guidance, and closed the issue as completed. Two generic documentation gaps were reported: numeric filters on feedback, and which feedback the Quality charts include. The profile remains maintained in the author's repository under the MIT license. No endorsement is implied.

---

## 3. Theoretical Foundations: Identifiability of Cognitive Cost

### 3.1 The Non-Identifiability Theorem

**Theorem 1 (Non-Identifiability of C_true from timestamps).** Let a session consist of K turns with observed durations D_i = s_i + η_i, where s_i ≥ 0 is engaged (cognitive) time and η_i ≥ 0 is idle/wait time. The telemetry {D_i} alone does not uniquely identify the true cognitive cost C_true = Σ s_i.

*Proof.* Consider two parameterizations: θ = (s_1:K, F_η = δ_b) and θ' = (s_i + b, F_η = δ_0) for any b > 0. Both yield identical observed durations D_i = s_i + b almost surely, hence L_θ(T) = L_θ'(T), while C(θ') − C(θ) = Kb ≠ 0. Therefore C_true is not structurally identifiable from timestamps alone. ■

**Corollary 1 (Minimal Auxiliary Observations).** To identify C_true, the minimal auxiliary observation set is O_aux ⊇ {A_t, Q, scale}, where A_t is an activity indicator, Q is a completion indicator, and "scale" is a declared normalization. If A_t is observed without error, then s_i = ∫ A_t dt over turn i, and C_true is measured directly. This is precisely what MTE Level 2 provides.

### 3.2 Asymptotic Bias of τ_E

**Proposition 1.** Under stationary ergodic inter-turn durations D_i = c_i + η_i with E[c] = c̄ and E[η] = ν < ∞:

lim_{K→∞} E[τ_E − C_true/K] = ν

τ_E is consistent for mean engaged time per turn if and only if ν = 0 (no idle or machine-wait time inside t_span). τ_E fails when (i) E[η] = ∞ (e.g. Pareto tail), (ii) the process is non-stationary, or (iii) K is a stopping time dependent on cost.

### 3.3 Efficiency of τ_E as a Time Estimator (Conditional)

**Proposition 2.** *Conditionally on* D_i ~ Exp(μ) i.i.d., τ_E = t_span/K is the Minimum Variance Unbiased Estimator of mean time per turn, attaining the Cramér–Rao lower bound Var(μ̂) ≥ μ²/K.

*Fence.* This result holds **only** under the exponential assumption. Empirical inter-turn durations in human–AI interaction are typically heavy-tailed (log-normal or Pareto); under those families the sample mean is not MVUE and estimator efficiency is family-dependent. Accordingly, Proposition 2 should be read as a benchmark case, not as a claim about human data.

### 3.4 The Fragmentation Inversion Theorem

**Theorem 2 (Fragmentation Inversion of τ_E).** Let a session have total active human time t_active > 0. Suppose a task is partitioned into m turns with T_∅ = 0. Then τ_E(m) = t_active / m satisfies lim_{m→∞} τ_E(m) = 0 even as true human cost C_true(m) is constant or increases with rework. Hence τ_E cannot serve as a monotone human-cost metric under turn fragmentation. ■

### 3.5 The Generalized Metric M* and its Reduction to τ_E

M*(S) = [(t_active + α · t_wait) · (1 + β · (1 − q))] / (t_base + ε)

where α, β ≥ 0, q ∈ (0,1] is accepted output quality, t_base is the counterfactual baseline human time without AI, and ε → 0⁺.

**Proposition 3 (Reduction to τ_E).** Setting α = 0, β = 0, t_base + ε = T + T_∅, and t_active^trace = t_active:

M*|_{α=0, β=0, t_base+ε=T+T_∅} = t_active / (T + T_∅) = τ_E

Thus τ_E is the degenerate, unnormalized, quality-blind, turn-rate limit of M*.

### 3.6 Prospective Causal Identification of t_base (Design, Not Result)

> **Status note.** With N = 8 self-study sessions, causal identification is *not* claimed. This subsection specifies a prospective design to be executed with independent participants.

**Theorem 3 (Back-Door Identification of t_base — design condition).** Under a structural causal model with V = {X (AI usage), T (time), Q (quality), C (cognitive cost)}, if a set of observed pre-treatment covariates Z (e.g. task type, user expertise) satisfies the back-door criterion relative to (X, T), then:

t_base := E[T_{X=0} | X=1] = ∫_Z E[T | X=0, Z=z] dP(Z=z | X=1)

Identification additionally requires unconfoundedness and positivity. Where unmeasured confounding is suspected, Manski no-assumption bounds and Rosenbaum sensitivity bounds (Γ ≥ 1) are planned as sensitivity analysis. No causal estimate is reported in this pilot.

### 3.7 Algorithmic Lower Bound on Cognitive Cost (Modeling Assumption)

> **Assumption note.** This is an idealized theoretical bound. K(x|y) is uncomputable; the LLM cross-entropy L_θ(x|y) is an empirical proxy, not the bound itself. The mapping from algorithmic complexity to human cognitive cost is a *modeling assumption*, not a proven theorem.

**Theorem 4 (Algorithmic Lower Bound — Modeling Assumption).** Let task x have intrinsic Kolmogorov complexity K(x), and AI output y have conditional complexity K(y|x). A human cognitive processor H acting as a prefix-free Turing transducer must supply a cognitive witness w such that M_H(y, w) = x*. The minimum cognitive work satisfies:

W_min(x, y) ≥ c · K(x | y) = c · (K(x) − I_K(x:y)) − O(1), where c = η_H / κ_H > 0.

Since K(·) is non-computable (Chaitin), we use the computable proxy K̂(x|y) via LLM cross-entropy: L_θ(x|y) = −Σ log₂ P_θ(x_t | x_{<t}, y).

*Interpretation (not theorem).* Human cognitive cost is conjectured to be bounded below by the algorithmic complexity the AI failed to resolve: an ambiguous output (high K(x|y)) would force a high cognitive cost even if wall-clock time is short. This interpretation is a hypothesis for empirical testing.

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

*Note.* Session 6 percentages from raw CSV (`data/session_06_deepseek.csv`); Sessions 7–8 from `data/session_07_gemini.csv` and `data/session_08_gemini_vpn.csv`. Percentages may not sum to 100 due to pause and rounding.

### 4.2 Finding 1: No Single State Dominates; High Inter-Session Variance

Aggregate shares across the 8 sessions: compose 43.6%, wait 28.6%, review 27.7%. Review was the largest state in 2 of 8 sessions (S3: 51.0%; S4: 41.7%) and among the top two in 4 of 8 (S3, S4, S5, S7). Session 6 (T_∅ = 1, coverage = 0.75) shifted toward composition (75.5%).

In the sessions where review is the largest state, our observation aligns qualitatively with Mozannar et al. (CHI 2024) on the dominance of VERIFYING in AI-assisted programming. However, this short self-study pilot does not replicate that dominance in aggregate. We report the discrepancy rather than smoothing it: with 1–4 minute sessions and a single participant, no distributional claim about typical human–AI work is warranted.

### 4.3 Finding 2: Network Infrastructure Is Associated With Wait Share

VPN sessions (Qwen, Gemini; n = 5) show mean wait share 36.0% (range 11.9–52.0%); direct sessions (DeepSeek; n = 3) show mean 16.3% (range 11.4–19.2%). This suggests network conditions are a measurable component of t_active rather than noise. The comparison is confounded with tool identity and session length (Section 5).

### 4.4 Finding 3: Illustrative Non-Identifiability (Sessions 7 vs 8)

Sessions 7 and 8 both used Gemini via VPN, with similar τ_E (40.2 s vs 34.6 s), yet opposite state distributions:

- **Session 7:** compose 51.6%, wait 11.9%, review 36.5% — fast responses; time spent composing and reviewing.
- **Session 8:** compose 34.1%, wait 52.0%, review 13.8% — slow responses; time spent waiting, little review.

This pair is **illustrative evidence consistent with** Theorem 1: a single ratio cannot distinguish a high-wait / low-review experience from a low-wait / high-review one. Two sessions from one participant do not establish the theorem; they show the non-identifiability gap occurring in practice. State separation (Level 2) is therefore both theoretically required and empirically motivated.

### 4.5 Finding 4: Rework = 0 Across All Sessions

Rework was recorded as 0 in all 8 sessions. This is a real zero, not ∅: in Level 2 the participant actively did not press the rework button. It may reflect high initial AI quality, simple tasks, or a learning curve in using the rework button. Future pilots will include explicit prompts so the state is used when applicable.

### 4.6 Coverage and the ∅ Protocol in Practice

Session 6 contains one unrecorded turn (T_∅ = 1): coverage = 0.75, τ_E = 13.8 s flagged `partial = yes`. Treating this turn as zero would have understated the mean human time per turn; the ∅ protocol prevented that. All other sessions have coverage = 1.00.

---

## 5. Limitations

1. **T inversion (Fragmentation):** low τ_E does not imply better AI; a model fragmenting one task into many turns drives τ_E → 0 while true human cost stays constant or rises (Theorem 2).
2. **Idle time:** t_active excludes manual pauses only; no automatic idle cap is implemented. A 5-minute idle rule is planned for Level 1.
3. **Friction vs. engagement:** the current model does not separate mandatory friction (rework, wait) from voluntary engagement (compose, review). Level 2 will address this.
4. **φ/ρ/δ:** the conceptual variables for friction (φ), alignment (ρ), and context decay (δ) have no mathematical formula yet.
5. **Output quality:** no quality factor is measured. Level 3 introduces self-reported quality; Level 4 explores algorithmic proxies.
6. **Single participant:** N = 1 self-study limits generalizability.
7. **Short sessions:** sessions lasted 1–4 minutes; distributional claims about realistic work sessions are not supported.
8. **VPN confound:** network condition is confounded with tool identity (Qwen/Gemini via VPN; DeepSeek direct). A crossover design is needed.
9. **Timer imprecision:** timings come from manual button presses and browser timers; sub-second precision is not claimed.
10. **Self-report bias:** participant and researcher are the same person; independent participants and inter-rater agreement are needed.
11. **Non-identifiability of C_true:** as shown in Theorem 1, cognitive cost cannot be identified from timestamps alone; Level 2 (A_t) is the minimal auxiliary observation required.
12. **Counterfactual baseline unobservable here:** t_base is not measured; the back-door route (Theorem 3) is a prospective design requiring covariates Z, unconfoundedness and positivity.
13. **Algorithmic bound is an assumption:** Theorem 4 is an idealized bound with an uncomputable K(x|y); L_θ(x|y) is a proxy. No empirical test of the bound is reported.
14. **Aggregate state shares do not replicate review dominance:** reported honestly in §4.2; the pilot does not support a claim that review dominates typical human–AI work.
15. **Agentic instability:** in agentic workflows one human prompt may trigger N internal tool calls; T stays 1 while wait time grows. Level 4 addresses this via task-completion normalization.

---

## 6. Related Work

### 6.1 Time-on-Task and AI Productivity

Mozannar et al. (CHI 2024) introduced the CUPS taxonomy and reported verification as a dominant share of programmer time in AI-assisted coding. METR (2025) ran a randomized controlled trial with 16 experienced open-source developers and 246 tasks, finding a 19% slowdown despite a perceived 20% speedup. MTE complements these studies with a lightweight session-level disclosure convention rather than an instrumented lab setting.

### 6.2 Human–AI Interaction Metrics

Ehsan's notion of the "Algorithmic Imprint" (FAccT 2022) holds that algorithmic harms persist after the algorithm is removed. MTE draws conceptual inspiration from this idea, applying it to the temporal dimension of human–AI interaction. MTE can likewise be read as a form of social transparency (Ehsan et al., CHI 2021) that makes the hidden human cost of AI interactions auditable. We do not claim to extend these works; MTE operationalizes their insights at the session level.

### 6.3 Identifiability and Causal Inference in HCI

Theorem 1 shows that cognitive cost is not identifiable from timestamp telemetry alone — a result parallel to classical system identification. The back-door formulation (Theorem 3) offers a principled route to no-AI baselines without controlled experiments, but it is a design, not a finding at N = 8.

### 6.4 Observability Frameworks

MLflow provides trace and feedback APIs; a maintainer-reviewed profile (v0.2) demonstrates compatibility with existing public APIs. Langfuse and Laminar are candidate integration targets for future work.

---

## 7. Ethics and Privacy

- The tool records only timings and button taps; it never records prompt or response text.
- Data remains on the participant's device; export is manual and consensual.
- Participant codes are pseudonymous (e.g. P01); no names or emails are stored.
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

AI tools (Qwen, DeepSeek, Claude, Gemini) were used for code drafting, translation, editorial assistance, and for drafting mathematical derivations in Sections 3.1–3.7. All measurements, protocol decisions, empirical interpretations and theoretical claims remain the author's responsibility. No AI system is an author of this draft. Mathematical statements in Section 3 were drafted with AI assistance under author supervision and verified by the author; the assumptions and fences stated there are part of the claim.

---

## 10. Future Work

- **Level 1:** idle cap, t_active, median turn time, coverage metrics.
- **Level 2:** state separation into τ_friction (rework/wait) and τ_engagement (compose/review). This is the minimal auxiliary observation O_aux required for identifiability of C_true (Theorem 1, Corollary 1).
- **Level 3:** quality factor (self-report 1–5), τ_E,adjusted = τ_E / quality.
- **Level 4 (theoretical limit — M* and Ω*):**
  - operationalize M* with computable proxies for q (LLM cross-entropy) and t_base (back-door adjustment with covariates Z);
  - define the dimensionless Cognitive Efficiency Ratio Ω* = C_actual / W_min, comparing actual human cost (adjusted for A_t) to the theoretical minimum W_min ≥ c · K(x|y), normalized by the causal counterfactual;
  - address agentic instability via task-completion-based normalization (headline metric: t_active per completed decision, not per turn);
  - introduce an industry-facing naming convention — "review tax" (human review minutes per 1,000 AI actions) — for reports that a non-researcher can price.
- **Prospective causal design for t_base:** pre-register covariates Z (task type, expertise), run a crossover design (VPN vs direct; tool identity separated), report Manski/Rosenbaum sensitivity bounds; do not report a causal estimate from the current N = 8 pilot.
- **Multi-participant validation:** target ≥ 10 sessions from ≥ 2 participants, including cross-geography (Iran vs Europe) and at least two independent raters for inter-rater agreement.
- **Integration:** explore compatibility with Langfuse, Laminar and MLflow trace feedback.

---

## 11. Conclusion

A single-participant pilot is not evidence of generalizability, but it is sufficient to test the operationalizability of the MTE convention: can a human log these fields honestly and reproducibly? The pilot answers affirmatively. MTE Logger v0.2 functioned without errors across 8 sessions, 3 tools and varying network conditions. Its most informative result is negative rather than positive: two sessions with near-identical τ_E carried opposite human experiences, which is exactly the non-identifiability gap formalized in Theorem 1 and the reason Level 2 (activity indicators) is required. Claims about state dominance are not supported by this pilot and are reported as such. Next steps are multi-participant validation, the prospective causal design, and Levels 1–4.

---

## Acknowledgments

The author thanks the MLflow maintainer Haoji Tang for technical feedback on the MLflow profile; no endorsement is implied. The author also thanks colleagues who provided informal critique on earlier drafts.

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
4. Ehsan, U., Liao, Q. V., Muller, M., Riedl, M. O., & Weisz, J. D. (2021). *Expanding Explainability: Towards Social Transparency in AI Systems.* CHI 2021. DOI: 10.1145/3411764.3445188.
5. Pearl, J. (2009). *Causality: Models, Reasoning, and Inference* (2nd ed.). Cambridge University Press.
6. Cover, T. M., & Thomas, J. A. (2006). *Elements of Information Theory* (2nd ed.). Wiley.
7. Chaitin, G. J. (1974). *Information-theoretic limitations of formal systems.* Journal of the ACM, 21(3), 403–424.
8. MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078.
9. MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860.
10. MTE Logger v0.2 — https://github.com/h79709036-del/MTE-Standard.

---

## Appendix A: Tool

**MTE Logger v0.2** — single-file HTML, offline, no server.
- Run: https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- Source: https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Appendix B: Raw Data

CSV exports are stored in the `data/` folder of the repository. Summary columns:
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
| `t_active_s` | Active human time (manual pauses excluded) |
| `turns_recorded` | T |
| `turns_unrecorded` | T_∅ |
| `coverage` | T / (T + T_∅) |
| `tau_E_s` | τ_E in seconds |
| `tau_E_partial` | yes/no |
| `median_turn_s` | Median turn including review |
| `method` | timer / estimated |
| `idle_rule` | manual pause only |