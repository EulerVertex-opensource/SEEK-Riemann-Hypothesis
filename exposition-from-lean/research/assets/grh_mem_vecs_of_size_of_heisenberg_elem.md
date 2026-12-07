---
type: lemma
title: "Recovering the Size of Heisenberg Parameters from a Scaled Column"
status: draft
source:
  kind: note
depends_on: [grh_unipotent_below_mul_vec_apply, grh_split_gram_eq_ite_opposite_index]
uses_definitions: [grh_size_2, grh_heisenberg_elem, grh_e_star, grh_vecs_of_size, grh_eichler_map, grh_place_2, grh_shape_2, grh_split_gram, grh_floor_of, grh_fi_level, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Size.mem_vecsOfSize_of_heisenbergElem"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "21-26"
  statement_hash: "4855562dce66"
  proof_hash: "c020a89f8572"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Write $`\tau\in A`$ for the trace-one element supplied by the place, so that $`\tau+\bar\tau=1`$. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) with $`\varrho`$ hyperbolic planes and Bessel index set $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Let $`T`$ be a matrix over $`A`$ on the middle index set, and assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`h(r,s)=\bar r^{\mathsf T}J_Ts`$ for the associated form.

Fix $`i\in\mathbb N`$, $`a\in\{0,\ldots,\varrho-1\}`$, a size structure $`S`$ for $`T`$, and a unit $`u\in A^\times`$. Write $`B_i`$ for the size-$`i`$ set of $`S`$. Let $`t=(w,\beta)`$, where $`w`$ is an $`A`$-valued function on $`\{k\in I:a+1\le\mathrm{fl}(k)\}`$, with $`\mathrm{fl}`$ the [floor of a basis index](../definitions/grh_floor_of.md), and $`\beta\in A`$ satisfies $`\bar\beta=-\beta`$. Let $`v\in A^I`$ be the extension of $`w`$ by zero, and let $`\nu_a(w,\beta)`$ be the [Heisenberg element](../definitions/grh_heisenberg_elem.md), the Eichler transformation with matrix $`\mathrm{Eich}_{J_T}(e_{a+1},-v,\tau h(v,v)-\beta)`$ given by the [Eichler map](../definitions/grh_eichler_map.md). Here $`e_{a+1}`$ and $`e^*_{a+1}`$ are the standard basis vectors for index $`a`$ in the first and last blocks, respectively. Let $`\mathcal N_{< a}`$ be the subgroup of $`U(J_T)`$ that is block upper triangular with identity diagonal blocks for the levels $`\mathrm{lev}(k)`$ on indices of floor less than $`a`$ and level $`\varrho`$ on all remaining indices, where $`\mathrm{lev}`$ is the [level of an index](../definitions/grh_fi_level.md).

If there exists $`\xi\in\mathcal N_{< a}`$ such that every coordinate of $`u^{-1}(\xi\,\nu_a(w,\beta)-\mathrm{Id})e^*_{a+1}`$ lies in $`B_i`$, then every coordinate of $`u^{-1}v`$ lies in $`B_i`$ and $`u^{-1}(\beta-\tau h(v,v))\in B_i`$.

## Proof

Choose $`\xi`$ witnessing the hypothesis. Put $`x=e_{a+1}`$, $`y=e^*_{a+1}`$, and $`c=\beta-\tau h(v,v)`$. Both basis indices have floor $`a`$, so $`v`$ vanishes at both of them since the inclusion matrix extends a vector by zero. The split Gram matrix pairs $`y`$ with $`x`$ by a unit entry equal to $`1`$, and the column $`J_Ty`$ is exactly $`x`$ by [the split Gram matrix entries at hyperbolic indices](grh_split_gram_eq_ite_opposite_index.md). Thus $`h(x,y)=1`$ and $`h(-v,y)=0`$, the latter because the coordinate of $`v`$ at $`x`$ vanishes.

The underlying matrix of $`\nu_a(w,\beta)`$ is the Eichler matrix above. Applying the defining formula of $`\mathrm{Eich}_{J_T}`$ to $`y`$ gives

```math
\nu_a(w,\beta)y=y+h(-v,y)x-h(x,y)(-v-cx)=y+v+cx.
```

Write $`z'=\nu_a(w,\beta)y`$. For each $`b\in\{0,\ldots,\varrho-1\}`$ with $`b< a`$, the coordinate of $`z'`$ at $`e^*_{b+1}`$ is zero. Indeed, $`x`$ and $`y`$ are supported at floor $`a`$, and $`v`$ is supported at floors at least $`a+1`$. Therefore [the coordinate preservation under the subgroup unipotent below a floor](grh_unipotent_below_mul_vec_apply.md), with threshold $`a`$ and input $`z'`$, gives $`(\xi z')_k=z'_k`$ at every index $`k`$ of floor at least $`a`$. At each such index the scaled column from the hypothesis consequently has coordinate

```math
u^{-1}(\xi\,\nu_a(w,\beta)-\mathrm{Id})y\big|_k=u^{-1}(z'_k-y_k)=u^{-1}(v_k+cx_k).
```

For every index of floor at least $`a+1`$, $`x_k=0`$, so the hypothesis gives $`u^{-1}v_k\in B_i`$. At every index of floor less than $`a+1`$, $`v_k=0`$, and the same membership follows from $`0\in B_i`$. Finally, at the index of $`x`$, which has floor $`a`$, we have $`v_k=0`$ and $`x_k=1`$. The displayed coordinate is then $`u^{-1}c`$, so the hypothesis gives $`u^{-1}(\beta-\tau h(v,v))\in B_i`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L21-L26)

```lean
/-- Let u be a unit, v in V_{a+1}. If the column e*_{a+1} of (ν·ν(v,β) − 1)/u has size i for
some ν in 𝒩_{<a}, then v/u and (β − τh(v,v))/u have size i. -/
lemma Size.mem_vecsOfSize_of_heisenbergElem {S : Size T} {u :
  Aˣ} {t} : let v := inclMatrix A (↑) *ᵥ t.1; (∃ ν ∈ T.unipotentBelow a, u⁻¹.1 • (((ν *
    heisenbergElem a t).1.1 - 1) · (eStar a)) ∈ S.vecsOfSize i) → u⁻¹.1 • v ∈ S.vecsOfSize i ∧
    u⁻¹ * (t.2 - τ * star v ⬝ᵥ T.splitGram *ᵥ v) ∈ S.ofSize i := fun ⟨ν, hν, h⟩ ↦ by
  have E n k l := congr(_ * ($(unipotentBelow_mulVec_apply hν n k l) - _) ∈ _).mp (h k)
  simp [heisenbergElem, eichlerMap, vecMulVec, inclMatrix_val_mulVec, -inclMatrix] at *; grind
```
