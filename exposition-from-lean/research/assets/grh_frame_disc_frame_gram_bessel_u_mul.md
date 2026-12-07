---
type: lemma
title: "Invariance of the frame discriminant under left and right Bessel unipotent multiplication"
status: draft
source:
  kind: note
depends_on: [grh_leading_minor_frame_gram_bessel_u_mul]
uses_definitions: [grh_frame_disc, grh_form_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameDisc_frameGram_besselU_mul"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "57-60"
  statement_hash: "c216ab8e6afc"
  proof_hash: "dd93fff37f09"
---

## Statement

Let $`F`$ be a commutative ring with involution $`x\mapsto\bar x`$. Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`F`$ indexed by $`\kappa\sqcup\{z\}`$. On the ordered blocks $`(e_i)_{0\le i<\rho}`$, $`\kappa\sqcup\{z\}`$, and $`(e_i^*)_{0\le i<\rho}`$, set
```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix}.
```
Let $`G`$ be the group of invertible matrices $`g`$ on this index set satisfying $`g^*Jg=J`$, where $`g^*`$ denotes conjugate transpose. Let $`U`$ be the subgroup of $`G`$ consisting of block upper triangular matrices with identity diagonal blocks for the increasing levels $`i`$ on $`e_i`$, $`\rho`$ on the middle indices, and $`2\rho-i`$ on $`e_i^*`$. Write $`Z_T(g)`$ for the [frame Gram matrix](../definitions/grh_form_frame_gram.md), the submatrix of $`Jg`$ with rows and columns taken in the frame order $`(e_0,\ldots,e_{\rho-1},z)`$. For a square matrix $`Z`$ of size $`\rho+1`$, let $`D_\ell(Z)`$ be the determinant of its upper-left $`\ell\times\ell`$ submatrix, with $`D_0(Z)=1`$, and write $`\mathfrak d_N(Z)`$ for the [frame discriminant](../definitions/grh_frame_disc.md)
```math
\mathfrak d_N(Z)=\det(Z)\,\overline{\det(Z)}-N^2D_\rho(Z)\,\overline{D_\rho(Z)}.
```
Let $`\gamma,u,u'\in G`$ and suppose $`u,u'\in U`$. Then for every $`N\in F`$,
```math
\mathfrak d_N\bigl(Z_T(u^{-1}\gamma u')\bigr)=\mathfrak d_N\bigl(Z_T(\gamma)\bigr).
```

## Proof

Set $`Z_1=Z_T(u^{-1}\gamma u')`$ and $`Z_0=Z_T(\gamma)`$. By the [invariance of the leading frame Gram minors under Bessel unipotent multiplication](grh_leading_minor_frame_gram_bessel_u_mul.md), the assumptions $`u,u'\in U`$ give $`D_\ell(Z_1)=D_\ell(Z_0)`$ for every $`\ell\in\{0,\ldots,\rho+1\}`$. At $`\ell=\rho`$ this identifies the minors in the terms multiplied by $`N^2`$. At $`\ell=\rho+1`$, the leading submatrix uses every row and column in their original order, so the identity gives $`\det(Z_1)=\det(Z_0)`$. Applying the involution to these two equalities also identifies the conjugate factors. Substituting all four equalities into the defining formula for $`\mathfrak d_N`$ proves the result for every $`N\in F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L57-L60)

```lean
lemma Filling.frameDisc_frameGram_besselU_mul (a : u ∈ besselU) (b : u' ∈ besselU) N :
  frameDisc N (T.frameGram (u⁻¹ * γ * u').1.1) = frameDisc
  N (T.frameGram γ) := by erw [frameDisc, leadingMinor_frameGram_besselU_mul,
  @id (det _ = _) (leadingMinor_frameGram_besselU_mul a b ⊤)] <;> tauto
```
