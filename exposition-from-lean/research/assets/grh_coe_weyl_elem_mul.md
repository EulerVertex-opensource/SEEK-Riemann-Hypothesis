---
type: lemma
title: "Block matrix of the full-length Weyl element times a floor-subgroup element"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_apply]
uses_definitions: [grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.coe_weylElem_mul"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "537-539"
  statement_hash: "b2076b568c0f"
  proof_hash: "eb284ccf3b59"
---

## Statement

Let $`A`$ be a field with involution $`x\mapsto x^\star`$, and let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`I=\{a\in\mathbb N:a<\rho\}`$ and $`M=\kappa\sqcup\{z\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$, and let $`U(J_T)`$ be the group of invertible matrices preserving the split Gram matrix $`J_T`$ with middle block $`T`$ and identity pairings between the two copies of $`I`$. Order the three blocks as $`I,M,I`$, with the two copies of $`I`$ indexing $`e_a`$ and $`e_a^*`$, respectively.

For every $`\sigma\in U(J_T)`$ and every $`p\colon\mathbb N\to A^\times`$, assume $`\sigma\in H_\rho`$, the subgroup of $`U(J_T)`$ fixing $`e_a`$ and $`e_a^*`$ for each $`a\in I`$. Let $`S`$ be the matrix of $`\sigma`$, let $`B=S_{M,M}`$, and write $`u_a`$ for the image of $`p(a)`$ in $`A`$. The [Weyl element](../definitions/grh_weyl_elem.md) $`w_{T,\rho}(p)`$ sends $`e_a`$ to $`u_a e_a^*`$ and $`e_a^*`$ to $`(u_a^\star)^{-1}e_a`$ and fixes the middle basis vectors. The matrix of $`w_{T,\rho}(p)\,\sigma`$ is

```math
\begin{pmatrix}
0 & 0 & \mathrm{diag}_{a\in I}\bigl((u_a^\star)^{-1}\bigr)\\
0 & B & 0\\
\mathrm{diag}_{a\in I}(u_a) & 0 & 0
\end{pmatrix}.
```

## Proof

Write $`\langle y,y'\rangle=y^*J_Ty'`$. For a middle basis vector $`x`$, $`\langle e_a,\sigma x\rangle=\langle\sigma e_a,\sigma x\rangle=\langle e_a,x\rangle=0`$ and likewise for $`e_a^*`$; since $`J_T`$ pairs $`e_a`$ with $`e_a^*`$, this shows that $`\sigma x`$ has no outer components, so $`S=\mathrm{diag}(I,B,I)`$. Composing with $`w_{T,\rho}(p)`$, which sends $`e_a\mapsto u_ae_a^*`$, $`e_a^*\mapsto(u_a^\star)^{-1}e_a`$ and fixes the middle block, gives the displayed matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L537-L539)

```lean
lemma coe_weylElem_mul : (weylElem 𝔰.ϱ p * σ).1.1 =
  fromBlocks 0 (fromCols 0 (diagonal fun a ↦ (star (p a.1).1)⁻¹)) (fromRows 0 (diagonal (p ·.1)))
  (σ.1.1.toBlocks₂₂.toBlocks₁₁.fromBlocks 0 0 0) := by simp [weylElem, floorGroup_apply hσ]; lia
```
