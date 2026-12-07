---
type: lemma
title: "The node-level index equals the order of the untwisted residue general linear group"
status: draft
source:
  kind: note
depends_on: [grh_reduction_k0_surjective]
uses_definitions: [grh_level_index, grh_grid_index, grh_grid_modulus, grh_node_level, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_triangle_modulus, grh_reduce_to_triangle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.levelIndex_eq_untwisted"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "181-184"
  statement_hash: "6fdafefc2dab"
  proof_hash: "d680355ed66e"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and $`\vartheta`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) of $`D`$. Let $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`a,b\in\mathbb N`$. Assume that $`z=\mathrm{true}`$ or $`a\ne0`$. Let $`E`$ be the CM field of $`D`$, put $`p=(z,a,b)`$, and let $`I=I_z(a,b)`$ be the [index set of the grid node](../definitions/grh_grid_index.md) $`p`$. For each $`m`$-fold twist $`\eta`$ of $`D`$, let $`\mathfrak m_\eta`$ be the ideal of the [grid modulus](../definitions/grh_grid_modulus.md) of $`\eta`$ and $`R_\eta=\mathcal O_E/\mathfrak m_\eta`$. Write $`1`$ for the trivial $`m`$-fold twist. Then the [index](../definitions/grh_level_index.md) of the [node level](../definitions/grh_node_level.md) $`\bar K_{\vartheta,p}`$ in $`\mathrm{GL}_I(R_\vartheta)`$ satisfies

```math
[\mathrm{GL}_{I}(R_\vartheta):\bar K_{\vartheta,p}]=\bigl|\mathrm{GL}_I(R_1)\bigr|,
```

where the subgroup index on the left and the cardinality on the right are both viewed as complex numbers.

## Proof

The hypothesis excludes $`(z,a)=(\mathrm{false},0)`$, so the definition of the node level selects the kernel branch. At Boolean argument $`\mathrm{true}`$, the [triangle modulus](../definitions/grh_triangle_modulus.md) $`\mathfrak m^{\triangle}_{\mathrm{true},\vartheta}`$ uses the trivial $`m`$-fold twist and exponent $`b_1`$, exactly the arguments defining $`\mathfrak m_1`$. Thus the [reduction to the triangle residue ring](../definitions/grh_reduce_to_triangle.md) at $`\mathrm{true}`$ is the quotient homomorphism $`R_\vartheta\to R_1`$ associated with the ideal inclusion $`\mathfrak m_\vartheta\subseteq\mathfrak m_1`$. Let $`f\colon\mathrm{GL}_I(R_\vartheta)\to\mathrm{GL}_I(R_1)`$ be the homomorphism obtained by applying this quotient map to each matrix entry. The node level is $`\ker f`$.

For $`\eta=\vartheta`$ and $`\eta=1`$, let $`\rho_\eta\colon K_f(E,I)\to\mathrm{GL}_I(R_\eta)`$ be the reduction modulo $`\mathfrak m_\eta`$ on the standard lattice stabilizer, where $`K_f(E,I)`$ is the stabilizer of the standard integral lattice in the finite adelic unitary group. Take any $`y\in\mathrm{GL}_I(R_1)`$. By [the surjectivity of this reduction](grh_reduction_k0_surjective.md) for the trivial twist's modulus, there is $`k\in K_f(E,I)`$ with $`\rho_1(k)=y`$. Applied to $`\mathfrak m_\vartheta\subseteq\mathfrak m_1`$, the compatibility of matrix reduction with quotient maps says that the underlying matrix of $`f(\rho_\vartheta(k))`$ equals that of $`\rho_1(k)`$. A matrix unit is determined by its underlying matrix, since the inverse is unique. Hence $`f(\rho_\vartheta(k))=y`$, proving that $`f`$ is surjective.

The index form of the first isomorphism theorem gives $`[\mathrm{GL}_I(R_\vartheta):\ker f]=|\mathrm{im}f|`$. Surjectivity identifies the image with $`\mathrm{GL}_I(R_1)`$. This group is finite because $`I`$ and the residue ring $`R_1`$ are finite. Viewing the equality of natural numbers in $`\mathbb C`$ gives the stated formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L181-L184)

```lean
/-- In grid Z, and in grid V for a ≠ 0, the index of the level at node (a, b) is the order of GL
of its rank over O_E/𝔟, so it is free of ϑ. -/
lemma levelIndex_eq_untwisted (h : z ∨ a ≠ 0) : levelIndex ϑ z a b =
  Fintype.card (GL (D.GridIndex z a b) (D.gridModulus 1).ResRing) := by
  rw [levelIndex, nodeLevel, ite_eq_right (by lia), Subgroup.index_ker, MonoidHom.range_eq_top.2
    (reductionK₀_surjective.forall.2 fun _ ↦ ⟨_, Units.ext Modulus.factor_reductionK₀⟩)]; simp; rfl
```
