---
type: lemma
title: "Pushforward of product volume onto the coordinates of floor at least $l$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_index, grh_floor_of, grh_floor_volume, grh_place_2, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "map_inclMatrix_eq_floorVolume"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "258-261"
  statement_hash: "7845e9bbf197"
  proof_hash: "abaae0d701e0"
---

## Statement

Let $`A`$ be a commutative ring with involution. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite set, and $`k_0\in\kappa`$. Fix $`l\in\mathbb N`$. Equip $`A`$ with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`N`$ be a finite set.

The [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak{s}`$ is $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup\bigl((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}\bigr)`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}:I_{\mathrm{Bessel}}\to\mathbb N`$ assigns the value $`a`$ to the index $`a`$ in either outer block, $`\varrho+1`$ to each index in the $`\kappa`$ block, and $`\varrho`$ to $`z`$.

Let $`f:N\to I_{\mathrm{Bessel}}`$ be injective and suppose that for every $`i\in I_{\mathrm{Bessel}}`$, $`i\in\mathrm{range}(f)`$ if and only if $`l\le\mathrm{fl}(i)`$. Put $`S_l=\{i\in I_{\mathrm{Bessel}}:l\le\mathrm{fl}(i)\}`$ and write $`j:S_l\hookrightarrow I_{\mathrm{Bessel}}`$ for the inclusion. For a map $`u:I\to J`$ between finite sets, let $`L_u:A^I\to A^J`$ be multiplication by the matrix $`P_u`$, whose column indexed by $`a\in I`$ is the standard coordinate vector at $`u(a)`$. Write $`\mathrm{vol}_I`$ for the product volume on $`A^I`$. Then, as measures on $`A^{I_{\mathrm{Bessel}}}`$,

```math
(L_f)_*\mathrm{vol}_N=\mathrm{vol}_{\ge l},
\qquad\text{where}\qquad
\mathrm{vol}_{\ge l}=(L_j)_*\mathrm{vol}_{S_l}
```

is the [pushforward volume on the coordinates of floor at least](../definitions/grh_floor_volume.md) $`l`$.

## Proof

The range condition gives $`f=j\circ g`$ for a bijection $`g\colon N\to S_l`$, so $`L_f=L_j\circ L_g`$. Since $`L_g`$ is a permutation of coordinates, it preserves product volume, and hence $`(L_f)_*\mathrm{vol}_N=(L_j)_*\mathrm{vol}_{S_l}=\mathrm{vol}_{\ge l}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L258-L261)

```lean
lemma map_inclMatrix_eq_floorVolume (f : n → 𝔰.BesselIndex) (hf : Injective f := by intro; simp)
  (h : ∀ i, i ∈ Set.range f ↔ l ≤ floorOf i := by simp) : volume.map (inclMatrix A f *ᵥ ·) =
  floorVolume l := by simp (disch := fun_prop) [floorVolume, ← (measurePreserving_inclMatrix
  (.trans (.ofInjective f hf) (.subtypeEquivRight h))).2, Measure.map_map, mul_inclMatrix]; rfl
```
