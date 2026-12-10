# Machine-Time Equivalent (MTE) Standard

**Status:** Draft for Public Review
**Version:** 1.0

## 📌 Overview
The **Machine-Time Equivalent (MTE)** is an open framework designed to measure the human cost of AI interactions. While current AI metrics focus on machine efficiency (tokens, latency, compute), MTE quantifies the continuous human time (\(t_{span}\)), cognitive friction, and environmental constraints required to collaborate with AI systems.

## 🚨 The Problem
Modern AI systems optimize for machine speed, often ignoring the human cognitive load. A model that generates text in 2 seconds may require 20 minutes of human review, correction, and context-switching. This creates a measurement gap in Human-Computer Interaction (HCI) and AI safety.

## 💡 The Solution: The Carrier Span Ratio (\(\tau_E\))
The core metric of MTE is defined as:
\[
 \tau_E \approx \frac{t_{span}}{T} 
\]
Where:
*   \(t_{span}\): Continuous human time in seconds (including breaks, friction, and cognitive processing).
*   \(T\): Discrete machine turns (prompt + response).

A higher \(\tau_E\) indicates high human friction or deep cognitive engagement.

## 🛡️ Core Principles
1.  **The \(\emptyset\) (Null) Protocol:** Missing or unobservable data must never be guessed. It must be explicitly marked as \(\emptyset\).
2.  **Honest Friction:** Environmental and cognitive resistance (e.g., network instability, fatigue) are valid metrics, not errors.
3.  **Human Primacy:** The framework prioritizes the human carrier's time and well-being over machine throughput.

## 📂 Repository Structure
*   `SPECIFICATION.md`: The formal technical specification (v1.0).
*   *(Coming Soon)* `engine/`: The Python reference implementation (EchoMetrics).
*   *(Coming Soon)* `data/`: Sample datasets and reproducibility logs.
## 🚀 Quick Start
To run the MTE reference implementation:

1. Clone this repository.
2. Import the engine in your Python script:
   ```python
   from mte_engine import calculate_mte_metrics
   
   result = calculate_mte_metrics("Your prompt", "AI response")
   print(result)
## 🤝 Contributing
This is an open standard. We welcome review, critique, and contributions from researchers in HCI, AI Safety, and Enterprise Architecture.

---
*This standard is released under the MIT License.*