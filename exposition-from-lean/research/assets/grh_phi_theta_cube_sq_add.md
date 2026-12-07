---
type: lemma
title: "The Weierstrass cubic after clearing theta denominators"
status: draft
source:
  kind: note
depends_on: [grh_weierstrass_equation, grh_phi_theta_cube_spec, grh_theta_mem]
uses_definitions: [lib_normalized_sigma_function, grh_phi_theta_cube, grh_cm_lattice_theta, grh_cm_lattice, grh_twisted_translate]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.phiThetaCube_sq_add"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "354-356"
  statement_hash: "ea87949bc8ee"
  proof_hash: "0bc72dc2800f"
---

## Statement

Let $`d\in\mathbb N`$ and let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$. Write $`L`$ for its period pair, $`\Lambda_C`$ for its period lattice, and $`t,a_1\in\mathbb C`$ for its distinguished parameters. The datum satisfies $`2t\in\Lambda_C`$, $`t\notin\Lambda_C`$, $`g_2(L)=12\wp_L(t)^2-4`$, and $`a_1^2=12\wp_L(t)`$. If $`d\ne 0`$, it also satisfies $`a\lambda\in\Lambda_C`$ for every $`a\in\mathcal O_{K_d}`$ and $`\lambda\in\Lambda_C`$, and both $`\omega_dt`$ and $`\overline{\omega_d}t`$ lie outside $`\Lambda_C`$, where $`\omega_d=(1+i\sqrt d)/2`$. Here $`\mathcal O_{K_d}\subseteq\mathbb C`$ is the image of the ring of integers of $`\mathbb Q(i\sqrt d)`$ under the canonical algebra maps into $`\mathbb C`$.

Let $`\sigma_L`$ be the chosen odd [sigma function](../library/lang_elliptic_functions/definitions/lib_normalized_sigma_function.md) of $`L`$ with $`\sigma_L'(0)=1`$. Let $`\theta_C(z)=(\mathrm{sh}^{(1)}_t\sigma_L)(z)/(\mathrm{sh}^{(1)}_t\sigma_L)(0)`$ be the [normalized twisted sigma translate](../definitions/grh_cm_lattice_theta.md), where $`\mathrm{sh}^{(1)}_t`$ is the degree-one [twisted translation](../definitions/grh_twisted_translate.md) for $`L`$, given by $`(\mathrm{sh}^{(1)}_tF)(z)=\exp[-\pi(z\overline t+|t|^2/2)/A]F(z+t)`$ with $`A=\mathrm{area}(L)`$. The quotient uses the convention that division by zero is zero. Let $`G_C`$ be the [sigma–theta expression](../definitions/grh_phi_theta_cube.md)

```math
G_C(z)=\sigma_L(z)\left[\sigma_L'(z)\theta_C(z)-\sigma_L(z)\left(\theta_C'(z)+\frac{a_1}{2}\theta_C(z)\right)\right].
```

Then for every $`z\in\mathbb C`$,

```math
G_C(z)^2+a_1\sigma_L(z)^2\theta_C(z)G_C(z)=\sigma_L(z)^6+\sigma_L(z)^2\theta_C(z)^4.
```

## Proof

First fix $`z\in\mathbb C`$ with $`z+t\notin\Lambda_C`$. Put $`\xi=\wp_L(z+t)-\wp_L(t)`$ and $`\phi=(\wp'_L(z+t)-a_1\xi)/2`$. The [Weierstrass equation for the translated coordinates](grh_weierstrass_equation.md) gives $`\phi^2+a_1\xi\phi=\xi^3+\xi`$. At the same point, [the sigma-square and theta-cube identities](grh_phi_theta_cube_spec.md) give $`\sigma_L(z)^2=\xi\theta_C(z)^2`$ and $`G_C(z)=\phi\theta_C(z)^3`$. Hence

```math
\begin{aligned}
G_C(z)^2+a_1\sigma_L(z)^2\theta_C(z)G_C(z)
&=(\phi^2+a_1\xi\phi)\theta_C(z)^6\\
&=(\xi^3+\xi)\theta_C(z)^6\\
&=(\xi\theta_C(z)^2)^3+(\xi\theta_C(z)^2)\theta_C(z)^4\\
&=\sigma_L(z)^6+\sigma_L(z)^2\theta_C(z)^4.
\end{aligned}
```

The function $`\sigma_L`$ is entire by definition, and $`\theta_C`$ is entire for the CM lattice $`C`$ because [it is a theta section of degree one](grh_theta_mem.md). The derivative of an entire function is entire, by the Cauchy integral formula. Thus the defining expression for $`G_C`$, which uses sums and products of $`\sigma_L`$, $`\theta_C`$, and their derivatives with constant coefficients, is entire as well. Writing $`f(z)=G_C(z)^2+a_1\sigma_L(z)^2\theta_C(z)G_C(z)`$ and $`g(z)=\sigma_L(z)^6+\sigma_L(z)^2\theta_C(z)^4`$, both $`f`$ and $`g`$ are polynomial expressions in entire functions and are therefore entire. Consequently the map $`z\mapsto(f(z),g(z))`$ from $`\mathbb C`$ to $`\mathbb C\times\mathbb C`$ is complex differentiable, hence continuous. Because $`\mathbb C`$ is Hausdorff, the diagonal $`\{(w,w):w\in\mathbb C\}`$ is closed in $`\mathbb C\times\mathbb C`$, so its preimage $`E=\{z\in\mathbb C:f(z)=g(z)\}`$ is closed in $`\mathbb C`$. On the other hand, the period lattice $`\Lambda_C=\mathbb Z\omega_1+\mathbb Z\omega_2`$ (where $`\omega_1,\omega_2`$ are the periods of $`L`$) is countable, so its translate $`\Lambda_C-t=\{z\in\mathbb C:z+t\in\Lambda_C\}`$ is also countable. Since every nonempty open subset of $`\mathbb C`$ contains a nonempty open disk and is therefore uncountable, it cannot be contained in $`\Lambda_C-t`$; hence the complement $`U=\{z\in\mathbb C:z+t\notin\Lambda_C\}`$ is dense in $`\mathbb C`$. By the computation above, $`U\subseteq E`$. As $`E`$ is closed and contains the dense set $`U`$, we conclude that $`E=\mathbb C`$, so $`f(z)=g(z)`$ for every $`z\in\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L354-L356)

```lean
/-- For a CM datum, G² + a₁σ²θG = σ⁶ + σ²θ⁴ on ℂ, where G is `CMLattice.phiThetaCube`: the cubic φ²
+ a₁ξφ = ξ³ + ξ multiplied by θ⁶, with G in the role of φθ³. -/
lemma phiThetaCube_sq_add : ∀ z, C.phiThetaCube z ^ 2 + C.a₁ * C.σ z ^ 2 * C.θ z * C.phiThetaCube
  z = C.σ z ^ 6 + C.σ z ^ 2 * C.θ z ^ 4 := C.eq_of_eq_off_lattice C.t
  (by grind [weierstrass_equation, phiThetaCube_spec]) (by fun_prop [phiThetaCube])
```
