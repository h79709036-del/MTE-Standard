# A Six-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft v3.2 — NOT ready for citation
**Author:** Mahmoud Reza Abdi (Independent Researcher)
**Date:** December 2026
**Repository:** https://github.com/h79709036-del/MTE-Standard
**Companion theory appendix:** docs/theory-appendix.md
Locked prior draft: Release paper-v3.1-draft — Zenodo DOI: 10.5281/zenodo.25579468
Current draft: Release paper-v3.2-draft — Zenodo DOI: pending / assigned upon release
**Keywords:** human–AI interaction, time-on-task, measurement convention, ∅ protocol, multi-participant pilot, cognitive cost identifiability, cross-participant consistency, state diversity, data-quality audit

**Changes v3.1 → v3.2:**
- Added participant Mahtab (independent, Iran, ChatGPT, Level 2; network ∅; T_∅ = 4): N=6, 14 sessions, 12 state sessions. Table 4.1 adds row 14; Abstract, 1.4, 2.2, 2.3, 2.4, 4.2, 4.3, 4.4, 4.6, 4.7, 4.9, 5, 7, 8, 11 updated.
- H definition clarified: H is computed over t_active states (compose, wait, review, rework, other); pause is excluded and reported separately as pause share. First non-zero pause in the pilot (Mahtab, 688.3 s; pause share of session 67.6%).
- Added Appendix E: Exploratory Data-Quality Audit (rule-based, no raters) of the 8 deposited CSVs: 0 fatal mismatches, 3 rounding artifacts (Δ=0.1 s), 1 known double-press (Liuna, L16), 30 not-applicable cells.
- Added Limitations L17–L21: Mahtab session anomalies; audit scope; pause/H semantics; participant labels; partial coverage and decision definition.
- Future Work: added T_∅ operationalization (explicit ∅ flag + trace reconciliation + double-press guard); conversation-export reconciliation (∅ for current pilot); MLflow trace fence (instrumented code only; cannot validate t_active or C_true); descriptive record S_s instead of a scalar; audit extension to S1–S6 (∅).
- Added reference [27] (Manski 2003) for the Partial-Identification Remark.
- Descriptive per-decision reporting (previously named "review tax") repositioned as a descriptive phrase, not a KPI.

**Changes v3.0 → v3.1 (preserved):**
- Theorem 1 remark softened: no finite bound claim without explicit bounded-noise assumptions; added Partial-Identification Remark with C̲/C̄ interval.
- Corollary 1 softened: A_t is one operationalization, not the unique minimal auxiliary.
- τ_E positioning added to Conclusion: diagnostic signal, not enterprise KPI; fragmentation inversion acknowledged.
- Limitation L16 added: construct validity of "cognitive cost" (engaged time ≠ effort without validation).
- Table 2.1 "partial" row wording corrected: "direction ambiguous" replaces "underestimate".

**Changes v2.9 → v3.0 (preserved):**
- Added participant Liuna (independent, Iran, Gemini/VPN, Level 1): 13 sessions, 5 participants (1 author + 4 independent).
- Updated Abstract, Section 2.2, Table 4.1 (new # column + Liuna row), Section 4.2, 4.7, 4.8, Section 5, Section 11.
- Level 1 double-press confirmed by Liuna (independent of P01).
- τ_E updated: all sessions mean 71.4 s, median 60.4 s; complete sessions (n=12) mean 76.5 s, median 60.85 s.
- Data Availability updated (Liuna CSV deposited).

---

## Abstract

Large Language Model (LLM) workflows are measured mainly on machine-side efficiency (tokens/sec, latency, cost), leaving the continuous human time spent composing prompts, waiting, reviewing outputs, and correcting errors largely unrecorded. We define the Machine-Time Equivalent (MTE) convention, τ_E = t_active / (T + T_∅), where t_active is active human time in a session, T is the number of recorded machine turns, and T_∅ is the number of unrecorded turns marked as ∅ (unrecorded, not zero).

We formalize a Non-Identifiability Theorem: true cognitive cost C_true is not structurally identifiable from timestamp telemetry alone; additional observations are required, with activity indicators A_t (MTE Level 2) supplying one operationalization of the necessary auxiliary observations. We present a six-participant pilot (14 sessions, 6 participants [1 author + 5 independent], 5 tools, MTE Logger v0.2, offline single-file HTML).

Central illustrative evidence: two Gemini/VPN sessions with comparable τ_E (40.2 s vs 34.6 s; both within a 35–40 s band, well inside the session range 10.35–181.0 s) show inverted state distributions (Session 7: 51.6% compose / 11.9% wait / 36.5% review; Session 8: 34.1% compose / 52.0% wait / 13.8% review). One ratio hides opposite human experiences, which is the non-identifiability gap in practice.

Further observations: across 12 state sessions, aggregate shares are compose 44.9%, wait 26.0%, review 28.8% (other 0.3%, rework 0%); no single state dominates (compose largest in 6/12, wait 3/12, review 3/12). Rework was recorded as a real zero (not ∅) across all sessions with state tracking. State Diversity Index H is introduced as a descriptive metric over t_active states (mean 1.41 bits, range 1.05–1.53) — not evaluative: high-H is not "better than" low-H. Network condition and tool identity remain confounded for Qwen/Gemini (VPN-only) and ChatGPT (direct-only, except one session whose network is ∅), but partially relaxed for DeepSeek (direct + one VPN session); no causal claim is made. Heavier theoretical constructs (fragmentation inversion, generalized metric M*, Ω*, prospective causal baseline, algorithmic lower bound) are fenced in the companion theory appendix and are not validated here.

Five independent participants (P01, Pary, Pony, Liuna, Mahtab) recorded sessions across four tools (ChatGPT, Claude, DeepSeek, Gemini), extending cross-participant consistency: P01 recorded two sessions at different MTE levels (Level 1 without state decomposition; Level 2 with full state decomposition), providing cross-participant evidence for Corollary 1 (auxiliary observations necessary) and for the state taxonomy; Pary (Claude/VPN) and Pony (DeepSeek/VPN) recorded Level 2 sessions showing compose-dominant and review-dominant profiles among independent participants; Liuna (Gemini/VPN) recorded a Level 1 session (τ_E = 110.3 s, T = 2, no state decomposition), fitting within the τ_E range and independently confirming the Level 1 double-press UX issue first reported by P01; Mahtab (ChatGPT, Level 2, network ∅) recorded the first session with T_∅ = 4 (coverage 0.667), the first non-zero `other` (12.4 s), and the first non-zero pause (688.3 s; 67.6% of session duration).

An exploratory rule-based audit of the 8 deposited CSVs (Appendix E) found no fatal mismatch between the deposited files and Table 4.1: 20 checks passed, 3 rounding artifacts (Δ = 0.1 s), 1 known double-press (Liuna), 30 cells not applicable (six of eight files are summary-only). This is an operational feasibility pilot; larger-scale validation is required.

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
3. A six-participant pilot (14 sessions, 5 tools) demonstrating operational feasibility and cross-participant consistency.
4. Formalization of the Non-Identifiability Theorem and the auxiliary observations required for C_true.
5. An exploratory, rule-based data-quality audit of the deposited CSVs (Appendix E).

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
| partial | Flag: T_∅ > 0 ⇒ τ_E direction ambiguous without assumptions on unrecorded-turn cost (see Theorem 1, Partial-Identification Remark) | 0 |
| A_t | Activity indicator (compose, wait, review, rework, other) | 2 |
| H | State Diversity Index = −Σ pᵢ log₂(pᵢ) over t_active states (pause excluded) | 2 |
| pause_share | pause / (t_active + pause) — reported separately; pause is excluded from t_active by design | 2 |
| s_i | Engaged cognitive time in turn i | latent |
| η_i | Non-cognitive idle/wait duration in turn i | latent |
| q (scalar) | Accepted output quality ∈ (0,1] | 3–4 |
| Q_comp | Task completion indicator ∈ {0,1} | 2–3 |
| scale | Declared unit / anchor for quality normalization (e.g., quality score range) | 3–4 |
| C_true | True cognitive cost = Σ s_i | latent |

Level 0: τ_E, T, T_∅, ∅, coverage. Level 1: t_active, idle rule, coverage. Level 2: activity indicator A_t, H, pause_share. Level 3–4: quality q, completion Q_comp, and theoretical constructs in the appendix.

### 2.2 Pilot Design

- Participants: 6 (N=6) — the author (self-study, Iran); independent participant P01 (Charlotte, location ∅); and four independent participants from Iran: Pary (Claude/VPN, Level 2), Pony (DeepSeek/VPN, Level 2), Liuna (Gemini/VPN, Level 1), and Mahtab (ChatGPT, Level 2, network ∅). P01 recorded on phone while interacting with ChatGPT on laptop (cross-device).
- Tool: MTE Logger v0.2 — offline HTML, no server, no data leaves device.
- Logged states: compose, wait, review, rework, other, pause (Level 2).
- Logged events: start, sent, arrived, review, end.
- Models tested: Qwen (VPN), DeepSeek (direct and VPN), Gemini (VPN), ChatGPT (direct; P01, P01a; network ∅ for Mahtab), Claude (VPN; Pary only).
- Network condition recorded per session.
- P01 recorded two sessions: P01 (Level 1, ChatGPT Instant/Medium) and P01a (Level 2, ChatGPT High).
- Pary recorded one session: Claude/VPN, Level 2.
- Pony recorded one session: DeepSeek/VPN, Level 2.
- Liuna recorded one session: Gemini/VPN, Level 1.
- Mahtab recorded one session: ChatGPT, Level 2, network ∅.

### 2.3 Data Collection Protocol and Session Boundaries

- Sessions recorded 16 December 2026 (author), 17–18 December 2026 (P01), 19–20 December 2026 (Pary, Pony), 20 December 2026 (Liuna), and 29 December 2026 (Mahtab); each 1–17 minutes of single-task interaction.
- CSV export per session stored in data/ (selected sessions; see Section 8).
- ∅ used whenever a state could not be recorded.
- rework = 0 recorded only when actively not pressed; otherwise ∅.
- Idle rule (protocol): long breaks require manual Pause; if a gap > 5 minutes occurs without Pause, the session is flagged or excluded, not silently imputed.
- Tool implementation: idle_rule = manual pause only; no automatic idle cap exists yet (planned Level 1).
- Multi-task sessions: not present in this pilot; future versions separate session_id and task_id.

### 2.4 Analysis Scope

The pilot reports descriptive statistics only. Network condition and tool identity remain confounded for Qwen/Gemini (VPN-only) and ChatGPT (direct-only, except Mahtab whose network is ∅); DeepSeek now has both direct and VPN sessions (one VPN, preliminary), so its confound is partially relaxed. The pair Sessions 7 and 8 is used as an illustrative within-tool/within-network contrast, not as proof of a theorem. P01's sessions are used as cross-participant evidence for the state taxonomy and the Level 1/Level 2 distinction; Pary, Pony, Liuna, and Mahtab extend cross-participant consistency across five independent participants. With N=5 independent participants, this is illustrative consistency, not replication.

---

## 3. Non-Identifiability of Cognitive Cost

### 3.1 The Non-Identifiability Theorem

**Theorem 1 (Non-Identifiability of C_true from timestamps).** Let a session consist of K turns with observed durations D_i = s_i + η_i, where s_i ≥ 0 is engaged cognitive time and η_i ≥ 0 is non-cognitive idle/wait time. Define C_true = Σ_{i=1}^K s_i. The telemetry {D_i} alone does not uniquely identify C_true.

*Proof.* Consider θ = (s_{1:K}, F_η = δ_b) and θ' = (s_{1:K}+b, F_η = δ_0) for any b > 0. Both give D_i = s_i + b almost surely, so L_θ({D_i}) = L_θ'({D_i}), while C(θ') − C(θ) = Kb ≠ 0. Hence C_true is not structurally identifiable from timestamps alone. ■

*Remark.* If a wait interval involves active cognitive monitoring, that portion belongs to s_i (or is captured via A_t), not to η_i; the non-identifiability comes from unobserved decomposition, not from defining wait as zero cost.

*Remark (Partial Identification).* Theorem 1 establishes non-identifiability; it does not, by itself, yield a finite lower or upper bound on C_true. Under explicit bounded-noise assumptions — specifically, 0 ≤ η_i ≤ η_max for all i, and 0 ≤ s_u ≤ s_max for each unrecorded turn u — a partial-identification interval (in the sense of Manski [27]) can be derived: C̲_true = Σ_i max(0, D_i − η_max) ≤ C_true ≤ Σ_i D_i + Σ_u s_max = C̄_true. Without such bounds, the observed durations {D_i} are consistent with arbitrarily large or arbitrarily small C_true. The ∅-protocol (unrecorded ≠ 0) is a data-hygiene principle that prevents false precision; it does not, alone, create identification or a bound. Deriving tight partial-identification bounds under defensible η_max and s_max assumptions is left for future work (v3.3+).

**Corollary 1 (Auxiliary Observations).** To identify C_true, some auxiliary observation beyond timestamps is required (Theorem 1). Candidate auxiliary sets include activity indicators A_t, quality assessments q, declared scales, physiological measures, think-aloud protocols, keystroke dynamics, or experience sampling. MTE Level 2 supplies A_t as one operationalization; full identification of C_true additionally requires q (Levels 3–4), a declared scale, and Q_comp where task completion is ambiguous. We do not claim A_t is the unique minimal auxiliary — it is the one MTE operationalizes.

**Remark (Dominance Reporting).** Because collapsing (τ_E, outcome) into a scalar requires arbitrary weights (Goodhart's law), we adopt dominance reporting: Session A dominates B iff τ_A ≤ τ_B AND Y_A ≥ Y_B, where Y = outcome vector (q, ΔP, Q_comp) from Levels 3–4. The comparison is component-wise: q_A ≥ q_B ∧ ΔP_A ≥ ΔP_B ∧ Q_comp_A ≥ Q_comp_B. Pareto dominance (at least one strict) can be defined on top of this. Since these outcomes are not measured in the pilot, this is a design principle for future work, not an empirical claim.

---

## 4. Results

### 4.1 Summary Table

| # | Participant | Tool | Network | T | T_∅ | coverage | τ_E (s) | partial | H (bits) | Wait % | Review % | Compose % | Pause % / Other % |
|---|-------------|------|---------|---|-----|----------|---------|---------|----------|--------|----------|-----------|-------------------|
| 1 | Author (S1) | Qwen | VPN | 1 | 0 | 1.00 | 30.8 | no | 1.43 | 41.0 | 13.0 | 46.0 | 0 / 0 |
| 2 | Author (S2) | Qwen | VPN | 1 | 0 | 1.00 | 61.3 | no | 1.49 | 50.0 | 21.7 | 28.5 | 0 / 0 |
| 3 | Author (S3) | Qwen | VPN | 2 | 0 | 1.00 | 119.5 | no | 1.49 | 25.2 | 51.0 | 23.7 | 0 / 0 |
| 4 | Author (S4) | DeepSeek | Direct | 4 | 0 | 1.00 | 60.4 | no | 1.51 | 19.2 | 41.7 | 39.1 | 0 / 0 |
| 5 | Author (S5) | DeepSeek | Direct | 1 | 0 | 1.00 | 31.1 | no | 1.47 | 18.3 | 31.5 | 50.2 | 0 / 0 |
| 6 | Author (S6) | DeepSeek | Direct | 3 | 1 | 0.75 | 10.35 | yes | 1.05 | 11.4 | 13.0 | 75.5 | 0 / 0 |
| 7 | Author (S7) | Gemini | VPN | 2 | 0 | 1.00 | 40.2 | no | 1.39 | 11.9 | 36.5 | 51.6 | 0 / 0 |
| 8 | Author (S8) | Gemini | VPN | 1 | 0 | 1.00 | 34.6 | no | 1.41 | 52.0 | 13.8 | 34.1 | 0 / 0 |
| 9 | P01 | ChatGPT | Direct | 7 | 0 | 1.00 | 128.9 | no | ∅ | ∅ | ∅ | ∅ | 14.8 / ∅ |
| 10 | P01a | ChatGPT | Direct | 5 | 0 | 1.00 | 181.0 | no | 1.53 | 45.7 | 24.7 | 29.5 | 0 / 0 |
| 11 | Pary | Claude | VPN | 2 | 0 | 1.00 | 61.7 | no | 1.44 | 17.9 | 28.9 | 53.3 | 0 / 0 |
| 12 | Pony | DeepSeek | VPN | 4 | 0 | 1.00 | 58.5 | no | 1.46 | 15.4 | 47.2 | 37.4 | 0 / 0 |
| 13 | Liuna | Gemini | VPN | 2 | 0 | 1.00 | 110.3 | no | ∅ | ∅ | ∅ | ∅ | 0 / ∅ |
| 14 | Mahtab | ChatGPT* | ∅ | 8 | 4 | 0.667 | 27.5 | yes | 1.20 | 3.8 | 22.0 | 70.4 | 208.4 / 3.8 |

*Note.* Rows 1–8: author. Rows 9–10 (P01, P01a): independent participant P01 (Charlotte). Rows 11 (Pary), 12 (Pony), 13 (Liuna), and 14 (Mahtab): independent participants from Iran. P01 was recorded at MTE Level 1 (no state tracking; state columns and H are ∅); pause 14.8% was button-testing, not work interruption; T may be inflated (see Section 4.8). P01a was recorded at Level 2; the participant reported missing state transitions under cognitive load (Section 4.8). Pary and Pony were recorded at Level 2 via VPN; pause and other were 0 / 0 per 100% state sums. Liuna was recorded at Level 1 via VPN; double `sent` and double `arrived` presses confirm the Level 1 UX finding; pause = 0; other = ∅ (Level 1 does not expose per-state timing). Mahtab was recorded at Level 2; the `tool` field in the deposited CSV is blank (∅) and ChatGPT is confirmed by the participant but is not re-verifiable from the CSV (*); network is ∅; T_∅ = 4 (coverage 0.667; τ_E = 27.5 s, partial = yes); `other` = 12.4 s (first non-zero other in the pilot); pause = 688.3 s, which exceeds t_active by design (pause is excluded from t_active; pause share of the session, t_active + pause = 1018.6 s, is 67.6%). Rounding produces ±0.2% sums (e.g., S2 100.2%, S8 99.9%, Pary 100.1%); rework = 0 across all state sessions. Session 6 shares come from the initial session log; its raw CSV is not deposited in data/ (∅). Session 6 is partial (coverage = 0.75, T_∅ = 1); its τ_E shown (10.35 s) is the corrected value per t_active / (T + T_∅), replacing the buggy CSV value (13.8 s) — see Section 5, Limitation L11. All sessions N=14. Complete sessions only (n=12, excluding S6 and Mahtab, both partial): mean τ_E 76.5 s; median 60.85 s. The range 10.35–181.0 s includes S6 and Mahtab (partial); the n=12 mean and median exclude them.

### 4.2 Descriptive Statistics

| Metric | N | Mean | Median | Range |
|--------|---|------|--------|-------|
| τ_E (s) — all sessions | 14 | 68.3 | 59.45 | 10.35–181.0 |
| τ_E (s) — complete only (excl. S6, Mahtab) | 12 | 76.5 | 60.85 | 30.8–181.0 |
| Wait % — all state sessions | 12 | 26.0 | 18.75 | 3.8–52.0 |
| Review % — all state sessions | 12 | 28.8 | 26.8 | 13.0–51.0 |
| Compose % — all state sessions | 12 | 44.9 | 42.55 | 23.7–75.5 |
| H (bits) — all Level 2 sessions | 12 | 1.41 | 1.45 | 1.05–1.53 |
| H (bits) — complete only (excl. S6, Mahtab) | 10 | 1.46 | 1.47 | 1.39–1.53 |

*State-metrics note.* State metrics are N=12 (8 author sessions + P01a + Pary + Pony + Mahtab; P01 and Liuna are Level 1 with no state data). Complete-only state values (n=10, excluding S6 and Mahtab partial): Wait mean 29.7, median 22.2; Review mean 31.0, median 30.2; Compose mean 39.3, median 38.25. H uses the same n=12 / n=10 split; see Section 4.9 for saturation, bias, and pause notes.

### 4.3 Finding 1: No Single State Dominates

Aggregate shares (N=12 state sessions): compose 44.9%, wait 26.0%, review 28.8% (other 0.3%, rework 0%). Compose is largest in 6/12 sessions (S1 46.0%, S5 50.2%, S6 75.5%, S7 51.6%, Pary 53.3%, Mahtab 70.4%). Wait is largest in 3/12 (S2 50.0%, S8 52.0%, P01a 45.7%). Review is largest in 3/12 (S3 51.0%, S4 41.7%, Pony 47.2%). No single state dominates in aggregate; high inter-session variance is the main descriptive result.

### 4.4 Finding 2: Network and Tool Confounding (Partially Relaxed for DeepSeek)

Qwen (n=3) and Gemini (n=3, including Liuna at Level 1) remain VPN-only; ChatGPT (n=3: P01, P01a, Mahtab) is direct for P01 and P01a but the network is ∅ for Mahtab; Claude appears once (Pary, VPN). DeepSeek now has direct sessions (S4, S5; S6 direct but partial) and one VPN session (Pony). The perfect tool–network confound is therefore partially relaxed for DeepSeek alone, while remaining N=1 in the VPN condition.

For DeepSeek:
- Direct (S4, S5; S6 partial): wait 18.3–19.2%, review 31.5–41.7%.
- VPN (Pony, n=1): wait 15.4%, review 47.2%.

With one VPN session and different tasks, this is a preliminary within-tool observation, not a network effect.

Across all state sessions with known network (N=11; Mahtab network ∅ excluded): VPN (Qwen, Gemini, Claude, DeepSeek/VPN; n=7) mean wait 30.5% (range 11.9–52.0%); direct (DeepSeek, ChatGPT; n=4) mean wait 23.7% (range 11.4–45.7%). Because tool identity still varies within each network group, no causal claim is made.

### 4.5 Finding 3: Illustrative Non-Identifiability (Sessions 7 vs 8)

Sessions 7 and 8 both used Gemini via VPN, with comparable τ_E (40.2 s vs 34.6 s), yet opposite state distributions:

- Session 7: compose 51.6%, wait 11.9%, review 36.5% — fast responses; time spent composing and reviewing.
- Session 8: compose 34.1%, wait 52.0%, review 13.8% — slow responses; time spent waiting, little review.

This pair is illustrative evidence consistent with Theorem 1: a single ratio cannot distinguish a high-wait/low-review experience from a low-wait/high-review one. Two sessions from one participant do not establish the theorem; they show the non-identifiability gap occurring in practice. State separation (Level 2) is therefore both theoretically required and empirically motivated. This is the same dissociation recently formalized by arXiv:2609.21117 as P_z = z(Q) − z(C): identical quality can require different cost, and outcome-level ratings alone cannot distinguish productive from costly collaboration.

### 4.6 Finding 4: Rework = 0, ∅, and Pause in Practice

Rework was recorded as 0 in all sessions with state tracking (a real zero: the button was actively not pressed). Session 6 has T_∅ = 1: coverage 0.75, τ_E 10.35 s, partial = yes. Treating that turn as zero would have distorted the mean human time per turn; the ∅ protocol prevented that.

Session 14 (Mahtab) is the first session with T_∅ = 4 (coverage 0.667; τ_E = 27.5 s; partial = yes), the first non-zero `other` (12.4 s), and the first non-zero pause (688.3 s). The direction of the τ_E bound is ambiguous without assumptions on the cost of unrecorded turns (Theorem 1, Partial-Identification Remark). Pause is excluded from t_active by design; Mahtab's pause share of the full session (t_active + pause = 1018.6 s) is 67.6%.

### 4.7 Finding 5: Cross-Participant Consistency

Participant P01 (Charlotte) recorded two sessions at different MTE levels; Pary and Pony (both from Iran, both via VPN) recorded one Level 2 session each; Liuna (Iran, Gemini/VPN) recorded one Level 1 session; Mahtab (Iran, ChatGPT, network ∅) recorded one Level 2 session.

Summary of independent-participant sessions:

- **P01 (Level 1, ChatGPT):** τ_E = 128.9 s, T = 7, no state data (Level 1 does not expose state tracking).
- **P01a (Level 2, ChatGPT):** τ_E = 181.0 s, T = 5, full state decomposition (compose 29.5%, wait 45.7%, review 24.7%, rework 0).
- **Pary (Level 2, Claude/VPN):** τ_E = 61.7 s, T = 2, compose 53.3%, wait 17.9%, review 28.9%, H = 1.44.
- **Pony (Level 2, DeepSeek/VPN):** τ_E = 58.5 s, T = 4, compose 37.4%, wait 15.4%, review 47.2%, H = 1.46.
- **Liuna (Level 1, Gemini/VPN):** τ_E = 110.3 s, T = 2, no state data (Level 1).
- **Mahtab (Level 2, ChatGPT, network ∅):** τ_E = 27.5 s (partial), T = 8, T_∅ = 4, coverage 0.667, compose 70.4%, wait 3.8%, review 22.0%, other 3.8%, H = 1.20; pause 688.3 s.

Observations:

1. **All three dominant-state profiles appear among independent participants.** Wait-dominant (P01a, 45.7%), compose-dominant (Pary 53.3%; Mahtab 70.4%), review-dominant (Pony, 47.2%). The same three profiles occur among the author's sessions (wait: S2, S8; compose: S1, S5, S7; review: S3, S4). This is cross-participant consistency: the taxonomy captures activity patterns that are not unique to the author.
2. **τ_E varies widely across participants.** Independent participants span 27.5–181.0 s (27.5 s partial; 58.5–181.0 s complete); complete author sessions span 30.8–119.5 s. Inter-participant variability is comparable to inter-session variability within one participant. Liuna's τ_E (110.3 s) falls in the upper part of the complete-session range; Mahtab's (27.5 s, partial) falls in the lower part.
3. **Level 1 vs. Level 2 distinction is empirically meaningful.** P01 and Liuna (Level 1) yield τ_E but no state decomposition; P01a, Pary, Pony, and Mahtab (Level 2) yield full decomposition. This is cross-participant evidence for Corollary 1 (auxiliary observations are necessary for C_true).
4. **Cross-geography.** Independent participants are in Iran (Pary, Pony, Liuna, Mahtab) and location ∅ (P01); the logger works across VPN conditions and cross-device setups.
5. **With N=5 independent participants and single-session data for Pary, Pony, Liuna, and Mahtab, this is illustrative consistency, not statistical validation.**
6. **Coverage varies substantially in practice.** Twelve of fourteen sessions have coverage 1.00; S6 has 0.75 (T_∅ = 1) and Mahtab has 0.667 (T_∅ = 4). Reporting τ_E without coverage would hide this variation.
7. **Missed state transitions (P01a), button double-pressing (P01, Liuna), and UX observations (Section 4.8) remain valid.**

### 4.8 Finding 6: Level 1 UX Observations (P01 and Liuna)

Qualitative observations from Level 1 sessions (P01 and Liuna):

1. **Level 1 lacks visual feedback.** Button double-pressing occurred because the UI did not clearly indicate that "Prompt sent" had been registered. Liuna independently showed double `sent` and double `arrived` presses (events 2–3 and 4–5), confirming P01's finding. This affects T reliability.
2. **"Answer arrived" is ambiguous.** P01 was unsure whether to press it at first token or at end of streaming. Liuna's double `arrived` presses suggest a similar ambiguity.
3. **Cross-device logging introduces timing lag.** P01 used phone for logging and laptop for ChatGPT, which may add manual timing offset between events.
4. **Cognitive overload causes missed state transitions (Level 2).** P01a reported forgetting to press state buttons. On a phone, this is worse than on desktop.
5. **Pause usage was not work-related (P01).** P01 pause = 133.4 s (14.8% of t_active); reported as button-testing, not a break.
6. **Median turn equals t_active in Level 1 double-press (Liuna).** Liuna's `median_turn_s` = 220.6 s equals her `t_active`, not τ_E = 110.3 s: turn segmentation failed because both `sent` presses occurred before any `arrived`. This is an additional Level 1 reliability issue under double-press.

Implications for the roadmap:

- Level 1 without state tracking is unreliable for state measurement; visual feedback (Level 2 UI) is necessary.
- "Answer arrived" needs a precise definition (first token vs. end of streaming).
- Single-device mode should be recommended; cross-device adds a timing lag.
- A "reminder" feature or manual fallback for missed state transitions is needed.
- Turn segmentation in Level 1 needs a guard for double `sent`/`arrived` presses (Logger v0.3).

### 4.9 State Diversity Index (H)

The State Diversity Index is defined over the state shares p_i within a session as the Shannon entropy of the state distribution over **t_active states**:

    H = −Σ_i p_i log₂(p_i)

where the sum runs over the states with p_i > 0 among compose, wait, review, rework, and other. Pause is excluded from H and reported separately as pause_share = pause / (t_active + pause). H is expressed in bits.

**Interpretation.** H measures activity-profile diversity: how spread the session's t_active time is across states. It is **descriptive, not evaluative**. A high-H session is not "more aware" or "more engaged" than a low-H session; a low-H session is not "more focused" or "worse." H does not measure cognitive depth, task quality, or user experience. It is a diversity index on the state vector, in the sense of Shannon (1948) and of policy entropy in reinforcement learning.

**Computed values (all 12 Level 2 sessions):**

| Session | H (bits) |
|---------|----------|
| S1 | 1.43 |
| S2 | 1.49 |
| S3 | 1.49 |
| S4 | 1.51 |
| S5 | 1.47 |
| S6 | 1.05 |
| S7 | 1.39 |
| S8 | 1.41 |
| P01a | 1.53 |
| Pary | 1.44 |
| Pony | 1.46 |
| Mahtab | 1.20 |

**Summary statistics:**

- n=12 (all Level 2): mean 1.41, median 1.45
- n=10 (complete only, excluding S6 and Mahtab): mean 1.46, median 1.47
- Range: 1.05–1.53 bits

**Caveats (also listed in Section 5):**

1. **Narrow range.** With rework = 0 in all 12 state sessions and pause excluded, the effective state count is 3 for 11 sessions (max log₂3 ≈ 1.58 bits) and 4 for Mahtab (max log₂4 = 2.00 bits). The observed range 1.05–1.53 sits close to the 3-state ceiling. H will become more informative in real sessions where rework > 0, pause > 0, or other > 0.
2. **Saturation.** Max H for the full 6-state set is log₂(6) ≈ 2.58 bits. Very diverse sessions cannot exceed this; H is a bounded quantity.
3. **Miller-Madow bias.** For short sessions with few transitions, the plug-in entropy estimator is biased downward. The bias is bounded by (|states|−1)/(2n), where n is the number of observed state-transitions. With typical pilot session sizes, this bias is ~0.1–0.2 bits — comparable to the observed spread. H values reported here are raw plug-in estimates, not bias-corrected.
4. **Partial sessions.** S6's H (1.05 bits) and Mahtab's H (1.20 bits) are computed from the recorded state shares; T_∅ does not enter H. Both sessions are excluded from complete-only statistics.
5. **Pause excluded.** In 13 of 14 sessions pause = 0. Only Mahtab has pause > 0 (688.3 s). If pause were included in the distribution for Mahtab (shares of t_active + pause), H would be 1.30 bits instead of 1.20 bits; pause_share is 67.6%.

**Not evaluated.** H is not correlated with task quality q, task progress ΔP, or subjective engagement in the pilot. Whether H is a useful predictor of those outcomes is an open question retained as ∅. The dominance reporting principle in Section 3 (Remark) does not include H; H is a Level 2 descriptor of activity diversity, not part of the outcome vector Y.

---

## 5. Limitations

Primary limitations of this pilot:

1. **Small participant count (N=6)**: one self-study and five independent participants (P01, Pary, Pony, Liuna, Mahtab). Pary, Pony, Liuna, and Mahtab recorded one session each; P01 recorded two. Not generalizability evidence.
2. **VPN partially confounded with tool identity**: Qwen and Gemini remain VPN-only; ChatGPT is direct-only except Mahtab (network ∅); Claude appears once (Pary, VPN); DeepSeek has direct (S4, S5; S6 partial) and one VPN (Pony) session. DeepSeek's confound is partially relaxed, but the VPN sample is N=1. No causal claim is made.
3. **Session length heterogeneity**: author sessions 1–4 minutes; P01 sessions ~15 minutes; Liuna ~3.7 minutes; Mahtab ~17 minutes (of which 11.5 minutes paused); Pary/Pony: ∅ (not reported in summary). Distributional claims across realistic work sessions are not supported.
4. **Non-identifiability of C_true without A_t and q**: timestamps alone cannot identify cognitive cost (Theorem 1); q is not measured in this pilot.
5. **No quality measure (q) in pilot**: output quality and task completion are not recorded.
6. **Aggregate dominance not replicated for any state**: compose is largest in 6/12, wait in 3/12, review in 3/12; no general dominance claim is supported.
7. **Level 1 reliability without visual feedback**: P01 and Liuna (Level 1) T may be inflated; button double-pressing documented in both; Liuna's median turn equals t_active under double-press.
8. **"Answer arrived" protocol ambiguity**: first token vs. end of streaming not resolved.
9. **Cross-device timing lag**: P01's phone/laptop logging may introduce offset.
10. **Cognitive overload causes missed state transitions**: P01a participant report; affects state distribution classification, not coverage (states sum to 100%).
11. **Logger bug in tau_E_s**: The `tau_E_s` column in CSV exports divides by T only, not (T + T_∅). Only Session 6 is affected in the pilot (T_∅ = 0 for all other sessions except Mahtab, whose τ_E is reported from the corrected formula). Session 6's correct τ_E is 10.35 s (was 13.8 s in v2.6). Fix planned for Logger v0.3.
12. **H saturation and bias**: State Diversity Index saturates at log₂(6) ≈ 2.58 bits; the effective state count in the pilot is 3 (11 sessions) and 4 (Mahtab), so H clusters in a narrow range (1.05–1.53 bits). Miller-Madow bias in short sessions is ~0.1–0.2 bits. H is a descriptive index of activity diversity, not a measure of cognitive depth, quality, or awareness.
13. **self_over_logged ∅ for independent participants**: Calibration gap between self-estimated and logged time is not computed for P01/Pary/Pony/Liuna/Mahtab sessions; author sessions require extraction. Deferred to Future Work (v3.3+).
14. **Single-session participants (Pary, Pony, Liuna, Mahtab)**: no within-participant variance available for these four participants.
15. **Partial raw-data deposit (∅ for S1–S6)**: Only Sessions 7–8 and all independent-participant sessions (P01, P01a, Pary, Pony, Liuna, Mahtab) are deposited in data/ (8 files). Sessions 1–6 were early self-study calibration logs; their raw CSVs are not in the public folder, though summary values are reported in Table 4.1.
16. **Construct validity of "cognitive cost"**: C_true = Σ s_i is defined as engaged time, not directly as cognitive effort. One minute composing an easy prompt is not one minute composing a hard prompt. The label "cognitive cost" is retained for continuity with the measurement-gap literature (METR, Mozannar, arXiv:2611.12019), but readers should interpret C_true as "engaged time" unless a validation argument linking s_i to effort (e.g., NASA-TLX, EEG, keystroke dynamics) is provided. This validation is ∅ in the current pilot and is deferred to v3.3+.
17. **Mahtab session anomalies**: the `tool` field is blank in the deposited CSV (∅; ChatGPT confirmed by participant, not re-verifiable), network is ∅, T_∅ = 4 (coverage 0.667; τ_E = 27.5 s, partial = yes; direction ambiguous), pause = 688.3 s (67.6% of session; excluded from t_active by design), and `other` = 12.4 s (first non-zero other). The session is excluded from complete-only statistics.
18. **Audit scope**: the rule-based audit in Appendix E covers only the 8 deposited CSVs; S1–S6 were not audited (∅). The CSV schema has no `network` column; network values in Table 4.1 come from session logs. The filename `session_p01a_chatgpt_level2.csv` contains an invisible U+2009 character after the extension and should be renamed. Six of the eight deposited files contain no event table.
19. **H semantics and pause**: H is computed over t_active states; pause is excluded and reported separately as pause_share. In 13 of 14 sessions pause = 0; only Mahtab has pause > 0. Including pause in H for Mahtab would give 1.30 bits instead of 1.20.
20. **Participant labels**: labels Pary, Pony, Liuna, and Mahtab are first names or aliases supplied by the participants; P01 is a pseudonymous code. Consent for using the label is implied by submission of the session CSV; a separate written consent form is not deposited (∅). No contact details or chat content are stored.
21. **Partial coverage and "decision" definition**: coverage = T/(T+T_∅) ranges 0.667–1.00; two of 14 sessions are partial (S6 0.75; Mahtab 0.667). τ_E for partial sessions carries `partial = yes` and its direction is ambiguous without assumptions on unrecorded-turn cost. The pilot has no task-completion (Q_comp) or quality (q) registry; a "turn" is a prompt–response cycle, not a validated "decision".

Extended theoretical and technical limitations (fragmentation inversion, idle implementation gap, friction/engagement separation, timer imprecision, self-report bias, agentic instability, multi-task boundaries) are listed in the companion theory appendix.

---

## 6. Related Work

### 6.1 Time-on-Task and AI Productivity

Existing work establishes that AI assistance reallocates work time without reliably reducing it. Mozannar et al. (CHI 2024) introduced the CUPS taxonomy and reported verification as a substantial share of programmer time in AI-assisted coding. METR (2025) ran a randomized controlled trial with 16 experienced open-source developers and 246 tasks, finding a 19% slowdown despite a perceived 20% speedup. Two further studies extend this picture. arXiv:2605.23177 (N=1237) reports no difference in actual completion time between independent and AI-assisted tasks, while participants predict AI to be substantially faster; effort and time dissociate, and the speedup is largely subjective. arXiv:2607.01904 (802 developers, 196,212 pull requests) reports that AI roughly doubled PR throughput, but reviewer load per PR also doubled and automated review overtook human review — the adoption cost fell on review, not on generation.

CHI 2025 work sharpens the evaluation shift. Simkute et al. [18] document productivity losses as users move from production to evaluation; Qiao et al. [19] identify a "gulf of impatience" (underuse at moderate wait) and a "gulf of overreliance" (overuse when one factor is excellent but another is poor); Xu et al. [20] distinguish productive from reflective integration; and Lee et al. [21] show that GenAI reduces perceived effort while shifting users from task execution to AI oversight. MTE operationalizes these shifts at session level: compose and wait capture production and latency tolerance, while review captures evaluation and oversight.

Recent Zenodo work extends this line. Kadowaki (2026) [13] formalizes oversight as a consumable resource bounded by "interaction time" and "context re-acquisition cost", arguing that when arrival rates exceed capacity oversight becomes insolvent. This is direct support for the need for a standardized interaction-time convention such as MTE's τ_E. The mapping between Kadowaki's "context re-acquisition cost" and MTE's proposed "continuity overhead" concept (Section 10) is suggestive, not established; the exact mapping is ∅. Lee (2026) [15] presents a 157-day single-user (N=1) longitudinal case study on personalization, reporting "context re-explanations" of 5–7 per new session vs 0–1 for established sessions and "correction requests" of 20–25 vs 2–5. This provides a methodological precedent for N=1 longitudinal pilots in this space — not a validation of N=1 methodology in general. Lee's "context re-explanations" quantify the continuity overhead proposed in Section 10; the construct (personalization index) is not directly comparable to τ_E.

MTE complements these studies with a lightweight session-level disclosure convention rather than an instrumented lab setting, and its state decomposition (compose / wait / review / rework) makes the redistribution visible: the same throughput gain cited in arXiv:2607.01904 corresponds, in the pilot, to a review-share of 13–51% across sessions and a dominant-compose/dominant-wait split across sessions with comparable aggregate τ_E (Section 4.5).

Independent participant P01's UX observations (Section 4.8) — missed state transitions under cognitive load, Level 1's lack of visual feedback, cross-device timing lag — provide cross-participant validation that Level 2 (state decomposition) is necessary for reliable measurement. Pary (compose-dominant) and Pony (review-dominant) add two more independent profiles; Liuna (Level 1) independently confirms the Level 1 double-press UX issue; and Mahtab (compose-dominant, T_∅ = 4) adds the first session in which coverage falls to 0.667.

### 6.2 Human–AI Interaction Metrics

Recent metrics separate quality from cost. arXiv:2609.21117 defines P_z = z(Q) − z(C), where Q is rubric-scored quality and C is interaction cost, and shows that sessions with identical quality can require very different cost: outcome ratings alone cannot distinguish productive from costly collaboration. arXiv:2611.12019 measures objective cognitive workload with a dual-task probe (tDRT reaction times) and finds that AI assistance increased workload by 11.2% while self-reported workload remained unchanged; verification of AI output was a major hidden cost. arXiv:2402.09683 argues that friction in human–AI interaction can be productive or wasteful and that the two must be distinguished.

Work on oversight and automation bias motivates measuring review effort directly. Romeo and Conti [22] review evidence that cognitive overload inhibits verification and increases automation bias, and that user engagement is a more impactful intervention than XAI alone; Langer et al. [23] formalize effective human oversight as reliable error detection (AI Act Article 14), not mere presence; Wang et al. [24] frame human metacognition as the bounded counterpart to AI's bounded context. MTE's review state provides a session-level, continuous-time measure of the verification and oversight effort these frameworks treat qualitatively.

Al-Mutairi (2026) [14] proposes "Desk Power" (DP) and "Concurrent Human-Speed Workflows" (CHW) as a dual-metric framework for AI infrastructure decisions, using a human baseline of T_h = 0.15 tok/s and a quality correction factor Q. The direction of this work is aligned with MTE's move toward human-equivalent metrics (MTE Levels 3–4). Two caveats apply:

- **Output vs. reading:** T_h measures human output (writing) rate; MTE's t_active includes both composing and reviewing. The two are not directly comparable.
- **Unit inversion:** T_h is a rate (tok/s, output per time); t_active is a duration (s/turn, time per interaction). They measure inverse dimensions. The relationship between T_h and t_active is ∅.

Q conceptually maps to MTE Level 3 (quality q); the exact mapping is ∅.

Ehsan's notion of the "Algorithmic Imprint" (FAccT 2022) holds that algorithmic harms persist after the algorithm is removed. MTE draws conceptual inspiration from this idea, applying it to the temporal dimension of human–AI interaction. MTE can likewise be read as a form of social transparency (Ehsan et al., CHI 2021) that makes the hidden human cost of AI interactions auditable. We do not claim to extend these works; MTE operationalizes their insights at the session level.

MTE is compatible with these findings and adds four properties they do not provide:

(i) **Continuous human time, complementary to interaction count and physiological probe.** Cost is measured in seconds of active human time (t_active), so it can be logged in ordinary workflows without dedicated hardware.
(ii) **State decomposition.** Time is split into compose, wait, review, rework, other, and pause — making "productive" vs "wasteful" friction measurable rather than conceptual — a direct operationalization of arXiv:2402.09683.
(iii) **Explicit ∅-protocol.** Missing data is recorded as ∅ and never imputed as 0.0 — a requirement when automation hides part of the human cost, as in arXiv:2607.01904.
(iv) **Tool-agnostic session-level instrument.** The same fields apply across Qwen, DeepSeek, Gemini, ChatGPT, and Claude (pilot, N=6, 14 sessions) without platform modification.

### 6.3 Identifiability and Observability

Theorem 1 shows cognitive cost is not identifiable from timestamp telemetry alone. MTE Logger is a lightweight instrument; MLflow, Langfuse, and Laminar are candidate observability targets for future integration.

A one-page profile, MTE on MLflow Profile v0.2, was submitted to MLflow (see the practical field note). This is not scientific validation; it is evidence that MTE-compatible logging is possible on existing public APIs without platform modification.

### 6.4 Positioning

The works above establish the problem: outcome and throughput metrics do not measure human cost (arXiv:2609.21117, arXiv:2607.01904); subjective effort dissociates from measured time (arXiv:2605.23177, arXiv:2611.12019); verification is a hidden cost (arXiv:2611.12019, arXiv:2607.01904); friction can be productive or wasteful (arXiv:2402.09683); oversight is capacity-bounded (Kadowaki [13]); personalization maintenance consumes measurable continuity overhead (Lee [15]). Global AI indices likewise focus on technical and economic dimensions and underrepresent human and social cost (Sioumalas-Christodoulou & Tympas [25]). What they do not provide is a standard — a fixed set of fields, a ∅-rule, and a state taxonomy that different tools can log identically.

MTE is proposed as that standard. It is not a new theory of human–AI collaboration; it is a proposed convention for measuring the human side of it. Its theorems make the limits explicit:

- **Theorem 1** (non-identifiability of C_true from timestamps alone) explains why state separation is necessary — cf. arXiv:2609.21117 and the S7/S8 case.
- **Theorem 2** (fragmentation inversion; theory appendix) explains why per-turn averages and session-level τ_E can disagree — cf. arXiv:2607.01904 on how aggregated throughput hides distributional cost. [verified: Theorem 2 in appendix states τ_E → 0 under turn fragmentation; see A.1]
- **Theorem 3** (back-door identification of t_base; theory appendix) specifies what must be conditioned on for causal claims — cf. the prediction-versus-actual dissociation in arXiv:2605.23177. [verified: Theorem 3 in appendix is stated as a prospective design condition, not an empirical claim; see A.5]
- **Modeling Assumption 1** (W_min ≥ c·K(x|y); theory appendix) gives a lower bound on verification cost — arXiv:2611.12019 is an empirical instantiation (verification as the major hidden cost), and arXiv:2402.09683 names the complementary productive-versus-wasteful distinction. [verified: renamed to Modeling Assumption 1 in appendix; the link between K(x|y) and human verification cost is a modeling assumption, not a theorem; see A.6]

**Open question retained as ∅:** arXiv:2609.21117, arXiv:2605.23177, arXiv:2607.01904 report group-level effects (N=1237, N=802, etc.), whereas MTE is currently a six-participant pilot (N=6). Whether session-level τ_E distributions reproduce those group-level effects is not yet established.

**Verification note (v3.2).** Analyses in 6.1–6.4 use paper abstracts/summaries; full-text verification of the cited arXiv papers: ∅. Author names in References 8–12 are verified (v2.5). References 13–15 were verified against Zenodo pages by the author (2026-12-19). References 16–17 are TechRxiv preprints (not peer-reviewed). References 18–26 are metadata-verified (2026-12-20); full-text verification: ∅. Reference [27] is a standard methodological reference for partial identification. Appendix E is a rule-based audit of the deposited CSVs (exploratory; the author has seen the data). Theorem cross-reference (Section 6.4 → theory appendix) remains to be verified: ∅.

### 6.5 Convergent Preprint Proposals (Non-Peer-Reviewed)

Two TechRxiv preprints (not peer-reviewed as of 2026-12-19) propose constructs that align with MTE's direction:

He et al. (2026) [16] propose Time-To-Acceptance (TTA) — the time until AI output is accepted under a documented acceptance test — and the Human-AI Productivity Card (HAP Card) as a lightweight reporting artifact. TTA operates at the task level (complementary to τ_E's session-level granularity) and could serve as an outcome metric for dominance reporting (Section 3, Remark). HAP Card is a reporting standard, not a raw logger; it is a candidate for MTE Level 4 integration. The formal relationship between TTA and τ_E is not yet established.

Salama (2026) [17] proposes the Collaboration Protocol with measurable constructs: Intent Control Degree (ICD, 0.0–1.0), Intent Fidelity Index (IFI), and Context Roots (CR). IFI measures intent preservation across interactions — a candidate outcome dimension distinct from quality q. CR anchors ambiguity in interaction history, conceptually related to MTE's proposed "continuity overhead" (Section 10) but not equivalent: CR is a structural mechanism, continuity overhead is a temporal cost. Whether IFI correlates with q remains an open empirical question.

These preprints are cited as convergent proposals, not as validated evidence. MTE's core claims do not depend on them.

---

## 7. Ethics and Privacy

- The tool records only timings and button taps; it never records prompt or response text.
- Data remains on the participant's device; export is manual and consensual.
- Participant labels are short identifiers (P01, Pary, Pony, Liuna, Mahtab). Four of the five labels are first names or aliases supplied by the participants and used with their consent; P01 is a pseudonymous code. No contact details or chat content are stored.
- The author's sessions are a self-study; P01, Pary, Pony, Liuna, and Mahtab are independent participants who provided consent to share their session CSV.
- The MTE Logger is MIT-licensed and public for audit.

---

## 8. Data Availability

Raw CSV exports currently deposited in data/ (8 files):

- data/session_07_gemini.csv
- data/session_08_gemini_vpn.csv
- data/session_p01_chatgpt_level1.csv
- data/session_p01a_chatgpt_level2.csv
- data/session_pary_claude_vpn.csv
- data/session_pony_deepseek_vpn.csv
- data/session_liuna_gemini_vpn.csv
- data/session_mahtab_chatgpt_level2.csv

Only `session_08_gemini_vpn.csv` and `session_liuna_gemini_vpn.csv` contain event tables; the other six files are summary-only. Sessions 1–6 are early self-study calibration sessions; their raw CSVs were not deposited in the public data/ folder (∅). Their summary metrics are reported in Table 4.1. All independent-participant sessions (P01, P01a, Pary, Pony, Liuna, Mahtab) and Sessions 7–8 are publicly deposited.

∅-marked fields are recorded as-is and never imputed. Prior rows and values are not overwritten; new sessions are appended below existing rows with dated notes. The deposited CSVs were audited with fixed rules (Appendix E).

---

## 9. Use of AI

AI tools (Qwen, DeepSeek, Claude, Gemini) were used for code drafting, translation, editorial assistance, and drafting mathematical derivations. All measurements, protocol decisions, empirical interpretations, and theoretical claims remain the author's responsibility. No AI system is an author of this draft. Theoretical statements in Section 3 and the companion appendix were drafted with AI assistance under author supervision and verified by the author; the assumptions and fences stated there are part of the claim. Agreement among AI systems on a critique (e.g., Claude, Qwen, DeepSeek) is editorial input, not empirical validation.

---

## 10. Future Work

- **Level 1:** idle cap, t_active, median turn time, coverage metrics.
- **Level 2:** state separation into τ_friction (rework/wait) and τ_engagement (compose/review); supplies A_t (Corollary 1 necessary part).
- **Level 3:** quality factor q (self-report 1–5), τ_E,adjusted = τ_E / q; supplies q.
- **Level 4 (theory appendix):** operationalize M* and Ω* with proxies; address agentic instability; descriptive per-decision reporting (e.g., human review minutes per 1,000 AI actions; informally "review tax") as a descriptive phrase, not a KPI.
- **Descriptive record instead of a scalar:** report S_s = (A_s / N_done, q_s, N_fail, coverage, flags), where A_s is the duration of the union of observed activity intervals and N_done comes from a pre-registered decision registry with fixed completion and quality rules; if N_done = 0 or unknown, the ratio is ∅; report bounds [L, U] rather than a point estimate when no activity stream exists. Adopted from an external critique; untested on real sessions (∅).
- **T_∅ operationalization:** explicit ∅ flag, trace reconciliation with platform-side records, and a double-press guard (Logger v0.3 / v3.3). T_∅ is the denominator boundary that sets cross-team comparability of τ_E and coverage.
- **Conversation-export reconciliation:** compare T_logger with T_platform from original chat histories. Requires new data collection; not available for the current pilot (∅). This would validate T (turn count), not t_active or C_true.
- **Trace reconciliation via MLflow (Phase B):** MLflow traces only instrumented code paths; they can check turn completeness and request/response times but cannot validate t_active or C_true.
- **Passive instrumentation (later):** keystrokes, pause detection, screen state; would provide observed activity data independent of self-report.
- **Agentic oversight:** as LLM reasoning moves to autonomous agents, human-in-the-loop oversight remains essential (Ferrag et al. [26]); MTE should provide a session-level oversight-effort metric for agentic workflows.
- **Continuity Overhead (proposed new state or Level 4 metric):** inspired by Lee [15] ("context re-explanations", "correction requests") and by participant P01's UX feedback. Candidate states: "coordinate" (preparing context for a new session) or "transfer" (moving context between sessions). Kadowaki's "context re-acquisition cost" [13] is a related concept. The exact formalization is ∅.
- **State Diversity Index (H) for larger datasets:** the pilot's narrow effective state count (3 states in 11 sessions; 4 in Mahtab) limits H's range (1.05–1.53 bits). H should be recomputed on real sessions where rework > 0, pause > 0, or other > 0. Whether H correlates with q or ΔP is ∅.
- **Calibration Gap (self_over_logged):** the ratio ŝ/s between self-estimated and logged time. Independent participants (P01, Pary, Pony, Liuna, Mahtab) have ∅ for self_over_logged; author sessions require extraction. Related to METR (2025) and arXiv:2605.23177 (speedup illusion). Deferred to v3.3+.
- **Logger v0.3:** fix the tau_E_s column to divide by (T + T_∅) not T. Add visual feedback for Level 1. Define "Answer arrived" precisely (first token vs. end of streaming). Add reminder/fallback for missed state transitions. Add fields suggested by Charlotte: thread (new/existing), task type, completion (Q_comp). Add double-press guard for Level 1 median turn segmentation. Rename `session_p01a_chatgpt_level2.csv` to remove the invisible U+2009 character.
- **Audit extension:** extend the rule-based audit (Appendix E) to S1–S6 if the raw CSVs are recovered (currently ∅).
- **Prospective causal design:** pre-register covariates Z, crossover design (each tool under VPN and direct), Manski/Rosenbaum sensitivity bounds; no causal claim from N=14.
- **Multi-participant validation:** N=14 sessions from 6 participants (5 independent) now met (v3.2); next target ≥ 20 sessions from ≥ 8 participants, cross-geography, ≥ 2 raters for inter-rater agreement where possible.
- **Integration:** explore compatibility with Langfuse, Laminar, and MLflow trace feedback.

---

## 11. Conclusion

This N=6 pilot is not generalizability evidence; it tests operationalizability and cross-participant consistency. MTE Logger v0.2 ran without errors across 14 sessions, 5 tools, 6 participants, and mixed network conditions. The most informative result remains negative: comparable τ_E can hide opposite human experiences (S7 vs S8), matching Theorem 1 and motivating Level 2. Across five independent participants (P01, Pary, Pony, Liuna, Mahtab), all three dominant-state profiles appear — wait-dominant (P01a), compose-dominant (Pary, Mahtab), review-dominant (Pony) — demonstrating that the taxonomy captures generalizable activity patterns rather than author-specific ones. P01 and Liuna (Level 1) independently show the double-press UX issue and the failure of Level 1 to supply state decomposition; P01a, Pary, Pony, and Mahtab (Level 2) yield full decomposition — cross-participant evidence for Corollary 1. Liuna's median turn equals t_active under double-press, an additional Level 1 reliability finding; Mahtab shows that coverage can fall to 0.667 (T_∅ = 4) and that pause can exceed t_active by design (688.3 s; 67.6% of the session). State Diversity Index H is introduced as a descriptive metric of activity diversity over t_active states; it is not a measure of awareness or cognitive depth, and its range in the pilot is narrow (1.05–1.53 bits) because of the effective 3–4-state regime. Claims of review dominance are not supported in aggregate and are reported as such. An exploratory rule-based audit of the 8 deposited CSVs found no fatal mismatch (Appendix E). Next steps are larger multi-participant validation, the prospective causal design, Levels 1–4, UX fixes from P01 and Liuna, and the Logger v0.3 bug fix.

τ_E is a diagnostic signal for session-level friction, not an enterprise evaluation KPI. It is susceptible to fragmentation inversion (Appendix Theorem 2) and to dependence on how turns are segmented; for enterprise evaluation we recommend dominance/Pareto reporting over scalar collapse.

---

## Acknowledgments

Thanks to participant P01 (Charlotte) for data collection and UX feedback, and to participants Pary, Pony, Liuna, and Mahtab for their sessions. Thanks to MLflow maintainer Haoji Tang for technical feedback on a use-case profile (no endorsement implied), and to colleagues who provided informal critique on earlier drafts.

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
13. Kadowaki, N. (2026). Human-on-the-Loop: A Theory of Oversight Capacity, Its Failure Modes, and the Non-Delegable Residual in the Age of AI Agents. VURA Working Paper Series, No. 8, ISSN 2761-011X. DOI: 10.5281/zenodo.21971214.
14. Al-Mutairi, N. F. (2026). Desk Power and Concurrent Human-Speed Workflows: A Dual-Metric Framework for AI Infrastructure Decision-Making. International Journal of Engineering Research and Reviews, 14(2), 10–16. ISSN 2348-697X (Online). DOI: 10.5281/zenodo.20408317.
15. Lee (2026). Toward an AI Personalization Index: A 157-Day Single-User Case Study. DOI: 10.5281/zenodo.19433655.
16. He, C., Zhou, X., Wang, D., Xu, H., Liu, W., & Miao, C. (2026). Human-AI productivity claims should be reported as time-to-acceptance under explicit acceptance tests. TechRxiv. DOI: 10.36227/techrxiv.177040595.50580086.
17. Salama, M. (2026). The Collaboration Protocol: Silent Intent Inference as an Accountability Challenge in Human-LLM Interaction. TechRxiv. DOI: 10.36227/techrxiv.177006153.39365379.
18. Simkute, A., Tankelevitch, L., Kewenig, V., Scott, A. E., Sellen, A., & Rintel, S. (2025). Ironies of Generative AI: Understanding and Mitigating Productivity Loss in Human-AI Interaction. International Journal of Human–Computer Interaction. DOI: ∅ (metadata verified; full text ∅).
19. Qiao, H., Vermeulen, J., Fitzmaurice, G., & Matejka, J. (2025). To Use or Not to Use: Impatience and Overreliance When Using Generative AI Productivity Support Tools. CHI 2025. DOI: 10.1145/3706598.3714103.
20. Xu, X. T., Konnova, A., Gao, B., Peng, C., Vo, D., & Dow, S. P. (2025). Productive vs. Reflective: How Different Ways of Integrating AI into Design Workflows Affect Cognition and Motivation. CHI 2025. DOI: 10.1145/3706598.3713649.
21. Lee, H.-P., Sarkar, A., Tankelevitch, L., Drosos, I., Rintel, S., Banks, R., & Wilson, N. (2025). The Impact of Generative AI on Critical Thinking. CHI 2025. DOI: 10.1145/3706598.3713778.
22. Romeo, G., & Conti, D. (2025). Exploring automation bias in human-AI collaboration: a review and implications for explainable AI. AI & Society, 41, 259–278. DOI: 10.1007/s00146-025-02422-7.
23. Langer, M., Baum, K., & Schlicker, N. (2024). Effective Human Oversight of AI-Based Systems: A Signal Detection Perspective on the Detection of Inaccurate and Unfair Outputs. Minds and Machines. DOI: 10.1007/s11023-024-10671-9.
24. Wang, P., Liu, H., Zou, L., & Paas, F. (2026). Overloaded minds and machines: a cognitive load framework for human-AI symbiosis. Artificial Intelligence Review, 59, 109. DOI: 10.1007/s10462-026-11510-z.
25. Sioumalas-Christodoulou, K., & Tympas, A. (2025). AI metrics and policymaking: assumptions and challenges in the shaping of AI. AI & Society, 40, 4655–4670. DOI: 10.1007/s00146-025-02181-5.
26. Ferrag, M. A., et al. (2026). From LLM Reasoning to Autonomous AI Agents. IEEE Access. DOI: 10.1109/ACCESS.2026.3560907.
27. Manski, C. F. (2003). Partial Identification of Probability Distributions. Springer.

*References 8–12 are verified author lists (v2.5). References 13–15 verified against Zenodo pages on 2026-12-19 (v2.7). References 16–17 are TechRxiv preprints (not peer-reviewed). References 18–26 are metadata-verified (2026-12-20); full-text verification: ∅. Reference 27 is a standard methodological reference.*

*Note on [15]: Zenodo lists the creator as "1. Independent Researcher"; the family name "Lee" is inferred from the deposited file names (Lee_2026_AI_Personalization_Index_v3.pdf). Given name: ∅.*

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
| tau_E_s | τ_E in seconds (v0.2: divided by T only; bug noted in Section 5, L11) |
| tau_E_partial | yes/no |
| median_turn_s | Median turn including review |
| method | timer / estimated |
| idle_rule | manual pause only |

---

## Appendix E: Exploratory Data-Quality Audit

*Scope.* Rule-based audit of the 8 deposited CSV files in data/ (S7, S8, P01, P01a, Pary, Pony, Liuna, Mahtab). The author has seen the data; the audit is exploratory and is not a validation. S1–S6 are not deposited and are not audited (∅). No raters were used: the audit is scripted against fixed rules.

*Checks (7 per session).* Ck1: count of `missed_turn` events vs `turns_unrecorded` column. Ck2: count of `sent` vs `arrived` events (double-press detection). Ck3: order violations (arrived before sent; end without arrived). Ck4: coverage recomputation T / (T + T_∅) vs CSV value. Ck5: T column vs count of `arrived` events. Ck6: t_active from event timestamps vs CSV value. Ck7: sum of state durations vs t_active (Level 2 only).

*Availability.* Only `session_08_gemini_vpn.csv` and `session_liuna_gemini_vpn.csv` contain event tables. For the other six files (S7, P01, P01a, Pary, Pony, Mahtab), Ck1–Ck3, Ck5, and Ck6 are ∅ (not applicable). Ck7 is not applicable to Level-1 sessions (P01, Liuna).

*Results.*

| Session | Ck1 | Ck2 | Ck3 | Ck4 | Ck5 | Ck6 | Ck7 | Flags |
|---------|-----|-----|-----|-----|-----|-----|-----|-------|
| S7 | ∅ | ∅ | ∅ | ✓ | ∅ | ∅ | ⚠R | rounding Δ=0.1 s |
| S8 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | none |
| Liuna | ✓ | ⚠DP | ✓ | ✓ | ✓ | ✓ | — | double-press (L16) |
| P01 | ∅ | ∅ | ∅ | ✓ | ∅ | ∅ | — | summary-only |
| P01a | ∅ | ∅ | ∅ | ✓ | ∅ | ∅ | ✓ | none |
| Pary | ∅ | ∅ | ∅ | ✓ | ∅ | ∅ | ⚠R | rounding Δ=0.1 s |
| Pony | ∅ | ∅ | ∅ | ✓ | ∅ | ∅ | ⚠R | rounding Δ=0.1 s |
| Mahtab | ∅ | ∅ | ∅ | ✓ | ∅ | ∅ | ✓ | tool=∅; pause=688.3 s |

Legend: ✓ pass; ⚠R rounding artifact; ⚠DP known double-press; ∅ not applicable; — Level 1 (Ck7 N/A).

*Cell counts (8 sessions × 7 checks = 56 cells).* 20 pass; 4 flagged (3 rounding artifacts of Δ = 0.1 s in S7, Pary, Pony; 1 known double-press in Liuna, L16); 30 not applicable (summary-only files and Level-1 Ck7); 2 cells structurally not applicable (Ck7 for P01 and Liuna). Fatal mismatches: 0.

*Data-quality observations (not checks).*

1. Mahtab: `tool` field is blank in the deposited CSV (∅). ChatGPT is confirmed by the participant but is not re-verifiable from the CSV.
2. No `network` column exists in any CSV; network values in Table 4.1 come from session logs.
3. Tool naming is not standardized: S8 is "Gemini with vpn", S7 and Liuna are "Gemini".
4. The filename `session_p01a_chatgpt_level2.csv` contains an invisible U+2009 character after the extension; it should be renamed.
5. Only Mahtab has a non-zero `pause_s`; all other sessions have `pause_s = 0`.
6. Mahtab's pause (688.3 s) exceeds t_active (330.3 s); this is by design (pause is excluded from t_active). t_active + pause = 1018.6 s ≈ session duration (1019 s).

*Interpretation limits.* The audit checks internal consistency only. It cannot validate the recorded states against an independent record: original chat histories are not available (∅), and 6 of 8 deposited files lack event tables. An audit of S1–S6 is not possible because their raw CSVs are not deposited (∅).

*Reproducibility.* The audit is deterministic: the rules above, applied to the deposited CSV files, reproduce the table.