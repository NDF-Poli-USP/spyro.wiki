# **Code Verification Workflow for New Governing Equations**

This page describes a standard verification steps for any new physics added to the wave propagator (acoustic, isotropic elastic, anisotropic, viscoelastic, etc.).
All new physics should pass the tests below before being merged, **only** if the physics are compatible with the tests below. This should serve as a guide for researchers/developers of spyro and not a fixed rule. Each researchers should try to figure out the best way to verify their own code. However, I hope the following guide can be of help.

---

## **1. Method of Manufactured Solutions (MMS)**

**Goal:** Verify that the spatial discretization of the PDE is correct.

### Procedure

1. Choose a smooth manufactured solution ( u(x,t) ).
2. Substitute into the PDE to compute the exact forcing term ( f(x,t) ).
3. Implement a **full-field source term** equal to ( f(x,t) ).
4. Run the simulation with appropriate boundary conditions (usually periodic or Dirichlet).
5. Compute numerical errors against the manufactured solution.
6. Run **h-refinement** and **p-refinement** studies.

### Pass criteria

* Observed convergence rate matches the spatial order of the chosen finite elements or, if not (which is usually what happens), we understand the mathematical reasoning behind it.
* Errors decay under refinement.

---

## **2. Homogeneous Point-Source Verification (Analytical Comparison)**

**Goal:** Validate correctness of the physical wave propagation for each equation type.

### Procedure

1. Use a point source (like a Ricker wavelet) at a single point.
2. Propagate waves in a **homogeneous medium** (constant parameters).
3. Use **periodic boundaries** and a bigger domain to avoid reflections.
4. Compare to analytical solutions (if avalable):

   * Acoustic: spherical ( p(r,t) )
   * Elastic: P- and S-wave analytical displacement
   * Anisotropic: theoretical wavefronts and group velocities
5. Evaluate:

   * arrival times
   * amplitude decay
   * symmetry and wavefront geometry

### Pass criteria

* Analytical wavefronts match numerical solutions in shape, timing, and amplitude. Again, I do not understand all of the equations in the project, so use what you think is best. Always research avaliable analytical solutions in the literature.

---

## **3. Cross-Verification With External Software**

**Goal:** Confirm physical correctness by comparing with well-established external solvers.

Suggested codes: SPECFEM (should yield similar results our quad/hexa meshes) and Devito.

### Procedure

1. Reproduce the test case in the external solver.
2. Compare:

   * snapshots
   * seismograms
   * P/S arrival times
   * amplitude and spectral content
3. Assess correlation and residuals.

### Pass criteria

* High waveform correlation.
* Numerical differences explained by discretization differences, not physics.

---

## **4. Time-Integration Scheme Verification (Error Decay in Time)**

**Goal:** Verify that the temporal discretization (e.g., 2nd-order central differences) achieves the expected convergence rate.

### Procedure

1. Use a test that isolates temporal errors:

   * Fix a **very fine spatial mesh** to remove spatial discretization effects.
   * Use MMS or a homogeneous analytical solution (acoustic or elastic).
2. Run simulations with decreasing time steps ( \Delta t ) (e.g., halved each run).
3. Measure the error norm at a fixed final time:
   [
   E(\Delta t) = | u_{\text{num}}(\Delta t) - u_{\text{exact}} |.
   ]
4. Fit a slope on a log–log plot of error vs. ( \Delta t ).

### Expected behavior

* **2nd-order central differences:**
  [
  E(\Delta t) = \mathcal{O}(\Delta t^{2})
  ]
* For higher-order time integrators (future RK solvers), compare against their theoretical order.

### Pass criteria

* Measured slope ≈ theoretical order (e.g., **1.9–2.1** for 2nd order).
* Stable error decay under time-step refinement.

---

## **5. PR Verification Checklist**

All new physics modules should include something similar to:

* [ ] **MMS verification** with convergence plots
* [ ] **Time-integration error decay test** (temporal convergence)
* [ ] **Point-source homogeneous analytical test**
* [ ] **Cross-verification with an external solver**
* [ ] Automated pytest tests
* [ ] Updated readme documentation

---

# Example: acoustic wave implementation

---

## **1. Method of Manufactured Solutions (MMS)**

This section is based on the Thesis "Development of software for modeling and inversion of the wave equation using high-order finite element methods." that can be found at https://www.teses.usp.br/teses/disponiveis/3/3150/tde-06032025-083245/en.php If you want a closer look at the equations and results please look at the link.

We use a case of heterogeneous velocity but with a time-dependent source that is also applied to the whole domain. The heterogenous velocity model used is shown below, with c =1 + sin(π − x_1) sin(π x_2).

<img width="1762" height="1246" alt="Captura de tela 2025-12-01 144706" src="https://github.com/user-attachments/assets/96363cbd-e956-40bc-b973-a794713c61d3" />

Using Dirichlet boundary conditions and the analytical solution of ua(x,t) = x_1 (x_1 + 1) x_2 (x_2 − 1) t, we calculate the source as f =2t(−x_1^2 −x_1 −x_2^2 +x_2).

Test runs in CI:https://github.com/NDF-Poli-USP/spyro/blob/main/tests/on_one_core/test_MMS.py

---

## **2. Homogeneous Point-Source Verification (Analytical Comparison)**

This section is based on the Thesis "Development of software for modeling and inversion of the wave equation using high-order finite element methods." that can be found at https://www.teses.usp.br/teses/disponiveis/3/3150/tde-06032025-083245/en.php If you want a closer look at the equations and results please look at the link.

The analytical solution of a 2D ricker propagation was obtained from Watanabe (2015) and Louboutin (2020). 

Analytical solution calculation code at: https://github.com/NDF-Poli-USP/spyro/blob/main/spyro/utils/analytical_solution_nodal.py

Test results only in thesis, because of computational runtime. However, a reduced version of these tests for the time integration scheme runs in the CI at:https://github.com/NDF-Poli-USP/spyro/blob/main/tests/on_one_core/test_time_convergence.py

---

## **3. Cross-Verification With External Software**

---

We used to have a devito-based numerical solution at receiver locations saved at the input_files folder in the test suite. We should add them back in the future.

## **4. Time-Integration Scheme Verification (Error Decay in Time)**
---
Reduced version of these tests for the time integration scheme runs in the CI at:https://github.com/NDF-Poli-USP/spyro/blob/main/tests/on_one_core/test_time_convergence.py

From thesis:
<img width="1788" height="1270" alt="Captura de tela 2025-12-01 145916" src="https://github.com/user-attachments/assets/0f7cd2a0-cd87-47ea-9aa2-b6efe62f05bc" />
