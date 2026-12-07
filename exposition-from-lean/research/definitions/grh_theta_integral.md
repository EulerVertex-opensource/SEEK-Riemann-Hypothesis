---
type: definition
title: "Integral of the Theta Kernel in the Second Unitary Variable"
status: draft
depends_on: [grh_pair_theta, grh_space_quot_measure, grh_weil_data, grh_std_form_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaIntegral"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "88-88"
  statement_hash: "3dc72a66ff4f"
  proof_hash: "26c096572069"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ and $`I'`$ be finite index sets, with sign functions $`s\colon I\to\{\pm1\}`$ and $`s'\colon I'\to\{\pm1\}`$. Let $`S`$ and $`T`$ be spaces with adelic frames of signs $`s`$ and $`s'`$, respectively. Such a space $`V`$ on an index set $`K`$ with signs $`r`$ consists of a matrix $`J_V`$ over $`E`$, an invertible adelic matrix $`x_V`$, and the identity $`x_V^*J_Vx_V=J_{r,\mathbb A}`$ after embedding $`J_V`$ entrywise into the adeles. The [standard form](grh_std_form_2.md) $`J_{r,\mathbb A}`$ is $`\mathrm{diag}(r)`$ at every infinite place and the identity at the finite places.

Write $`G(E,r)`$ for the product of the complex unitary group of $`\mathrm{diag}(r)`$ at each infinite place and the unitary group of the identity matrix over the finite adeles. Here the unitary group of a matrix $`J`$ consists of invertible matrices $`u`$ satisfying $`u^*Ju=J`$. Let $`a`$ and $`b`$ be continuous circle-valued characters of the norm-one adelic group $`U(1)(\mathbb A_E)`$, trivial on its rational points.

Put $`H=\mathrm{Hom}(S,T)`$. It has index set $`I'\times I`$, signs $`(i,j)\mapsto s'(i)s(j)`$, Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$, and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$, where $`-\mathsf T`$ denotes inverse transpose. Take $`f\in\mathcal S(H)`$, the Banach space of integrable complex-valued functions on $`\mathbb A_E^{I'\times I}`$ satisfying, at every $`x`$,

```math
f(x)=\int f(y)\,\beta_H(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y).
```

Here $`\beta_H`$ is the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s'\otimes s}`$ for the signs of $`H`$, $`\varphi^\circ_{\mathbb A}`$ is the [vacuum function](grh_vacuum_fn.md), and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md), all for the signs of $`H`$. The norm on this model is the $`L^1(\mu_{\mathbb A})`$ norm.

Let $`\Gamma_T=x_T^{-1}U(J_T)(E)x_T`$ in $`G(E,s')`$. Let $`\mu_T`$ be the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G(E,s')`$, obtained by weighting its prescribed Haar measure by the chosen cutoff for counting measure on $`\Gamma_T`$. This is the measure used to compute integrals over the left quotient $`\Gamma_T\backslash G(E,s')`$. We write $`\int_{[U(T)]}\theta^{S,T}_{a,b}(f)`$ for the function on $`G(E,s)`$ defined, for each $`g\in G(E,s)`$, by

```math
\Bigl(\int_{[U(T)]}\theta^{S,T}_{a,b}(f)\Bigr)(g)
=\int_{G(E,s')}\theta_H\!\left(a(\det h)\,b(\det g)^{-1}\,\omega_H(L_{g,h})f\right)\,d\mu_T(h),
\qquad L_{g,h}(X)=hXg^{-1}.
```

Here $`\theta_H`$ is the [theta functional](grh_space_theta.md) of $`H`$, and $`\omega_H(L_{g,h})`$ is the Weil operator on $`\mathcal S(H)`$ for the indicated action on adelic matrices; the integrand is the [theta kernel](grh_pair_theta.md) $`\theta^{S,T}_{a,b}`$ of the pair. The result is a complex-valued function on $`G(E,s)`$. The integral is the Bochner integral, with the convention that its value is zero whenever the integrand is not integrable with respect to $`\mu_T`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L88-L88)

```lean
/-- The function g ↦ ∫ θ^{S,T}_{a,b}(f)(g,h) dh on U(S), the integral taken over [U(T)]. -/
def thetaIntegral g := ∫ h, pairTheta S T a b f (g, h) ∂T.quotMeasure
```
