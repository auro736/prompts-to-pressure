# prompts-to-pressure

This repository contains the system prompts used in the experiments presented in the paper:

> **From Prompts to Pressure: Evaluating LLM-driven Agents for GPU Stress-code Generation**  
> Aurora Gensale, Giuseppe Esposito, Juan-David Guerrero-Balaguera, Josie E. Rodriguez Condia, Luca Cagliero, Matteo Sonza Reorda  
> Politecnico di Torino – Department of Control and Computer Engineering (DAUIN)  
> *Accepted at IOLTS 2026*

---

## Overview

The paper proposes a multi-agent LLM-based framework for the automated generation of GPU stress-testing code. Three specialized agents collaborate in an iterative Hardware-in-the-Loop pipeline:

- **Stress Code Expert** – generates the stress-testing code targeting a specified hardware feature.
- **Code Fixer** – debugs compilation and runtime errors by analyzing error logs.
- **Refiner** – analyzes profiling metrics and produces optimization directives for the next generation round.

This repository collectsthe sytstem prompts, which encode the agents' roles, constraints, and output format.

---

## Repository structure

```
prompts-to-pressure/
│
├── README.md
├── S1_application_generation_prompts.md   # Scenario 1: generation from scratch
└── S2_kernel_refinement_prompts.md        # Scenario 2: refinement of GPU-Burn
```

### S1 – Application generation

The framework autonomously generates and iteratively refines a CUDA workload compiled with `nvcc`. The generated applications are compared against GPU-Rodinia benchmarks.

### S2 – Kernel refinement

The original GPU-Burn C++ implementation is injected as the starting point. Agents are configured to explore PTX-based alternatives integrated into the existing C++ codebase and compiled with `g++`.

---

## Citation


