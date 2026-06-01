# ⚡ ThermoTrainLab

**Interactive Stochastic Thermodynamics of Neural Network Training**

[![Daily Webapp](https://img.shields.io/badge/daily--webapp-%2318-orange)](https://github.com/middesurya)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What is this?

ThermoTrainLab is an interactive web simulator exploring the deep physics connecting stochastic gradient descent (SGD), free energy minimization, entropy production, and Landauer's principle in neural network training.

Built in response to the Bay Area thermodynamic computing revolution — Extropic's 10,000× efficiency claims and Normal Computing's $50M Samsung raise — this tool makes the physics of AI training tangible and interactive.

## 🔬 Simulations

### 1. SGD as Free Energy Minimization
Watch 50 SGD particles navigate a loss landscape while the free energy decomposition **F = U − TS** updates in real-time. Adjust learning rate (temperature) and batch size (noise scale) to see how they affect exploration vs exploitation.

### 2. Entropy Production During Training
Visualize the irreversibility of gradient descent. Track total entropy production, system/environment entropy changes, work done, and the Jarzynski equality connecting non-equilibrium training to equilibrium free energy.

### 3. Landauer's Principle for Weight Updates
Every bit erased during a weight update costs at least **kT·ln(2) ≈ 2.87×10⁻²¹ J**. See how modern GPUs operate at 10⁶−10⁹× above this fundamental limit, and why thermodynamic computing matters.

### 4. Boltzmann Machine Sampling (Ising Model)
A live Ising model simulation showing how probabilistic bits (p-bits) — the core of Extropic's thermodynamic chips — naturally sample from Boltzmann distributions. Watch the phase transition at the critical temperature T_c ≈ 2.27.

### 5. Thermodynamic vs Digital Energy Race
Compare GPU and thermodynamic chip energy consumption across model sizes on a log scale. See the potential 100-10,000× energy savings for probabilistic AI workloads.

## 🚀 Getting Started

```bash
# Just open the HTML file
open index.html

# Or serve locally
npx serve .
```

## 📚 Key References

- [SGD as Free Energy Minimization](https://arxiv.org/abs/2505.23489) (2025)
- [Stochastic Thermodynamics of Associative Memory](https://arxiv.org/abs/2601.01253) (2026)
- [Extropic: Thermodynamic Computing From Zero to One](https://extropic.ai/writing/thermodynamic-computing-from-zero-to-one)
- [Thermodynamic Bounds on Energy in DNNs](https://arxiv.org/abs/2503.09980) (2025)
- [Normal Computing Raises $50M from Samsung](https://fortune.com/2026/03/25/normal-computing-raises-50m-from-samsung-catalyst-ai-chip-costs-power-demands/)

## 🏗️ Tech Stack

Single-file HTML + vanilla JavaScript + Canvas API. Zero dependencies. Zero build step.

## 📄 License

MIT — Built by [Surya Midde](https://github.com/middesurya) as Daily Webapp #18
