---
type: lemma
title: "Block decomposition of the class coordinate matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filling_2, grh_class_coord, grh_class_coord_x0, grh_filling_class_basis, grh_filling_classes, grh_lat_basis, grh_to_bessel_h, grh_middle_base_change, grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoord_eq_fromBlocks"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "76-78"
  statement_hash: "e21789fceed3"
  proof_hash: "a7bc4e5df4a2"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. For every $`c\in \mathcal C_S`$, the [set of double cosets](../definitions/grh_filling_classes.md) of the standard finite adelic unitary group on $`\kappa`$ by the rational unitary subgroup on the left and the column level of $`S`$ on the right, let $`B_c^{-1}`$ be the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$ and $`B_c^{-1}|_{X_0}`$ the [standard basis coordinates](../definitions/grh_class_coord_x0.md) of $`X_0`$ in the middle lattice of $`c`$. Put $`F=\{0,\ldots,\varrho-1\}`$ and $`M=\kappa\sqcup\{z\}`$. Over the finite adele ring $`\mathbb A_{E,f}`$, the square matrix $`B_c^{-1}`$ on $`F\sqcup(M\sqcup F)`$ satisfies

```math
B_c^{-1}=\begin{pmatrix}
I_F&0&0\\
0&[\,B_c^{-1}|_{X_0}\mid e_z\,]&0\\
0&0&I_F
\end{pmatrix}.
```

Here $`B_c^{-1}|_{X_0}`$ has rows indexed by $`M`$ and columns indexed by $`\kappa`$, and $`e_z`$ is the column on $`M`$ with entry $`1`$ at $`z`$ and $`0`$ on $`\kappa`$.

## Proof

Let $`g_c`$ be the underlying $`\kappa\times\kappa`$ matrix of the fixed representative of $`c`$, and let $`B^{\mathrm{lat}}`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$. The [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ sends this representative to the matrix $`H_c=\mathrm{diag}(I_F,\mathrm{diag}(g_c,1),I_F)`$. The definition of the [class basis matrix](../definitions/grh_filling_class_basis.md) gives $`B_c=H_cB^{\mathrm{lat}}`$. Both factors are invertible, so the coordinate matrix $`B_c^{-1}`$ is the matrix $`(B^{\mathrm{lat}})^{-1}H_c^{-1}`$.

Put $`p=\bar\pi`$, the conjugate generator of $`S`$, and let $`B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$ be the [middle base-change matrix](../definitions/grh_middle_base_change.md), with rows indexed by $`M`$ and columns indexed by $`\kappa`$. By definition, $`B^{\mathrm{lat}}`$ is the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) $`B^{\mathrm{lat}}(p)`$. Its defining formula gives its inverse matrix as $`\mathrm{diag}(I_F,[\,B^{\mathrm{lat}}(p)^{-1}|_{X_0}\mid e_z\,],I_F)`$. In that formula the last column of the middle block is formed by stacking the zero column on $`\kappa`$ above the singleton identity, which gives $`e_z`$.

The inverse of $`H_c`$ has the same blocks as $`H_c`$ with $`g_c`$ replaced by $`g_c^{-1}`$. Thus the product $`(B^{\mathrm{lat}})^{-1}H_c^{-1}`$ has identity blocks on the two copies of $`F`$ and zero blocks between the three summands. Its middle block is

```math
[\,B^{\mathrm{lat}}(p)^{-1}|_{X_0}\mid e_z\,]\begin{pmatrix}g_c^{-1}&0\\0&1\end{pmatrix}
=[\,B^{\mathrm{lat}}(p)^{-1}|_{X_0}\, g_c^{-1}\mid e_z\,].
```

By the definition of the class coordinates of $`X_0`$, the first group of columns is exactly $`B_c^{-1}|_{X_0}=B^{\mathrm{lat}}(p)^{-1}|_{X_0}\,g_c^{-1}`$. This gives the stated matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L76-L78)

```lean
lemma classCoord_eq_fromBlocks {S : Filling E 𝔰} c : S.classCoord c = fromBlocks 1 0 0
    (((S.classCoordX₀ c).fromCols (fromRows 0 1)).fromBlocks 0 0 1) := by simp [classCoordX₀,
  classCoord, classBasis]
```
