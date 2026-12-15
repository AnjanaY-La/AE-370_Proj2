# AE-370_Proj2
Repository: `https://github.com/AnjanaY-La/AE-370_Proj2`

## Overview

This project investigates how a sonic boom's overpressure field $p(x, y, t)$ evolves across horizontal distance and altitude over time as it propagates through an atmospheric layer with a spatially varying speed of sound $c(y)$.

We model a vertical cross-section $(x, y)$ of initially undisturbed air using the two-dimensional linear acoustic wave initial boundary value problem (IBVP):

$$p_{tt} = c(y)^2 \,(p_{xx} + p_{yy}), \qquad p(x,y,0) = 0, \quad p_t(x,y,0) = 0$$

- **Inlet condition ($x = 0$):** Prescribed synthetic N-wave $p(0,y,t) = A(y)\,p_{\text{in}}(t)$, scaled to a peak overpressure of $144~\text{lbf/ft}^2$ ($\approx 6.90~\text{kPa}$) from the 1967 F-4 Phantom II flight test (Mach 1.26, $95~\text{ft}$ altitude) with Gaussian vertical profile $A(y) = \exp\!\left[-(y - y_s)^2 / (2w^2)\right]$.
- **Open boundaries:** Outgoing Sommerfeld radiation conditions ($p_t + c\,p_n = 0$) with domain padding so artificial boundary reflections do not contaminate the region of interest before `t_final`.
- **Discretization & Time Stepping:** Method of Lines with finite-difference spatial stencils (`order=2` and `order=4`) and explicit fourth-order Runge--Kutta (RK4) time integration subject to a 2D CFL stability constraint.
- **Comparison Cases:** `uniform` ($\varepsilon = 0.0$), `fast_layer` ($\varepsilon = +0.10$), and `slow_layer` ($\varepsilon = -0.10$).

## Repository Structure

- `parameters.ipynb` — Physical constants, ISA reference atmosphere at $95~\text{ft}$, `Params` dataclass, CFL/domain padding helpers, grid/initial-state builders, probe locations (`X_PROBES`, `Y_PROBES`), snapshot times, and overpressure/damage thresholds.
- `model.ipynb` — Sound-speed profile `sound_speed`, smooth synthetic N-wave `p_in` and its time derivatives, vertical profile `altitude_profile`, `build_model`, right-hand-side operator `rhs`, and post-processing metrics (`load_metrics`, `damage_category`).
- `rk4.ipynb` / `baseline.ipynb` — RK4 / time-stepping integration and baseline propagation run.
- `verification.ipynb` — Analytical plane-wave verification in a uniform medium, 2D CFL check, standalone RK4 step check, relative $L_2$/$L_\infty$ error and discrete acoustic energy diagnostics, and `load_metrics` sanity checks.
- `convergence.ipynb` — Grid and time-step refinement study computing relative $L_2$/$L_\infty$ errors, observed convergence rates, and log-log convergence plots.
- `sweep.ipynb` — Parameter/case sweeps across atmospheric sound-speed profiles (`uniform`, `fast_layer`, `slow_layer`) and study refinements.
- `plots.ipynb` — Generates report figures from saved simulation results.

## Requirements & How to Run

### Dependencies
- Python 3.10+
- `numpy`
- `matplotlib`
- `jupyter` / `ipykernel`

### Execution Order
Open Jupyter / VS Code in the repository root and run everyone's `.ipynb` notebooks in sequence (note that several notebooks invoke `%run` on earlier notebooks, so keep all `.ipynb` files in the same directory):

1. `parameters.ipynb` — Defines physical constants, ISA reference values, `Params`, `BASE`, and `CASES`.
2. `model.ipynb` — Defines the IBVP operators (`sound_speed`, `p_in`, `altitude_profile`, `build_model`, `rhs`) and `load_metrics`.
3. `rk4.ipynb` / `baseline.ipynb` — Runs the RK4 time-stepping integration and baseline case.
4. `verification.ipynb` — Verifies the solver against the analytical plane-wave limit and checks CFL, energy, and load diagnostics.
5. `convergence.ipynb` — Runs the grid and time-step refinement study and produces convergence tables and plots.
6. `sweep.ipynb` — Executes the parameter/atmospheric-layer sweeps (`uniform`, `fast_layer`, `slow_layer`).
7. `plots.ipynb` — Generates and saves the final overpressure slice and 2D contour figures for the report.

## Key Modeling Assumptions & Limitations

1. **Linear acoustics:** Nonlinear shock steepening and thermoviscous damping are neglected.
2. **Stationary air & constant reference density:** Background wind and density stratification are omitted in the wave operator.
3. **Synthetic N-wave:** Uses a smooth analytical pulse scaled to $144~\text{psf}$ rather than an empirical pressure recording.
4. **Free-field open boundaries:** Models open-air propagation without ground or building-wall reflections.
5. **Stratified layer contrast:** Uses $\varepsilon = \pm 0.10$ to make refractive and travel-time effects clearly observable over the simulation window.
   
## Contributions

Anjana Yaramaka: Stated and refined the reasoning for RK4 in methods. Developed the RK4 python as well
as the baseline and complied all of the code into one cohesive python script. Participated actively in all team discussions and offered different ideas for certain aspects of the project. Estimated contribution: 20-25%

Charlotte Damewood: Estimated contribution: 20–25%.

Blanca Albuixech-Robinson: Implemented independent verification checks and step-refinement/convergence
studies, error/energy diagnostics, and repository documentation while participating in all team discussions.
Estimated contribution: 20–25%.

Teagan Arndt: Developed the central parameters file that defined physical constants, modeling assumptions, and initial system conditions. Initiated the Word document, establishing layout and formatting prior to the final report. Conducted review of the code repository and document drafts to verify technical accuracy and ensured alignment between the written analysis and code output. Participated actively in all team discussions, focusing on clarifying project goals and identifying discrepancies. Estimated contribution: 20-25%.


## Generative AI

Generative AI tools were used throughout the project to support brainstorming, software development, and documentation. AI was initially used to help generate and evaluate potential project ideas before the team selected the sonic boom of an aircraft with the example of the F-4 Phantom II. AI was also used to assist with writing and debugging code for the numerical simulations, generating portions of the repository documentation, and improving report formatting and presentation. All generated content, code, analyses, and conclusions were reviewed, modified where necessary, and validated by the project team prior to inclusion in the final submission.
