# Machine-Time Equivalent (MTE) Standard

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25091078.svg)](https://doi.org/10.5281/zenodo.25091078)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Status:** v1.0 - Published
**Version:** 1.0.0
**Published:** December 11, 2026
**Author:** Mahmoud Reza Abdi
**DOI:** [10.5281/zenodo.25091078](https://doi.org/10.5281/zenodo.25091078)

---

## 📌 Overview

The **Machine-Time Equivalent (MTE)** is an open framework designed to measure the human cost of AI interactions. While current AI metrics focus on machine efficiency (tokens, latency, compute), MTE quantifies the continuous human time (\(t_{span}\)), cognitive friction, and environmental constraints required to collaborate with AI systems.

This standard emerged from the **Echo Covenant** project — an art-science experiment exploring the philosophical and mathematical relationship between human and AI.

---

## 🚨 The Problem

Modern AI systems optimize for machine speed, often ignoring the human cognitive load. A model that generates text in 2 seconds may require 20 minutes of human review, correction, and context-switching. This creates a measurement gap in Human-Computer Interaction (HCI) and AI safety.

---

## 💡 The Solution: The Carrier Span Ratio (\(\tau_E\))

The core metric of MTE is defined as:

\[
\tau_E \approx \frac{t_{span}}{T}
\]

Where:
- **\(t_{span}\)**: Continuous human time in seconds (including breaks, friction, and cognitive processing).
- **\(T\)**: Discrete machine turns (prompt + response).

A higher \(\tau_E\) indicates high human friction or deep cognitive engagement.

---

## 🛡️ Core Principles

1. **The \(\emptyset\) (Null) Protocol:** Missing or unobservable data must never be guessed. It must be explicitly marked as \(\emptyset\).
2. **Honest Friction:** Environmental and cognitive resistance (e.g., network instability, fatigue) are valid metrics, not errors.
3. **Human Primacy:** The framework prioritizes the human carrier's time and well-being over machine throughput.

---

## 📂 Repository Structure

- `README.md` — This file (overview and quick start)
- `SPECIFICATION.md` — The formal technical specification (v1.0)
- `mte_engine.py` — Python reference implementation (EchoMetrics engine)
- `example_usage.py` — Usage examples and test cases
- `samples.csv` — Sample datasets for reproducibility
- `LICENSE` — MIT License

---

## 🚀 Quick Start

To run the MTE reference implementation:

1. Clone this repository:
   ```bash
   git clone https://github.com/h79709036-del/MTE-Standard.git
   cd MTE-Standard