---
type: lemma
title: "Change of coefficients for tableau basis polynomials"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_nabla_basis, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "map_nablaBasis"
  module: "Lib.GLn.SchurModule.Nabla"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Nabla.lean"
  lines: "83-83"
  statement_hash: "69587d703535"
  proof_hash: "6419bed636f7"
---

## Statement

Let $`\Phi`$ be a finite set, let $`R`$ and $`S`$ be commutative rings, and let $`\varphi\colon R\to S`$ be a unital ring homomorphism. Let $`(n_\tau)_{\tau\in\Phi}`$ be a family of finite row sets, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$. Write $`N_\tau=|n_\tau|`$ and $`M=\coprod_{\tau\in\Phi}n_\tau`$. For every $`i`$ in the [index set](../definitions/grh_weyl_index_fam.md) $`I_{n,\kappa}`$, let $`T_\tau`$ be the underlying filling of its component $`i_\tau\in\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau)`$, the set of [chosen standard tableaux](../definitions/grh_std_tableau.md): the fillings in the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md). For a coefficient ring $`A`$, the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md) $`b_i^{A,n,\kappa}`$, a polynomial in variables indexed by $`M\times\mathbb N`$, is
```math
\prod_{\tau\in\Phi}\prod_{h=0}^{N_\tau-1}\prod_{j=0}^{\kappa_\tau(h)-1}
\det\!\left(X_{((\tau,T_\tau(h,j,a)),b)}\right)_{0\le a,b< h}.
```
Here column indices $`b`$ are natural numbers, and empty products and the determinant of the $`0\times0`$ matrix have value $`1`$. The coefficient map $`\varphi_*`$ on polynomials satisfies
```math
\varphi_*\bigl(b_i^{R,n,\kappa}\bigr)
=b_i^{S,n,\kappa}.
```

## Proof

The coefficient map $`\varphi_*`$ is a ring homomorphism fixing the variables, and $`b_i^{R,n,\kappa}`$ is a product of determinants of matrices of variables, which are integer polynomials in those variables by the Leibniz formula; so $`\varphi_*`$ sends it to the same expression over $`S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Nabla.lean#L83-L83)

```lean
@[simp] lemma map_nablaBasis i : map φ (nablaBasis R n κ i) = nablaBasis S n κ i := by simp
```
