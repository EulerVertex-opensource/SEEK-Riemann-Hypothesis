---
type: lemma
title: "Dirac measures from the next floor subgroup commute with the Heisenberg measure"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_floor_block_mul_vec, grh_incl_matrix_mul_vec_floor_block, grh_heisenberg_elem_mul_vec, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_heisenberg_measure, grh_place_2, grh_split_gram, grh_floor_of, grh_is_herm_unit]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dirac_mconv_heisenbergMeasure_comm"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "366-370"
  statement_hash: "4fd333a9008b"
  proof_hash: "7978a4c00fc3"
---

## Statement

Let $`A`$ be a commutative ring with involution. Fix a shape $`\mathfrak{s}=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set and $`k_0\in\kappa`$, and let $`l\in\mathbb N`$. Equip $`A`$ with a topology, a measure-space structure and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), its extension by $`\rho`$ hyperbolic planes. Thus $`J_T`$ has middle block $`T`$ and pairs the two sets of hyperbolic basis vectors by identity blocks. Write $`G=U(J_T)=\{g\in\mathrm{GL}(A^I):g^*J_Tg=J_T\}`$, where $`I`$ is the resulting basis index set and $`*`$ denotes conjugate transpose on matrices. Let $`s\in G`$ and assume that $`J_T`$ is a Hermitian unit, that is, Hermitian and invertible.

For $`j\in\mathbb N`$, let $`H_j`$ be the subgroup of $`G`$ fixing every basis vector whose floor is strictly less than $`j`$. The two hyperbolic basis vectors indexed by $`a\in\{0,\ldots,\rho-1\}`$ have floor $`a`$, the index $`z`$ has floor $`\rho`$, and the indices in $`\kappa`$ have floor $`\rho+1`$. Let $`\eta_l`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at floor $`l`$ on $`G`$. For $`l<\rho`$, put $`I_{l+1}=\{i\in I:l+1\le\mathrm{fl}(i)\}`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md), and $`A^-=\{\beta\in A:\beta^*=-\beta\}`$. Then $`\eta_l`$ is the pushforward of the product of the coordinate volume on $`A^{I_{l+1}}`$ and the Haar measure $`\mathrm{vol}_{A^-}`$ on $`A^-`$ supplied by $`P`$ under the Heisenberg parametrization $`(v,\beta)\mapsto\nu_l(v,\beta)`$ at floor $`l`$. For $`l\ge\rho`$, set $`\eta_l=\delta_1`$.

If $`s\in H_{l+1}`$, then, with $`\ast_m`$ denoting multiplicative convolution of measures on $`G`$,

```math
\delta_s\ast_m\eta_l=\eta_l\ast_m\delta_s.
```

## Proof

For $`l\ge\rho`$ both sides equal $`\delta_s`$. Suppose $`l<\rho`$. Write $`E`$ for extension by zero from $`I_{l+1}`$ and $`B`$ for the principal block of $`s`$ on $`I_{l+1}`$. Since $`l+1\le\rho`$ and $`s\in H_{l+1}`$, [extension by zero intertwines the floor block with the full matrix](grh_incl_matrix_mul_vec_floor_block.md), so $`sEv=E(Bv)`$.

Put $`h(u,w)=u^*J_Tw`$ and let $`x=e_{l+1}`$ be the first vector of the hyperbolic pair at floor $`l`$. Then $`sx=x`$, and $`d=h(x,w)`$ is the coordinate of $`w`$ at $`e_{l+1}^*`$. Since $`s`$ preserves $`h`$, the same coordinate of $`sw`$ is $`h(x,sw)=d`$. With $`u=Ev`$ and the trace-one element $`\tau`$ supplied by $`P`$, the [action of a Heisenberg element on a vector](grh_heisenberg_elem_mul_vec.md) is
```math
\nu_l(v,\beta)w=w+d u+\bigl((\beta-\tau h(u,u))d-h(u,w)\bigr)x.
```
Applying $`s`$ replaces $`w,u`$ by $`sw,su`$ and fixes $`x`$. Both pairings keep their values, since $`h(su,su)=h(u,u)`$ and $`h(su,sw)=h(u,w)`$. Thus the resulting vector is $`\nu_l(Bv,\beta)sw`$ for every $`w`$, with the same $`\beta`$.

By part 5 of [the continuity result for the Bruhat maps](grh_big_cell_measurable_and_conv_sfinite.md), the Heisenberg parametrization is continuous. Composing its pushforward with left and right translation by $`s`$ therefore gives the two convolutions as images of the product parameter measure under $`(v,\beta)\mapsto s\nu_l(v,\beta)`$ and $`(v,\beta)\mapsto\nu_l(v,\beta)s`$, respectively. These maps agree after precomposing the second with $`(v,\beta)\mapsto(Bv,\beta)`$. This change of variables preserves the product measure by [volume preservation of the principal block](grh_measure_preserving_floor_block_mul_vec.md) for $`s\in H_{l+1}`$ and the identity on $`A^-`$. Hence the two images coincide.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L366-L370)

```lean
lemma dirac_mconv_heisenbergMeasure_comm [H : IsHermUnit T.splitGram]
    (h : s ∈ GT (l + 1)) : dirac s ∗ₘ heisenbergMeasure l =
  heisenbergMeasure l ∗ₘ dirac s := by fun_cases heisenbergMeasure; nth_rw 2
  [← ((measurePreserving_floor_block_mulVec h).prod (.id _)).2]; repeat simp (disch :=
  fun_prop) [↓Measure.map_map, mul_heisenbergElem (a := ⟨l, _⟩) h, Prod.map_def]
```
