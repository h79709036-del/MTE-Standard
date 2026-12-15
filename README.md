# Machine-Time Equivalent (MTE) Standard

**Author:** Mahmoud Reza Abdi (Independent Researcher)  
**License:** MIT  
**Status:** Active Development | Practically Reviewed  

---

## Overview
The **Machine-Time Equivalent (MTE)** is an open framework for measuring the hidden human cost — cognitive friction, continuous time ($t_{span}$), and review burden — required to collaborate with AI systems. It shifts the focus from machine efficiency to human temporal sovereignty.

---

## Core Metrics & Notation
- **$\tau_E$ (Tau-E):** The fundamental MTE ratio, calculated as $t_{span} / T$ (total continuous human time divided by the number of AI interaction turns).
- **$\tau_{turn\_mean}$:** The mean human time invested per individual turn (for granular session analysis).
- **$\emptyset$ (Empty Set):** Denotes "unrecorded" or "not applicable". In MTE, $\emptyset$ is **never** treated as `0` to preserve data integrity and prevent false baseline assumptions.

---

## Practical Review: MLflow (Dec 2026)
The MTE tracing specification was reviewed by MLflow maintainer Haoji Tang through GitHub Issue [#28797](https://github.com/mlflow/mlflow/issues/28797) (closed as `completed`).

- The review identified two documentation gaps in MLflow's tracing API (metadata filtering limitations and session-level counting), which MLflow addressed separately.
- The resulting profile, refined through this exchange, is maintained here as an external convention:
  - **[MTE on MLflow Profile v0.2](https://gist.github.com/h79709036-del/8e01c624e24b40301d416a2464c0d97b)** *(MIT-licensed, includes maintainer-reviewed adjustments)*

---

## Published Versions (DOI)
The MTE ecosystem is formally registered via CERN's Zenodo to ensure immutability and academic traceability:

1. **MTE Specification v1.0 (The Technical Foundation):**  
   - DOI: [10.5281/zenodo.25091078](https://doi.org/10.5281/zenodo.25091078)  
   - Focus: Core definitions, the $\tau_E$ formula, and the Null Protocol.

2. **MTE v1.1: When the Machine Takes Our Time (The Crypto Critique):**  
   - DOI: [10.5281/zenodo.25159860](https://doi.org/10.5281/zenodo.25159860)  
   - Focus: An essay critiquing extractive digital models through the lens of human cognitive debt, including self-critique of the MTE framework.

---

## EchoMetrics (Reference Implementation)
The open-source Python reference implementation (**EchoMetrics**) demonstrates how to calculate MTE metrics. The primary evaluation tool is currently maintained privately for controlled human-AI interaction assessment.
- `mte_engine.py`: The core logic.
- `FAQ.md`: Technical clarifications.

---

## Contributing
I am an independent researcher without institutional affiliation. I welcome rigorous, honest technical critique.

If you find flaws in the mathematical structure, the HCI perspective, or the implementation, **please open an issue**. Truth and structural integrity are the only metrics that matter here.

> *"این نشد بعدی"*