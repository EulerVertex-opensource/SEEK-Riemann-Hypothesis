---
type: lemma
title: "Square of the Normalized Theta Function"
status: draft
source:
  kind: note
depends_on: [lib_sigma_wp_difference_formula, lib_sigma_quasi_periodicity]
uses_definitions: [lib_normalized_sigma_function, grh_cm_lattice_theta, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.θ_sq"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "293-294"
  statement_hash: "32799b645988"
  proof_hash: "2c098e2e1c24"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with period pair $`L`$, period lattice $`\Lambda_C`$, and distinguished point $`t`$. Write $`\sigma_L`$ and $`\wp_L`$ for the sigma and Weierstrass functions of $`L`$, and write $`\theta_C`$ for the [normalized twisted translate](../definitions/grh_cm_lattice_theta.md) of $`\sigma_L`$ by $`t`$. Then for every $`z\in\mathbb C`$ with $`z\notin\Lambda_C`$,
```math
\theta_C(z)^2=\bigl(\wp_L(z)-\wp_L(t)\bigr)\sigma_L(z)^2.
```

## Proof

Write $`\Lambda=\Lambda_C`$. Write $`\omega_1,\omega_2`$ for the periods of $`L`$, $`A=\mathrm{area}(L)`$, $`\sigma^{\mathrm W}`$ for the Weierstrass sigma function of $`\Lambda`$ and $`\eta^{\mathrm W}\colon\Lambda\to\mathbb C`$ for its quasi-period map. The library results are stated for $`\sigma^{\mathrm W}`$, while $`\sigma_L`$ is the Hermitian-normalized [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md); we first show that the two differ by a Gaussian factor. Order the periods so that $`\mathrm{Im}(\omega_2/\omega_1)>0`$; then $`A=\mathrm{Im}(\overline{\omega_1}\omega_2)`$, and [Legendre's relation](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md) reads $`\eta^{\mathrm W}(\omega_1)\omega_2-\eta^{\mathrm W}(\omega_2)\omega_1=2\pi i=\tfrac{\pi}{A}(\overline{\omega_1}\omega_2-\overline{\omega_2}\omega_1)`$. Thus $`(\eta^{\mathrm W}(\lambda)-\tfrac{\pi}{A}\overline\lambda)/\lambda`$ takes the same value at $`\lambda=\omega_1`$ and $`\lambda=\omega_2`$, and since $`\eta^{\mathrm W}`$ is $`\mathbb Z`$-linear there is $`a\in\mathbb C`$ with $`\eta^{\mathrm W}(\lambda)=\tfrac{\pi}{A}\overline\lambda-2a\lambda`$ for all $`\lambda\in\Lambda`$. Substituting this into the quasi-periodicity of $`\sigma^{\mathrm W}`$ in the same result, and noting that $`\lambda\in2\Lambda`$ exactly when $`\lambda/2\in\Lambda`$, shows that $`e^{az^2}\sigma^{\mathrm W}(z)`$ satisfies the transformation law of $`\sigma_L`$. Hence $`\sigma_L(z)/(e^{az^2}\sigma^{\mathrm W}(z))`$ is $`\Lambda`$-periodic. It is entire, because $`\sigma^{\mathrm W}`$ has simple zeros exactly on $`\Lambda`$, while $`\sigma_L`$ vanishes on $`\Lambda`$ (it is odd, so $`\sigma_L(0)=0`$, and the transformation law propagates this). By Liouville's theorem the quotient is constant, and since both functions have derivative $`1`$ at $`0`$, $`\sigma_L(z)=e^{az^2}\sigma^{\mathrm W}(z)`$ for all $`z`$. In particular $`\sigma_L`$ vanishes exactly on $`\Lambda`$, and the [difference formula](../library/lang_elliptic_functions/assets/lib_sigma_wp_difference_formula.md) holds for $`\sigma_L`$, the Gaussian factors cancelling because $`(z+u)^2+(z-u)^2=2z^2+2u^2`$:

```math
\sigma_L(z+u)\,\sigma_L(z-u)=-\bigl(\wp_L(z)-\wp_L(u)\bigr)\sigma_L(z)^2\sigma_L(u)^2\qquad(z,u\notin\Lambda).
```

Since $`t\notin\Lambda`$, $`\sigma_L(t)\ne0`$, so the normalizing denominator of $`\theta_C`$ is nonzero and $`\theta_C(z)=e^{-H_L(t,z)}\sigma_L(z+t)/\sigma_L(t)`$, where $`H_L(y,z)=(\pi/A)\overline yz`$; in particular $`\theta_C(0)=1`$.

Next, $`\theta_C`$ is even. Indeed $`\sigma_L`$ is odd, and the transformation law with $`\ell=-2t\in\Lambda`$, where $`\varepsilon_L(-2t)=-1`$ because $`t\notin\Lambda`$, gives $`\sigma_L(z-t)=-e^{-2H_L(t,z)}\sigma_L(z+t)`$. Hence

```math
\theta_C(-z)=\frac{e^{H_L(t,z)}\sigma_L(t-z)}{\sigma_L(t)}=-\frac{e^{H_L(t,z)}\sigma_L(z-t)}{\sigma_L(t)}=\frac{e^{-H_L(t,z)}\sigma_L(z+t)}{\sigma_L(t)}=\theta_C(z).
```

Finally, for $`z\notin\Lambda`$, the difference formula with $`u=t`$ gives

```math
\theta_C(z)^2=\theta_C(z)\,\theta_C(-z)=-\frac{\sigma_L(z+t)\,\sigma_L(z-t)}{\sigma_L(t)^2}=\bigl(\wp_L(z)-\wp_L(t)\bigr)\sigma_L(z)^2.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L293-L294)

```lean
/-- For z outside the lattice Λ, θ(z)² = (℘(z) − ℘(t))·σ(z)², with t the point of order two of
C. -/
lemma θ_sq : z ∉ C.Λ → C.θ z ^ 2 = (℘[C.1] z - ℘[C.1] C.t) * C.σ z ^ 2 := by
  nth_rw 1 [sq, ← θ_neg]; simp; grind [→ sigma_add_mul_sigma_sub, CMLattice]
```
