# Supplementary Analytical Verification  
**Phase I Nonspatial PAM Model**  
**Date:** 1 December 2026  

**Status:** Supplementary analytical verification only.  
This document records mathematical observations and numerical cross-checks performed on the existing production implementation. It does **not** modify the production model, the original parameter dictionary, any archived numerical datasets, or the primary mathematical-framework documentation.

---

## 1. Production System (Unchanged)

The production right-hand side, as implemented in `nonspatial_model.py`, is:

$$
\begin{align*}
\frac{dP}{dt} &= r P \Bigl(1 - \frac{P}{K}\Bigr)\frac{V}{V_0} - \mu P I, \\
\frac{dV}{dt} &= -(\alpha P + \beta I) V, \\
\frac{dI}{dt} &= \gamma P + \delta D - \omega I, \\
\frac{dD}{dt} &= (\alpha P + \beta I) V - \lambda D, \\
\frac{dB}{dt} &= -(\theta I + \kappa P) B + \rho (1 - B).
\end{align*}
$$

**State order:** $(P, V, I, D, B)$.

**Original parameter dictionary (`PARAMS`):**

```python
{
    "r": 0.8, "K": 1.0, "mu": 1.2,
    "alpha": 0.6, "beta": 0.9,
    "gamma": 0.5, "delta": 0.7, "omega": 1.0,
    "lam": 0.4, "theta": 0.8, "kappa": 0.5, "rho": 0.3,
    "V0": 1.0,
}
```

**Initial condition used in the verified parameter slice and supplementary analysis:**

$$
\mathbf{y}(0) = (0.05,\ 1.0,\ 0.0,\ 0.0,\ 1.0).
$$

**Investigated parameter slice (verified in the supplementary analysis):**  
All entries of `PARAMS` held fixed except  
- `delta = 0.2` (overridden),  
- `lam` varied about the archived critical value $\lambda^{\ast} = 0.6930586454068971$.

**Notation correspondence.**  
In the mathematical discussion below, the injury-dominance indicator is written $g(t;\lambda)$. In the production code and numerical drivers this quantity is computed as `diff = p['beta']*I - p['alpha']*P` (sometimes stored under the local name `delta`). The two notations refer to the identical expression.

---

## 2. Forward Invariance of the Admissible Domain

**Admissible set**

$$
\mathcal{D} = \{ (P,V,I,D,B) \mid P \ge 0,\; V \ge 0,\; I \ge 0,\; D \ge 0,\; 0 \le B \le 1 \}.
$$

**Assumptions**

- $K > 0$, $V_0 > 0$.
- All parameters appearing in the boundary expressions ($r, \mu, \alpha, \beta, \gamma, \delta, \omega, \lambda, \theta, \kappa, \rho$) are nonnegative.
- The vector field $\mathbf{F}$ is continuously differentiable on $\mathcal{D}$ (hence locally Lipschitz continuous).

**Boundary evaluation**

- On $P=0$: $\dot P = 0$ (invariant face).  
- On $V=0$: $\dot V = 0$ (invariant face).  
- On $I=0$: $\dot I = \gamma P + \delta D \ge 0$ whenever $P,D\ge 0$ (inward or tangent).  
- On $D=0$: $\dot D = (\alpha P + \beta I)V \ge 0$ whenever the remaining variables are non-negative (inward or tangent).  
- On $B=0$: $\dot B = \rho \ge 0$, with strict inward direction when $\rho > 0$.  
- On $B=1$: $\dot B = -(\theta I + \kappa P) \le 0$ (inward or tangent).

The boundary evaluations establish that the vector field does not point strictly outward on any face of $\partial\mathcal{D}$. Consequently the tangent-cone condition holds, and the set $\mathcal{D}$ is forward-invariant for the production vector field throughout the maximal interval of existence of any solution starting in $\mathcal{D}$.

This is a mathematically established property of the existing equations. It supplies an analytical foundation for the previously performed numerical bounds checks on the verified parameter slice.

---

## 3. Local Grazing Expansion and Square-Root Duration Law

Let the injury-dominance indicator be

$$
g(t;\lambda) := \beta I(t;\lambda) - \alpha P(t;\lambda).
$$

(The production code evaluates the identical expression.)

The defining conditions for a grazing point $(t^{\ast},\lambda^{\ast})$ are

$$
g(t^{\ast};\lambda^{\ast}) = 0, \qquad \partial_t g(t^{\ast};\lambda^{\ast}) = 0.
$$

The two nondegeneracy conditions required for the leading-order square-root law are:

- $c := -\partial_{tt} g(t^{\ast};\lambda^{\ast}) > 0$,
- $\sigma := \partial_\lambda g(t^{\ast};\lambda^{\ast}) < 0$.

**Local expansion (conditional analytical derivation)**  
For $\varepsilon = \lambda^{\ast} - \lambda > 0$ sufficiently small, and under the defining conditions and nondegeneracy conditions above,

$$
g(t^{\ast}+\tau;\lambda^{\ast}-\varepsilon)
= -\frac{c}{2}\tau^2 - \sigma\varepsilon + O(|\tau|^3 + \varepsilon|\tau| + \varepsilon^2).
$$

The zeros of the leading-order terms yield the duration of the positive excursion:

$$
T(\varepsilon) = 2\sqrt{\frac{-2\sigma}{c}}\,\sqrt{\varepsilon} + O(\varepsilon).
$$

Thus the leading-order prefactor is

$$
C = 2\sqrt{\frac{-2\sigma}{c}}.
$$

This functional form is a conditional asymptotic conclusion that follows from the local Taylor expansion under the observed quadratic tangency and the stated conditions. The existence and precise location of the grazing point $(t^{\ast},\lambda^{\ast})$ themselves rest on numerical evidence; the expansion does not constitute a global theorem for the full nonlinear system.

---

## 4. Variational Sensitivity Equations and Analytical Curvature

**Trajectory sensitivity**  
Define the sensitivity vector

$$
\mathbf{s}(t) := \frac{\partial\mathbf{y}}{\partial\lambda}(t).
$$

**Exact Jacobian of the production vector field** (state order $P,V,I,D,B$):

$$
D_y\mathbf{F} =
\begin{pmatrix}
r(1-2P/K)(V/V_0)-\mu I & rP(1-P/K)/V_0 & -\mu P & 0 & 0 \\
-\alpha V & -(\alpha P+\beta I) & -\beta V & 0 & 0 \\
\gamma & 0 & -\omega & \delta & 0 \\
\alpha V & \alpha P+\beta I & \beta V & -\lambda & 0 \\
-\kappa B & 0 & -\theta B & 0 & -(\theta I+\kappa P)-\rho
\end{pmatrix}.
$$

**Explicit parameter derivative**

$$
\partial_\lambda\mathbf{F} = (0,\ 0,\ 0,\ -D,\ 0)^\top.
$$

**Coupled state–sensitivity system**

$$
\begin{aligned}
\dot{\mathbf{y}} &= \mathbf{F}(\mathbf{y};\lambda), \\
\dot{\mathbf{s}} &= D_y\mathbf{F}(\mathbf{y};\lambda)\,\mathbf{s} + \partial_\lambda\mathbf{F}(\mathbf{y};\lambda),
\end{aligned}
$$

with $\mathbf{s}(0)=\mathbf{0}$.

**Sensitivity of the indicator**  
Because $g = \beta I - \alpha P$,

$$
\sigma = \beta s_I(t^{\ast}) - \alpha s_P(t^{\ast}).
$$

**Analytical curvature**  
Because $\nabla g = (-\alpha,\ 0,\ \beta,\ 0,\ 0)$ is constant,

$$
\partial_t g = \nabla g\cdot\mathbf{F},
\qquad
\partial_{tt} g = \nabla g\cdot\bigl(D_y\mathbf{F}\cdot\mathbf{F}\bigr).
$$

---

## 5. Tissue–Debris Balance Identity

**Analytical consequence of the unchanged production equations**

Adding the production equations for $V$ and $D$ yields the exact identity

$$
\frac{d}{dt}(V + D) = -\lambda D.
$$

Integrating from $0$ to $t$ gives

$$
V(t) + D(t) = V(0) + D(0) - \lambda\int_0^t D(s)\,ds.
$$

Under the verified initial condition $V(0)=1$, $D(0)=0$ this simplifies to

$$
V(t) + D(t) = 1 - \lambda\int_0^t D(s)\,ds.
$$

Dimensional consistency of the production equations further requires that the source term of the debris equation and the tissue-loss term share the same dimension, which implies

$$
[D] = [V].
$$

No other dimensional assignment is compatible with the written production system. Concrete physical units remain unresolved, as previously documented.

This relation is an algebraic consequence of the production right-hand side and does not constitute an independently executed numerical test.

---

## 6. Quantitative Comparison with Archived Numerical Findings

All values below were obtained from the production system under the verified parameter slice described in Section 1. No parameters or equations were altered. Values are reported at the precision available in the supplementary execution output.

| Quantity | Value | Source / Notes |
|----------|-------|----------------|
| Archived critical value $\lambda^{\ast}$ | $0.6930586454068971$ | Prior numerical campaign |
| Located grazing time $t^{\ast}$ | $7.671799781602$ | Supplementary verification |
| Indicator residual $g(t^{\ast};\lambda^{\ast})$ | $1.387779\times 10^{-16}$ | Supplementary verification |
| Stationarity residual $\partial_t g$ (analytic) | $4.817974\times 10^{-10}$ | Supplementary verification |
| $\sigma$ (central finite difference, $h=5\times10^{-8}$) | $-0.05370131$ | Supplementary verification |
| $\sigma$ (variational equation) | $-0.05370131$ | Supplementary verification |
| $\lvert\sigma_\text{var}-\sigma_\text{FD}\rvert$ | $8.739363\times 10^{-10}$ | Direct comparison |
| $c$ (analytical, $\nabla g\cdot(J\mathbf{F})$) | $0.00406305$ | Supplementary verification |
| $c$ (central FD in time, $dt=10^{-5}$) | $0.00406369$ | Supplementary verification |
| Predicted prefactor $C=2\sqrt{-2\sigma/c}$ (analytic $c$) | $10.282803$ | Derived from above |
| Archived numerical scaling coefficient | $10.2828$ | Prior numerical campaign (reported to this precision) |

The analytical prediction agrees with the archived numerical coefficient to the precision at which the archived coefficient is reported.

The close agreement among the variational sensitivity, the finite-difference sensitivity, the analytically computed curvature, and the previously archived scaling coefficient constitutes numerical support for the local asymptotic description on the verified slice. It does not elevate the local expansion to a rigorously proved global property of the system.

---

## 7. Explicit Limitations

- **Parameter calibration.** All parameter values remain hypothetical. No empirical calibration or biological parameter estimation has been performed.  
- **Biological validation.** The model has not been validated against experimental or clinical data. No biological or clinical claims are made.  
- **Numerical localization of the grazing point.** The values of $t^{\ast}$ and $\lambda^{\ast}$ are determined numerically. While they are consistent across independent solvers and tight tolerances on the verified slice, they are not closed-form expressions.  
- **Independent computational reproduction.** Full end-to-end public reproduction of every archived dataset still requires the complete set of original driver scripts. The present supplementary verification depends on the production model file and is self-contained only for the sensitivity and curvature calculations on the verified slice. Independent reproduction of the full numerical campaign has not been performed from a clean public checkout.  
- **Scope of the asymptotic result.** The square-root duration law is a local asymptotic description valid in a neighborhood of the observed quadratic tangency under the stated conditions. It is not asserted as a global property of the nonlinear system.

---

## 8. References to Verification Artifacts

The calculations reported above were performed with the following supplementary artifacts (all dated 1 December 2026). These files were present at the time of verification:

- `variational_sensitivity_verification.py` — executable verification script  
- `variational_sensitivity_output_2026-12-01.txt` — exact numerical output  
- `sensitivity_comparison_2026-12-01.csv` — tabulated comparisons  
- `environment_versions_2026-12-01.txt` — Python / NumPy / SciPy versions  
- `SHA256SUMS.txt` — checksum manifest  
- `README_supplementary_verification_2026-12-01.md` — package description  

These files are supplementary analytical verification materials only. They leave the production implementation and all previously archived research results unchanged. The verification package depends on the production model source and does not by itself enable independent reproduction of the complete archived numerical campaign. Checksum integrity of the listed files was verified by direct inspection of the manifest against the files present at the time of this documentation.
Independent cross-environment execution (Python 3.13.5, NumPy 2.3.5, SciPy 1.17.0) reproduced all reported numerical results to displayed precision and produced a byte-identical sensitivity comparison CSV.

---

*End of supplementary analytical verification note.*  
*Original production model, parameters, and archived numerical findings are preserved without modification.*
