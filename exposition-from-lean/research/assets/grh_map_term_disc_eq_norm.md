---
type: lemma
title: "The term discriminant equals its complex absolute value at every infinite place"
status: draft
source:
  kind: note
depends_on: [grh_norm_sq_middle_part_eq]
uses_definitions: [grh_term_disc, grh_frame_products]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.map_termDisc_eq_norm"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "225-228"
  statement_hash: "ca4807eced54"
  proof_hash: "f537cc4d4b05"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$ of $`E`$. Let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$, and let $`N\in\mathbb N`$ be its prime. Let $`\gamma\in G_S(E)`$, the unitary group over $`E`$ of the Hermitian form $`h`$ with $`\rho`$ hyperbolic pairs and middle Gram block $`\mathrm{diag}(I_\kappa,-N)`$ on $`X_0\oplus Ez`$. For the ordered frame $`(f_1,\ldots,f_{\rho+1})=(e_1,\ldots,e_\rho,z)`$, put $`Z=(h(f_j,\gamma f_\ell))_{1\le j,\ell\le\rho+1}`$ and let $`D_j`$ be the determinant of the upper-left $`j\times j`$ submatrix of $`Z`$, with $`D_0=1`$. Define the [term discriminant](../definitions/grh_term_disc.md) in $`E`$ by

```math
\mathfrak d_S(\gamma)=D_{\rho+1}\overline{D_{\rho+1}}-N^2D_\rho\overline{D_\rho},
```

where the bars denote the CM involution and $`N`$ is viewed in $`E`$. For every infinite place $`v`$ of $`E`$,

```math
\Phi_v\bigl(\mathfrak d_S(\gamma)\bigr)=\bigl|\Phi_v\bigl(\mathfrak d_S(\gamma)\bigr)\bigr|
\quad\text{in }\mathbb C,
```

where the real absolute value on the right is viewed as a complex number.

## Proof

Write $`D=D_{\rho+1}=\det Z`$ and $`d=D_\rho`$. In the coordinate set $`\{0,\ldots,\rho\}`$, let $`q`$ be the vector with entry $`1`$ at $`\rho`$ and $`0`$ elsewhere. Take $`y=\mathrm{adj}(Z)q`$, the last column of the adjugate. The identity $`Z\mathrm{adj}(Z)=D I`$ gives $`Zy=Dq`$ even when $`Z`$ is singular. The last entry $`y_\rho`$ is the last diagonal cofactor of $`Z`$. Its sign is $`+1`$, and deleting the last row and column leaves the leading $`\rho\times\rho`$ submatrix, so $`y_\rho=d`$, including the empty determinant $`d=1`$ when $`\rho=0`$. Let $`t=(\gamma f_1\,\cdots\,\gamma f_{\rho+1})y`$ and write $`t_i`$ for its $`X_0`$ coordinate indexed by $`i\in\kappa`$.

Fix an infinite place $`v`$. [The norm identity for the middle component of a transformed frame vector](grh_norm_sq_middle_part_eq.md), applied to $`Zy=Dq`$ and the defining equality for $`t`$, gives the following equality in $`\mathbb R`$:

```math
N\sum_{i\in\kappa}|\Phi_v(t_i)|^2=|\Phi_v(D)|^2-\bigl(N|\Phi_v(d)|\bigr)^2.
```

The left-hand side is nonnegative because $`N`$ is a natural number and each summand is a square. The ring embedding $`\Phi_v`$ sends the natural-number scalar $`N`$ to the same scalar in $`\mathbb C`$, and the compatibility of complex embeddings with CM conjugation identifies the image of the CM involution with complex conjugation. Since $`w\overline w=|w|^2`$ in $`\mathbb C`$ for every $`w\in\mathbb C`$, it follows that

```math
\Phi_v\bigl(\mathfrak d_S(\gamma)\bigr)=|\Phi_v(D)|^2-N^2|\Phi_v(d)|^2=N\sum_{i\in\kappa}|\Phi_v(t_i)|^2,
```

with all real quantities embedded in $`\mathbb C`$. A nonnegative real number viewed in $`\mathbb C`$ has complex absolute value equal to that real number. This yields the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L225-L228)

```lean
lemma map_termDisc_eq_norm : Φ v (S.termDisc γ) = ‖Φ v (S.termDisc γ)‖ := eq_coe_norm_of_nonneg (by
  choose y e l using exists_mulVec_eq_single_det (S.frameProducts γ)
  simpa [l, mul_pow] using
    zero_le_real.2 (((norm_sq_middle_part_eq e rfl).2 v).1.subst (by positivity)))
```
