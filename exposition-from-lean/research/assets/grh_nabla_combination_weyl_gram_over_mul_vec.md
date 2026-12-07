---
type: lemma
title: "The Weyl Gram matrix formula for the polynomial map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_nabla_combination, grh_weyl_gram_over, grh_to_poly, grh_weyl_index_fam, grh_is_std_tableau_set, grh_weyl_gram, grh_nabla_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.nablaCombination_weylGramOver_mulVec"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "62-63"
  statement_hash: "86c1f637c787"
  proof_hash: "9dd2aaa27fb3"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n=(n_\tau)_{\tau\in\Phi}`$ be a family of finite sets. Let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Put $`I=I_{n,\kappa}`$, the finite set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), choosing at each $`\tau`$ a tableau in the project's chosen standard set for row set $`n_\tau`$, height bound $`|n_\tau|`$, and column multiplicities $`\kappa(\tau)`$. Here the standard set is the finite set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md), with an arbitrary fallback if no such set exists.

Let $`G_{n,\kappa}\in\mathrm{Mat}_{I\times I}(\mathbb Z)`$ be the project's integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md), and write again $`G_{n,\kappa}\in\mathrm{Mat}_{I\times I}(R)`$ for its entrywise image under the canonical map $`\mathbb Z\to R`$, the [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) over $`R`$. For $`i\in I`$, let $`b_i^{R,n,\kappa}`$ be the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md), the product over $`\tau\in\Phi`$ of the tableau minor polynomials for $`i_\tau`$ with their rows embedded by $`a\mapsto(\tau,a)`$. Let $`\mathbf b^{R,n,\kappa}(\eta)=\sum_{i\in I}\eta(i)b_i^{R,n,\kappa}`$ be the [linear combination of the indexed products of minors](../definitions/grh_nabla_combination.md). Then for every $`\xi\colon I\to R`$, in the polynomial ring $`R[y_{(\tau,a),j}\mid \tau\in\Phi,\ a\in n_\tau,\ j\in\mathbb N]`$ one has

```math
\mathbf b^{R,n,\kappa}(G_{n,\kappa}\xi)=\mathrm{poly}_\kappa(\xi),
```

where $`\mathrm{poly}_\kappa`$ is the [linear map from Weyl coordinates to polynomials via the Gram matrix](../definitions/grh_to_poly.md).

## Proof

By definition $`\mathrm{poly}_\kappa`$ is the composite of $`\xi\mapsto G_{n,\kappa}\xi`$ with $`\mathbf b^{R,n,\kappa}`$, so both sides equal $`\sum_{i\in I}(G_{n,\kappa}\xi)_i\,b_i^{R,n,\kappa}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L62-L63)

```lean
lemma nablaCombination_weylGramOver_mulVec : nablaCombination κ (weylGramOver *ᵥ ξ) =
  toPoly n κ ξ := rfl
```
