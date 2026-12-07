---
type: lemma
title: "The Schur matrix of a family of diagonal matrices"
status: draft
source:
  kind: note
depends_on: [grh_schur_eq_of_expansion]
uses_definitions: [grh_schur_2, grh_nabla_basis, grh_row_subst, grh_weyl_index_fam, grh_std_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_diagonal_eq_prod"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "117-119"
  statement_hash: "df515878c2fa"
  proof_hash: "cf63f0e490d3"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite index set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite row set. Fix $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$, and put $`r_\tau=|n_\tau|`$. Let $`I=I_{n,\kappa}`$ be the [index set of families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), whose elements choose for each $`\tau`$ a filling in the set $`\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md) for row set $`n_\tau`$, height bound $`r_\tau`$, and multiplicities $`\kappa_\tau`$. Write $`T^i_\tau(h,j,s)\in n_\tau`$ for the entry in position $`s`$ of column $`j`$ of height $`h`$ in the filling chosen by $`i\in I`$. Write $`\mathrm{Fin}(m)=\{0,\ldots,m-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$.

For every family $`x_\tau:n_\tau\to R`$, the [Schur matrix](../definitions/grh_schur_2.md) satisfies

```math
S_\kappa\bigl((\mathrm{diag}(x_\tau))_{\tau\in\Phi}\bigr)
=\mathrm{diag}_{i\in I}\left(
\prod_{\tau\in\Phi}\prod_{h\in\mathrm{Fin}(r_\tau)}
\prod_{j\in\mathrm{Fin}(\kappa_\tau(h))}\prod_{s\in\mathrm{Fin}(h)}
x_\tau\bigl(T^i_\tau(h,j,s)\bigr)
\right).
```

Both sides are matrices indexed by $`I\times I`$ over $`R`$. Empty products are $`1`$.

## Proof

Substituting $`z_\tau=\mathrm{diag}(x_\tau)`$ multiplies each variable $`Y_{(\tau,a),c}`$ by $`x_\tau(a)`$, so each minor in $`b_i^{R,n,\kappa}`$ is multiplied by the product of $`x_\tau`$ over its rows, and $`b_i^{R,n,\kappa}(zY)=d_i\,b_i^{R,n,\kappa}`$ with $`d_i`$ the displayed product. Since the row families coincide, the Schur determinant exponents vanish, so these identities are the row expansions of $`\mathrm{diag}_{i\in I}(d_i)`$, and the [identification of the Schur matrix from row expansions](./grh_schur_eq_of_expansion.md) gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L117-L119)

```lean
@[local simp] lemma schur_diagonal_eq_prod : schur κ (diagonal <| x ·) = diagonal fun i ↦ ∏ τ, ∏ h,
  ∏ j, ∏ s, x τ ((i τ).1 h j s) :=
  schur_eq_of_expansion (by simp [diagonal, nablaBasis, rowSubst, ← prod_mul_distrib])
```
