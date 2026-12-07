---
type: definition
title: "Index of the span of the first conjugated frame rows"
status: draft
depends_on: [grh_lat_middle, grh_filling_g_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.xRowsIndex"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "341-342"
  statement_hash: "3e30724b83d0"
  proof_hash: "3a66f561b595"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\rho`$, finite middle index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Fix filling data $`S`$ for $`E`$ and $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles, with the involution induced by CM conjugation, and $`\widehat{\mathcal O}_E\subseteq A`$ for the subring of adeles integral at every finite place.

Let $`T=T^{\mathrm{lat}}_{S,\mathbb A_f}`$ be the [middle Gram matrix in the lattice basis](grh_lat_middle.md), and let $`J`$ be the full Gram matrix obtained by adjoining $`\rho`$ hyperbolic pairs to $`T`$. For $`j\in\{0,\ldots,\rho+1\}`$ and $`k`$ in the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f=\{g\in\mathrm{GL}_{2\rho+|\kappa|+1}(A):g^*Jg=J\}`$, where $`g^*`$ denotes conjugate transpose, let $`Z(k)`$ be the submatrix of $`Jk`$ on the frame $`(e_1,\ldots,e_\rho,z)`$ in both rows and columns. Index its rows and columns from $`0`$ to $`\rho`$.

For each $`0\le a<\rho`$, let $`u_a=(\overline{Z(k)_{ab}})_{b=0}^{\rho}\in A^{\rho+1}`$ be the conjugate of row $`a`$ of $`Z(k)`$, viewed as a column; these are the conjugated rows of the submatrix of the first $`\rho`$ rows $`Z(k)_X`$. Define the $`\widehat{\mathcal O}_E`$-submodules

```math
L_j(k)=\sum_{0\le a<\min(j,\rho)}\widehat{\mathcal O}_E\,u_a,
\qquad
L(k)=\sum_{0\le a<\rho}\widehat{\mathcal O}_E\,u_a.
```

We write $`i_j(k)`$ for the row-span index: the additive group index $`[L(k):L_j(k)]`$ when the quotient is finite, and $`0`$ when it is infinite. The empty span at $`j=0`$ is the zero submodule. At $`j=\rho`$ and $`j=\rho+1`$ the two spans agree, so the index is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L341-L342)

```lean
/-- For j and adelic k, the index of the Ô-span of the conjugated first min(j,ϱ) rows of Z(k) in the
Ô-span of the conjugated first ϱ rows (0 if infinite). -/
def xRowsIndex := submoduleIndex (colLattice (Ô E) (((S.latMiddle _).frameGram k).submatrix
  (·.1.castSucc : IndexBelow j → _) id)ᴴ) (colLattice _ (xRows ((S.latMiddle _).frameGram k))ᴴ)
```
