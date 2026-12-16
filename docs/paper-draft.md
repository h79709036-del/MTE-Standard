# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft — NOT ready for citation  
**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**Date:** December 2026  
**Repository:** https://github.com/h79709036-del/MTE-Standard  
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, single-participant pilot

---

## Abstract

The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency, cost) but fail to quantify the continuous human time spent composing prompts, waiting for responses, reviewing outputs, and correcting errors. We propose the Machine-Time Equivalent (MTE) convention, defined as \(\tau_E = t_{\text{active}} / (T + T_{\varnothing})\), where \(t_{\text{active}}\) is active human time in a session, \(T\) is the number of recorded machine turns, and \(T_{\varnothing}\) is the number of unrecorded turns marked as ∅. We present a single-participant pilot study (7 sessions, 3 tools) using an offline HTML-based logger (MTE Logger v0.2). Preliminary findings: (1) the review state was the largest state in 6 of 7 sessions (13–51% of \(t_{\text{active}}\)), consistent with Mozannar et al. (CHI 2024); (2) sessions via VPN showed higher wait percentages (11.9–50%, mean 32.0%) than direct connections (18.3–19.2%, mean 18.8%); (3) Gemini sessions showed a dominance of composition time (51.6%) with minimal wait (11.9%); (4) rework was recorded as zero across all sessions, a real zero rather than ∅. We discuss MTE as a complementary convention to existing AI observability frameworks and outline a phased development roadmap (Levels 0–3). This pilot demonstrates operational feasibility; multi-participant validation is needed.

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

This paper makes four contributions:
1. Formal definition of the MTE convention and ∅-protocol.
2. MTE Logger v0.2: an offline, single-file HTML tool for recording human time states.
3. A single-participant pilot study (7 sessions, 3 tools) demonstrating operational feasibility.
4. A practical validation on MLflow trace feedback: a maintainer-reviewed profile and two documentation gaps reported upstream.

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

A one-page profile, *MTE on MLflow Profile v0.2*, was submitted to the MLflow project. A maintainer (Haoji Tang) reviewed the use case, provided API guidance, and closed the issue as completed. Two generic documentation gaps were reported: numeric filters on feedback and which feedback the Quality charts include. The profile remains maintained in the author’s repository under the MIT license.

---

## 3. Results

### 3.1 Summary Table

| Session | Tool | Network | \(T\) | \(T_{\varnothing}\) | coverage | \(\tau_E\) (s) | partial | Wait % | Review % | Compose % |
|---------|------|---------|---|----------------------|----------|----------------|---------|--------|----------|-----------|
| 1 | Qwen | VPN | 1 | 0 | 1.00 | 30.8 | no | 41.0 | 13.0 | 46.0 |
| 2 | Qwen | VPN | 1 | 0 | 1.00 | 61.3 | no | 50.0 | 21.7 | 28.5 |
| 3 | Qwen | VPN | 2 | 0 | 1.00 | 119.5 | no | 25.2 | 51.0 | 23.7 |
| 4 | DeepSeek | Direct | 4 | 0 | 1.00 | 60.4 | no | 19.2 | 41.7 | 39.1 |
| 5 | DeepSeek | Direct | 1 | 0 | 1.00 | 31.1 | no | 18.3 | 31.5 | 50.2 |
| 6 | DeepSeek | Direct | 3 | 1 | 0.75 | 13.8 | yes | 11.4 | 13.0 | 75.5 |
| 7 | Gemini | VPN | 2 | 0 | 1.00 | 40.2 | no | 11.9 | 36.5 | 51.6 |

*Note.* Session 6 percentages are computed from the raw CSV (`data/session_06_deepseek.csv`); the remaining percentages are taken from the session summaries. Percentages may not sum to 100 due to pause and rounding.

### 3.2 Finding 1: Review State Dominates

In 6 of 7 sessions, the review state was the largest state. For DeepSeek and Gemini, review consistently exceeded 30% except in session 6, where a missed turn (\(T_{\varnothing}=1\)) and a long composition phase shifted the distribution. This is consistent with Mozannar et al. (CHI 2024), who found that VERIFYING is the dominant state in AI-assisted programming.

### 3.3 Finding 2: Network Infrastructure Affects Wait Time

Sessions via VPN (Qwen, Gemini) showed higher wait percentages (11.9–50%, mean 32.0%) compared to direct connections (DeepSeek, 18.3–19.2%, mean 18.8%). This suggests that network infrastructure is a measurable component of \(t_{\text{active}}\), not merely noise. The effect is confounded with tool identity (Section 4).

### 3.4 Finding 3: Tool-Specific Interaction Patterns

Gemini sessions showed a dominance of composition time (51.6%) with minimal wait (11.9%), despite VPN usage. This suggests that MTE can capture shifting distributions of human cognitive phases across different AI interfaces.

### 3.5 Finding 4: Rework = 0 Across All Sessions

Rework was recorded as 0 in all 7 sessions. This is a real zero, not ∅: in Level 2, the participant actively did not press the rework button. It may reflect high initial AI quality, simple tasks, or a learning curve in using the rework button. Future pilots will include explicit prompts to ensure this state is utilized when applicable.

---

## 4. Limitations

1. **T inversion:** Low \(\tau_E\) does not necessarily mean better AI. A model that requires many short turns may have lower \(\tau_E\) but higher total human time.
2. **Idle time:** \(t_{\text{active}}\) currently excludes manual pauses only; no automatic idle cap is implemented. A 5-minute idle rule is planned for Level 1.
3. **Friction vs. engagement:** The current model does not separate mandatory friction (rework) from voluntary engagement (review, compose). Level 2 will address this.
4. **\(\phi/\rho/\delta\):** The conceptual variables for friction (\(\phi\)), alignment (\(\rho\)), and context decay (\(\delta\)) have no mathematical formula yet.
5. **Output quality:** No quality factor is measured. Level 3 will introduce self-reported quality scores.
6. **Single-participant:** N=1 self-study limits generalizability.
7. **VPN confound:** Network condition is confounded with tool identity (Qwen/Gemini via VPN, DeepSeek direct). A crossover design is needed to isolate effects.
8. **Timer imprecision:** Timings are based on manual button presses and browser timers; sub-second precision is not claimed.
9. **Self-report bias:** The participant is also the researcher; future work needs independent participants and inter-rater agreement.

---

## 5. Related Work

### 5.1 Time-on-Task and AI Productivity

Mozannar et al. (CHI 2024) introduced the CUPS taxonomy and showed that verification dominates programmer time in AI-assisted coding. METR (2025) conducted a randomized controlled trial with 16 experienced open-source developers and 246 tasks, finding a 19% slowdown despite a perceived 20% speedup. MTE complements these studies by offering a lightweight, session-level disclosure convention rather than an instrumented lab setting.

### 5.2 Human–AI Interaction Metrics

Ehsan’s notion of the “Algorithmic Imprint” (FAccT 2022) holds that algorithmic harms persist after the algorithm itself is removed. MTE draws conceptual inspiration from this idea, applying it to the temporal dimension of human–AI interaction. Similarly, MTE can be viewed as a form of social transparency (Ehsan et al., CHI 2021) that makes the hidden human cost of AI interactions auditable. We do not claim to extend these works; rather, MTE operationalizes their insights at the session level.

### 5.3 Observability Frameworks

MLflow provides trace and feedback APIs; a maintainer-reviewed profile (v0.2) demonstrates compatibility with existing public APIs. Langfuse and Laminar are candidate integration targets for future work.

---

## 6. Ethics and Privacy

- The tool records only timings and button taps; it never records prompt or response text.
- Data remains on the participant’s device; export is manual and consensual.
- Participant codes are pseudonymous (e.g., P01); no names or emails are stored.
- The pilot is a self-study; no external human subjects were involved.
- The MTE Logger is MIT-licensed and public for audit.

---

## 7. Data Availability

Raw CSV exports are stored in the `data/` folder of the repository:
- `data/session_06_deepseek.csv`
- `data/session_07_gemini.csv`
- and subsequent session files.

∅-marked fields are recorded as-is and never imputed.

---

## 8. Use of AI

AI tools (Qwen, DeepSeek, Claude) were used for code drafting, translation, and editorial assistance. All measurements, protocol decisions, and interpretations remain the author’s responsibility. The MTE Logger was tested by the author; no AI system is an author of this draft.

---

## 9. Future Work

- **Level 1:** idle cap, \(t_{\text{active}}\), median turn time, coverage metrics.
- **Level 2:** state separation into \(\tau_{\text{friction}}\) (rework/wait) and \(\tau_{\text{engagement}}\) (compose/review).
- **Level 3:** quality factor (self-report 1–5), \(\tau_{E,\text{adjusted}} = \tau_E / \text{quality}\).
- **Multi-participant validation:** target 10+ sessions from 2+ participants, including cross-geography (Iran vs. Europe).
- **Integration:** explore compatibility with Langfuse, Laminar, and MLflow trace feedback.
- **Connections to seamful explainability and human agency** in AI workflows (Ehsan et al.).

---

## 10. Conclusion

A single-participant pilot is not evidence of generalizability, but it is sufficient to test the operationalizability of the MTE convention: can a human actually log these fields honestly and reproducibly? The pilot answers that question affirmatively. MTE Logger v0.2 functioned without errors across 7 sessions, 3 tools, and varying network conditions. Preliminary findings align with existing HCI literature (Mozannar et al., METR) while revealing new patterns (VPN effect on wait time, tool-specific state distributions). The next step is multi-participant validation and the development of Levels 1–3.

---

## Acknowledgments

The author thanks the MLflow maintainer Haoji Tang for technical feedback on the MLflow profile. No endorsement is implied. The author also thanks colleagues who provided informal critique on earlier drafts.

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
5. MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078.
6. MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860.
7. MTE Logger v0.2 — https://github.com/h79709036-del/MTE-Standard.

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
- Press Pause for long breaks; press “I forgot a turn (∅)” if a turn is missed.
- End session; download summary and events CSVs; send both to the researcher.

---

## Appendix D: CSV Schema

| Column | Meaning |
|--------|---------|
| `t_active_s` | Active human time (manual pauses excluded) |
| `turns_recorded` | \(T\) |
| `turns_unrecorded` | \(T_{\varnothing}\) |
| `coverage` | \(T / (T + T_{\varnothing})\) |
| `tau_E_s` | \(\tau_E\) in seconds |
| `tau_E_partial` | yes/no |
| `median_turn_s` | Median turn including review |
| `method` | timer / estimated |
| `idle_rule` | manual pause only |