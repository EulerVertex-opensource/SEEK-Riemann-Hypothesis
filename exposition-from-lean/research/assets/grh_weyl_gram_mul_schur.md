---
type: lemma
title: "Adjointness of Schur matrices for the Weyl Gram form"
status: draft
source:
  kind: note
depends_on: [grh_vec_mul_schur_eq_iff, grh_nabla_combination_weyl_gram_over_mul_vec, grh_schur_det_exp_self, grh_gap_to_poly_schur, grh_fits_ranks_refl]
uses_definitions: [grh_weyl_gram_over, grh_schur_2, grh_weyl_gram, grh_std_tableau, grh_nabla_basis, grh_nabla_combination, grh_to_poly, grh_row_subst, grh_schur_det_exp, grh_det_pow_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGram_mul_schur"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "169-171"
  statement_hash: "c1b68e057293"
  proof_hash: "9a84753815fa"
---

## Statement

Let $`\Phi`$ be a finite set, let $`R`$ be a commutative integral domain of characteristic zero, and let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$. Fix $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and a family of square matrices $`g_\tau\in R^{n_\tau\times n_\tau}`$. Write $`g^{\mathsf T}`$ for the family $`(g_\tau^{\mathsf T})_{\tau\in\Phi}`$. Let $`S_\kappa(g)`$ be the [Schur matrix](../definitions/grh_schur_2.md) of $`g`$, and let $`G_{n,\kappa}`$ be the integral [Weyl Gram matrix](../definitions/grh_weyl_gram.md) with its entries mapped to $`R`$. Both matrices have rows and columns indexed by $`I=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$, the families of [chosen standard fillings](../definitions/grh_std_tableau.md). Then
```math
G_{n,\kappa} S_\kappa(g)=S_\kappa(g^{\mathsf T})^{\mathsf T}G_{n,\kappa}.
```

## Proof

Write $`G=G_{n,\kappa}`$. Let $`P`$ be the polynomial ring over $`R`$ in variables $`y_{(\tau,a),j}`$ for $`\tau\in\Phi`$, $`a\in n_\tau`$, and $`j\in\mathbb N`$. For $`i\in I`$, let $`b_i^{R,n,\kappa}`$ be the corresponding [blockwise product of tableau minors](../definitions/grh_nabla_basis.md). Write $`\mathbf b^{R,n,\kappa}\colon R^I\to P`$ for the [linear combination](../definitions/grh_nabla_combination.md) $`v\mapsto\sum_{i\in I}v_i b_i^{R,n,\kappa}`$ and $`\mathrm{poly}_\kappa\colon R^I\to P`$ for the [linear map from Weyl coordinates to polynomials](../definitions/grh_to_poly.md). The [Weyl Gram matrix formula for the polynomial map](grh_nabla_combination_weyl_gram_over_mul_vec.md) gives
```math
\mathrm{poly}_\kappa(v)=\mathbf b^{R,n,\kappa}(Gv)\qquad(v\in R^I).
```
For a square family $`z`$, write $`f\mapsto f(zy)`$ for the [row substitution](../definitions/grh_row_subst.md), the $`R`$-algebra map that sends $`y_{(\tau,b),j}`$ to $`\sum_{a\in n_\tau}z_\tau(b,a)y_{(\tau,a),j}`$. The equal-rank condition needed by the Schur identities is supplied by [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md). Since the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) of $`n`$ [relative to itself vanishes](grh_schur_det_exp_self.md), every determinant exponent is zero, so the [product of block determinant powers](../definitions/grh_det_pow_2.md) $`\Delta_n^{0}`$ is $`1`$, a product of zeroth powers. Thus [the transformation rule](grh_gap_to_poly_schur.md) for $`\mathrm{poly}_\kappa`$ under the Schur matrix specializes to
```math
\mathrm{poly}_\kappa\bigl(S_\kappa(z)v\bigr)=\bigl(\mathrm{poly}_\kappa(v)\bigr)(z^{\mathsf T}y)\qquad(v\in R^I).
```
Likewise, the [equivalence between Schur matrix multiplication and a row-substitution identity](grh_vec_mul_schur_eq_iff.md) specializes to the following equivalence for $`c,x\in R^I`$, where $`c\cdot S_\kappa(z)`$ denotes row-vector multiplication:
```math
c\cdot S_\kappa(z)=x\quad\Longleftrightarrow\quad \bigl(\mathbf b^{R,n,\kappa}(c)\bigr)(zy)=\mathbf b^{R,n,\kappa}(x).
```
Now fix $`v\in R^I`$. Applying the identity for $`\mathrm{poly}_\kappa`$ at $`z=g`$ gives
```math
\bigl(\mathbf b^{R,n,\kappa}(Gv)\bigr)(g^{\mathsf T}y)=\bigl(\mathrm{poly}_\kappa(v)\bigr)(g^{\mathsf T}y)=\mathrm{poly}_\kappa\bigl(S_\kappa(g)v\bigr)=\mathbf b^{R,n,\kappa}\bigl(G(S_\kappa(g)v)\bigr).
```
The equivalence with $`z=g^{\mathsf T}`$, $`c=Gv`$, and $`x=G(S_\kappa(g)v)`$ now gives $`(Gv)\cdot S_\kappa(g^{\mathsf T})=G(S_\kappa(g)v)`$. For any matrix $`A`$ on $`I`$, commutativity of $`R`$ gives $`(c\cdot A)_j=\sum_{i\in I}c_i A_{ij}=\sum_{i\in I}(A^{\mathsf T})_{ji}c_i`$. Hence row multiplication by $`A`$ has the same coordinates as the column $`A^{\mathsf T}c`$. By associativity of matrix action on columns, the last row-vector identity therefore reads
```math
\bigl(S_\kappa(g^{\mathsf T})^{\mathsf T}G\bigr)v=\bigl(G S_\kappa(g)\bigr)v.
```
This holds for every $`v\in R^I`$. Applying it to the coordinate vector at each $`j\in I`$ identifies the $`j`$th columns of the two matrices, which proves the equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L169-L171)

```lean
/-- Over a domain of characteristic zero, for square matrices g_τ, G·S_κ(g) = S_κ(gᵀ)ᵀ·G with G
the Gram matrix: the Schur matrices of g and gᵀ are adjoint for the bilinear form given by
G. -/
lemma weylGram_mul_schur : weylGramOver * schur κ g = (schur κ fun τ ↦ (g τ)ᵀ)ᵀ * weylGramOver :=
  .symm <| ext_iff_mulVec.2 (by simp [← mulVec_mulVec, mulVec_transpose,
  vecMul_schur_eq_iff, ↓nablaCombination_weylGramOver_mulVec, -Matrix.map])
```
