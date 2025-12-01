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