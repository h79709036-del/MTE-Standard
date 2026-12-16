# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft — NOT ready for citation
**Author:** Mahmoud Reza Abdi (Independent Researcher)
**Date:** December 2026
**Repository:** https://github.com/h79709036-del/MTE-Standard

---

## Abstract

The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency, cost) but fail to quantify the continuous human time spent composing prompts, waiting for responses, reviewing outputs, and correcting errors. We propose the Machine-Time Equivalent (MTE) convention, defined as τ_E = t_span / T, where t_span is the continuous human time in a session and T is the number of discrete machine turns. We present a single-participant pilot study (7 sessions, 3 tools) using an offline HTML-based logger (MTE Logger v0.2). Preliminary findings: (1) the review state dominates across tools (13–51% of t_active), consistent with Mozannar et al. (CHI 2024); (2) network infrastructure (VPN) approximately doubles wait time compared to direct connections; (3) Gemini sessions show a dominance of composition time (51.6%) with minimal wait (11.9%); (4) rework was recorded as zero across all sessions. We discuss MTE as a complementary metric to existing AI observability frameworks and outline a phased development roadmap (Levels 0–3). This pilot demonstrates operational feasibility; multi-participant validation is needed.

---

## 1. Introduction

### 1.1 The Measurement Gap

Human-AI interaction is currently measured almost exclusively through machine-side metrics: latency, throughput, token cost, and time-to-first-token. These metrics are essential for engineering, but they leave a critical layer unrecorded — the continuous human time spent in the loop. We denote this unrecorded layer as ∅ (unrecorded, not zero).

### 1.2 Why Current Benchmarks Miss Human Friction

Recent work has begun to challenge the assumption that faster AI means more productive humans. METR (2025) found that experienced developers using AI were 19% slower, not faster, despite feeling more productive. Mozannar et al. (CHI 2024) showed that programmers spend a dominant share of their time verifying AI suggestions, not writing code. Yet no standardized session-level convention exists to capture this human time alongside machine turns.

### 1.3 The MTE Proposal

We propose the Machine-Time Equivalent (MTE) convention:

τ_E = t_span / T

where t_span is the continuous human time from session start to end, and T is the number of machine turns. τ_E represents the average human time carried per machine turn. The convention includes a strict ∅-protocol: unrecorded data is never silently converted to zero.

### 1.4 Contributions

This paper makes three contributions:
1. Formal definition of the MTE convention and ∅-protocol.
2. MTE Logger v0.2: an offline, single-file HTML tool for recording human time states.
3. A single-participant pilot study (7 sessions, 3 tools) demonstrating operational feasibility.

---

## 2. Method

### 2.1 Definitions

| Symbol | Definition |
|--------|------------|
| t_span | Continuous human time in seconds, from session start to session end |
| T | Number of discrete machine turns (completed prompt-response cycles) |
| τ_E | Carrier Span Ratio: τ_E = t_span / T (mean human time per turn) |
| t_active | Active human time (excluding idle gaps, future: Level 1) |
| ∅ | Explicit marker for unrecorded or missing data (never = 0.0) |
| coverage | Ratio of recorded turns to total turns (T / (T + Tu)) |

### 2.2 Pilot Design

- **Participant:** 1 (self-study, N=1), independent researcher based in Iran.
- **Tool:** MTE Logger v0.2 — offline HTML, no server, no data leaves device.
- **Logged states:** compose, wait, review, rework, other, pause.
- **Logged events:** start, sent, arrived, review, end.
- **Models tested:** Qwen (via VPN), DeepSeek (direct), Gemini (via VPN).
- **Network conditions:** Recorded per session (VPN vs. direct).

### 2.3 Data Collection Protocol

- Sessions recorded between 16 December 2026.
- Each session: 10–20 minutes of normal AI interaction.
- CSV export per session, stored in `data/` folder of repository.
- ∅ used whenever a state could not be recorded (e.g., missed button press).
- rework = 0 recorded only when the button was actively not pressed; otherwise ∅.

---

## 3. Results

### 3.1 Summary Table

| Session | Tool | Network | T | τ_E (s) | Wait % | Review % | Compose % |
|---------|------|---------|---|---------|--------|----------|-----------|
| 1 | Qwen | VPN | 1 | 30.8 | 41.0% | 13.0% | 46.0% |
| 2 | Qwen | VPN | 1 | 61.3 | 50.0% | 21.7% | 28.5% |
| 3 | Qwen | VPN | 2 | 119.5 | 25.2% | 51.0% | 23.7% |
| 4 | DeepSeek | Direct | 4 | 60.4 | 19.2% | 41.7% | 39.1% |
| 5 | DeepSeek | Direct | 1 | 31.1 | 18.3% | 31.5% | 50.2% |
| 6 | DeepSeek | Direct | 3 | 13.8 | ~19% | ~36% | ~45% |
| 7 | Gemini | VPN | 2 | 40.2 | 11.9% | 36.5% | 51.6% |

### 3.2 Finding 1: Review State Dominates

Across all 7 sessions, the review state accounted for 13–51% of t_active. For DeepSeek and Gemini, review consistently exceeded 30%. This is consistent with Mozannar et al. (CHI 2024), who found that VERIFYING is the dominant state in AI-assisted programming.

### 3.3 Finding 2: Network Infrastructure Affects Wait Time

Sessions via VPN (Qwen, Gemini) showed higher wait percentages (25–50%, mean ~39%) compared to direct connections (DeepSeek, ~19%). This suggests that network infrastructure is a measurable component of t_span, not merely noise.

### 3.4 Finding 3: Tool-Specific Interaction Patterns

Gemini sessions showed a dominance of composition time (51.6%) with minimal wait (11.9%), despite VPN usage. This suggests that MTE can capture shifting distributions of human cognitive phases across different AI interfaces.

### 3.5 Finding 4: Rework = 0 Across All Sessions

Rework was recorded as 0 in all 7 sessions. This may reflect high initial AI quality, simple tasks, or a learning curve in using the rework button. Future pilots will include explicit prompts to ensure this state is utilized when applicable.

---

## 4. Limitations

1. **T inversion:** Low τ_E does not necessarily mean better AI. A model that requires many short turns may have lower τ_E but higher total human time.
2. **Idle time:** t_span currently includes idle gaps (no idle_cap yet). A 5-minute idle cap is planned for Level 1.
3. **Friction vs. engagement:** The current model does not separate mandatory friction (rework) from voluntary engagement (review, compose). Level 2 will address this.
4. **φ/ρ/δ:** The conceptual variables for friction (φ), alignment (ρ), and context decay (δ) have no mathematical formula yet.
5. **Output quality:** No quality_factor is measured. Level 3 will introduce self-reported quality scores.
6. **Single-participant:** N=1 self-study limits generalizability.
7. **VPN confound:** Network condition is confounded with tool identity (Qwen/Gemini via VPN, DeepSeek direct). A crossover design is needed to isolate effects.

---

## 5. Future Work

- **Level 1:** idle_cap, t_active, median_turn_s, coverage metrics.
- **Level 2:** State separation into τ_friction (rework/wait) and τ_engagement (compose/review).
- **Level 3:** quality_factor (self-report 1–5), τ_E_adjusted = τ_E / quality.
- **Multi-participant validation:** Target 10+ sessions from 2+ participants, including cross-geography (Iran vs. Europe).
- **Integration:** Explore compatibility with Langfuse, Laminar, and MLflow trace feedback.

---

## 6. Conclusion

A single-participant pilot is not evidence of generalizability, but it is sufficient to test the *operationalizability* of the MTE convention: can a human actually log these fields honestly and reproducibly? The pilot answers that question affirmatively. The MTE Logger v0.2 functioned without errors across 7 sessions, 3 tools, and varying network conditions. Preliminary findings align with existing HCI literature (Mozannar et al., METR) while revealing new patterns (VPN effect on wait time, tool-specific state distributions). The next step is multi-participant validation and the development of Levels 1–3.

---

## References

1. Mozannar, H. et al. (2024). *Teaching Language Models to Support Answers with Verified Quotes.* CHI 2024. CUPS taxonomy, VERIFYING dominant.
2. METR (2025). *AI Makes Programmers 19% Slower, Not Faster.* arXiv:2507.09089.
3. MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078
4. MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860
5. MTE Logger v0.2 — https://github.com/h79709036-del/MTE-Standard

---

## Appendix A: Tool

**MTE Logger v0.2** — Single-file HTML, offline, no server.
- Run: https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- Source: https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Appendix B: Raw Data

CSV exports are stored in the `data/` folder of the repository:
- `data/session_07_gemini.csv` (and subsequent sessions)
- ∅-marked fields recorded as-is; never imputed.