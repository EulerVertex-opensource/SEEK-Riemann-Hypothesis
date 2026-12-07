---
type: lemma
title: "Jet pairing of the scaled theta series"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_fischer_pairing, grh_weil_data, grh_space_2, grh_jet_series, grh_space_theta, grh_integrated, grh_poly_vector]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.jet_jetSeries_eq_theta"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "36-39"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Put $`\Lambda=V_E^\infty\times n`$ and $`\varepsilon(w,i)=s(i)`$. Write $`\mathcal S(V)`$ for the adelic Heisenberg vacuum model, $`\theta_V`$ for its [theta functional](../definitions/grh_space_theta.md), $`I_V`$ for the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md), $`Q\mapsto v_Q`$ for the [polynomial vector map](../definitions/grh_poly_vector.md) of the signs $`\varepsilon`$ into the Fock space, $`T_{V,a}`$ for the [scaled formal theta Taylor series](../definitions/grh_jet_series.md), and $`P(\partial)F\rvert_0`$ for the [factorial-weighted pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) of a polynomial $`P`$ with a formal power series $`F`$ over $`\mathbb C`$. Then for every $`f\in\mathcal S(V)`$, every $`P\in\mathbb C[X_\lambda\mid\lambda\in\Lambda]`$ and every $`a\in\mathbb C`$,

```math
P(\partial)\bigl(T_{V,a}f\bigr)\big\rvert_0=\theta_V\bigl(I_V(v_{P(aX)})f\bigr),
```

where $`P(aX)`$ is obtained from $`P`$ by the simultaneous substitution $`X_\lambda\mapsto aX_\lambda`$ for all $`\lambda\in\Lambda`$.

## Proof

Fix $`f`$ and $`a`$. Both sides are complex-linear in $`P`$: the left side because the [factorial-weighted pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) is linear in $`P`$; the right side because $`P\mapsto P(aX)`$ is an algebra endomorphism, $`Q\mapsto v_Q`$ is linear, the [integrated action](../definitions/grh_integrated.md) $`I_V(v)f`$ is linear in $`v`$, and $`\theta_V`$ is linear. It therefore suffices to take $`P=X^\alpha`$ for a finitely supported multi-index $`\alpha`$.

By the definition of the pairing, $`X^\alpha(\partial)F\rvert_0=\alpha!\,[X^\alpha]F`$, and by the coefficient formula defining the [scaled Taylor series](../definitions/grh_jet_series.md),

```math
X^\alpha(\partial)\bigl(T_{V,a}f\bigr)\big\rvert_0=\alpha!\,\frac{a^{|\alpha|}}{\alpha!}\,\theta_V\bigl(I_V(v_{X^\alpha})f\bigr)=a^{|\alpha|}\,\theta_V\bigl(I_V(v_{X^\alpha})f\bigr).
```

On the other side, the substitution sends $`X^\alpha`$ to $`a^{|\alpha|}X^\alpha`$, so the right-hand side is the same number. For $`\alpha=0`$ both factors $`a^{0}`$ equal $`1`$, including when $`a=0`$.

## Formalization

```lean
@[simp] lemma Space.jet_jetSeries_eq_theta f P a : jet ℂ P (V.jetSeries a f) =
  V.θ (V.integrated (polyVector _ (aeval (a • X ·) P)) f)
```
