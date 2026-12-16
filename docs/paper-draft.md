# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft v2.2 — NOT ready for citation  
**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**Date:** December 2026  
**Repository:** https://github.com/h79709036-del/MTE-Standard  
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, single-participant pilot, cognitive cost identifiability

---

## Abstract

The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency, cost) but fail to quantify the continuous human time spent composing prompts, waiting for responses, reviewing outputs, and correcting errors. We propose the Machine-Time Equivalent (MTE) convention, τ_E = t_active / (T + T_∅), where t_active is active human time in a session, T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns marked as ∅ (unrecorded, not zero).

We prove a Non-Identifiability Theorem: true cognitive cost C_true = Σ s_i is not structurally identifiable from timestamp telemetry alone. Full identification requires auxiliary observations {A_t, q, scale}, realized across MTE Levels 2 (activity indicator A_t) and 3–4 (quality q). We present a single-participant pilot (8 sessions, 3 tools, MTE Logger v0.2). Central illustrative evidence: two Gemini/VPN sessions with nearly identical τ_E (40.2 s vs 34.6 s) show inverted state distributions (Session 7: 51.6% compose / 11.9% wait / 36.5% review; Session 8: 34.1% compose / 52.0% wait / 13.8% review), illustrating that one ratio hides opposite human experiences.

Additional findings: aggregate state shares are compose 43.6%, wait 28.6%, review 27.7% (no single state dominates; review is largest in 2/8 sessions); VPN sessions show mean wait share 36.0% vs 16.3% direct, confounded with tool identity; rework was recorded as a real zero (not ∅) across all sessions. M* and Ω* are stated as Level-4 theoretical constructs and are not computed on this pilot. The algorithmic lower bound (Theorem 4) is an idealized modeling assumption with an uncomputable K(x|y); the causal baseline (Theorem 3) is a prospective design, not an empirical result at N=8.

---

## 1. Introduction

### 1.1 The Measurement Gap
Human–AI interaction is currently measured almost exclusively through machine-side metrics: latency, throughput, token cost, and time-to-first-token. These leave a critical layer unrecorded — the continuous human time spent in the loop. We denote this unrecorded layer as ∅ (unrecorded, not zero).

### 1.2 Why Current Benchmarks Miss Human Friction
METR (2025) found that experienced developers using AI were 19% slower, not faster, despite feeling more productive. Mozannar et al. (CHI 2024) showed programmers spend a dominant share of their time verifying AI suggestions, not writing code. No standardized session-level convention exists to capture this human time alongside machine turns.

### 1.3 The MTE Proposal
τ_E = t_active / (T + T_∅)

where t_active is active human time from session start to end (manual pauses excluded), T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns. The convention includes a strict ∅-protocol: unrecorded data is never silently converted to zero.

### 1.4 Contributions
1. Formal definition of the MTE convention and ∅-protocol.
2. MTE Logger v0.2: offline, single-file HTML tool recording human time states.
3. Single-participant pilot (8 sessions, 3 tools) demonstrating operational feasibility.
4. Practical validation on MLflow trace feedback: maintainer-reviewed profile and two documentation gaps reported upstream.
5. Formalization of the Non-Identifiability Theorem and the minimal auxiliary observations required for C_true.

---

## 2. Method

### 2.1 Definitions and Level Mapping

| Symbol | Definition | MTE Level |
|--------|------------|-----------|
| t_active | Active human time in seconds (manual pauses excluded) | 0/1 |
| T | Discrete recorded machine turns | 0 |
| T_∅ (= turns_unrecorded) | Unrecorded turns marked as ∅ | 0 |
| τ_E | Carrier span ratio: t_active / (T + T_∅) | 0 |
| ∅ | Explicit marker for unrecorded/missing data (never = 0.0) | 0 |
| coverage | T / (T + T_∅) | 0/1 |
| partial | Flag: T_∅ > 0 ⇒ τ_E underestimate | 0 |
| A_t | Activity indicator (compose, wait, review, rework, other) | 2 |
| s_i | Engaged cognitive time in turn i | latent |
| η_i | Non-cognitive idle/wait duration in turn i | latent |
| q (scalar) | Accepted output quality ∈ (0,1] | 3–4 |
| Q_comp | Task completion indicator ∈ {0,1} | 2–3 |
| C_true | True cognitive cost = Σ s_i | latent |
| M*, Ω* | Generalized theoretical limit metrics (not computed here) | 4 |

### 2.2 Pilot Design
- Participant: 1 (self-study, N=1), independent researcher in Iran.
- Tool: MTE Logger v0.2 — offline HTML, no server, no data leaves device.
- Logged states: compose, wait, review, rework, other, pause (Level 2).
- Logged events: start, sent, arrived, review, end.
- Models tested: Qwen (VPN), DeepSeek (direct), Gemini (VPN).
- Network recorded per session.

### 2.3 Data Collection Protocol and Session Boundaries
- Sessions recorded 16 Dec 2026; each 1–4 min of single-task interaction.
- CSV export per session in `data/`.
- ∅ used whenever a state could not be recorded.
- `rework = 0` recorded only when actively not pressed; otherwise ∅.
- **Idle rule (protocol):** long breaks require manual Pause; if a gap > 5 min occurs without Pause, the session is flagged or excluded, not silently imputed.
- **Tool implementation:** `idle_rule = manual pause only`; no automatic idle cap exists yet (planned Level 1).
- Multi-task sessions: not present in this pilot; future versions separate `session_id` and `task_id`.

### 2.4 Practical Validation on MLflow
A one-page profile, *MTE on MLflow Profile v0.2*, was submitted to MLflow. Maintainer Haoji Tang reviewed the use case, provided API guidance, and closed issue #28797 as completed. Two generic documentation gaps were reported: numeric filters on feedback, and which feedback Quality charts include. The profile remains maintained in the author's repository under MIT. No endorsement is implied.

---

## 3. Theoretical Foundations: Identifiability of Cognitive Cost

### 3.1 The Non-Identifiability Theorem

**Theorem 1 (Non-Identifiability of C_true from timestamps).** Let a session consist of K turns with observed durations D_i = s_i + η_i, where s_i ≥ 0 is engaged cognitive time and η_i ≥ 0 is non-cognitive idle/wait time. Define C_true = Σ_{i=1}^K s_i. The telemetry {D_i} alone does not uniquely identify C_true.

*Proof.* Consider θ = (s_{1:K}, F_η = δ_b) and θ' = (s_{1:K}+b, F_η = δ_0) for any b > 0. Both give D_i = s_i + b almost surely, so L_θ({D_i}) = L_θ'({D_i}), while C(θ') − C(θ) = Kb ≠ 0. Hence C_true is not structurally identifiable from timestamps alone. ■

*Remark.* If a wait interval involves active cognitive monitoring, that portion belongs to s_i (or is captured via A_t), not to η_i; the non-identifiability comes from unobserved decomposition, not from defining wait as zero cost.

**Corollary 1 (Minimal Auxiliary Observations).** To identify C_true, the minimal auxiliary set is O_aux ⊇ {A_t, q, scale}. With error-free A_t, s_i = ∫ A_t dt over turn i. MTE Level 2 supplies A_t (necessary); full identification of C_true additionally requires q (Levels 3–4), a declared scale, and Q_comp where task completion is ambiguous.

### 3.2 Asymptotic Bias of τ_E

**Proposition 1.** Under stationary ergodic inter-turn durations D_i = s_i + η_i with E[s] = s̄ and E[η] = ν < ∞:
lim_{K→∞} E[τ_E − C_true/K] = ν.
τ_E is consistent for mean engaged time per turn iff ν = 0. It fails when (i) E[η] = ∞, (ii) non-stationarity, or (iii) K is a cost-dependent stopping time.

### 3.3 Efficiency of τ_E as a Time Estimator (Conditional)

**Proposition 2.** Conditionally on D_i ~ Exp(μ) i.i.d., τ_E = t_span/K is MVUE of mean time per turn, attaining the Cramér–Rao bound Var(μ̂) ≥ μ²/K.

*Fence.* Human inter-turn durations are typically heavy-tailed (log-normal/Pareto); under those families the sample mean is not MVUE. Proposition 2 is a benchmark case only.

### 3.4 Fragmentation Inversion Theorem

**Theorem 2 (Fragmentation Inversion).** For t_active > 0 and a task partitioned into m turns with T_∅ = 0, τ_E(m) = t_active/m → 0 as m → ∞ even if C_true(m) is constant or increases with rework. τ_E is not a monotone human-cost metric under fragmentation. ■

### 3.5 Generalized Metric M* and Reduction to τ_E (Level 4 Theoretical)

M*(S) = [(t_active + α·t_wait)·(1 + β·(1 − q))] / (t_base + ε)

with α, β ≥ 0, scalar q ∈ (0,1], counterfactual baseline t_base, ε → 0⁺.

**Proposition 3 (Reduction).** Setting α = 0, β = 0, t_base + ε = T + T_∅, and t_active^trace = t_active yields M* = τ_E. Thus τ_E is the degenerate, quality-blind, turn-rate limit of M*. M* and Ω* are not computed on this pilot.

### 3.6 Prospective Causal Identification of t_base (Design Only)

> With N = 8 self-study sessions, no causal identification is claimed.

**Theorem 3 (Back-Door Design Condition).** Under SCM with V = {X (AI usage), T (time), Q (quality), C (cost)}, if pre-treatment covariates Z satisfy the back-door criterion relative to (X,T):
t_base := E[T_{X=0} | X=1] = ∫_Z E[T | X=0, Z=z] dP(Z=z | X=1).
Identification requires unconfoundedness and positivity. In practice X depends heavily on perceived task complexity and momentary user skill, which may be unobserved or nonlinear; therefore Manski bounds and Rosenbaum sensitivity bounds (Γ ≥ 1) are planned, and an RCT/crossover remains preferable.

### 3.7 Algorithmic Lower Bound (Modeling Assumption)

> Idealized bound: K(x|y) is uncomputable; L_θ(x|y) is a proxy; the complexity-to-cognitive-cost link is a modeling assumption, not a proven theorem.

**Theorem 4 (Algorithmic Lower Bound — Modeling Assumption).** Let task x have Kolmogorov complexity K(x) and AI output y have K(y|x). A human transducer H must supply a cognitive witness w such that M_H(y, w) = x*. Then
W_min(x,y) ≥ c·K(x|y) = c·(K(x) − I_K(x:y)) − O(1), c = η_H/κ_H > 0.
Since K is non-computable (Chaitin), use proxy K̂(x|y) via LLM cross-entropy L_θ(x|y) = −Σ log₂ P_θ(x_t | x_{<t}, y). Operationalizing x, y requires an explicit serialization and tokenization scheme; the witness w is a conceptual construct (minimal instructions/checks needed to resolve x given y), not a measured quantity in this pilot.

---

## 4. Results

### 4.1 Summary Table (Shares of t_active; pause/other excluded where zero)

| Session | Tool | Network | T | T_∅ | coverage | τ_E (s) | partial | Wait % | Review % | Compose % | Pause % / Other % |
|---------|------|---------|---|-----|----------|---------|---------|--------|----------|-----------|-------------------|
| 1 | Qwen | VPN | 1 | 0 | 1.00 | 30.8 | no | 41.0 | 13.0 | 46.0 | 0 / 0 |
| 2 | Qwen | VPN | 1 | 0 | 1.00 | 61.3 | no | 50.0 | 21.7 | 28.5 | 0 / 0 |
| 3 | Qwen | VPN | 2 | 0 | 1.00 | 119.5 | no | 25.2 | 51.0 | 23.7 | 0 / 0 |
| 4 | DeepSeek | Direct | 4 | 0 | 1.00 | 60.4 | no | 19.2 | 41.7 | 39.1 | 0 / 0 |
| 5 | DeepSeek | Direct | 1 | 0 | 1.00 | 31.1 | no | 18.3 | 31.5 | 50.2 | 0 / 0 |
| 6 | DeepSeek | Direct | 3 | 1 | 0.75 | 13.8 | yes | 11.4 | 13.0 | 75.5 | 0 / 0 |
| 7 | Gemini | VPN | 2 | 0 | 1.00 | 40.2 | no | 11.9 | 36.5 | 51.6 | 0 / 0 |
| 8 | Gemini | VPN | 1 | 0 | 1.00 | 34.6 | no | 52.0 | 13.8 | 34.1 | 0 / 0 |

*Note.* Rounding produces ±0.2% sums (e.g., S2 100.2%, S8 99.9%); rework = 0 and pause = 0 in these sessions. Session 6 shares from raw CSV.

### 4.2 Descriptive Statistics (N = 8)

| Metric | Mean | Median | Range |
|---|---|---|---|
| τ_E (s) | 49.0 | 37.4 | 13.8–119.5 |
| Wait % | 28.6 | 22.2 | 11.4–52.0 |
| Review % | 27.8 | 26.6 | 13.0–51.0 |
| Compose % | 43.6 | 42.6 | 23.7–75.5 |

By tool (mean τ_E): Qwen 70.5 s (n=3), DeepSeek 35.1 s (n=3), Gemini 37.4 s (n=2). Direct sessions: wait mean 16.3%; VPN sessions: wait mean 36.0% (confounded with tool identity).

### 4.3 Finding 1: No Single State Dominates
Aggregate shares: compose 43.6%, wait 28.6%, review 27.7%. Review is largest in 2/8 sessions (S3 51.0%, S4 41.7%). In those sessions the observation is qualitatively consistent with Mozannar et al. (CHI 2024) on VERIFYING dominance, but the pilot does not replicate that dominance in aggregate. High inter-session variance is the main descriptive result.

### 4.4 Finding 2: Network Infrastructure and Wait Share
VPN (n=5) wait mean 36.0% (11.9–52.0%); direct (n=3) 16.3% (11.4–19.2%). Confounded with tool identity and session length.

### 4.5 Finding 3: Illustrative Non-Identifiability (Sessions 7 vs 8)
Both Gemini/VPN, similar τ_E (40.2 s vs 34.6 s), opposite state distributions:
- S7: compose 51.6%, wait 11.9%, review 36.5%.
- S8: compose 34.1%, wait 52.0%, review 13.8%.
This is illustrative evidence consistent with Theorem 1: one ratio cannot distinguish high-wait/low-review from low-wait/high-review. Two sessions do not prove the theorem; they show the gap in practice. Level 2 state separation is theoretically required and empirically motivated.

### 4.6 Finding 4: Rework = 0 and ∅ in Practice
Rework was 0 in all 8 sessions (real zero: button actively not pressed). Session 6 has T_∅ = 1: coverage 0.75, τ_E 13.8 s, partial = yes; treating that turn as zero would have distorted the mean.

---

## 5. Limitations
1. **T inversion (Fragmentation):** low τ_E ≠ better AI (Theorem 2).
2. **Idle time:** tool has manual pause only; no automatic idle cap (Level 1 planned); protocol requires Pause for breaks > 5 min or flagging.
3. **Friction vs engagement:** not separated yet (Level 2).
4. **φ/ρ/δ:** no mathematical formula yet.
5. **Output quality:** not measured (Level 3/4); q not in pilot.
6. **Single participant (N=1).**
7. **Short sessions (1–4 min)** limit distributional claims.
8. **VPN confound** with tool identity.
9. **Timer imprecision** (manual taps, browser timers).
10. **Self-report bias** (participant = researcher).
11. **Non-identifiability of C_true** without A_t and q (Theorem 1, Corollary 1).
12. **Counterfactual baseline t_base** unobservable here; Theorem 3 is prospective design.
13. **Algorithmic bound is an assumption** with uncomputable K and proxy L_θ; witness w not operationalized empirically.
14. **Aggregate state shares do not show review dominance.**
15. **Agentic instability:** one prompt → N internal calls keeps T=1 while wait grows (Level 4 task-completion normalization).
16. **Multi-task sessions** not tested; session/task separation deferred.

---

## 6. Related Work
### 6.1 Time-on-Task and AI Productivity
Mozannar et al. (CHI 2024): CUPS taxonomy, verification dominant. METR (2025): 16 developers, 246 tasks, 19% slowdown vs 20% perceived speedup. MTE complements with lightweight session-level disclosure.
### 6.2 Human–AI Interaction Metrics
Ehsan's *Algorithmic Imprint* (FAccT 2022) and *Social Transparency* (CHI 2021): MTE draws conceptual inspiration and operationalizes insights at the session level; not an extension.
### 6.3 Identifiability and Causal Inference in HCI
Theorem 1 parallels system identification; Theorem 3 is a prospective back-door design, not a finding at N=8.
### 6.4 Observability Frameworks
MLflow profile v0.2; Langfuse/Laminar candidate targets.

---

## 7. Ethics and Privacy
- Only timings and button taps recorded; no prompt/response text.
- Data stays on device; manual export.
- Pseudonymous codes; self-study; MIT-licensed logger.

---

## 8. Data Availability
CSV exports in `data/`: `session_06_deepseek.csv`, `session_07_gemini.csv`, `session_08_gemini_vpn.csv`, etc. ∅ fields preserved, never imputed.

---

## 9. Use of AI
AI tools (Qwen, DeepSeek, Claude, Gemini) used for code drafting, translation, editorial assistance, and drafting mathematical derivations (Sections 3.1–3.7). All measurements, protocol decisions, interpretations and claims remain author responsibility; no AI is an author.

---

## 10. Future Work
- **Level 1:** idle cap, t_active, median turn time, coverage.
- **Level 2:** state separation into τ_friction (rework/wait) and τ_engagement (compose/review); supplies A_t (Corollary 1 necessary part).
- **Level 3:** quality factor q (self-report 1–5), τ_E,adjusted = τ_E / q; supplies q.
- **Level 4 (theoretical):** operationalize M* and Ω* = C_actual / W_min with proxies (L_θ, back-door t_base); address agentic instability via task-completion normalization; introduce "review tax" (human review minutes per 1,000 AI actions).
- **Prospective causal design:** pre-register covariates Z, crossover (VPN vs direct; tools separated), Manski/Rosenbaum bounds; no causal claim from N=8.
- **Multi-participant:** ≥ 10 sessions from ≥ 2 participants, cross-geography, ≥ 2 raters for inter-rater agreement.
- **Integration:** Langfuse, Laminar, MLflow trace feedback.

---

## 11. Conclusion
This N=1 pilot is not generalizability evidence; it tests operationalizability. MTE Logger v0.2 ran without errors across 8 sessions, 3 tools, mixed networks. The most informative result is negative: near-identical τ_E can hide opposite human experiences (S7 vs S8), matching Theorem 1 and motivating Level 2. Claims of review dominance are not supported in aggregate and are reported as such. Next steps: multi-participant validation, prospective causal design, Levels 1–4.

---

## Acknowledgments
Thanks to MLflow maintainer Haoji Tang for technical feedback (no endorsement implied); colleagues for informal critique.

## Conflict of Interest
None.

## Funding
No external funding.

## References
1. Mozannar et al. (2024). CHI 2024. arXiv:2210.14306.
2. Becker et al. (2025). METR. arXiv:2507.09089.
3. Ehsan et al. (2022). The Algorithmic Imprint. FAccT 2022.
4. Ehsan et al. (2021). Social Transparency. CHI 2021. DOI:10.1145/3411764.3445188.
5. Pearl (2009). Causality.
6. Cover & Thomas (2006). Elements of Information Theory.
7. Chaitin (1974). JACM 21(3), 403–424.
8. MTE Standard v1.0 — DOI:10.5281/zenodo.25091078.
9. MTE v1.1 — DOI:10.5281/zenodo.25159860.
10. MTE Logger v0.2 — GitHub.

## Appendix A: Tool
MTE Logger v0.2 — single-file HTML offline.
Run: https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
Source: https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

## Appendix B: Raw Data Columns
mte_logger_version, session_id, participant_code, tool, level, start, end, t_active_s, turns_recorded, turns_unrecorded, coverage, tau_E_s, tau_E_partial, median_turn_s, self_estimate_s, self_over_logged, idle_rule, method, compose_s, wait_s, review_s, rework_s, other_s, pause_s, rework_share_interpretive.

## Appendix C: Pilot Protocol
Open in Chrome (no Incognito); pseudonymous code; consent; start; natural order Prompt sent → Answer arrived → Reading/Fixing/Other; Pause for breaks; "I forgot a turn (∅)" if missed; End session; download summary + events CSVs.

## Appendix D: CSV Schema
t_active_s, turns_recorded (T), turns_unrecorded (T_∅), coverage, tau_E_s, tau_E_partial, median_turn_s, method (timer/estimated), idle_rule (manual pause only).