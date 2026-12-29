# Mathematical Modeling & Numerical Methods

A collection of four Python notebooks exploring nonlinear parameter estimation, discrete and continuous dynamical systems, and stability analysis.

## Repository Structure

| File | Description |
| :--- | :--- |
| `nonlinear_parameter_estimation.ipynb` | Least-squares estimation of a nonlinear logistic density model on empirical data |
| `Dane1.csv` | Empirical time-series dataset (`n = 21`, `t ∈ [0, 5]`, step `0.25`) |
| `predator_prey_population_dynamics.ipynb` | Discrete-time predator–prey model with symbolic equilibria and scenario simulations |
| `numerical_methods_runge_kutta.ipynb` | Continuous-time Lotka–Volterra ODE stability analysis and Euler / RK2 / RK4 comparison |
| `romeo_juliet_dynamic_systems.ipynb` | Discrete linear dynamical system analyzing emotional coupling, Jury's criterion, and fixed-point families |

## Projects Overview

### 1. Nonlinear Parameter Estimation (`nonlinear_parameter_estimation.ipynb`)
Fits the standard logistic density model 

```math
f(t; p) = \frac{e^{t-p}}{(1 + e^{t-p})^2}
```

to empirical observations from `Dane1.csv` by minimizing the sum of squared errors (SSE) with `scipy.optimize.minimize` (Nelder–Mead).
- **Optimal parameter:** `p = 0.9749` (converged in 14 iterations)
- **Goodness of fit:** `SSE = 0.005508`, `RMSE = 0.0162`, `MAE = 0.0137`, `R² = 0.9629`

### 2. Discrete Predator–Prey Population Dynamics (`predator_prey_population_dynamics.ipynb`)
Derives analytical equilibrium states symbolically using `SymPy` for a discrete-time prey–predator model with logistic prey growth, then simulates 100-generation trajectories and phase portraits across two parameter regimes:
- **Scenario 1:** theoretical coexistence equilibrium `E2 = (0.1010, 0.1945)`; end state `P(100) = 0.1087`, `Q(100) = 0.1891`
- **Scenario 2:** converges directly to `E2 = (0.3636, 0.2621)` with `P(100) = 0.3636`, `Q(100) = 0.2621`

### 3. Continuous Lotka–Volterra ODE & Numerical Solvers (`numerical_methods_runge_kutta.ipynb`)
Analyzes local stability of the continuous predator–prey system via the Jacobian matrix and its eigenvalues (`P0 = 0.3, Q0 = 0.9, r = 1.2, u = 0.2, s = 2, a = 0.5, K = 1`):
- **Equilibria & stability:** unstable saddle points `E0 = (0, 0)` (`λ = 1.2, -0.2`) and `E1 = (1, 0)` (`λ = -1.2, 0.8`), plus a stable coexistence focus `E2 = (0.2, 0.48)` (`λ = -0.12 ± 0.4214i`)
- **Custom solvers (Euler, RK2 midpoint, RK4):** evaluated across `dt ∈ {0.1, 1, 1.1, 3, 3.2}`. Over `T = 100` at `dt = 0.1` vs. a high-resolution `RK4 (dt = 0.01)` reference, max absolute errors are:
  - **Euler:** `P: 1.86e-2`, `Q: 1.49e-2` (overflows by `dt = 1.1`)
  - **RK2:** `P: 2.60e-4`, `Q: 2.38e-4` (overflows by `dt = 3.0`)
  - **RK4:** `P: 6.26e-8`, `Q: 1.07e-7` (stable through `dt = 3.0`; overflows at `dt = 3.2`)

### 4. Discrete "Romeo & Juliet" Dynamical Systems (`romeo_juliet_dynamic_systems.ipynb`)
Models coupled linear dynamics $R_{n+1} = a_R R_n + p_R L_n$, $L_{n+1} = a_L L_n + p_L R_n$ using phase portraits, Jacobian determinants, Jury's stability criterion, and symbolic eigenvalues in `SymPy`:
- **Case 1** (`aR = 0.5, aL = 0.7, pR = 0.7, pL = 0.9`): unstable divergence (`λ ∈ {-0.2, 1.4}`)
- **Case 2** (`aR = 1.0, aL = 1.0, pR = 0.2, pL = -0.2`): slowly expanding oscillations (`λ = 1 ± 0.2i`, `|λ| ≈ 1.02`)
- **Case 3** (`aR = 0.5, aL = 0.8, pR = 0.2, pL = 0.5`): invariance regime (`aR + pL = 1`, `aL + pR = 1`, `λ ∈ {0.3, 1}`) with a fixed-point line `L* = 2.5 R*`, converging to `(R*, L*) = (0.5714, 1.4286)` from `(1, 1)`

## Tech Stack

- **Language & Environment:** Python, Jupyter Notebook
- **Numerical & Symbolic Computing:** NumPy, SciPy, SymPy, Pandas
- **Visualization:** Matplotlib

## How to Run Locally

```bash
git clone [https://github.com/zuzannawozniak25/mathematical-modeling.git](https://github.com/zuzannawozniak25/mathematical-modeling.git)
cd mathematical-modeling
pip install numpy pandas scipy sympy matplotlib jupyter
jupyter notebook
