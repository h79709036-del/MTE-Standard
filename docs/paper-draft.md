# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft v2.5 — NOT ready for citation  
**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**Date:** December 2026  
**Repository:** https://github.com/h79709036-del/MTE-Standard  
**Companion theory appendix:** docs/theory-appendix.md  
**Locked prior draft:** Release paper-v2.3-draft  
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, single-participant pilot, cognitive cost identifiability

**Changes v2.4 → v2.5:**
- **C1** — Section 1.3: added sentence clarifying that the Level 1 formulation (τ_E = t_active / (T + T_∅)) extends the Level 0 formulation (τ_E = t_span / T) in [5,6]; [5,6] retained as the historical reference.
- **C2** — Abstract (Finding 3): "nearly identical" replaced by "comparable", with band context (35–40 s) and full-session range (13.8–119.5 s).
- **C3** — Table 4.1 Note: added n=7 mean (54.0 s) and median (40.2 s) across complete sessions, and clarified that the 13.8–119.5 s range includes Session 6 (partial).
- **M1** — References 8–12 replaced with verified author lists.
- **M2** — Symbol Table: added "scale" definition.
- **M4** — Section 6.2 point (i): "not" → "complementary to".
- **M3** — Section 6.4: cross-reference to Theorems 2/3/4 flagged as `[verify against docs/theory-appendix.md]`; pending confirmation before submission.

---

## Abstract

Large Language Model (LLM) workflows are measured mainly on machine-side efficiency (tokens/sec, latency, cost), leaving the continuous human time spent composing prompts, waiting, reviewing outputs, and correcting errors largely unrecorded. We define the Machine-Time Equivalent (MTE) convention, τ_E = t_active / (T + T_∅), where t_active is active human time in a session, T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns marked as ∅ (unrecorded, not zero).

We formalize a Non-Identifiability Theorem: true cognitive cost C_true is not structurally identifiable from timestamp telemetry alone; additional observations are required, with activity indicators A_t (MTE Level 2) supplying the minimal necessary part. We present a single-participant pilot (8 sessions, 3 tools, MTE Logger v0.2, offline single-file HTML).

Central illustrative evidence: two Gemini/VPN sessions with comparable τ_E (40.2 s vs 34.6 s; both within a 35–40 s band, well inside the session range 13.8–119.5 s) show inverted state distributions (Session 7: 51.6% compose / 11.9% wait / 36.5% review; Session 8: 34.1% compose / 52.0% wait / 13.8% review). One ratio hides opposite human experiences, which is the non-identifiability gap in practice.

Further observations: aggregate state shares are compose 43.6%, wait 28.6%, review 27.8%; no single state dominates, and review is largest in 2/8 sessions. Rework was recorded as a real zero (not ∅) across all sessions. Network condition and tool identity are confounded in this pilot, so no tool or network effect is claimed. Heavier theoretical constructs (fragmentation inversion, generalized metric M*, Ω*, prospective causal baseline, algorithmic lower bound) are fenced in the companion theory appendix and are not validated here. This is an operational feasibility pilot; multi-participant validation is required.

---

## 1. Introduction

### 1.1 The Measurement Gap

Human–AI interaction is currently measured mostly through machine-side metrics: latency, throughput, token cost, and time-to-first-token. These metrics are essential for engineering but leave a critical layer unrecorded — the continuous human time spent in the loop. We denote this unrecorded layer as ∅ (unrecorded, not zero).

### 1.2 Why Current Benchmarks Miss Human Friction

METR (2025) found that experienced developers using AI were 19% slower, not faster, despite feeling more productive. Mozannar et al. (CHI 2024) showed that programmers spend a substantial share of their time verifying AI suggestions rather than writing code. Recent studies extend this picture: arXiv:2605.23177 (N=1237) finds no difference in actual completion time between independent and AI-assisted tasks, while participants predict AI to be substantially faster — subjective effort dissociates from measured time. arXiv:2607.01904 (802 developers, 196,212 pull requests) reports that AI doubled PR throughput, but reviewer load per PR also doubled and automated review overtook human review — the adoption cost fell on review, not on generation. Yet no standardized session-level convention exists to capture this human time alongside machine turns.

### 1.3 The MTE Proposal

τ_E = t_active / (T + T_∅)

where t_active is active human time from session start to end (manual pauses excluded), T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns. The convention includes a strict ∅-protocol: unrecorded data is never silently converted to zero.

The Level 0 formulation τ_E = t_span / T in [5,6] is extended here by idle exclusion and ∅-marking; [5,6] are retained as the historical reference.

### 1.4 Contributions

1. Formal definition of the MTE convention and the ∅-protocol.
2. MTE Logger v0.2: an offline, single-file HTML tool for recording human time states.
3. A single-participant pilot (8 sessions, 3 tools) demonstrating operational feasibility.
4. Formalization of the Non-Identifiability Theorem and the minimal auxiliary observations required for C_true.

*Practical engagement with MLflow is reported separately as a field note and is not a scientific contribution or endorsement (see Acknowledgments).*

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
| scale | Declared unit / anchor for quality normalization (e.g., quality score range) | 3–4 |
| C_true | True cognitive cost = Σ s_i | latent |

Level 0: τ_E, T, T_∅, ∅, coverage. Level 1: t_active, idle rule, coverage. Level 2: activity indicator A_t. Level 3–4: quality q, completion Q_comp, and theoretical constructs in the appendix.

### 2.2 Pilot Design

- Participant: 1 (self-study, N=1), independent researcher in Iran.
- Tool: MTE Logger v0.2 — offline HTML, no server, no data leaves device.
- Logged states: compose, wait, review, rework, other, pause (Level 2).
- Logged events: start, sent, arrived, review, end.
- Models tested: Qwen (VPN), DeepSeek (direct), Gemini (VPN).
- Network condition recorded per session.

### 2.3 Data Collection Protocol and Session Boundaries

- Sessions recorded 16 December 2026; each 1–4 minutes of single-task interaction.
- CSV export per session stored in data/.
- ∅ used whenever a state could not be recorded.
- rework = 0 recorded only when actively not pressed; otherwise ∅.
- Idle rule (protocol): long breaks require manual Pause; if a gap > 5 minutes occurs without Pause, the session is flagged or excluded, not silently imputed.
- Tool implementation: idle_rule = manual pause only; no automatic idle cap exists yet (planned Level 1).
- Multi-task sessions: not present in this pilot; future versions separate session_id and task_id.

### 2.4 Analysis Scope

The pilot reports descriptive statistics only. Because network condition and tool identity are confounded, no tool-level or network-level effect is estimated. The pair Sessions 7 and 8 is used as an illustrative within-tool/within-network contrast, not as proof of a theorem.

---

## 3. Non-Identifiability of Cognitive Cost

### 3.1 The Non-Identifiability Theorem

**Theorem 1 (Non-Identifiability of C_true from timestamps).** Let a session consist of K turns with observed durations D_i = s_i + η_i, where s_i ≥ 0 is engaged cognitive time and η_i ≥ 0 is non-cognitive idle/wait time. Define C_true = Σ_{i=1}^K s_i. The telemetry {D_i} alone does not uniquely identify C_true.

*Proof.* Consider θ = (s_{1:K}, F_η = δ_b) and θ' = (s_{1:K}+b, F_η = δ_0) for any b > 0. Both give D_i = s_i + b almost surely, so L_θ({D_i}) = L_θ'({D_i}), while C(θ') − C(θ) = Kb ≠ 0. Hence C_true is not structurally identifiable from timestamps alone. ■

*Remark.* If a wait interval involves active cognitive monitoring, that portion belongs to s_i (or is captured via A_t), not to η_i; the non-identifiability comes from unobserved decomposition, not from defining wait as zero cost.

**Corollary 1 (Minimal Auxiliary Observations).** To identify C_true, the minimal auxiliary set is O_aux ⊇ {A_t, q, scale}. With error-free A_t, s_i = ∫ A_t dt over turn i. MTE Level 2 supplies A_t (necessary); full identification of C_true additionally requires q (Levels 3–4), a declared scale, and Q_comp where task completion is ambiguous.

---

## 4. Results

### 4.1 Summary Table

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

*Note.* Rounding produces ±0.2% sums (e.g., S2 100.2%, S8 99.9%); rework = 0 and pause = 0 in these sessions. Session 6 shares from raw CSV. Session 6 is partial (coverage = 0.75, T_∅ = 1). Mean τ_E across complete sessions only (n=7): 54.0 s; median: 40.2 s. The range 13.8–119.5 s includes Session 6 (partial); the n=7 mean and median exclude it.

### 4.2 Descriptive Statistics (N = 8)

| Metric | Mean | Median | Range |
|---|---|---|---|
| τ_E (s) | 49.0 | 37.4 | 13.8–119.5 |
| Wait % | 28.6 | 22.2 | 11.4–52.0 |
| Review % | 27.8 | 26.6 | 13.0–51.0 |
| Compose % | 43.6 | 42.6 | 23.7–75.5 |

### 4.3 Finding 1: No Single State Dominates

Aggregate shares: compose 43.6%, wait 28.6%, review 27.8%. Review is largest in 2/8 sessions (S3 51.0%, S4 41.7%). In those sessions the observation is qualitatively consistent with Mozannar et al. (CHI 2024) on VERIFYING dominance, but the pilot does not replicate that dominance in aggregate. High inter-session variance is the main descriptive result.

### 4.4 Finding 2: Network and Tool Are Confounded

Sessions via VPN (Qwen, Gemini; n=5) show mean wait share 36.0% (range 11.9–52.0%); direct sessions (DeepSeek; n=3) show mean 16.3% (range 11.4–19.2%). Because tool identity and network condition are perfectly confounded, these differences are not interpretable as a network effect or a tool effect. No causal claim is made.

### 4.5 Finding 3: Illustrative Non-Identifiability (Sessions 7 vs 8)

Sessions 7 and 8 both used Gemini via VPN, with comparable τ_E (40.2 s vs 34.6 s), yet opposite state distributions:

- Session 7: compose 51.6%, wait 11.9%, review 36.5% — fast responses; time spent composing and reviewing.
- Session 8: compose 34.1%, wait 52.0%, review 13.8% — slow responses; time spent waiting, little review.

This pair is illustrative evidence consistent with Theorem 1: a single ratio cannot distinguish a high-wait/low-review experience from a low-wait/high-review one. Two sessions from one participant do not establish the theorem; they show the non-identifiability gap occurring in practice. State separation (Level 2) is therefore both theoretically required and empirically motivated. This is the same dissociation recently formalized by arXiv:2609.21117 as P_z = z(Q) − z(C): identical quality can require different cost, and outcome-level ratings alone cannot distinguish productive from costly collaboration.

### 4.6 Finding 4: Rework = 0 and ∅ in Practice

Rework was recorded as 0 in all 8 sessions (a real zero: the button was actively not pressed). Session 6 has T_∅ = 1: coverage 0.75, τ_E 13.8 s, partial = yes. Treating that turn as zero would have distorted the mean human time per turn; the ∅ protocol prevented that.

---

## 5. Limitations

Primary limitations of this pilot:

1. **Single participant (N=1)**: self-study; participant and researcher are the same person.
2. **VPN confounded with tool identity**: Qwen/Gemini via VPN, DeepSeek direct; tool and network comparisons are not interpretable.
3. **Short sessions (1–4 minutes)**: distributional claims about realistic work sessions are not supported.
4. **Non-identifiability of C_true without A_t and q**: timestamps alone cannot identify cognitive cost (Theorem 1); q is not measured in this pilot.
5. **No quality measure (q) in pilot**: output quality and task completion are not recorded.
6. **Aggregate review dominance not replicated**: review is largest in only 2/8 sessions; no general dominance claim is supported.

Extended theoretical and technical limitations (fragmentation inversion, idle implementation gap, friction/engagement separation, timer imprecision, self-report bias, agentic instability, multi-task boundaries) are listed in the companion theory appendix.

---

## 6. Related Work

### 6.1 Time-on-Task and AI Productivity

Existing work establishes that AI assistance reallocates work time without reliably reducing it. Mozannar et al. (CHI 2024) introduced the CUPS taxonomy and reported verification as a substantial share of programmer time in AI-assisted coding. METR (2025) ran a randomized controlled trial with 16 experienced open-source developers and 246 tasks, finding a 19% slowdown despite a perceived 20% speedup. Two further studies extend this picture. arXiv:2605.23177 (N=1237) reports no difference in actual completion time between independent and AI-assisted tasks, while participants predict AI to be substantially faster; effort and time dissociate, and the speedup is largely subjective. arXiv:2607.01904 (802 developers, 196,212 pull requests) reports that AI roughly doubled PR throughput, but reviewer load per PR also doubled and automated review overtook human review — the adoption cost fell on review, not on generation.

MTE complements these studies with a lightweight session-level disclosure convention rather than an instrumented lab setting, and its state decomposition (compose / wait / review / rework) makes the redistribution visible: the same throughput gain cited in arXiv:2607.01904 corresponds, in the pilot, to a review-share of 13–51% across sessions and a dominant-compose/dominant-wait split across sessions with comparable aggregate τ_E (Section 4.5).

### 6.2 Human–AI Interaction Metrics

Recent metrics separate quality from cost. arXiv:2609.21117 defines P_z = z(Q) − z(C), where Q is rubric-scored quality and C is interaction cost, and shows that sessions with identical quality can require very different cost: outcome ratings alone cannot distinguish productive from costly collaboration. arXiv:2611.12019 measures objective cognitive workload with a dual-task probe (tDRT reaction times) and finds that AI assistance increased workload by 11.2% while self-reported workload remained unchanged; verification of AI output was a major hidden cost. arXiv:2402.09683 argues that friction in human–AI interaction can be productive or wasteful and that the two must be distinguished.

Ehsan's notion of the "Algorithmic Imprint" (FAccT 2022) holds that algorithmic harms persist after the algorithm is removed. MTE draws conceptual inspiration from this idea, applying it to the temporal dimension of human–AI interaction. MTE can likewise be read as a form of social transparency (Ehsan et al., CHI 2021) that makes the hidden human cost of AI interactions auditable. We do not claim to extend these works; MTE operationalizes their insights at the session level.

MTE is compatible with these findings and adds four properties they do not provide:

(i) **Continuous human time, complementary to interaction count and physiological probe.** Cost is measured in seconds of active human time (t_active), so it can be logged in ordinary workflows without dedicated hardware.
(ii) **State decomposition.** Time is split into compose, wait, review, rework, other, and pause — making "productive" vs "wasteful" friction measurable rather than conceptual — a direct operationalization of arXiv:2402.09683.
(iii) **Explicit ∅-protocol.** Missing data is recorded as ∅ and never imputed as 0.0 — a requirement when automation hides part of the human cost, as in arXiv:2607.01904.
(iv) **Tool-agnostic session-level instrument.** The same fields apply across Qwen, DeepSeek, and Gemini (pilot, N=1, 8 sessions) without platform modification.

### 6.3 Identifiability and Observability

Theorem 1 shows cognitive cost is not identifiable from timestamp telemetry alone. MTE Logger is a lightweight instrument; MLflow, Langfuse, and Laminar are candidate observability targets for future integration.

A one-page profile, MTE on MLflow Profile v0.2, was submitted to MLflow (see the practical field note). This is not scientific validation; it is evidence that MTE-compatible logging is possible on existing public APIs without platform modification.

### 6.4 Positioning

The works above establish the problem: outcome and throughput metrics do not measure human cost (arXiv:2609.21117, arXiv:2607.01904); subjective effort dissociates from measured time (arXiv:2605.23177, arXiv:2611.12019); verification is a hidden cost (arXiv:2611.12019, arXiv:2607.01904); friction can be productive or wasteful (arXiv:2402.09683). What they do not provide is a standard — a fixed set of fields, a ∅-rule, and a state taxonomy that different tools can log identically.

MTE is proposed as that standard. It is not a new theory of human–AI collaboration; it is a proposed convention for measuring the human side of it. Its theorems make the limits explicit:

- **Theorem 1** (non-identifiability of C_true from timestamps alone) explains why state separation is necessary — cf. arXiv:2609.21117 and the S7/S8 case.
- **Theorem 2** (fragmentation inversion; theory appendix) explains why per-turn averages and session-level τ_E can disagree — cf. arXiv:2607.01904 on how aggregated throughput hides distributional cost. `[verify against docs/theory-appendix.md]`
- **Theorem 3** (back-door identification of t_base; theory appendix) specifies what must be conditioned on for causal claims — cf. the prediction-versus-actual dissociation in arXiv:2605.23177. `[verify against docs/theory-appendix.md]`
- **Theorem 4** (W_min ≥ c·K(x|y); theory appendix) gives a lower bound on verification cost — arXiv:2611.12019 is an empirical instantiation (verification as the major hidden cost), and arXiv:2402.09683 names the complementary productive-versus-wasteful distinction. `[verify against docs/theory-appendix.md]`

**Open question retained as ∅:** arXiv:2609.21117, arXiv:2605.23177, arXiv:2607.01904 report group-level effects (N=1237, N=802, etc.), whereas MTE is currently a single-participant pilot (N=1). Whether session-level τ_E distributions reproduce those group-level effects is not yet established.

**Verification note (v2.5).** Analyses in 6.1–6.4 use paper abstracts/summaries; full-text verification of the five cited papers: ∅. Author names in References 8–12 are now verified and complete. Theorem cross-reference (Section 6.4 → theory appendix) remains to be verified: ∅.

---

## 7. Ethics and Privacy

- The tool records only timings and button taps; it never records prompt or response text.
- Data remains on the participant's device; export is manual and consensual.
- Participant codes are pseudonymous (e.g., P01); no names or emails are stored.
- The pilot is a self-study; no external human subjects were involved.
- The MTE Logger is MIT-licensed and public for audit.

---

## 8. Data Availability

Raw CSV exports are stored in data/:
- data/session_06_deepseek.csv
- data/session_07_gemini.csv
- data/session_08_gemini_vpn.csv
- and subsequent session files.

∅-marked fields are recorded as-is and never imputed. Prior rows and values are not overwritten; new sessions are appended below existing rows with dated notes.

---

## 9. Use of AI

AI tools (Qwen, DeepSeek, Claude, Gemini) were used for code drafting, translation, editorial assistance, and drafting mathematical derivations. All measurements, protocol decisions, empirical interpretations, and theoretical claims remain the author's responsibility. No AI system is an author of this draft. Theoretical statements in Section 3 and the companion appendix were drafted with AI assistance under author supervision and verified by the author; the assumptions and fences stated there are part of the claim.

---

## 10. Future Work

- **Level 1:** idle cap, t_active, median turn time, coverage metrics.
- **Level 2:** state separation into τ_friction (rework/wait) and τ_engagement (compose/review); supplies A_t (Corollary 1 necessary part).
- **Level 3:** quality factor q (self-report 1–5), τ_E,adjusted = τ_E / q; supplies q.
- **Level 4 (theory appendix):** operationalize M* and Ω* with proxies; address agentic instability; introduce industry-facing "review tax" (human review minutes per 1,000 AI actions).
- **Prospective causal design:** pre-register covariates Z, crossover design (each tool under VPN and direct), Manski/Rosenbaum sensitivity bounds; no causal claim from N=8.
- **Multi-participant validation:** target ≥ 10 sessions from ≥ 2 participants, cross-geography, ≥ 2 raters for inter-rater agreement where possible.
- **Integration:** explore compatibility with Langfuse, Laminar, and MLflow trace feedback.

---

## 11. Conclusion

This N=1 pilot is not generalizability evidence; it tests operationalizability. MTE Logger v0.2 ran without errors across 8 sessions, 3 tools, and mixed network conditions. The most informative result is negative: comparable τ_E can hide opposite human experiences (S7 vs S8), matching Theorem 1 and motivating Level 2. Claims of review dominance are not supported in aggregate and are reported as such. Next steps are multi-participant validation, the prospective causal design, and Levels 1–4.

---

## Acknowledgments

Thanks to MLflow maintainer Haoji Tang for technical feedback on a use-case profile (no endorsement implied), and to colleagues who provided informal critique on earlier drafts.

## Practical Field Note (Non-Scientific)

A one-page profile, MTE on MLflow Profile v0.2, was submitted to MLflow. Maintainer Haoji Tang reviewed the use case, provided API guidance, and closed issue #28797 as completed. Two generic documentation gaps were reported: numeric filters on feedback, and which feedback Quality charts include. The profile remains maintained in the author's repository under MIT. This is maintainer feedback, not scientific validation or endorsement.

## Conflict of Interest

The author declares no competing interests.

## Funding

This work received no external funding.

## References

1. Mozannar, H., Bansal, G., Fourney, A., & Horvitz, E. (2024). Reading Between the Lines: Modeling User Behavior and Costs in AI-Assisted Programming. CHI 2024. arXiv:2210.14306.
2. Becker, J., Rush, N., Barnes, B., & Rein, D. (2025). Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity. METR. arXiv:2507.09089.
3. Ehsan, U., Singh, R., Metcalf, J., & Riedl, M. (2022). The Algorithmic Imprint. FAccT 2022, 1305–1317.
4. Ehsan, U., Liao, Q. V., Muller, M., Riedl, M. O., & Weisz, J. D. (2021). Expanding Explainability: Towards Social Transparency in AI Systems. CHI 2021. DOI: 10.1145/3411764.3445188.
5. MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078.
6. MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860.
7. MTE Logger v0.2 — https://github.com/h79709036-del/MTE-Standard.
8. Imai, S., İnan, M., & Alikhani, M. (2026). From Task Success to Productive Success: Evaluating Human-AI Collaboration by Quality and Cost. arXiv:2609.21117 [cs.CL]. EMNLP 2026.
9. Yu, S., Cheng, M., Jabbar, A., Sucholutsky, I., Collins, K. M., Jurafsky, D., & Hawkins, R. D. (2026). Cognitive offloading and the speedup illusion in human-AI interaction. arXiv:2605.23177 [cs.CY]. CogSci 2026.
10. White, M., Rose, M., Buckman, M., McDonnell, A., Ortega, F., & Trinkenreich, B. (2026). Feeling Easier, Working Harder: Cognitive Load in AI-Assisted Code Comprehension. arXiv:2611.12019 [cs.SE]. ICSE 2027.
11. He, H., Agarwal, S., Denisov-Blanch, Y., Azaletskiy, P., Koyejo, S., & Vasilescu, B. (2026). AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise "2×" Mandate. arXiv:2607.01904 [cs.SE]. CMU / Stanford, 2026.
12. Chen, Z., & Schmidt, R. (2024). Exploring a Behavioral Model of "Positive Friction" in Human-AI Interaction. arXiv:2402.09683 [cs.HC]. HCII 2024, Springer LNCS 14713.

*References 8–12 are verified author lists (v2.5). Full-text verification of these five papers: ∅ (see Section 6.4).*

---

## Appendix A: Tool

MTE Logger v0.2 — single-file HTML, offline, no server.
- Run: https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- Source: https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Appendix B: Raw Data Columns

mte_logger_version, session_id, participant_code, tool, level, start, end, t_active_s, turns_recorded, turns_unrecorded, coverage, tau_E_s, tau_E_partial, median_turn_s, self_estimate_s, self_over_logged, idle_rule, method, compose_s, wait_s, review_s, rework_s, other_s, pause_s, rework_share_interpretive.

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