# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft — NOT ready for citation  
**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**Date:** December 2026  
**Repository:** https://github.com/h79709036-del/MTE-Standard  
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, single-participant pilot, cognitive cost identifiability

---

## Abstract

The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency, cost) but fail to quantify the continuous human time spent composing prompts, waiting for responses, reviewing outputs, and correcting errors. We propose the Machine-Time Equivalent (MTE) convention, defined as \(\tau_E = t_{\text{active}} / (T + T_{\varnothing})\), where \(t_{\text{active}}\) is active human time in a session, \(T\) is the number of recorded machine turns, and \(T_{\varnothing}\) is the number of unrecorded turns marked as ∅. We present a single-participant pilot study (8 sessions, 3 tools) using an offline HTML-based logger (MTE Logger v0.2). Preliminary findings: (1) the review state was the largest state in 6 of 8 sessions (13–51% of \(t_{\text{active}}\)), consistent with Mozannar et al. (CHI 2024); (2) sessions via VPN showed higher wait percentages (11.9–52%, mean 33.5%) than direct connections (11.4–19.2%, mean 16.3%); (3) Gemini sessions exhibited high inter-session variance in state distribution (Session 7: 51.6% compose, 11.9% wait; Session 8: 34.1% compose, 52.0% wait), demonstrating that \(\tau_E\) alone is insufficient to characterize human experience; (4) rework was recorded as zero across all sessions, a real zero rather than ∅. We formalize the Non-Identifiability Theorem: true cognitive cost \(C_{\text{true}}\) is not structurally identifiable from timestamp telemetry \(\mathcal{T}\) alone, requiring auxiliary activity indicators \(A_t\) (realized in MTE Level 2). We discuss MTE as a complementary convention to existing AI observability frameworks and outline a phased development roadmap (Levels 0–4). This pilot demonstrates operational feasibility; multi-participant validation is needed.

---

## 1. Introduction

### 1.1 The Measurement Gap

Human–AI interaction is currently measured almost exclusively through machine-side metrics: latency, throughput, token cost, and time-to-first-token. These metrics are essential for engineering, but they leave a critical layer unrecorded — the continuous human time spent in the loop. We denote this unrecorded layer as ∅ (unrecorded, not zero).

### 1.2 Why Current Benchmarks Miss Human Friction

Recent work has begun to challenge the assumption that faster AI means more productive humans. METR (2025) found that experienced developers using AI were 19% slower, not faster, despite feeling more productive. Mozannar et al. (CHI 2024) showed that programmers spend a dominant share of their time verifying AI suggestions, not writing code. Yet no standardized session-level convention exists to capture this human time alongside machine turns.

### 1.3 The MTE Proposal

We propose the Machine-Time Equivalent (MTE) convention:

\[
\tau_E = \frac{t_{\text{active}}}{T + T_{\varnothing}}
\]

where \(t_{\text{active}}\) is active human time from session start to end (manual pauses excluded), \(T\) is the number of recorded machine turns, and \(T_{\varnothing}\) is the number of unrecorded turns. The convention includes a strict ∅-protocol: unrecorded data is never silently converted to zero.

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
| \(t_{\text{active}}\) | Active human time in seconds, from session start to end, excluding manual pauses |
| \(T\) | Number of discrete recorded machine turns (completed prompt–response cycles) |
| \(T_{\varnothing}\) | Number of unrecorded turns (marked as ∅) |
| \(\tau_E\) | Carrier span ratio: \(\tau_E = t_{\text{active}} / (T + T_{\varnothing})\) |
| ∅ | Explicit marker for unrecorded or missing data (never = 0.0) |
| coverage | Ratio of recorded turns to total turns: \(T / (T + T_{\varnothing})\) |
| partial | Flag indicating \(T_{\varnothing} > 0\); \(\tau_E\) is then an underestimate |
| \(A_t\) | Activity indicator (compose, wait, review, rework, other) — Level 2 |
| \(C_{\text{true}}\) | True cognitive cost (latent, unobservable from \(\mathcal{T}\) alone) |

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

**Theorem 1 (Non-Identifiability of \(C_{\text{true}}\) from \(\mathcal{T}\)).** Let a session consist of \(K\) turns with observed durations \(D_i = s_i + \eta_i\), where \(s_i \ge 0\) is engaged (cognitive) time and \(\eta_i \ge 0\) is idle/wait time. The telemetry \(\mathcal{T} = \{D_i\}_{i=1}^K\) alone does not uniquely identify the true cognitive cost \(C_{\text{true}} = \sum_{i=1}^K s_i\).

*Proof.* Consider two parameterizations: \(\vartheta = (s_{1:K}, F_\eta = \delta_b)\) and \(\vartheta' = (s_i + b, F_\eta = \delta_0)\) for any \(b > 0\). Both yield identical observed durations \(D_i = s_i + b\) almost surely, hence \(\mathcal{L}_\vartheta(\mathcal{T}) = \mathcal{L}_{\vartheta'}(\mathcal{T})\), while \(C(\vartheta') - C(\vartheta) = Kb \ne 0\). Therefore, \(C_{\text{true}}\) is not structurally identifiable from \(\mathcal{T}\) alone. \(\blacksquare\)

**Corollary 1 (Minimal Auxiliary Observations).** To identify \(C_{\text{true}}\), the minimal auxiliary observation set is \(\mathcal{O}_{\text{aux}} \supseteq \{A_t, Q, \text{scale}\}\), where \(A_t \in \{0,1\}\) is an activity indicator (engaged or not), \(Q\) is a completion indicator, and "scale" is a declared normalization. If \(A_t\) is observed without error, then \(s_i = \int A_t \, dt\) over turn \(i\), and \(C_{\text{true}}\) is measured directly.

### 3.2 Asymptotic Bias of \(\tau_E\)

**Proposition 1.** Under stationary ergodic inter-turn durations \(D_i = c_i + \eta_i\) with \(\mathbb{E}[c] = \bar{c}\) and \(\mathbb{E}[\eta] = \nu < \infty\), the estimator \(\hat{C}_\tau\) implied by \(\tau_E\) satisfies:

\[
\lim_{K \to \infty} \mathbb{E}[\hat{C}_\tau - C_{\text{true}}/K] = \nu
\]

That is, \(\tau_E\) is consistent for mean engaged time per turn if and only if \(\nu = 0\) (i.e., \(t_{\text{span}}\) contains no idle or machine-wait time). \(\tau_E\) fails catastrophically when: (i) \(\mathbb{E}[\eta] = \infty\) (e.g., Pareto tail with index \(\le 1\)); (ii) the process is non-stationary; (iii) \(K\) is a stopping time dependent on cost.

### 3.3 Efficiency of \(\tau_E\) as a Time Estimator

**Proposition 2.** Under the assumption that inter-turn durations \(D_i \sim \text{Exp}(\mu)\) i.i.d., \(\tau_E = t_{\text{span}}/K\) is the Minimum Variance Unbiased Estimator (MVUE) of the mean time per turn, attaining the Cramér-Rao Lower Bound \(\text{Var}(\tilde{\mu}) \ge \mu^2/K\). Thus, \(\tau_E\) is statistically optimal for estimating *time*, but invalid as an estimator of *cognitive cost* without \(A_t\) and \(Q\).

### 3.4 The Fragmentation Inversion Theorem

**Theorem 2 (Fragmentation Inversion of \(\tau_E\)).** Let a session have total active human time \(t_{\text{active}} > 0\), quality \(q \in (0,1]\), and baseline cost \(t_{\text{base}} > 0\). Suppose a task is partitioned into \(m \in \mathbb{N}_{\ge 1}\) turns with \(T_\varnothing = 0\). Then \(\tau_E(m) = t_{\text{active}} / m\) satisfies \(\lim_{m \to \infty} \tau_E(m) = 0\) even as true human cost \(C_{\text{true}}(m)\) is constant or increases with rework. Furthermore, for any two sessions \(S_1, S_2\) with equal \(t_{\text{active}}\) and equal turn count \(m\), \(\tau_E(S_1) = \tau_E(S_2)\) identically, whereas a quality-sensitive metric \(M^*\) satisfies \(M^*(S_1) \ne M^*(S_2)\) whenever \(q_1 \ne q_2\) or \((t_{\text{base},1}, t_{\text{wait},1}) \ne (t_{\text{base},2}, t_{\text{wait},2})\). Hence \(\tau_E\) cannot serve as a monotone human-cost metric under turn fragmentation or quality variation. \(\blacksquare\)

### 3.5 The Generalized Metric \(M^*\) and its Reduction to \(\tau_E\)

The macroscopic metric \(M^*\) resolves fragmentation and incorporates quality:

\[
M^*(S) = \frac{(t_{\text{active}}^{\text{trace}} + \alpha \cdot t_{\text{wait}}) \cdot (1 + \beta \cdot (1 - q))}{t_{\text{base}} + \varepsilon}
\]

where \(\alpha, \beta \in \mathbb{R}_{\ge 0}\), \(q \in (0,1]\) is accepted output quality, \(t_{\text{base}}\) is the counterfactual baseline human time for the task without AI, and \(\varepsilon \to 0^+\).

**Proposition 3 (Reduction to \(\tau_E\)).** Setting \(\alpha = 0\), \(\beta = 0\) (no quality variation), \(t_{\text{base}} + \varepsilon = T + T_\varnothing\) (unit baseline per turn), and \(t_{\text{active}}^{\text{trace}} = t_{\text{active}}\) (single-cycle, unclipped active time in chat mode):

\[
M^*\big|_{\alpha=0, \beta=0, t_{\text{base}}+\varepsilon = T+T_\varnothing, t_{\text{active}}^{\text{trace}} = t_{\text{active}}} = \frac{t_{\text{active}}}{T + T_\varnothing} = \tau_E
\]

Thus \(\tau_E\) is the degenerate, unnormalized, quality-blind, turn-rate limit of \(M^*\).

### 3.6 Causal Identification of the Counterfactual Baseline \(t_{\text{base}}\)

Since forcing a human to perform complex tasks without AI to measure \(t_{\text{base}}\) is ethically and practically infeasible, we derive the identification condition using Pearl's Do-Calculus.

**Theorem 3 (Back-Door Identification of \(t_{\text{base}}\)).** Under the Structural Causal Model \(\mathcal{