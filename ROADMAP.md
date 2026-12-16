# MTE Development Roadmap

## Current Status: v0.2 (Pilot Phase)
- Formula: τ_E = t_span / T
- Tool: MTE Logger v0.2 (HTML offline)
- Data: N sessions (ongoing pilot)
- DOI: 10.5281/zenodo.25159860

## Known Limitations
1. T inversion: low τ_E ≠ better AI
2. Idle time included in t_span (no idle_cap yet)
3. Friction/engagement not separated
4. φ/ρ/δ have no mathematical formula
5. Output quality not measured (no quality_factor)
6. Single-participant pilot (N=1, self-study)
7. VPN confounded with tool identity (Qwen vs DeepSeek)

## Planned Levels
- Level 0: τ_E + ∅ rule + method tag ✅ (current)
- Level 1: idle_cap + t_active + median_turn_s + coverage
- Level 2: state separation + τ_friction + τ_engagement
- Level 3: quality_factor + τ_E_adjusted

## Paper Timeline
- Pilot completion: Jan 5, 2027
- Draft paper: docs/paper-draft.md
- Multi-participant validation: TBD