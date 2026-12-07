---
type: lemma
title: "Finite adelic Heisenberg operators commute with the integrated archimedean action"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_u3f1, grh_integrated, grh_adelic_heis, grh_weil_data, grh_space_2, grh_real_heis, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.rho_integrated"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "43-44"
  statement_hash: "eb2cf5217a9a"
  proof_hash: "6c6da6029168"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ for which $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$.

Write $`T=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places, and $`s_\infty(w,i)=s(i)`$. Let $`v`$ belong to the vacuum model of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{s_\infty}`$ on $`\mathbb C^T`$, with Gaussian vacuum $`u\mapsto \exp(-\lVert u\rVert_2^2/2)`$ and measure $`\pi^{-|T|}`$ times Lebesgue measure. Let $`f\in\mathcal S(V)`$, the adelic vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with signs $`s`$, the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$, and the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. Write $`\varrho_V`$ for the [adelic Heisenberg action](../definitions/grh_space_u3f1.md) on $`\mathcal S(V)`$ and $`I_V(v)`$ for the [integrated Archimedean Heisenberg action](../definitions/grh_integrated.md), the operator obtained by integrating its archimedean restriction against $`v`$ with the indicated measure on $`\mathbb C^T`$. If $`y\in\mathbb A_E^n`$ has zero archimedean component in every coordinate, then

```math
\varrho_V(y)\bigl(I_V(v)f\bigr)
=I_V(v)\bigl(\varrho_V(y)f\bigr).
```

## Proof

The operator $`I_V(v)`$ is a strong integral against $`v`$ of Heisenberg operators $`\varrho_V(\lambda_\infty(u))`$, $`u\in\mathbb C^T`$, where the [archimedean scaling map](../definitions/grh_real_vec_2.md) gives each resulting adelic vector zero finite part. Since $`y`$ has zero archimedean part, the adelic Heisenberg bicharacter, a character of a sum of coordinatewise products, equals $`1`$ on $`(y,\lambda_\infty(u))`$ and on $`(\lambda_\infty(u),y)`$, so $`\varrho_V(y)`$ commutes with each $`\varrho_V(\lambda_\infty(u))`$. Being continuous and linear, $`\varrho_V(y)`$ commutes with their integral.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L43-L44)

```lean
lemma rho_integrated {y} (hy : ∀ i, (y i).1 = 0) : V.ϱ y (V.integrated v f) = V.integrated v
  (V.ϱ y f) := by apply map_integrated; simp_all [left, adelicHeis, dotProduct, add_comm]
```
