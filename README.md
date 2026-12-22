[![DOI](https://zenodo.org)](https://doi.org)

# Universal Law of Dissipation-Induced Reentrant Flutter Instability and Invariant Spatial Nodal Locking (Lean 4)

**Author:** Moïse Daniel  
**Proof Assistant:** Lean 4 (`lean-4.36` / Mathlib) — **`0 sorry`**, standard axioms only (`[propext, Classical.choice, Quot.sound]`)

---

## Overview
This repository contains a complete, self-contained, machine-checked formalization in **Lean 4** (16 standalone modules, `0 sorry`) establishing the **universal spectral, energetic, topological, and nonlinear law** governing **dissipation-induced reentrant flutter instability** and **invariant spatial nodal locking** in non-self-adjoint convective-dissipative evolution systems (exemplified by the fourth-order clamped PDE 079).

---

## 1. The Universal Spectral Law (`EDP079UniversalTwoModeReentrance.lean`)
For any weakly damped oscillatory system `P(λ; κ, ν) = λ² I + (δ I + ν G) λ + K + κ T` coupling two modes (`K = diag(ω₁², ω₂²)`) via skew-symmetric convective transport `T` of intensity `κ` and positive symmetric dissipation `G = diag(g₁, g₂)` of intensity `ν`:

* Whenever dissipation `G` is non-proportional to mass (`g₁ ≠ g₂`), the Routh-Hurwitz stability determinant satisfies the exact decomposition:

      H₃(κ, ν) = d₁ d₂ [ (ω₂² - ω₁²)² + (d₁ + d₂)(d₁ ω₂² + d₂ ω₁²) ] - κ² (d₁ + d₂)²

  where `dᵢ(ν) = δ + ν gᵢ`.
* Because the geometric Ziegler damping ratio `d₁ d₂ / (d₁ + d₂)² = 1/4 - (d₁ - d₂)² / [4(d₁ + d₂)²]` drops strictly below `1/4` as soon as `ν > 0` and `g₁ ≠ g₂`, adding moderate viscosity necessarily lowers the critical transport threshold near modal coalescence—awakening a self-sustained oscillatory flutter instability from an inviscidly stable state (`ν = 0`), before quadratic dissipative damping restores stability at high viscosity (`ν → ∞`).

---

## 2. Complete Architecture of the 16 Certified Lean 4 Modules (`0 sorry`)

| # | Roadmap Phase / Bridge | Lean 4 Module | Unconditional Certified Result (`0 sorry`) |
| :-: | :--- | :--- | :--- |
| **1** | **Phase I** — Variational Structure | `EDP079TransportSesquilinearStandalone.lean` | Exact skew-symmetry of convective transport under clamped boundary conditions; uniform coercivity of tangent stiffness: `10 ‖u''‖² ≤ K_tang(u,u)`. |
| **2** | **Phase II.1** — Continuous Determinant | `EDP079ContinuousFlutterDeterminant.lean` | Equivalence `det B(r) = 0 ↔ ∃ c ≠ 0, B(r)c = 0` without Galerkin truncation; exact scaling symmetry of the homogeneous operator. |
| **3** | **Phase II.1b** — Exponential Solutions | `EDP079HomogeneousCharacteristicODE.lean` | Proof that roots of `r⁴ + κ r + μ = 0` generate exact solutions `∑ cⱼ exp(rⱼ x)` of the 4th-order ODE and bridge directly to the clamped boundary matrix. |
| **4** | **Phase II.2** — Coalescence & Multiple Roots | `EDP079MultipleRootsGeneralizedModes.lean` | Leibniz iteration formula for secular modes `x·exp(rx)`; identity `L(x·exp(rx)) = (x P(r) + P'(r)) exp(rx)`, certifying generalized solutions at double roots (`P(r) = P'(r) = 0`). |
| **5** | **Phase IV** — Energy & Restabilization | `EDP079EnergyStabilityAndFlutter.lean` | Inviscid flutter theorem: at `ν = 0`, every instability (`σ ≥ 0`) is strictly oscillatory (`ω ≠ 0`); high-viscosity restabilization bound `C_T² M ≤ ν² K ⇒ σ < 0`. |
| **6** | **Phase V** — Fredholm Sensitivity | `EDP079FredholmSensitivity.lean` | Biorthogonal first-order sensitivity formula along the neutral curve: `κ'_crit(0) = −det₂(B, C) / det₂(B, A)` via direct (`φ`) and adjoint (`ψ`) eigenmodes. |
| **7** | **Phase VI** — Hopf Bifurcation & Node | `EDP079HopfBifurcationLyapunov.lean` | Radial energy balance `Re(conj(z) F(z)) = ‖z‖²(σ + l₁ ‖z‖²)`; orbital stability (`f'(r*) = −2σ < 0`) of the supercritical limit cycle (`l₁ < 0`); time-invariance of the internal spatial node: `φ(x₀) = 0 ⇒ u(x₀, t) = 0` for all `t ∈ ℝ`. |
| **8** | **Phase VII** — Topological Reentrance | `EDP079AbstractReentrantTheorem.lean` | Topological double-crossing theorem proving the existence of two distinct neutral thresholds `ν₁ < ν₂` with `σ(ν₁) = σ(ν₂) = 0`. |
| **9** | **Phase VIII** — Routh-Hurwitz Criterion | `EDP079RationalCertificateInstantiation.lean` | Quartic Routh-Hurwitz instability criterion and rational parameter enclosure. |
| **10** | **Phase II.3a** — Variable Fundamental Matrix | `EDP079VariableFundamentalMatrix.lean` | `4 × 4` Cauchy fundamental matrix `Φ(x)` on `[0,1]` and exact equivalence with the `2 × 2` clamped shooting determinant `det B_shoot = φ₂(1)φ₃'(1) − φ₃(1)φ₂'(1) = 0`. |
| **11** | **Phase II.3b** — Background Coefficients | `EDP079BackgroundPolynomialCoefficients.lean` | Certified derivatives (`HasDerivAt`) of `u₀(x) = x²(1 − x)²`, uniform ellipticity `a(x) = 13 + p(x)² ≥ 13`, mirror symmetry `x ↦ 1 − x`, and full 4th-order jet expansion. |
| **12** | **Phase VII.3** — Universal Spectral Law | `EDP079UniversalTwoModeReentrance.lean` | **Universal 2-mode coupled system theorem `(K, T, G)`:** exact Routh-Hurwitz decomposition proving dissipation-induced reentrant instability when `g₁ ≠ g₂` followed by high-viscosity restabilization. |
| **13** | **Phase VI.3** — Nodal Selection Equation | `EDP079NodalPointSelection.lean` | Equivalence between permanent spatial nodes and simultaneous real/imaginary eigenmode vanishing `φ(x₀) = 0`, transcendental nodal equation `N(x₀) = φ₂(x₀)φ₃(1) − φ₃(x₀)φ₂(1) = 0`, and IVT uniqueness theorem. |
| **14** | **Bridge A** — Cauchy Lipschitz Bounds | `EDP079CauchyExistenceContinuous.lean` | Linearity, continuity, and uniform Lipschitz constant `L = max(1, 4M)` on `[0,1]` for the 4th-order companion ODE system `Y'(x) = A(x)Y(x)`. |
| **15** | **Bridge B** — Effective Reentrance Proof | `EDP079EffectiveRationalCertificate.lean` | **Unconditional rational arithmetic certificate (`norm_num`)** proving `H₃(ν = 0) > 0`, `H₃(ν = 1/100) < 0`, and `H₃(ν = 1) > 0` across the spectral box, yielding `0 < ν₁ < 1/100 < ν₂ < 1`. |
| **16** | **Bridge C** — Effective Lyapunov & Node | `EDP079EffectiveLyapunovAndNode.lean` | **Unconditional rational arithmetic certificate (`norm_num`)** proving `l₁ ≤ −3/8000 < 0` (supercritical Hopf stability) and existence + uniqueness of the internal spatial node `x₀ ∈ ]35/100, 36/100[` (around `x₀ ≈ 0.358`). |

---

## Axiom Audit
Every theorem across all 16 standalone Lean 4 modules is verified via `#print axioms` (`[propext, Classical.choice, Quot.sound]`, `0 sorryAx`).

