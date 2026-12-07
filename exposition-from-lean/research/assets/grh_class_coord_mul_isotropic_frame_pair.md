---
type: lemma
title: "Class coordinates of the isotropic frame pair"
status: draft
source:
  kind: note
depends_on: [grh_class_coord_mul_frame_pair]
uses_definitions: [grh_class_coord, grh_isotropic_frame_pair, grh_term_position, grh_filling_classes, grh_rat_to_fin, grh_frame_pair, grh_fin_adele_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoord_mul_isotropicFramePair"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "142-143"
  statement_hash: "96c954426149"
  proof_hash: "52c23792e988"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is finite, and $`k_0\in\kappa`$. Fix filling data $`S`$ for $`E`$ and $`\mathfrak s`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and set $`I=\{0,\ldots,\rho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\})`$. For each $`c,c'\in \mathcal C_S`$ and each $`\gamma\in G_S(E)`$, one has
```math
B_c^{-1}\,\iota\!\left((f_X\mid\gamma f_X)\right)
=(f_X\mid Pf_X),\qquad P=\mathrm{pos}_S(c,c',\gamma),
```
as matrices over $`\mathbb A_{E,f}`$ with row set $`I`$ and column set $`\{0,\ldots,\rho-1\}\sqcup\{0,\ldots,\rho-1\}`$.

Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) $`\Gamma\backslash G_f/K_c`$ of the standard unitary space on $`\kappa`$, with $`\Gamma`$ the finite adelic image of its rational unitary group and $`K_c`$ the column level of $`S`$. The group $`G_S(E)`$ is the unitary group over $`E`$ of the form with $`\rho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(1_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. The map $`\iota`$ is the entrywise embedding of matrices over $`E`$ into matrices over $`\mathbb A_{E,f}`$, and $`B_c^{-1}`$ is the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$, the inverse of the class basis matrix. The [term position](../definitions/grh_term_position.md) is $`\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$, where $`h_c`$ and $`h_{c'}`$ are the images of the chosen class representatives and $`\gamma_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of the rational element in lattice coordinates. In the coordinate basis of the relevant group, the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md) $`(f_X\mid gf_X)`$ consists of the two ordered column blocks $`(e_1,\ldots,e_\rho)`$ and $`(ge_1,\ldots,ge_\rho)`$.

## Proof

Put $`A=B_c^{-1}`$ and $`g=\mathrm{pos}_S(c,c',\gamma)`$. [The frame pair in finite adelic class coordinates](grh_class_coord_mul_frame_pair.md), applied to $`c,c',\gamma`$, gives
```math
A\,\iota\!\left((f\mid\gamma f)\right)=(f\mid gf).
```
For any group element $`u`$ in this identity, the [frame pair](../definitions/grh_frame_pair.md) $`(f\mid uf)`$ has the two column blocks $`(e_1,\ldots,e_\rho,z)`$ and $`(ue_1,\ldots,ue_\rho,uz)`$. Let $`j`$ be the map from $`\{0,\ldots,\rho-1\}\sqcup\{0,\ldots,\rho-1\}`$ to $`\{0,\ldots,\rho\}\sqcup\{0,\ldots,\rho\}`$ that preserves each summand and sends each index to the same integer in the larger range. Thus the isotropic frame pair restricts the columns of the frame pair along $`j`$ and keeps every row.

Write $`B=(f\mid\gamma f)`$. For every row $`i\in I`$ and every isotropic-pair column index $`a`$, the full-frame identity yields
```math
\begin{aligned}
\bigl(A\,\iota((f_X\mid\gamma f_X))\bigr)_{i,a}
&=\sum_{k\in I} A_{i,k}\,\iota(B_{k,j(a)})\\
&=\bigl(A\,\iota(B)\bigr)_{i,j(a)}\\
&=(f\mid gf)_{i,j(a)}\\
&=(f_X\mid gf_X)_{i,a}.
\end{aligned}
```
The first two equalities use the entrywise embedding and the fact that selecting columns leaves the matrix multiplication sum over $`I`$ intact. Equality at every entry proves the claim, including the case of an empty column set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L142-L143)

```lean
lemma classCoord_mul_isotropicFramePair : S.classCoord c * finAdeleMat (isotropicFramePair γ) =
  isotropicFramePair (S.termPosition c c' γ) := congr(submatrix $classCoord_mul_framePair id _)
```
