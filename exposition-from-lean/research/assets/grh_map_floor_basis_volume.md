---
type: lemma
title: "The floor basis pushes coordinate volume forward to the floor measure"
status: draft
source:
  kind: note
depends_on: [grh_map_incl_matrix_eq_floor_volume]
uses_definitions: [grh_floor_basis, grh_floor_volume, grh_place_2, grh_hyperbolic_basis, grh_floor_pairs, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HyperbolicBasis.map_floorBasis_volume"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "290-295"
  statement_hash: "942d2c6c0d53"
  proof_hash: "abb65f1ae6d4"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`[r]=\{0,\ldots,r-1\}`$ for $`r\in\mathbb N`$, and write $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$ and $`I_{\mathrm{Bessel}}=[\varrho]\sqcup I_{\mathrm{mid}}\sqcup[\varrho]`$ for the middle and Bessel index sets. Let $`\iota`$ be a finite index set, let $`T`$ be an $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$, let $`m\in\mathbb N`$, and let $`F\in\mathrm{Hyp}(\iota,T,m)`$ be a [hyperbolic basis](../definitions/grh_hyperbolic_basis.md). For every $`b\in[\varrho+1]`$, write $`|b|`$ for its underlying natural number and set

```math
R_b=\{a\in[\varrho]:|b|\le |a|\},\qquad \mathcal Q_{b,m}=[m]\sqcup R_b,\qquad D_b=[2]\sqcup \mathcal Q_{b,m}\sqcup\iota\sqcup \mathcal Q_{b,m}.
```

Here $`\mathcal Q_{b,m}`$ is the [pair index set](../definitions/grh_floor_pairs.md). Let $`B_{F,b}`$ be the [floor basis matrix](../definitions/grh_floor_basis.md), the $`I_{\mathrm{Bessel}}\times D_b`$ matrix that places the columns of the matrix $`B_F`$ of $`F`$ in the middle rows and inserts the two standard-coordinate columns for each $`a\in R_b`$ in their respective pair blocks. For a finite index set $`I`$, write $`\mathrm{vol}_I`$ for the product of the given volume measure on $`A`$ over $`I`$. Then, as measures on $`A^{I_{\mathrm{Bessel}}}`$,

```math
(x\mapsto B_{F,b}\,x)_*\mathrm{vol}_{D_b}=\mathrm{vol}_{\ge|b|}.
```

Here $`\mathrm{vol}_{\ge|b|}`$ is the [pushforward volume on the coordinates of floor at least](../definitions/grh_floor_volume.md) $`|b|`$: the pushforward of the coordinate volume on $`A^{I_{|b|}}`$ by extension by zero into $`A^{I_{\mathrm{Bessel}}}`$, where $`I_{|b|}=\{j\in I_{\mathrm{Bessel}}:|b|\le\mathrm{fl}(j)\}`$ and $`\mathrm{fl}`$ is the [floor of a Bessel basis index](../definitions/grh_floor_of.md). The floor of either outer index $`a`$ is $`|a|`$, the floor of the extra middle index $`*`$ is $`\varrho`$, and the floor of each index from $`\kappa`$ is $`\varrho+1`$.

## Proof

For a map $`w`$ between finite index sets, write $`P_w=\mathrm{incl\,matrix}_A(w)`$ for its [coordinate matrix](../definitions/grh_incl_matrix.md). By definition $`B_{F,b}=P_v\mathrm{diag}(B_F,1_E)P_u`$, where $`E=R_b\sqcup R_b`$, $`u`$ is a bijective relabelling of $`D_b`$, and $`v`$ is an injection whose range is the set of indices of floor at least $`|b|`$. The coordinate permutation $`P_u`$ preserves product volume. The cardinality identity $`|\kappa|+1=|\iota|+2m+2`$ in the [hyperbolic basis data](../definitions/grh_hyperbolic_basis.md) lets us relabel the columns of $`B_F`$ by $`I_{\mathrm{mid}}`$. Write $`C`$ for the resulting square matrix. Its Gram matrix $`G=C^\ast T C`$ permutes the coordinates by swapping the two members of each hyperbolic pair and fixing the $`\iota`$ coordinates. Thus $`G^2=1`$ and $`\det G=\pm1`$. Taking determinants gives $`\overline{\det C}\,\det T\,\det C=\det G`$, so $`\det C`$ is a unit in the commutative ring $`A`$. The modulus is multiplicative, invariant under involution and negation, and satisfies $`\mathrm{mod}_A(\det T)=1`$. Applying it to the determinant identity gives $`\mathrm{mod}_A(\det C)^2=1`$, hence $`\mathrm{mod}_A(\det C)=1`$.

The matrix change-of-variables axiom of the [place structure](../definitions/grh_place_2.md) therefore gives pushforward factor $`\mathrm{mod}_A(\det C)^{-1}=1`$. Undoing the coordinate relabelling preserves product volume, so $`B_F`$ preserves volume. Taking its product with the identity on $`A^E`$ shows that $`\mathrm{diag}(B_F,1_E)`$ preserves volume as well. Finally, since $`v`$ is injective with range $`I_{|b|}`$, the [floor-volume pushforward lemma](grh_map_incl_matrix_eq_floor_volume.md) gives the required pushforward under $`P_v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L290-L295)

```lean
lemma HyperbolicBasis.map_floorBasis_volume : volume.map (F.floorBasis b *ᵥ ·) = floorVolume b := by
  simp [floorBasis, ← mulVec_mulVec, fromBlocks_mulVec]
  apply (MeasurePreserving.comp ⟨by fun_prop, map_inclMatrix_eq_floorVolume _ _ _⟩
    (measurePreserving_sumElim.comp ((F.measurePreserving_mulVec.prod (.id _)).comp
    ((measurePreserving_sumPiEquivProdPi _).comp (measurePreserving_inclMatrix
    (.ofBijective ..)))))).2 <;> simp [Bijective, Injective, Surjective, b.is_le]
```
