# Machine-Time Equivalent (MTE) Specification v1.0
**Status:** Draft for Review
**Author:** Mahmoud Reza Abdi
**Date:** December 11, 2026

## 1. Abstract
The rapid integration of Large Language Models (LLMs) into enterprise workflows has created a critical measurement gap. Current metrics evaluate machine efficiency (tokens per second, inference latency) but fail to quantify the human cognitive and temporal cost required to generate and validate AI outputs. This document introduces the Machine-Time Equivalent (MTE), a formal framework for measuring the interaction between discrete machine processing and continuous human time.

## 2. Core Definitions
### 2.1 Continuous Human Time (t_span)
The total calendar time (in seconds) from the first human interaction to the final validation of an AI output, including cognitive processing, breaks, and environmental friction (e.g., network instability).

### 2.2 Discrete Machine Turns (T)
The total number of completed interactions (prompt + response) within t_span. Incomplete interactions are explicitly marked as T_partial.

### 2.3 The Carrier Span Ratio (\tau_E)
The core metric of the MTE framework, defined as:
\[
 \tau_E \approx \frac{t_{span}}{T} 
\]
This ratio quantifies the average human time invested per machine turn. A higher \tau_E indicates significant human friction or deep cognitive engagement.

## 3. The \emptyset (Null) Protocol
In alignment with AI safety and epistemic integrity, the MTE framework mandates the use of \emptyset (Null) for missing or unobservable data. 
- Systems implementing MTE must never estimate unrecorded t_span or infer missing data.
- If a session is interrupted or truncated, it must be explicitly logged as T_partial with a recorded \emptyset for the missing components.

## 4. Future Variables (Draft)
- **Friction (\phi):** The environmental or cognitive resistance encountered during t_span.
- **Resonance (\rho):** The qualitative alignment between human intent and machine output.
- **Decay (\delta):** The degradation of context over extended t_span.

## 5. Reproducibility and Open Source
The reference implementation of the MTE framework, including the Python-based calculation engine (EchoMetrics), will be provided in this repository to ensure full reproducibility for researchers and enterprise compliance teams.