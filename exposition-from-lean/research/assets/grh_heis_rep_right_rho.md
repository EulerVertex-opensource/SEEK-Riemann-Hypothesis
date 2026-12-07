---
type: lemma
title: "The finite component of the adelic Heisenberg representation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heis_rep, grh_adelic_sum, grh_space_u3f1, grh_fin_vec_2, grh_right]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.heisRep_right_rho"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "26-27"
  statement_hash: "26bf57cb18aa"
  proof_hash: "a9d2d312877b"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and Weil data, and let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the finite idele in those data. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^{\times}`$ be a sign function, and let $`V`$ be a hermitian space with a point for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ for which $`x^*J_{\mathbb A}x`$ is diagonal with entries $`s_i`$ at each infinite place and is the identity at the finite places. Write $`\varrho_V`$ for the adelic Heisenberg action on the complex Banach space $`\mathcal S(V)`$, and let $`\varrho_V|_{H_2}`$ denote the operator family of its [restriction to the right summand](../definitions/grh_right.md) $`H_2`$, the finite summand of the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) with coordinates $`\Sigma_s`$. For every finite adelic vector $`y\in(\mathbb A_{E,f})^n`$, let $`\lambda_f(y)_i=(0,\alpha y_i)`$ be the [finite-place vector](../definitions/grh_fin_vec_2.md), with zero component at every infinite place. Then, as continuous complex-linear endomorphisms of $`\mathcal S(V)`$,
```math
\varrho_V|_{H_2}(y)=\varrho_V\bigl(\lambda_f(y)\bigr).
```

## Proof

By definition $`\varrho_V|_{H_2}(y)=\varrho_V(\Sigma_s(0,y))`$. The $`i`$th coordinate of $`\Sigma_s(0,y)`$ is the scaling idele times $`(0,y_i)`$, which is $`(0,\alpha y_i)=\lambda_f(y)_i`$ because multiplication is componentwise and the finite component of the scaling idele is $`\alpha`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L26-L27)

```lean
lemma heisRep_right_rho : (V.heisRep.right (adelicSum E s)).ρ y =
  V.ϱ (finVec y) := congr(V.ϱ ($(mul_zero _), _ * y ·))
```
