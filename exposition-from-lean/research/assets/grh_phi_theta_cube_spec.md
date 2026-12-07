---
type: lemma
title: "The sigma-square and theta-cube identities for the translated Weierstrass functions"
status: draft
source:
  kind: note
depends_on: [lib_sigma_wp_difference_formula, lib_sigma_quasi_periodicity, lib_weierstrass_wp_prime_zeros, lib_weierstrass_second_order_equation, grh_theta_eq_zero_iff]
uses_definitions: [lib_normalized_sigma_function, grh_translated_wp, grh_cm_lattice_theta, grh_phi_theta_cube, grh_translated_wp_deriv, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "CMLattice.phiThetaCube_spec"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "342-350"
  statement_hash: "86d08566cf95"
  proof_hash: "83356a001c7d"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$, with period pair $`L`$, period lattice $`\Lambda_C`$, distinguished point $`t`$, and parameter $`a_1`$. Write $`\sigma_L`$ for the [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of $`L`$, $`\wp_L`$ for its Weierstrass function, and $`\theta_C`$ for the [twisted translate](../definitions/grh_cm_lattice_theta.md) of $`\sigma_L`$ by $`t`$, normalized at $`0`$. Let $`\xi_C`$ be the [translated Weierstrass function](../definitions/grh_translated_wp.md), $`\eta_C`$ the [translated Weierstrass derivative](../definitions/grh_translated_wp_deriv.md), and $`G_C`$ the [sigma–theta expression](../definitions/grh_phi_theta_cube.md):

```math
\begin{aligned}
\xi_C(z)&=\wp_L(z+t)-\wp_L(t),\\
\eta_C(z)&=\frac{\wp_L'(z+t)-a_1\xi_C(z)}{2},\\
G_C(z)&=\sigma_L(z)\left(\sigma_L'(z)\theta_C(z)-\sigma_L(z)\left(\theta_C'(z)+\frac{a_1}{2}\theta_C(z)\right)\right).
\end{aligned}
```

Then for every $`z\in\mathbb C`$ such that $`z+t\notin\Lambda_C`$, both identities hold:

```math
\sigma_L(z)^2=\xi_C(z)\theta_C(z)^2,\qquad G_C(z)=\eta_C(z)\theta_C(z)^3.
```

## Proof

Write $`\Lambda=\Lambda_C`$. Write $`\omega_1,\omega_2`$ for the periods of $`L`$, $`A=\mathrm{area}(L)`$, $`\sigma^{\mathrm W}`$ for the Weierstrass sigma function of $`\Lambda`$ and $`\eta^{\mathrm W}\colon\Lambda\to\mathbb C`$ for its quasi-period map. The library results are stated for $`\sigma^{\mathrm W}`$, while $`\sigma_L`$ is the Hermitian-normalized [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md); we first show that the two differ by a Gaussian factor. Order the periods so that $`\mathrm{Im}(\omega_2/\omega_1)>0`$; then $`A=\mathrm{Im}(\overline{\omega_1}\omega_2)`$, and [Legendre's relation](../library/lang_elliptic_functions/assets/lib_sigma_quasi_periodicity.md) reads $`\eta^{\mathrm W}(\omega_1)\omega_2-\eta^{\mathrm W}(\omega_2)\omega_1=2\pi i=\tfrac{\pi}{A}(\overline{\omega_1}\omega_2-\overline{\omega_2}\omega_1)`$. Thus $`(\eta^{\mathrm W}(\lambda)-\tfrac{\pi}{A}\overline\lambda)/\lambda`$ takes the same value at $`\lambda=\omega_1`$ and $`\lambda=\omega_2`$, and since $`\eta^{\mathrm W}`$ is $`\mathbb Z`$-linear there is $`a\in\mathbb C`$ with $`\eta^{\mathrm W}(\lambda)=\tfrac{\pi}{A}\overline\lambda-2a\lambda`$ for all $`\lambda\in\Lambda`$. Substituting this into the quasi-periodicity of $`\sigma^{\mathrm W}`$ in the same result, and noting that $`\lambda\in2\Lambda`$ exactly when $`\lambda/2\in\Lambda`$, shows that $`e^{az^2}\sigma^{\mathrm W}(z)`$ satisfies the transformation law of $`\sigma_L`$. Hence $`\sigma_L(z)/(e^{az^2}\sigma^{\mathrm W}(z))`$ is $`\Lambda`$-periodic. It is entire, because $`\sigma^{\mathrm W}`$ has simple zeros exactly on $`\Lambda`$, while $`\sigma_L`$ vanishes on $`\Lambda`$ (it is odd, so $`\sigma_L(0)=0`$, and the transformation law propagates this). By Liouville's theorem the quotient is constant, and since both functions have derivative $`1`$ at $`0`$, $`\sigma_L(z)=e^{az^2}\sigma^{\mathrm W}(z)`$ for all $`z`$. In particular $`\sigma_L`$ vanishes exactly on $`\Lambda`$, and the [difference formula](../library/lang_elliptic_functions/assets/lib_sigma_wp_difference_formula.md) holds for $`\sigma_L`$, the Gaussian factors cancelling because $`(z+u)^2+(z-u)^2=2z^2+2u^2`$:

```math
\sigma_L(z+u)\,\sigma_L(z-u)=-\bigl(\wp_L(z)-\wp_L(u)\bigr)\sigma_L(z)^2\sigma_L(u)^2\qquad(z,u\notin\Lambda).
```

Since $`t\notin\Lambda`$, $`\sigma_L(t)\ne0`$, so the normalizing denominator of $`\theta_C`$ is nonzero and $`\theta_C(z)=e^{-H_L(t,z)}\sigma_L(z+t)/\sigma_L(t)`$, where $`H_L(y,z)=(\pi/A)\overline yz`$; in particular $`\theta_C(0)=1`$.

Let $`U=\{z\in\mathbb C:z+t\notin\Lambda\}`$, an open set containing $`0`$. For $`z\in U\setminus\Lambda`$, apply the difference formula to the pair $`(z+t,t)`$, and use the transformation law with $`\ell=2t`$, where $`\varepsilon_L(2t)=-1`$: $`\sigma_L(z+2t)=-e^{2H_L(t,z)+2H_L(t,t)}\sigma_L(z)`$. This gives

```math
\xi_C(z)=\frac{e^{2H_L(t,z)+2H_L(t,t)}\sigma_L(z)^2}{\sigma_L(z+t)^2\sigma_L(t)^2},
\qquad\text{so}\qquad
\xi_C(z)\,\theta_C(z)^2=\kappa\,\sigma_L(z)^2,\quad \kappa=\frac{e^{2H_L(t,t)}}{\sigma_L(t)^4}.
```

At $`z\in U\cap\Lambda`$ both sides vanish, since $`\sigma_L(z)=0`$ and $`\xi_C(z)=0`$ by periodicity of $`\wp_L`$; so $`\xi_C\theta_C^2=\kappa\sigma_L^2`$ on all of $`U`$. To find $`\kappa`$, expand at $`z=0`$. Since $`2t\in\Lambda`$ and $`t\notin\Lambda`$, [the description of the zeros](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_wp_prime_zeros.md) of $`\wp'`$ gives $`\wp_L'(t)=0`$, and the [second-derivative formula](../library/silverman_arithmetic_elliptic_curves/assets/lib_weierstrass_second_order_equation.md) with $`g_2(L)=12\wp_L(t)^2-4`$ gives $`\wp_L''(t)=6\wp_L(t)^2-g_2(L)/2=2`$. Hence $`\xi_C(z)=z^2+O(z^3)`$, while $`\theta_C(0)=1`$ and $`\sigma_L(z)=z+O(z^2)`$. Comparing the coefficients of $`z^2`$ gives $`\kappa=1`$, which is the first identity.

For the second, differentiate $`\sigma_L^2=\xi_C\theta_C^2`$ on the open set $`U`$, using $`\xi_C'(z)=\wp_L'(z+t)`$: $`2\sigma_L\sigma_L'=\xi_C'\theta_C^2+2\xi_C\theta_C\theta_C'`$. Multiplying by $`\theta_C/2`$ and using the first identity once more gives $`\sigma_L(\sigma_L'\theta_C-\sigma_L\theta_C')=\tfrac12\xi_C'\theta_C^3`$. Therefore, on $`U`$,

```math
G_C=\sigma_L\bigl(\sigma_L'\theta_C-\sigma_L\theta_C'\bigr)-\frac{a_1}{2}\sigma_L^2\theta_C=\frac12\bigl(\wp_L'(z+t)-a_1\xi_C\bigr)\theta_C^3=\eta_C\,\theta_C^3 .
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L342-L350)

```lean
/-- At every z outside t + Λ one has σ² = ξθ² and G = φθ³, where G = `CMLattice.phiThetaCube` and φ
= `CMLattice.translatedWpDeriv`. -/
lemma phiThetaCube_spec : ∀ z, z + C.t ∉ C.Λ → C.σ z ^ 2 = C.translatedWp z * C.θ z ^ 2 ∧
  C.phiThetaCube z = C.translatedWpDeriv z * C.θ z ^ 3 := by
  have x := by simpa [θ.eq_1 _ (_ + _), add_assoc, sigma_mem_thetaSpace.2,
    C.θ_eq_zero_iff.2] using (@C.theta_add_mul_theta_sub _ · · (-C.t))
  have e := by simpa +contextual (disch := (try unfold translatedWp); fun_prop) [EqOn] using
    (EqOn.deriv · C.isClosed_lattice.1.preimage_of_continuous) x
  simp [phiThetaCube]; grind [exp_ne_zero, by
    simpa (disch := fun_prop) using
      EqOn.deriv e C.isClosed_lattice.1.preimage_of_continuous (by simp : 0 + C.t ∉ _)]
```
