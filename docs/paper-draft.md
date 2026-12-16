# A Single-Participant Pilot of the Machine-Time Equivalent (MTE) Convention

**Status:** Working Draft — NOT ready for citation
**Author:** Mahmoud Reza Abdi (Independent Researcher)
**Date:** December 2026

## Abstract
The rapid integration of Large Language Models (LLMs) into workflows has created a measurement gap: current metrics evaluate machine efficiency (tokens/sec, latency) but fail to quantify the human cognitive and temporal cost of generating and validating AI outputs. This paper reports a single-participant pilot study using the Machine-Time Equivalent (MTE) framework to measure the relationship between continuous human time (t_span) and discrete machine turns (T).

## 1. Introduction
- The measurement gap in HCI and AI safety
- Why current benchmarks miss human friction
- The MTE proposal: τ_E = t_span / T

## 2. Method
### 2.1 Definitions
- t_span: continuous human time in seconds
- T: discrete machine turns
- τ_E (Carrier Span Ratio): τ_E ≈ t_span / T
- ∅ (Void): explicit marker for unrecorded/missing data

### 2.2 Pilot Design
- Single participant (self-study, N=1)
- Sessions logged via MTE Logger v0.2 (offline HTML tool)
- Logged fields: start, sent, arrived, review, end, network_condition, rework
- Models tested: Qwen, DeepSeek, Gemini (network conditions noted)

### 2.3 Data Collection
- N sessions recorded (to be completed by Jan 5, 2027)
- CSV exports per session, SHA-256 hashes preserved
- ∅ used whenever data could not be recorded

## 3. Results
- Preliminary observations (pilot ongoing)
- τ_E distribution per session and per model
- Effect of network_condition (VPN/direct) on t_span
- Rework rate (0 vs ∅ distinction)
| Session | Tool | Network | T | τ_E (s) | Wait % | Review % |
|---------|------|---------|---|---------|--------|----------|
| 1 | Qwen | VPN | 1 | 30.8 | 41.0% | 13.0% |
| 2 | Qwen | VPN | 1 | 61.3 | 50.0% | 21.7% |
| 3 | Qwen | VPN | 2 | 119.5 | 25.2% | 51.0% |
| 4 | DeepSeek | Direct | 4 | 60.4 | 19.2% | 41.7% |
| 5 | DeepSeek | Direct | 1 | 31.1 | 18.3% | 31.5% |
| 6 | DeepSeek | Direct | 3 | 13.8 | ~19%* | ~36%* |
| 7 | Gemini | VPN* | 2 | 40.2 | 11.9% | 36.5% |

## 4. Limitations
1. T inversion: low τ_E ≠ better AI
2. Idle time included in t_span (no idle_cap yet)
3. Friction vs engagement not separated
4. φ/ρ/δ have no mathematical formula yet
5. Output quality not measured (no quality_factor)
6. Single-participant pilot (N=1)
7. VPN confounded with tool identity

## 5. Future Work
- Level 1: idle_cap, t_active, median_turn_s, coverage
- Level 2: state separation, τ_friction, τ_engagement
- Level 3: quality_factor, τ_E_adjusted
- Multi-participant validation (pending)

## 6. Conclusion
A single-participant pilot is not evidence of generalizability, but it is sufficient to test the *operationalizability* of the MTE convention: can a human actually log these fields honestly and reproducibly? The pilot answers that question.

## References
- MTE Standard (Specification v1.0/v1.1): DOI 10.5281/zenodo.25091078
- MTE v1.1 (When the Machine Takes Our Time): DOI 10.5281/zenodo.25159860

## Appendix A: Tool
MTE Logger v0.2 (HTML offline)
Repository: https://github.com/h79709036-del/MTE-Standard

## Appendix B: Raw Data
CSV exports attached with each session; ∅-marked fields recorded as-is.