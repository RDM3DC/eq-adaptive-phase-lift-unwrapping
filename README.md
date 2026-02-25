# Adaptive Phase-Lift Unwrap Recurrence (pi_a-gauged)

**ID:** `eq-adaptive-phase-lift-unwrapping`  
**Tier:** derived  
**Score:** 60  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\theta_R(t_k)=\theta(t_k)+2\pi_a(t_k)m_k,\quad m_k=\arg\min_{m\in\mathbb{Z}}\left|\theta(t_k)+2\pi_a(t_k)m-\theta_R(t_{k-1})\right|
$$

## Description

Adaptive Phase-Lift recurrence: unwrap arg using local identification length 2π_a (not fixed 2π); yields integer sheet count and Z2 parity tracking.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
