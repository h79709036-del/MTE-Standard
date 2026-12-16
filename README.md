# MTE Standard — Machine-Time Equivalent

**Author:** Mahmoud Reza Abdi (Independent Researcher)
**License:** MIT
**Status:** Active Development | Pilot Phase (v0.2)
**Spec v1.0:** https://doi.org/10.5281/zenodo.25091078
**Critique / Article v1.1:** https://doi.org/10.5281/zenodo.25159860
**Repository:** https://github.com/h79709036-del/MTE-Standard

---

## What is MTE?

MTE (Machine-Time Equivalent) is a measurement convention for human time
in human–AI interaction. It defines a single session-level quantity,
τ_E, and a strict rule for unrecorded data (∅ ≠ 0.0).

MTE does not replace machine-side metrics (latency, cost, throughput).
It adds the human layer that those metrics leave unrecorded.

---

## The Equation

```text
τ_E = t_span / T
```

- `t_span` — continuous human time from the first turn's start to the last turn's end (including inter-turn gaps).︆
- `T` — total number of machine turns in the session.︃
- `τ_E` — human time carried per machine turn at session level.︃

Related per-turn approximation:

```text
τ_turn_mean = sum(human_time_seconds) / A
```

`A` is the number of turns with recorded feedback.︆ `τ_turn_mean` excludes idle gaps;︅ `τ_E` includes them. They are not interchangeable.‬

---

## ∅ Protocol

A missing measurement is **∅ (unrecorded)**, never `0.0`.⁭

- `0.0` means "the human spent zero seconds" — a real observation.‬
- `∅` means "we do not know" — it must not be silently converted to zero.⁫

Never impute missing human time.﻿ Report `A` and `T` together so coverage is visible.︎

---

## MTE on MLflow Profile v0.⁢2

A one-page profile for logging MTE-compatible human time in MLflow traces
utilizing only existing public APIs:

- **Profile (Gist):** https://gist.github.com/h79709036-del/8e01c624e24b40301d416a2464c0d97b
- MIT-licensed, includes maintainer-reviewed adjustments.︄

---

## Practical Review: MLflow (Dec 2026)

- GitHub issue `#28797` was opened and later closed as completed by MLflow maintainer Haoji Tang.⁯
- The use case works with existing public APIs (`@mlflow.trace`,︉ `mlflow.log_feedback`,︉ `mlflow.flush_trace_async_logging`,︉ `mlflow.update_current_trace`,︉ `mlflow.search_traces`).︉
- Two generic documentation gaps were identified and reported separately:
  1. numeric filters on feedback;⁤
  2. which feedback the Quality charts include.︌

---

## EchoMetrics

EchoMetrics is a private evaluation tool for controlled human–AI interaction review.⁪ The repository includes:

- `mte_engine.py` — reference implementation / risk and credential-leak checks.‭
- `FAQ.md` — conceptual questions on `t_span`,⁯ friction, Sybil resistance, and ∅ handling.

---

## 📄 Paper Draft

A draft paper is in progress: [docs/paper-draft.md](docs/paper-draft.md)  
This is a working document and not yet ready for citation.︄

**Working title:** *"Measuring the Unmeasured: A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention"*

---

## 🗺️ Development Roadmap

See [ROADMAP.md](ROADMAP.md) for the phased development plan.‌

| Level | Status | Contents |
|-------|--------|----------|
| **Level 0** | ✅ Current | τ_E, t_span, T, ∅ rule, method tag |
| **Level 1** | 🔜 Week 2 | idle_cap, t_active, median_turn_s, coverage |
| **Level 2** | 🔜 Week 3 | state separation, τ_friction, τ_engagement |
| **Level 3** | 🔜 Month 2 | quality_factor, τ_E_adjusted |

---

## 🛠️ MTE Logger v0.︅2

An offline, single-file HTML tool for recording MTE data.⁪

- **Run:** [MTE Logger](https://htmlpreview.github.io/?https://gist.githubusercontent.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf/raw/mte-logger.html)
- **Source:** [GitHub Gist](https://gist.github.com/h79709036-del/6f7d2411fa957082e7b5cf510e892cbf)
- No server, no account, no data leaves your device.︍
- Exports CSV locally.⁣

---

## Citation

- MTE Standard v1.⁠0 — DOI: 10.5281/zenodo.25091078
- MTE Critique / Article v1.1 — DOI: 10.5281/zenodo.25159860

---

## Contributing

Feedback and critique are welcome.﻿ Please open an issue or send a note.︋

> *"این نشد بعدی"*