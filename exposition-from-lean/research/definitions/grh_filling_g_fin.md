---
type: definition
title: "Unitary group over the finite adeles of the hyperbolic form with middle block in the lattice basis"
status: draft
depends_on: [grh_lat_middle, grh_cm_type_2, grh_bessel_index, grh_split_index, grh_middle_index, grh_lat_middle_gram, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.GFin"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "86-86"
  statement_hash: "865c60bc450b"
  proof_hash: "9534ec594942"
uses_definitions: [grh_af, grh_filling_2, grh_lat_basis]
---

## Statement

Setting. $`E`$ is a field equipped with [a CM type](grh_cm_type_2.md), so $`E`$ is a CM number field with a chosen complex embedding above each infinite place. $`\mathfrak s`$ is a shape, with data $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Let $`S`$ be any [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and let $`N`$ be its natural-number component. The group depends on $`S`$ only through $`N`$.

Index set. $`I`$ is the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}`$ of $`\mathfrak s`$. This is the [split index set](grh_split_index.md) for $`\varrho`$ and the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$.

Ring. $`R=\mathbb A_{E,f}`$, the finite adele ring of $`E`$. Its involution $`x\mapsto x^\star`$ is induced on the finite adeles by the CM complex conjugation $`a\mapsto\bar a`$ of $`E`$. This map is an involutive ring endomorphism, so it makes $`R`$ a ring with involution.

Middle Gram matrix. $`T`$ is the [middle Gram matrix in the lattice basis](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,\mathbb A_f}=T^{\mathrm{lat}}_{\mathfrak s}(N)`$, the [lattice-basis middle Gram matrix](grh_lat_middle_gram.md) with $`N`$ viewed in $`\mathbb A_{E,f}`$. It is an $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`\mathbb A_{E,f}`$, written in block form as $`\begin{pmatrix}A&c\\c^{\mathsf T}&D\end{pmatrix}`$ with the following blocks.
- $`A=\mathrm{diag}_{k_0}(0)`$ is the diagonal matrix on $`\kappa`$ with diagonal entry $`0`$ at $`k_0`$ and $`1`$ at every other index.
- $`c`$ is the $`\kappa\times\{z\}`$ column with entry $`-1`$ in row $`k_0`$ and $`0`$ in every other row.
- $`D`$ is the $`\{z\}\times\{z\}`$ matrix whose only entry is $`-N`$. It is a $`1\times1`$ matrix, not the bare scalar $`-N`$.
Let $`\bar\pi\in\mathbb A_{E,f}^{\times}`$ be the unit of the filling datum satisfying $`\bar\pi\,\bar\pi^\star=N`$. In the [lattice basis of the filling](grh_lat_basis.md), the standard middle basis vector $`x_{k_0}`$ is replaced by $`v=(\bar\pi^\star)^{-1}x_{k_0}+N^{-1}z`$. In this basis $`T`$ is the Gram matrix of $`X_0\oplus Ez`$ over the finite adeles, with $`\langle v,z\rangle=-1`$ and $`\langle z,z\rangle=-N`$.

Full Gram matrix. $`J`$ is the [split Gram matrix](grh_split_gram.md) $`J_T`$, which is the hyperbolic Gram matrix $`J_{\varrho,T}`$, an $`I\times I`$ matrix over $`\mathbb A_{E,f}`$. It consists of $`\varrho`$ hyperbolic planes pairing $`e_j`$ with $`e^*_j`$ by identity blocks, with $`T`$ as the middle block. In the stated index order, the identity blocks occupy positions $`(1,3)`$ and $`(3,1)`$, and all blocks other than these and the middle block are zero.

Definition. We write $`G^{\mathrm{lat}}_f`$ for the unitary group of $`J`$ over the finite adeles: $`G^{\mathrm{lat}}_f=U(J)=\{g\in \mathrm{GL}_I(\mathbb A_{E,f}) : g^{\mathrm H}Jg=J\}`$. Here $`g^{\mathrm H}`$ is the conjugate transpose, the transpose with the involution applied entrywise. It is a subgroup of $`\mathrm{GL}_I(\mathbb A_{E,f})`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L86-L86)

```lean
/-- The unitary group over the finite adeles of E of the form made of ϱ hyperbolic pairs and the
middle Gram matrix `Filling.latMiddle` (lattice basis). -/
abbrev GFin := (S.latMiddle (𝔸f E)).G
```
