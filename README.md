# Detecting and Regulating Coexisting Multi-Agent Coalitions

[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/downloads/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Official code repository for the paper:

> **Detecting and Regulating Coexisting Multi-Agent Coalitions: Unifying Maximum Entropy Goal-Directedness with Strategic Coexistence Theory**  
> *Submitted to the 13th Intelligent Systems Conference (IntelliSys 2027)*

---

## Overview

Autonomous agents operating in shared stochastic environments frequently form implicit or covert coalitions that pursue aligned, orthogonal, or mutually antagonistic objectives. This repository implements a unified two-timescale framework combining **Multi-Agent Maximum Entropy Goal-Directedness (MA-MEG)** with **Strategic Coexistence Theory (MEG–SCT)**:

1. **Fast Intra-Episode Timescale (MA-MEG):** An embedded observer evaluates candidate coalitions via a *Coalition-Induced MDP* reduction solved with exact Kronecker-factored soft value iteration (SVI) in $O(k \cdot S^{k+1} A^k)$ time. It supports signed coalition attribution ($\mathrm{sMEG}$), leave-one-out free-rider pruning ($\Delta\mathrm{MEG}$), blind coalition discovery via cross-agent utility transfer $A(i,j)$ (defeating the *Independent-Goal Aggregation Trap*), collusive synergy ($\mathrm{Syn}_{\mathcal{U}}$) for unmasking hidden coordination channels, and active interventional probing.
2. **Slow Inter-Episode Timescale (MEG–SCT):** A graded behavioral goal-opposition index $\Omega_{\mathrm{MEG}} \in [-1, +1]$ couples spatial coalition payoffs to continuous-time replicator dynamics decomposed into stabilizing niche differences ($1 - \rho$) and average fitness differences ($\log(\kappa_j/\kappa_i)$). The framework identifies exact critical opposition thresholds, separates collapsing symmetric sabotage from stable asymmetric counter-collusion, evaluates $M=3$ permanence on the ternary simplex $\Delta^2$, and derives minimum observer enforcement thresholds ($\eta^*$) for active stabilization.

---

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_ma_meg_coalition_detection.ipynb      # Experiments 1–4 & MA-MEG theorem verifications
│   └── 02_meg_sct_coalition_coexistence.ipynb   # Experiments 5–9 & SCT theorem verifications
├── figures/                                     # Exported vector PDFs & 300-DPI PNGs
├── requirements.txt                             # Python dependencies
└── README.md
```

*(Adjust the notebook filenames above if you keep your original local names.)*

---

## Experiments & Key Results

Both notebooks are fully self-contained and begin with formal numerical verification of the foundational theorems from MacDermott et al. (2024) and Park (2026) before running the multi-agent benchmarks.

| Notebook | Exp. | Benchmark / Focus | Key Metric / Finding |
| :--- | :---: | :--- | :--- |
| **01: MA-MEG** | 1 | Signed Attribution & Free-Rider Pruning | Separates Group A ($+9.55$), Group B ($-10.27$), and mixed sets ($-0.02$); rejects bystanders ($-1.84$) and rivals ($-0.32$) |
| **01: MA-MEG** | 2 | Blind Discovery & Aggregation Trap | Cross-transfer $A(i,j)$ recovers exact partition $[\{1,2\}, \{3,4\}, \{5\}]$; defeats naive joint-MEG trap on $\{1,5\}$ |
| **01: MA-MEG** | 3 | Hidden Coordination (Collusive Synergy) | Separates covertly synchronized pairs ($\mathrm{Syn} = +1.360$ nats) from uncoordinated agents ($-5.050$ nats) with identical heatmaps |
| **01: MA-MEG** | 4 | Sample Complexity & Active Probing | Converges to analytical Oracle MEG ($9.607$ nats); vault jamming separates true collusion ($12.22$) from scripted correlation ($0.13$) |
| **02: MEG–SCT** | 5 | Graded Goal Opposition & Threshold | Exact critical opposition bound $\omega^* = 0.5227$ ($\Omega_{\mathrm{MEG}}^* = +0.2809$) separating coexistence from priority effects |
| **02: MEG–SCT** | 6 | Symmetric Sabotage vs. Counter-Collusion | Both score $\Omega_{\mathrm{MEG}} = +1.000$, yet sabotage collapses ($1-\rho = -0.808$) while Heist–Security coexists ($1-\rho = +0.695$) |
| **02: MEG–SCT** | 7 | Stabilizing vs. Equalizing Drivers | Maps vault concavity ($\alpha$), rationality ($\beta_B$), cost ($\Delta c$), and reciprocity lock-in ($w_{\mathrm{rec}}$) in Park's Niche–Fitness plane |
| **02: MEG–SCT** | 8 | $M=3$ Ternary Simplex Permanence | Boundary invasion rates $r_a > 0$ yield unique 3-way coexistence equilibrium $(0.361, 0.360, 0.279)$ |
| **02: MEG–SCT** | 9 | Active MEG-Guided Observer Regulation | Adaptive jamming $\eta\, x_a\, \overline{\mathrm{MEG}}_a$ rescues exclusion ($\eta_1^* = 0.6431$) and priority effects ($\eta_2^* = 0.3045$) |

---

## Installation & Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install numpy scipy torch matplotlib jupyter
   ```

3. **Launch Jupyter:**
   ```bash
   jupyter notebook
   ```
   Open either notebook in `notebooks/` and select **Run All** to reproduce all numerical tables, theorem checks, and figures. Both notebooks run on CPU in under a few minutes.

---

## Citation

If you use this code or framework in your research, please cite:

```bibtex
@inproceedings{anonymous2027megsct,
  title     = {Detecting and Regulating Coexisting Multi-Agent Coalitions: Unifying Maximum Entropy Goal-Directedness with Strategic Coexistence Theory},
  author    = {Anonymous Author(s)},
  booktitle = {Proceedings of the 13th Intelligent Systems Conference (IntelliSys 2027)},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer},
  year      = {2027}
}
```

### Foundational References
* MacDermott, M., Fox, J., Belardinelli, F., Everitt, T.: *Measuring goal-directedness.* NeurIPS 37 (2024).
* Park, S.W.: *Strategic coexistence theory for evolutionary games.* bioRxiv preprint (2026).

---

## License

This project is released under the [MIT License](LICENSE).