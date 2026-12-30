# MTE Standard — Machine-Time Equivalent

**Author:** Mahmoud Reza Abdi (Independent Researcher)
**License:** MIT
**Status:** Active Development | Pilot Phase (v3.2 Draft — Locked)
**Latest Locked Release:** paper-v3.2-draft — https://doi.org/10.5281/zenodo.25807998
**Prior Locked Release:** paper-v3.1-draft — https://doi.org/10.5281/zenodo.25579468
**Spec v1.0:** https://doi.org/10.5281/zenodo.25091078
**Critique / Article v1.1:** https://doi.org/10.5281/zenodo.25159860
**Paper Draft v3.2:** docs/paper-draft.md
**Theory Appendix:** docs/theory-appendix.md
**Repository:** https://github.com/h79709036-del/MTE-Standard

---

## What is MTE?

MTE (Machine-Time Equivalent) is a measurement convention for human time in human–AI interaction. It defines a session-level quantity τ_E and a strict ∅-protocol for unrecorded data.

---

## The Equation
τ_E = t_active / (T + T_∅)
- `t_active` — active human time in seconds (manual pauses excluded)
- `T` — number of recorded machine turns
- `T_∅` — number of unrecorded turns (marked ∅)
- `τ_E` — mean human time per turn at session level

**∅ Protocol:** A missing measurement is ∅ (unrecorded), never 0.0.

---

## Pilot Study (v3.2)

- **14 sessions, N=6 (1 author + 5 independent participants: P01, Pary, Pony, Liuna, Mahtab), 5 tools** (Qwen, DeepSeek, Gemini, ChatGPT, Claude)
- **Level split:** 12 Level 2 state sessions; 2 Level 1 sessions (P01, Liuna) with no state decomposition
- **Deposited raw data:** `data/` includes 8 CSVs (S7, S8, P01, P01a, Pary, Pony, Liuna, Mahtab). Early self-study sessions S1–S6 raw CSVs are not deposited (∅; summary metrics in paper).
- **Paper draft:** `docs/paper-draft.md`
- **Companion theory appendix:** `docs/theory-appendix.md`
- **Data-quality audit (Appendix E):** rule-based, exploratory on the 8 deposited CSVs — 0 fatal mismatches, 3 rounding artifacts (Δ=0.1 s), 1 known double-press (Liuna), 30 not-applicable cells (six of eight files are summary-only).
- **Key findings:**
  - Sessions 7 vs 8 (comparable τ_E 40.2 vs 34.6 s, opposite state distributions) illustrate the Non-Identifiability Theorem.
  - Independent Level 2 participants show all three dominant-state profiles (wait-dominant P01a, compose-dominant Pary & Mahtab, review-dominant Pony).
  - Level 1 vs Level 2 distinction is empirically illustrated (P01, Liuna vs P01a, Pary, Pony, Mahtab); Level 1 double-press UX issue is confirmed independently by P01 and Liuna.
  - Mahtab is the first session with T_∅ = 4 (coverage 0.667), the first non-zero `other` (12.4 s), and the first non-zero pause (688.3 s; 67.6% of session duration; pause is excluded from t_active by design).
  - τ_E summary: all 14 sessions mean 68.3 s, median 59.45 s; complete sessions (n=12, excl. S6 & Mahtab, both partial) mean 76.5 s, median 60.85 s.
  - **State Diversity Index (H):** descriptive only (not evaluative), computed over t_active states (pause excluded and reported separately as pause_share); mean 1.41 bits, range 1.05–1.53 across 12 Level 2 sessions.
  - τ_E is positioned as a session-level diagnostic signal, not an enterprise KPI (per v3.1; dominance/Pareto reporting over scalar collapse).

---

## MTE Logger v0.2

Offline single-file HTML tool. No installation, no server, no data leaves device.

- **Run:** https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- **Source:** https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Theoretical Foundations

**Main paper (v3.2):**
- **Theorem 1:** Non-Identifiability of C_true from timestamp telemetry (with Partial-Identification Remark under bounded-noise assumptions; Manski 2003)
- **Corollary 1:** Auxiliary observations (A_t as one operationalization, not unique minimal; alternatives listed)
- **Dominance Reporting (Remark):** component-wise comparison over outcome vector Y; no arbitrary scalar weights

**Companion theory appendix (Level-4 constructs; not validated in pilot):**
- **Theorem 2:** Fragmentation Inversion of τ_E
- **Theorem 3:** Back-door identification of t_base (prospective design only)
- **Modeling Assumption 1:** Algorithmic lower bound W_min ≥ c·K(x|y) (K uncomputable; L_θ is proxy only)
- **Remark 1:** Exponential benchmark case for τ_E efficiency (fenced; human data typically heavy-tailed)
- **M* and Ω*:** theoretical constructs (not computed in pilot)
- **HCE:** deprecated; retained in theory appendix only as Modeling Assumption (illustrative, unvalidated)

---

## Roadmap

| Level | Focus | Status |
|-------|-------|--------|
| 0 | τ_E, t_active, T, T_∅, ∅ protocol | ✅ Pilot complete (14 sessions, N=6) |
| 1 | idle_cap, median_turn_s, coverage | 🔜 Planned |
| 2 | τ_friction, τ_engagement (state separation), H over t_active states | ✅ Implemented in pilot; refinement planned |
| 3 | quality_factor q, Q_comp, τ_E_adjusted | 🔜 Planned |
| 4 | M*, Ω*, causal baseline, continuity overhead, agentic stability, descriptive record S_s | 🔬 Theoretical |

---

## MTE on MLflow Profile v0.2

A one-page profile for logging MTE-compatible human time in MLflow traces. Maintainer-reviewed (Haoji Tang, Dec 2026).

- **Profile:** https://gist.github.com/h79709036-del/8e01c624e24b40301d416a2464c0d97b

---

## Citation

- MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078
- MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860
- Paper Draft v3.2 — `docs/paper-draft.md` (Working Draft, NOT ready for citation)
- Locked Release v3.2 — `paper-v3.2-draft` — https://doi.org/10.5281/zenodo.25807998
- Locked Release v3.1 — `paper-v3.1-draft` — https://doi.org/10.5281/zenodo.25579468
- Locked Release v3.0 — `paper-v3.0-draft` — https://doi.org/10.5281/zenodo.25480696
- Locked Release v2.8 — `paper-v2.8-draft` — https://doi.org/10.5281/zenodo.25427903
- Concept DOI (all versions): 10.5281/zenodo.25136331

---

## Contributing

Feedback and critique are welcome. Please open an issue or send a note.
