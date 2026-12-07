---
type: lemma
title: "Weyl Gram identity for rectangular Schur matrices"
status: draft
source:
  kind: note
depends_on: [grh_vec_mul_schur_eq_iff, grh_nabla_combination_weyl_gram_over_mul_vec, grh_gap_to_poly_schur, grh_schur_map, grh_fits_ranks_refl]
uses_definitions: [grh_fits_ranks, grh_schur_2, grh_weyl_gram, grh_schur_det_exp, grh_weyl_gram_over, grh_weyl_index_fam, grh_nabla_combination, grh_to_poly, grh_row_subst, grh_det_pow_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.schur_conjTranspose_weylGram_schur"
  module: "Lib.Adelic.CuspForms.DeltaForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/DeltaForms.lean"
  lines: "36-41"
  statement_hash: "06152d9f3a47"
  proof_hash: "6f809c37dece"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$, let $`n_\tau`$ and $`n'_\tau`$ be finite row-index sets, and write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$. Assume that for every $`\tau`$ one has $`r_\tau\le r'_\tau`$ and that $`\kappa_\tau(h)=0`$ for every $`h\in\mathbb N`$ with $`r_\tau< h< r'_\tau`$. Set $`d_\tau=\kappa_\tau(r_\tau)`$ if $`r_\tau< r'_\tau`$, and $`d_\tau=0`$ otherwise.

Write $`I_{m,\kappa}`$ for the [set of families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) with row sets $`m_\tau`$, heights below $`|m_\tau|`$, and multiplicities $`\kappa_\tau`$. For a conforming family $`u`$ of matrices with row sets $`m'_\tau`$ and column sets $`m_\tau`$, write $`S_\kappa(u)`$ for the [Schur matrix](../definitions/grh_schur_2.md), with row set $`I_{m',\kappa}`$ and column set $`I_{m,\kappa}`$. Write $`G_{m,\kappa}`$ for the [Weyl Gram matrix](../definitions/grh_weyl_gram.md), indexed on both sides by $`I_{m,\kappa}`$, with its integer entries cast to $`\mathbb C`$.

For every pair of families $`w=(w_\tau)_{\tau\in\Phi}`$ and $`z=(z_\tau)_{\tau\in\Phi}`$ with $`w_\tau,z_\tau\in\mathrm{Mat}_{n'_\tau\times n_\tau}(\mathbb C)`$, one has

```math
S_\kappa(w)^*\bigl(G_{n',\kappa}S_\kappa(z)\bigr)
=
\left(\prod_{\tau\in\Phi}\det(w_\tau^*z_\tau)^{d_\tau}\right)
\bigl(G_{n,\kappa} S_\kappa((w_\tau^*z_\tau)_{\tau\in\Phi})\bigr),
```

where $`*`$ denotes conjugate transpose. The empty product and the determinant of a matrix of size zero are both $`1`$, and a zeroth power is $`1`$ even when the base is zero.

## Proof

For a row family $`m`$, let $`P_m`$ be the complex polynomial ring in variables $`Y_{(\tau,a),i}`$ with $`a\in m_\tau`$ and $`i\in\mathbb N`$. Write $`B_m=\mathbf b^{\mathbb C,m,\kappa}:\mathbb C^{I_{m,\kappa}}\to P_m`$ for the [linear combination of the indexed products of minors](../definitions/grh_nabla_combination.md), the linear map taking a coordinate vector to the corresponding linear combination of tableau products of minors. Put $`T_m(v)=B_m(G_{m,\kappa}v)`$; by [the Weyl Gram matrix formula for the polynomial map](grh_nabla_combination_weyl_gram_over_mul_vec.md), $`T_m`$ is the [polynomial map](../definitions/grh_to_poly.md) $`\mathrm{poly}_\kappa`$ for the row family $`m`$. For a matrix family $`u`$ with rows from $`m'`$ and columns from $`m`$, let $`R_u:P_{m'}\to P_m`$ denote the [row substitution](../definitions/grh_row_subst.md) $`f\mapsto f(uY)`$. It replaces each variable $`Y_{(\tau,b),i}`$ by $`\sum_{a\in m_\tau}u_\tau(b,a)Y_{(\tau,a),i}`$. Thus $`R_uR_v=R_{vu}`$ for compatible families, with both products taken blockwise, by the composition of row substitutions.

Let $`\Delta=\Delta_n^{d}`$ be the [product of powers of block determinants](../definitions/grh_det_pow_2.md) over $`\mathbb C`$. This is the product over $`\tau`$ of the determinant using all rows of block $`\tau`$ in their fixed enumeration and the first $`r_\tau`$ columns, raised to the power $`d_\tau`$. Set $`A_\tau=w_\tau^*z_\tau`$ and $`D=\prod_{\tau\in\Phi}\det(A_\tau)^{d_\tau}`$. Use $`S`$ for $`S_\kappa`$ in the proof and write $`A^{\mathsf T}`$ and $`z^{\mathsf T}`$ for the blockwise transposes.

Fix any column vector $`\xi\in\mathbb C^{I_{n,\kappa}}`$. Put $`c=G_{n',\kappa}S(z)\xi`$ and $`x=D\,G_{n,\kappa}S(A)\xi`$. Since [Schur matrices commute with extension of coefficients](grh_schur_map.md), applied to the ring automorphism of complex conjugation under the rank hypothesis, $`\overline{S(w)}=S(\bar w)`$. The $`j`$th coordinate of $`S(w)^*c`$ is therefore $`\sum_{i\in I_{n',\kappa}}c_iS(\bar w)_{ij}`$. Since [Schur matrix multiplication is equivalent to a row-substitution identity](grh_vec_mul_schur_eq_iff.md), applied to $`\bar w`$, the desired vector equality $`S(w)^*c=x`$ is equivalent to

```math
R_{\bar w}B_{n'}(c)=B_n(x)\,\Delta.
```

By the definition of $`T_{n'}`$ and [the substitution formula for the polynomial map under a Schur matrix](grh_gap_to_poly_schur.md), applied to $`z`$ over $`\mathbb C`$,

```math
B_{n'}(c)=T_{n'}(S(z)\xi)=R_{z^{\mathsf T}}\bigl(T_n(\xi)\,\Delta\bigr).
```

The composition rule for substitutions now gives

```math
R_{\bar w}B_{n'}(c)
=R_{A^{\mathsf T}}\bigl(T_n(\xi)\,\Delta\bigr),
```

because $`z_\tau^{\mathsf T}\bar w_\tau=(w_\tau^*z_\tau)^{\mathsf T}`$ for each $`\tau`$. The substitution $`R_{A^{\mathsf T}}`$ preserves products. By the substitution rule for the determinant powers, its value on $`\Delta`$ is $`D\Delta`$, since $`\det(A_\tau^{\mathsf T})=\det(A_\tau)`$. Its value on $`T_n(\xi)`$ is $`T_n(S(A)\xi)`$ by the same substitution formula for the square family $`A`$. In that application, the [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) supplies the rank hypothesis, and the [Schur determinant exponents](../definitions/grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau`$ vanish for equal row sets, so the determinant polynomial in the substitution formula is a product of zeroth powers, equal to $`1`$. Hence

```math
R_{\bar w}B_{n'}(c)
=T_n(S(A)\xi)\,(D\Delta)
=B_n(x)\,\Delta,
```

where the last equality uses the linearity of $`B_n`$. This proves $`S(w)^*c=x`$ for every $`\xi`$. Associativity of matrix action on vectors, and the fact that two matrices agreeing on every vector are equal, give the stated matrix equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/DeltaForms.lean#L36-L41)

```lean
/-- If the sizes fit κ (`FitsRanks`), then for complex n'_τ×n_τ matrices w_τ, z_τ: S_κ(w)* G'
S_κ(z) = ∏_τ det(w_τ* z_τ)^{d_τ} · G S_κ(w*z), with G', G the Gram matrices for n', n and
d_τ given by `schurDetExp`. -/
lemma PolyRep.schur_conjTranspose_weylGram_schur (hF : FitsRanks n n' κ) (w z : ∀ τ,
  Matrix (n' τ) (n τ) ℂ) : (schur κ w)ᴴ * ((weylGram n' κ).map (@Int.cast ℂ _) * schur κ z) = (∏ τ,
  ((w τ)ᴴ * z τ).det ^ schurDetExp n n' κ τ) • (weylGramOver * schur κ fun τ ↦ (w τ)ᴴ * z τ) :=
  ext_iff_mulVec.2 (by simp [conjTranspose, hF, transpose_map, vecMul_schur_eq_iff,
  nablaCombination_weylGramOver_mulVec, rowSubst_rowSubst, ← mulVec_mulVec,
  mulVec_transpose, ↓← det_transpose (_ᴴ * _)])
```
