---
type: lemma
title: "Squared duplication formula for the sigma function of a CM lattice"
status: draft
source:
  kind: note
depends_on: [lib_sigma_duplication_formula, lib_sigma_quasi_periodicity, lib_sigma_wp_difference_formula, lib_weierstrass_wp_prime_zeros, lib_weierstrass_differential_equation, grh_theta_sq]
uses_definitions: [lib_normalized_sigma_function, grh_cm_lattice_theta, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.σ_two_mul_sq"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "304-305"
  statement_hash: "2834dfe4b6cd"
  proof_hash: "e9a07d849db4"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with sigma function $`\sigma_C`$ (the [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of its period pair), [normalized twisted translate](../definitions/grh_cm_lattice_theta.md) $`\theta_C`$, and complex coefficient $`a_{1,C}`$. For every $`z\in\mathbb C`$,

```math
\sigma_C(2z)^2=(\sigma_C(z)\theta_C(z))^2\Bigl(4\bigl(\theta_C(z)^4+\sigma_C(z)^4\bigr)+(a_{1,C}\theta_C(z)\sigma_C(z))^2\Bigr).
```

## Proof

Write $`L`$ for the period pair of $`C`$, $`\Lambda`$ for its lattice, $`\sigma_L=\sigma_C`$, $`a_1=a_{1,C}`$ and $`t`$ for the distinguished point. Write $`\omega_1,\omega_2`$ for the periods of $`L`$, $`A=\mathrm{area}(L)`$, $`\sigma^{\mathrm W}`$ for the Weierstrass sigma function of $`\Lambda`$ and $`\eta^{\mathrm W}\colon\Lambda\to\mathbb C`$ for its quasi-period map. The library results are stated for $`\sigma^{\mathrm W}`$, while $`\sigma_L`$ is the Hermitian-normalized [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md); we first show that the two differ by a Gaussian factor. Order the periods so that $`\mathrm{Im}(\omega_2/\omega_1)>0`$; then $`A=\mathrm{Im}(\overline{\omega_1}\omega_2)`$, and [Legendre's relation](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md) reads $`\eta^{\mathrm W}(\omega_1)\omega_2-\eta^{\mathrm W}(\omega_2)\omega_1=2\pi i=\tfrac{\pi}{A}(\overline{\omega_1}\omega_2-\overline{\omega_2}\omega_1)`$. Thus $`(\eta^{\mathrm W}(\lambda)-\tfrac{\pi}{A}\overline\lambda)/\lambda`$ takes the same value at $`\lambda=\omega_1`$ and $`\lambda=\omega_2`$, and since $`\eta^{\mathrm W}`$ is $`\mathbb Z`$-linear there is $`a\in\mathbb C`$ with $`\eta^{\mathrm W}(\lambda)=\tfrac{\pi}{A}\overline\lambda-2a\lambda`$ for all $`\lambda\in\Lambda`$. Substituting this into the quasi-periodicity of $`\sigma^{\mathrm W}`$ in the same result, and noting that $`\lambda\in2\Lambda`$ exactly when $`\lambda/2\in\Lambda`$, shows that $`e^{az^2}\sigma^{\mathrm W}(z)`$ satisfies the transformation law of $`\sigma_L`$. Hence $`\sigma_L(z)/(e^{az^2}\sigma^{\mathrm W}(z))`$ is $`\Lambda`$-periodic. It is entire, because $`\sigma^{\mathrm W}`$ has simple zeros exactly on $`\Lambda`$, while $`\sigma_L`$ vanishes on $`\Lambda`$ (it is odd, so $`\sigma_L(0)=0`$, and the transformation law propagates this). Since $`\mathrm{Im}(\omega_2/\omega_1)>0`$, the periods $`\omega_1,\omega_2`$ are $`\mathbb R`$-linearly independent, so every $`z\in\mathbb C`$ is a $`\Lambda`$-translate of a point in the compact fundamental parallelogram $`\{s\omega_1+t\omega_2:0\le s,t\le 1\}`$. Being entire, the extended quotient is continuous and therefore bounded on this compact parallelogram, and $`\Lambda`$-periodicity gives the same bound on all of $`\mathbb C`$. By Liouville's theorem the quotient is constant, and since both functions have derivative $`1`$ at $`0`$, $`\sigma_L(z)=e^{az^2}\sigma^{\mathrm W}(z)`$ for all $`z`$. In particular $`\sigma_L`$ vanishes exactly on $`\Lambda`$, and the [difference formula](../library/lang_elliptic_functions/assets/lib_sigma_wp_difference_formula.md) holds for $`\sigma_L`$, the Gaussian factors cancelling because $`(z+u)^2+(z-u)^2=2z^2+2u^2`$:

```math
\sigma_L(z+u)\,\sigma_L(z-u)=-\bigl(\wp_L(z)-\wp_L(u)\bigr)\sigma_L(z)^2\sigma_L(u)^2\qquad(z,u\notin\Lambda).
```

By the same cancellation, since $`e^{a(2z)^2}=(e^{az^2})^4`$, the [duplication formula](../library/whittaker_modern_analysis/assets/lib_sigma_duplication_formula.md) holds for $`\sigma_L`$: $`\sigma_L(2z)=-\wp_L'(z)\sigma_L(z)^4`$ for $`z\notin\Lambda`$. This is the only change of normalization; the rest expresses $`\wp_L'(z)^2`$ through $`\theta_C`$ and $`\sigma_L`$, using the defining conditions of a [CM lattice](../definitions/grh_cm_lattice.md).

Put $`e=\wp_L(t)`$. Since $`2t\in\Lambda`$ and $`t\notin\Lambda`$, [the description of the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ gives $`\wp_L'(t)=0`$, so by the [differential equation of the Weierstrass function](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_differential_equation.md) $`e`$ is a root of $`4x^3-g_2x-g_3`$. Using $`g_2=12e^2-4`$, this gives

```math
4x^3-g_2x-g_3=(x-e)\bigl(4(x-e)^2+12e(x-e)+4\bigr).
```

For $`z\notin\Lambda`$ put $`y=\wp_L(z)-e`$, $`\sigma=\sigma_L(z)`$ and $`\theta=\theta_C(z)`$; by [the formula](grh_theta_sq.md) for $`\theta_C^2`$, $`y\sigma^2=\theta^2`$. Hence

```math
\sigma_L(2z)^2=\wp_L'(z)^2\sigma^8=y\bigl(4y^2+12ey+4\bigr)\sigma^8=4\theta^6\sigma^2+12e\,\theta^4\sigma^4+4\theta^2\sigma^6,
```

which is the right side of the statement because $`a_1^2=12e`$. Both sides of the statement are entire functions of $`z`$ that agree off the discrete set $`\Lambda`$, so they agree everywhere.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L304-L305)

```lean
/-- Duplication formula for the sigma function of a CM lattice: σ(2z)² = σ(z)²θ(z)²(4θ(z)⁴ +
a₁²θ(z)²σ(z)² + 4σ(z)⁴) for all complex z. -/
lemma σ_two_mul_sq : ∀ z, C.σ (2 * z) ^ 2 = (C.σ z * C.θ z) ^ 2 * (4 * (C.θ z ^ 4 + C.σ z ^ 4) +
    (C.a₁ * C.θ z * C.σ z) ^ 2) := C.eq_of_eq_off_lattice 0 (by grind [sigma_two_mul, θ_sq])
```
