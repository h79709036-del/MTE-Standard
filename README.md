# MTE Standard — Machine-Time Equivalent

**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**License:** MIT  
**Status:** Active Development | Pilot Phase (v2.7 Draft)  
**Spec v1.0:** https://doi.org/10.5281/zenodo.25091078  
**Critique / Article v1.1:** https://doi.org/10.5281/zenodo.25159860  
**Paper Draft v2.7:** docs/paper-draft.md  
**Repository:** https://github.com/h79709036-del/MTE-Standard

---

## What is MTE?

MTE (Machine-Time Equivalent) is a measurement standard for human time in human–AI interaction. It defines a session-level quantity τ_E and a strict ∅-protocol for unrecorded data.

---

## The Equation
τ_E = t_active / (T + T_∅)

- `t_active` — active human time in seconds (manual pauses excluded)
- `T` — number of recorded machine turns
- `T_∅` — number of unrecorded turns (marked ∅)
- `τ_E` — mean human time per turn at session level

**∅ Protocol:** A missing measurement is ∅ (unrecorded), never 0.0.

---

## Pilot Study

- **10 sessions, N=2 (two participants), 4 tools** (Qwen, DeepSeek, Gemini, ChatGPT)
- **Raw data:** data/ folder (selected sessions; see paper for full table)
- **Paper draft:** docs/paper-draft.md
- **Key finding:** Sessions 7 vs 8 (comparable τ_E, opposite state distributions) **illustrate** the Non-Identifiability Theorem.

---

## MTE Logger v0.2

Offline single-file HTML tool. No installation, no server, no data leaves device.

- **Run:** https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html
- **Source:** https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf

---

## Theoretical Foundations (v2.7)

- **Theorem 1:** Non-Identifiability of C_true from timestamp telemetry
- **Theorem 2:** Fragmentation Inversion of τ_E
- **Theorem 3:** Back-Door causal identification of t_base (prospective design)
- **Theorem 4:** Algorithmic lower bound W_min ≥ c·K(x|y) (modeling assumption)
- **M* and Ω*:** Level-4 theoretical constructs (not computed in pilot)
- **State Diversity Index (H):** descriptive, non-evaluative; bounded by log₂(6)

---

## Roadmap

| Level | Focus | Status |
|-------|-------|--------|
| 0 | τ_E, t_active, T, T_∅, ∅ protocol | ✅ Pilot complete (10 sessions, N=2) |
| 1 | idle_cap, median_turn_s, coverage | 🔜 Planned |
| 2 | τ_friction, τ_engagement (state separation) | 🔜 Planned |
| 3 | quality_factor, τ_E_adjusted | 🔜 Planned |
| 4 | M*, Ω*, causal baseline, agentic stability | 🔬 Theoretical |

---

## MTE on MLflow Profile v0.2

A one-page profile for logging MTE-compatible human time in MLflow traces. Maintainer-reviewed (Haoji Tang, Dec 2026).

- **Profile:** https://gist.github.com/h79709036-del/8e01c624e24b40301d416a2464c0d97b

---

## Citation

- MTE Standard v1.0 — DOI: 10.5281/zenodo.25091078
- MTE v1.1 (When the Machine Takes Our Time) — DOI: 10.5281/zenodo.25159860
- Paper Draft v2.7 — docs/paper-draft.md (Working Draft, NOT ready for citation)

---

## Contributing

Feedback and critique are welcome. Please open an issue or send a note.

"این نشد بعدی"