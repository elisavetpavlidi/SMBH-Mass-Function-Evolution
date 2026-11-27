# Evolution of Supermassive Black Hole Mass Functions under Mass-Dependent Accretion Scenarios

**Elisavet Pavlidi** — Department of Physics, National and Kapodistrian University of Athens (NKUA)

**Supervisor:** Maria Petropoulou | April 2026

## Research overview

An analytical and computational investigation of the continuity equation governing supermassive black hole (SMBH) mass functions, using the method of characteristics.

The study considers power-law accretion, $\dot{M}=AM^\beta$, continuous injection at a fixed seed mass, and extended mass-dependent source terms. It examines characteristic trajectories, logarithmic and linear mass distributions, and finite-mass population evolution, including formal runaway growth for superlinear accretion.

## Selected results

### Mass growth across accretion regimes
![Mass growth](plots/long_time_mass_growth.png)

### Mass function evolution
![Mass function](plots/mass_function_combined_summary.png)

### Extended-source piecewise solution
![Piecewise solution](plots/piecewise_beta_0p5_second.png)

## Repository structure

- [Research notebook](notebooks/ResearchProject.ipynb): original calculations and exploratory figures.
- [Plots](plots/): 28 distinct exported figures, including intermediate diagnostic results.
- [Dependencies](requirements.txt): Python environment.

## Reproducing the calculations

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook notebooks/ResearchProject.ipynb
```

Run the cells in order. The original notebook includes exploratory variants and writes figures to local output directories. In cell 8, replace the absolute path `/mnt/data/phi_mass_plots` with a writable local path such as `phi_mass_plots` if needed. The curated figures in this repository retain the original notebook outputs; a fresh run may produce additional figures with different filenames. Numerical results have not been independently revalidated as part of this repository organization.
