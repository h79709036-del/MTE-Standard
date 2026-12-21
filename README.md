# MTE Standard — Machine-Time Equivalent

**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**License:** MIT  
**Status:** Active Development | Pilot Phase (v3.0 Draft — Locked)  
**Latest Locked Release:** paper-v3.0-draft — https://doi.org/10.5281/zenodo.25480696  
**Spec v1.0:** https://doi.org/10.5281/zenodo.25091078  
**Critique / Article v1.1:** https://doi.org/10.5281/zenodo.25159860  
**Paper Draft v3.0:** docs/paper-draft.md  
**Theory Appendix:** docs/theory-appendix.md  
**Latest Locked Release:** paper-v2.8-draft — https://doi.org/10.5281/zenodo.25427903 (v3.0 pending lock)  
**Repository:** https://github.com/h79709036-del/MTE-Standard

---

## What is MTE?

MTE (Machine-Time Equivalent) is a measurement convention for human time in human–AI interaction. It defines a session-level quantity τ_E and a strict ∅-protocol for unrecorded data.

---

## The Equation

```
τ_E = t_active / (T + T_∅)
```

- `t_active` — active human time in seconds (manual pauses excluded)
- `T` — number of recorded machine turns
- `T_∅` — number of unrecorded turns (marked ∅)
- `τ_E` — mean human time per turn at session level

**∅ Protocol:** A missing measurement is ∅ (unrecorded), never 0.0.

---

## Pilot Study (v3.0)

- **13 sessions, N=5 (1 author + 4 independent participants: P01, Pary, Pony, Liuna), 5 tools** (Qwen, DeepSeek, Gemini, ChatGPT, Claude)
- **Level split:** 11 Level 2 state sessions; 2 Level 1 sessions (P01, Liuna) with no state decomposition
- **Deposited raw data:** `data/` includes S7, S8, P01, P01a, Pary, Pony, Liuna. Early self-study sessions S1–S6 raw CSVs are not deposited (∅; summary metrics in paper).
- **Paper draft:** `docs/paper-draft.md`
- **Companion theory appendix:** `docs/theory-appendix.md`
- **Key findings:**
  - Sessions 7 vs 8 (comparable τ_E 40.2 vs 34.6 s, opposite state distributions) illustrate the Non-Identifiability Theorem.
  - Independent Level 2 participants show all three dominant-state profiles (wait-dominant P01a, compose-dominant Pary, review-dominant Pony).
  - Level 1 vs Level 2 distinction is empirically illustrated (P01, Liuna vs P01a, Pary, Pony); Level 1 double-press UX issue is confirmed independently by P01 and Liuna.
  - τ_E summary: all sessions mean 71.4 s, median 60.4 s; complete sessions (n=12, excl. S6) mean 76.5 s, median 60.85 s.
  - **State Diversity Index (H):** descriptive only (not evaluative); mean 1.42 bits, range 1.05–1.53 across 11 Level 2 sessions.

---

## MTE Logger v0.2

Offline single-file HTML tool. No installation, no server, no data leaves device.

- **Run:** https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- **Source:** https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Theoretical Foundations

**Main paper (v3.0):**
- **Theorem 1:** Non-Identifiability of C_true from timestamp telemetry
- **Corollary 1:** Minimal auxiliary observations {A_t, q, scale}
- **Dominance Reporting (Remark):** component-wise comparison over outcome vector Y; no arbitrary scalar weights

**Companion theory appendix (Level-4 constructs; not validated in pilot):**
- **Theorem 2:** Fragmentation Inversion of τ_E
- **Theorem 3:** Back-door identification of t_base (prospective design only)
- **Modeling Assumption 1:** Algorithmic lower bound W_min ≥ c·K(x|y) (K uncomputable; L_θ is proxy only)
- **Remark 1:** Exponential benchmark case for τ_E efficiency (fenced; human data typically heavy-tailed)
- **M* and Ω*:** theoretical constructs (not computed in pilot)

---

## Roadmap

| Level | Focus | Status |
|-------|-------|--------|
| 0 | τ_E, t_active, T, T_∅, ∅ protocol | ✅ Pilot complete (13 sessions, N=5) |
| 1 | idle_cap, median_turn_s, coverage | 🔜 Planned |
| 2 | τ_friction, τ_engagement (state separation), H | ✅ Implemented in pilot; refinement planned |
| 3 | quality_factor q, Q_comp, τ_E_adjusted | 🔜 Planned |
| 4 | M*, Ω*, causal baseline, continuity overhead, agentic stability | 🔬 Theoretical |

---

## MTE on MLflow Profile v0.2

A one-page profile for logging MTE-compatible human time in MLflow traces. Maintainer-reviewed (Haoji Tang, Dec 2026).

- **Profile:** https://gist.github.com/h79709036-del/8e01c624e24b40301d416a2464c0d97b

---

## Citation

- MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078
- MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860
- Paper Draft v3.0 — `docs/paper-draft.md` (Working Draft, NOT ready for citation)
- Locked Release v3.0 — `paper-v3.0-draft` — https://doi.org/10.5281/zenodo.25480696
- Locked Release v2.8 — `paper-v2.8-draft` — https://doi.org/10.5281/zenodo.25427903
- Concept DOI (all versions): 10.5281/zenodo.25136331

---

## Contributing

Feedback and critique are welcome. Please open an issue or send a note.

"این نشد بعدی"