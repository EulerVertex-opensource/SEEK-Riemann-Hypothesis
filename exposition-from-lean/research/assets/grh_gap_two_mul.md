---
type: lemma
title: "Duplication formula for the theta function of a CM lattice"
status: draft
source:
  kind: note
depends_on: [lib_sigma_quasi_periodicity, lib_sigma_wp_difference_formula, grh_theta_sq, grh_phi_theta_cube_spec]
uses_definitions: [lib_normalized_sigma_function, grh_cm_lattice, grh_cm_lattice_theta, grh_translated_wp]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.θ_two_mul"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "360-361"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with period pair $`L`$. Write $`\theta_C`$ for its [theta function](../definitions/grh_cm_lattice_theta.md) and $`\sigma_L`$ for the [normalized odd sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of $`L`$. Then for every $`z\in\mathbb C`$,
```math
\theta_C(2z)=\theta_C(z)^4-\sigma_L(z)^4 .
```

## Proof

Write $`\Lambda`$ for the lattice of $`L`$, $`t`$ for the distinguished point of $`C`$ and $`\xi_C(z)=\wp_L(z+t)-\wp_L(t)`$ for the [translated Weierstrass function](../definitions/grh_translated_wp.md). Write $`\omega_1,\omega_2`$ for the periods of $`L`$, $`A=\mathrm{area}(L)`$, $`\sigma^{\mathrm W}`$ for the Weierstrass sigma function of $`\Lambda`$ and $`\eta^{\mathrm W}\colon\Lambda\to\mathbb C`$ for its quasi-period map. The library results are stated for $`\sigma^{\mathrm W}`$, while $`\sigma_L`$ is the Hermitian-normalized [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md); we first show that the two differ by a Gaussian factor. Order the periods so that $`\mathrm{Im}(\omega_2/\omega_1)>0`$; then $`A=\mathrm{Im}(\overline{\omega_1}\omega_2)`$, and [Legendre's relation](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md) reads $`\eta^{\mathrm W}(\omega_1)\omega_2-\eta^{\mathrm W}(\omega_2)\omega_1=2\pi i=\tfrac{\pi}{A}(\overline{\omega_1}\omega_2-\overline{\omega_2}\omega_1)`$. Thus $`(\eta^{\mathrm W}(\lambda)-\tfrac{\pi}{A}\overline\lambda)/\lambda`$ takes the same value at $`\lambda=\omega_1`$ and $`\lambda=\omega_2`$, and since $`\eta^{\mathrm W}`$ is $`\mathbb Z`$-linear there is $`a\in\mathbb C`$ with $`\eta^{\mathrm W}(\lambda)=\tfrac{\pi}{A}\overline\lambda-2a\lambda`$ for all $`\lambda\in\Lambda`$. Substituting this into the quasi-periodicity of $`\sigma^{\mathrm W}`$ in the same result, and noting that $`\lambda\in2\Lambda`$ exactly when $`\lambda/2\in\Lambda`$, shows that $`e^{az^2}\sigma^{\mathrm W}(z)`$ satisfies the transformation law of $`\sigma_L`$. Hence $`\sigma_L(z)/(e^{az^2}\sigma^{\mathrm W}(z))`$ is $`\Lambda`$-periodic. It is entire, because $`\sigma^{\mathrm W}`$ has simple zeros exactly on $`\Lambda`$, while $`\sigma_L`$ vanishes on $`\Lambda`$ (it is odd, so $`\sigma_L(0)=0`$, and the transformation law propagates this). By Liouville's theorem the quotient is constant, and since both functions have derivative $`1`$ at $`0`$, $`\sigma_L(z)=e^{az^2}\sigma^{\mathrm W}(z)`$ for all $`z`$. In particular $`\sigma_L`$ vanishes exactly on $`\Lambda`$, and the [difference formula](../library/lang_elliptic_functions/assets/lib_sigma_wp_difference_formula.md) holds for $`\sigma_L`$, the Gaussian factors cancelling because $`(z+u)^2+(z-u)^2=2z^2+2u^2`$:

```math
\sigma_L(z+u)\,\sigma_L(z-u)=-\bigl(\wp_L(z)-\wp_L(u)\bigr)\sigma_L(z)^2\sigma_L(u)^2\qquad(z,u\notin\Lambda).
```

Since $`t\notin\Lambda`$, $`\sigma_L(t)\ne0`$, so the normalizing denominator of $`\theta_C`$ is nonzero and $`\theta_C(z)=e^{-H_L(t,z)}\sigma_L(z+t)/\sigma_L(t)`$, where $`H_L(y,z)=(\pi/A)\overline yz`$; in particular $`\theta_C(0)=1`$.

Fix $`z`$ with $`z\notin\Lambda`$ and $`z+t\notin\Lambda`$. The difference formula for the pair $`(z+t,z)`$ gives $`\sigma_L(2z+t)\sigma_L(t)=-\bigl(\wp_L(z+t)-\wp_L(z)\bigr)\sigma_L(z+t)^2\sigma_L(z)^2`$. Since $`H_L(t,\cdot)`$ is linear,

```math
\theta_C(2z)=\frac{e^{-2H_L(t,z)}\sigma_L(2z+t)\,\sigma_L(t)}{\sigma_L(t)^2}=\theta_C(z)^2\bigl(\wp_L(z)-\wp_L(z+t)\bigr)\sigma_L(z)^2 .
```

Write $`\wp_L(z)-\wp_L(z+t)=\bigl(\wp_L(z)-\wp_L(t)\bigr)-\xi_C(z)`$. By [the formula](grh_theta_sq.md) for $`\theta_C^2`$, $`\theta_C(z)^2(\wp_L(z)-\wp_L(t))\sigma_L(z)^2=\theta_C(z)^4`$, and by [the sigma-square identity](grh_phi_theta_cube_spec.md), $`\xi_C(z)\theta_C(z)^2=\sigma_L(z)^2`$. Hence $`\theta_C(2z)=\theta_C(z)^4-\sigma_L(z)^4`$. Both sides are entire and agree off the discrete set $`\Lambda\cup(\Lambda-t)`$, so they agree everywhere.

## Formalization

```lean
@[simp] lemma θ_two_mul : ∀ z, C.θ (2 * z) = C.θ z ^ 4 - C.σ z ^ 4 :=
```
