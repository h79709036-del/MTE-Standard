# Changelog

All notable changes to the MTE Standard project will be documented in this file.

## [Unreleased]
### Changed
- Status updated to "Practically Reviewed".
- EchoMetrics clarified as private evaluation tool (reference implementation only).

### Added
- Persian phrase "این نشد بعدی" (If this didn't work, the next one will) in Contributing section.

## [1.1.0] - 2026-12-14
### Added
- MTE on MLflow Profile v0.1 (initial draft).
- GitHub Issue #28797 opened on mlflow/mlflow.
- Second Zenodo DOI registration: 10.5281/zenodo.25159860.
- Essay: "When the Machine Takes Our Time (The Crypto Critique)" — self-critique of MTE framework through lens of human cognitive debt.

### Changed
- Expanded MTE scope from pure metric to include critique of extractive digital models.

## [1.0.0] - 2026-12-11
### Added
- Initial release of the Machine-Time Equivalent (MTE) Specification.
- Core definitions for Continuous Human Time ($t_{span}$) and Discrete Machine Turns ($T$).
- Introduction of the Carrier Span Ratio ($\tau_E$).
- The $\emptyset$ (Null) Protocol for handling missing data.
- Reference Python implementation (`mte_engine.py`) for calculating metrics and detecting security leaks.
- Example usage script (`example_usage.py`).
- MIT License and Zenodo DOI registration (10.5281/zenodo.25091078).