---
type: lemma
title: "The first-column triangle group order is proportional to the grid level index"
status: draft
source:
  kind: note
depends_on: [grh_card_u1d52a, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_triangle_order, grh_level_index, grh_triangle_modulus, grh_grid_modulus, grh_data_y, grh_fin_mean, grh_node_level, grh_reduce_to_triangle, grh_parameters_2, grh_data_2, grh_grid_index, grh_row_index, grh_m_fold_twist, grh_data_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triangleOrder_eq_mul_levelIndex"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "22-30"
  statement_hash: "7f05d48048b4"
  proof_hash: "788031029e3b"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`j\in\mathbb N`$. Let $`E`$ be the CM field of $`D`$ and let $`I=I_{\mathrm{false}}(0,j)`$ be the [index set](../definitions/grh_grid_index.md) of the grid node, the disjoint union of the [row index set](../definitions/grh_row_index.md) $`I_Y`$ and $`j`$ copies of $`\{0,\ldots,t-1\}`$. Let $`M`$ be the product of the prime ideals in the two chosen families over $`g(0)`$ and $`g(1)`$. For a twist $`\vartheta`$, let $`\mathfrak Q_\vartheta=\prod_{w\in Q(\vartheta)}\mathfrak p_w`$, where $`Q(\vartheta)`$ is its set of places and $`\mathfrak p_w`$ is the prime ideal of the finite place $`w`$. Put

```math
R_\vartheta=\mathcal O_E/(M^{b_1}\mathfrak Q_\vartheta),\qquad S_\vartheta=\mathcal O_E/(M\mathfrak Q_\vartheta).
```

There exists $`C\in\mathbb C`$ such that for every $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$,

```math
\bigl|\mathrm{GL}_I(S_\vartheta)\bigr|=C\,[\mathrm{GL}_I(R_\vartheta):\{1\}].
```

The group order and subgroup index are viewed as complex numbers. The subgroup $`\{1\}`$ is the level at the grid node $`(\mathrm{false},0,j)`$.

## Proof

Fix $`P,D,j`$ and set $`d=|I|`$. In the definition of $`I_z(i,j)`$, the Boolean $`\mathrm{false}`$ adds zero singleton blocks and the first coordinate $`0`$ adds zero further blocks. The remaining $`j`$ blocks are indexed by $`\{0,\dots,t-1\}`$, since $`t-0=t`$. Thus $`I`$ is the block index set $`I_{Y_j}`$ of $`Y_j`$. By the definition of the [node level](../definitions/grh_node_level.md), the level at this node is the trivial subgroup, so its index is $`|\mathrm{GL}_I(R_\vartheta)|`$.

Fix an $`m`$-fold twist $`\vartheta`$. The map $`\rho:R_\vartheta\to S_\vartheta`$ is the [reduction to the triangle residue ring](../definitions/grh_reduce_to_triangle.md) at $`\mathrm{false}`$. It is the quotient map induced by the ideal inclusion in that definition, so it is surjective. Write $`\beta=\log b`$. The upper exponent of $`1`$ is $`0`$ by the [constant rule, part 3](grh_has_log_bound_rules.md), and the lower exponent of $`b_1`$ is $`\beta-2`$ by the [rounded-weight bound, part 19](grh_has_log_bound_scales.md). The datum has $`1\le s\le 32\log x`$ since $`s`$ is a positive multiple of $`22`$, and its scale inequalities give $`\beta\ge 10^6\log x_1\ge 10^{12}\log x>2`$. Thus $`0<\beta-2`$, and [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$.

Put $`J=M\mathfrak Q_\vartheta`$. If $`a\in\mathcal O_E`$ represents a unit modulo $`J`$, choose $`u\in\mathcal O_E`$ with $`1-au\in J`$. Modulo $`J^{b_1}`$ we have $`(1-au)^{b_1}=0`$, so $`u\sum_{k=0}^{b_1-1}(1-au)^k`$ is an inverse of $`a`$ there. Since $`b_1\ge1`$, we have $`\mathfrak Q_\vartheta^{b_1}\subseteq\mathfrak Q_\vartheta`$ and hence $`J^{b_1}=M^{b_1}\mathfrak Q_\vartheta^{b_1}\subseteq M^{b_1}\mathfrak Q_\vartheta`$. The quotient map from $`\mathcal O_E/J^{b_1}`$ to $`R_\vartheta`$ carries this inverse to an inverse of the class of $`a`$. Thus $`\rho`$ reflects units. It also preserves units because it is a ring homomorphism.

Applying $`\rho`$ entrywise gives a surjective homomorphism of additive groups $`\rho_*:\mathrm{Mat}_I(R_\vartheta)\to\mathrm{Mat}_I(S_\vartheta)`$. Surjectivity follows by lifting each entry of a target matrix. For any matrix $`A`$ over $`R_\vartheta`$, $`\det(\rho_*(A))=\rho(\det A)`$ since $`\rho`$ is a ring homomorphism. Since a matrix over a commutative ring is invertible exactly when its determinant is a unit, the preservation and reflection of units show that $`A`$ is invertible exactly when $`\rho_*(A)`$ is invertible. Every fiber of $`\rho_*`$ is a coset of its additive kernel and has the same size. Hence the proportion of invertible matrices is the same on both sides, by the invariance of finite means under surjections with equal fibers applied to the invertibility indicator. Each matrix has $`d^2`$ entries and the invertible matrices are identified with the elements of the general linear group by forgetting their inverses. Consequently,

```math
\frac{|\mathrm{GL}_I(S_\vartheta)|}{|S_\vartheta|^{d^2}}=\frac{|\mathrm{GL}_I(R_\vartheta)|}{|R_\vartheta|^{d^2}}.
```

Both residue rings contain a zero element, so their cardinalities are positive. Multiplying through gives

```math
|\mathrm{GL}_I(S_\vartheta)|=\left(\frac{|S_\vartheta|}{|R_\vartheta|}\right)^{d^2}|\mathrm{GL}_I(R_\vartheta)|.
```

Let $`L=\prod_w q(w)`$, with $`w`$ ranging over the two families of [chosen places](../definitions/grh_data_chosen.md), and let $`U_\vartheta=\prod_{w\in Q(\vartheta)}q(w)`$, where $`q(w)=|\mathcal O_E/\mathfrak p_w|`$. [The cardinality formula for the residue ring of the modulus](grh_card_u1d52a.md) gives $`|S_\vartheta|=LU_\vartheta`$ and $`|R_\vartheta|=L^{b_1}U_\vartheta`$. Each factor $`q(w)`$ is positive by the bounds on $`q(w)`$, and the empty product is $`1`$. Thus in $`\mathbb C`$ the ratio is $`L/L^{b_1}`$ for every twist. Choose

```math
C=\left(\frac{|S_1|}{|R_1|}\right)^{d^2}=\left(\frac{L}{L^{b_1}}\right)^{d^2},
```

where $`1`$ is the trivial $`m`$-fold twist, whose set of places is empty. Substituting this constant and the trivial-level index into the group order identity proves the equality for every $`\vartheta`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L22-L30)

```lean
/-- At node (0, j) of the grid V, the order `Data.triangleOrder` of GL modulo `Data.triangleModulus`
is C times the index `Data.levelIndex` of the level, with C independent of ϑ. -/
lemma triangleOrder_eq_mul_levelIndex j : ∃ C, ∀ ϑ, D.triangleOrder false ϑ j =
  C * levelIndex ϑ false 0 j := ⟨(card (D.triangleModulus false 1).ResRing / card
  (D.gridModulus 1).ResRing) ^ card (D.Y j) ^ 2, fun ϑ ↦ by
  simpa [finMean, nodeLevel, levelIndex, card_congr of.symm, card_𝔪, mul_pow, div_pow, field, sq,
    pow_mul, prod_eq_zero_iff, (card_congr (.ofInjective _ Units.val_injective)).trans (card_subtype
    IsUnit), isUnit_iff_isUnit_det, ← RingHom.map_det, -RingHom.mapMatrix_apply] using!
    (finMean_comp_surjective
    ((reduceToTriangle ϑ false).mapMatrix (m := D.Y j)).toAddMonoidHom (factor_surjective _ :
    Surjective (reduceToTriangle ..)).comp_left.comp_left (if IsUnit · then 1 else 0)).symm⟩
```
