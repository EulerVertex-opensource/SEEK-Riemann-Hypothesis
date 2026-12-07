---
type: lemma
title: "Volume bound for nonunits in a product of local rings of integers"
status: draft
source:
  kind: note
depends_on: [grh_gen_index_eq_inv_prod_norm]
uses_definitions: [grh_integral_place_r, grh_integral_place_int_units, grh_uniformizer_2, grh_shape_2, grh_filling_2, grh_integral_place, grh_gen_index_2, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.volume_nonunits_le"
  module: "New.Filling.FixedLines"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FixedLines.lean"
  lines: "19-34"
  statement_hash: "01dc7081b4ef"
  proof_hash: "b6f11faf0411"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak{s}`$ over $`E`$. Write $`b\in\mathbb R`$ for the scale of $`S`$ and $`\mathcal P_i`$ for its chosen sets of places, $`i\in\{0,1\}`$. Let $`T`$ be a finite set of finite places of $`E`$ stable under complex conjugation, and equip $`A=\prod_{w\in T}E_w`$, the finite product of local completions, with an [integral place structure](../definitions/grh_integral_place.md) $`P`$. Write $`R=\prod_{w\in T}\mathcal O_{E_w}`$ for its [integer subring](../definitions/grh_integral_place_r.md) and regard its [unit group](../definitions/grh_integral_place_int_units.md) $`R^\times`$ as a subset of $`A`$. For a real number $`x`$, let $`\iota(x)=\max(x,0)`$, viewed in $`[0,\infty]`$.

Suppose that
```math
T\subseteq\bigcup_{i\in\{0,1\}}\ \bigcup_{p\in \mathcal P_i}\{p,\bar p\},
```
where $`\bar p`$ is the conjugate of $`p`$. Then, in $`[0,\infty]`$,
```math
2\le\iota(b^9)\qquad\text{and}\qquad \mathrm{vol}(R\setminus R^\times)\le\bigl(\iota(b^9)\bigr)^{-1}.
```

## Proof

By the defining requirements of the filling datum, $`b\ge1000`$, so $`b^9\ge1000^9\ge2`$. Applying $`\iota`$ gives the first inequality.

For each $`w\in T`$, let $`a_w\in A^\times`$ have the chosen uniformizer $`\pi_w`$ at coordinate $`w`$ and $`1`$ at every other coordinate. Set $`B_w=\{x\in A:a_w^{-1}x\in R\}`$. By the axioms of the place structure, almost every $`x\in A`$ is a unit of $`A`$. Take such an $`x`$ in $`R\setminus R^\times`$. The definition of $`R^\times`$ gives $`x^{-1}\notin R`$. By membership in the distinguished subring of a finite product of local fields, some $`w\in T`$ satisfies $`v_w(x_w^{-1})>1`$, where $`v_w`$ is the multiplicative valuation on $`E_w`$. Since $`x_w`$ is nonzero, $`v_w(x_w^{-1})=v_w(x_w)^{-1}`$, so $`v_w(x_w)<1`$. The valuation criterion for division by a uniformizer now gives $`v_w(\pi_w^{-1}x_w)\le1`$. At every other coordinate, $`a_w^{-1}x`$ agrees with $`x\in R`$. Thus $`a_w^{-1}x\in R`$ and $`x\in B_w`$. Almost-everywhere monotonicity and finite subadditivity of volume yield
```math
\mathrm{vol}(R\setminus R^\times)\le\mathrm{vol}\Bigl(\bigcup_{w\in T}B_w\Bigr)\le\sum_{w\in T}\mathrm{vol}(B_w).
```

Write $`q(w)`$ for the size of the residue field at $`w`$. Applying the volume of the inverse image of the ring of integers under multiplication by a unit to $`a_w^{-1}`$, then using that the modulus $`\mathrm{mod}_A`$ is the reciprocal of the [generalised index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}_A`$ and the [generalized index as the reciprocal of the product of local norms](grh_gen_index_eq_inv_prod_norm.md), gives
```math
\mathrm{vol}(B_w)
=\bigl(\mathrm{mod}_A(a_w^{-1})\bigr)^{-1}
=\iota\bigl(\mathrm{ind}_A(a_w^{-1})\bigr)
=\iota\left(\left(\prod_{j\in T}\lVert(a_w^{-1})_j\rVert\right)^{-1}\right).
```
Each factor with $`j\ne w`$ is $`\lVert1\rVert=1`$. By the valuation of the chosen uniformizer, the valuation of $`\pi_w`$ is $`\exp(-1)`$ in the multiplicative value group, so the valuation of $`\pi_w^{-1}`$ is $`\exp(1)`$. The norm formula in a finite-place completion gives $`\lVert\pi_w^{-1}\rVert=q(w)`$. Consequently $`\mathrm{vol}(B_w)=\iota(q(w)^{-1})`$, with the reciprocal taken in $`\mathbb R`$.

For each $`w\in T`$, the covering hypothesis gives an $`i\in\{0,1\}`$ and a $`p\in \mathcal P_i`$ with $`w=p`$ or $`w=\bar p`$. Since conjugation preserves the norm of a finite place and every place of $`\mathcal P_i`$ has residue field size $`g_i`$, in either case $`q(w)=g_i`$, the $`i`$-th level prime of $`S`$. By the defining requirements of the filling datum, this is at least $`b^{10}>0`$. Taking reciprocals gives $`\mathrm{vol}(B_w)\le\iota(b^{-10})`$.

Let $`f`$ be the number of infinite places of $`E`$. Each pair $`\{p,\bar p\}`$ contributes at most two places to the union, and the defining requirements of the filling datum give $`|\mathcal P_0|=|\mathcal P_1|=f`$. Thus $`|T|\le 2(|\mathcal P_0|+|\mathcal P_1|)=4f`$. Viewing these cardinalities as real numbers, the requirement $`f\le b/1000`$ gives $`4f\le4b/1000\le b`$. Hence $`|T|b^{-10}\le b^{-9}`$. The sums and products of nonnegative finite reals agree with their images under $`\iota`$, so
```math
\mathrm{vol}(R\setminus R^\times)\le\iota(|T|b^{-10})\le\iota(b^{-9})=\bigl(\iota(b^9)\bigr)^{-1}.
```
The last equality uses $`b>0`$. The union and sum also give the bound when $`T`$ is empty, in which case both have volume contribution zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FixedLines.lean#L19-L34)

```lean
/-- If every place of T is a chosen place above g or the conjugate of one, then b⁹ ≥ 2 and the
non-units of the integers R at T have volume at most b⁻⁹. -/
lemma volume_nonunits_le (k : T ⊆ univ.biUnion fun p : Σ i, S.chosenPlaces i ↦
  {p.2.1, star p.2.1}) : 2 ≤ ENNReal.ofReal (S.b ^ 9) ∧
  volume (P.R \ P.intUnits) ≤ (.ofReal (S.b ^ 9))⁻¹ := by
  have b := S.thousand_le_b
  refine ⟨by grw [← b]; bound, .trans' ?_ (measure_mono_ae (t := ⋃ w, {x | (MulEquiv.piUnits.symm
    (mulSingle w (uniformizer _)) : (LocProd T)ˣ)⁻¹.1 * x ∈ R}) (P.ae_isUnit.mono fun x ⟨y, u⟩ ⟨a,
    n⟩ ↦ by_contra (n ⟨a, y, mem_O_locProd.2 fun j ↦ by_contra fun _ ↦ · ⟨_, ⟨j, rfl⟩,
    mem_O_locProd.2 fun i ↦ by obtain rfl | _ := (eq_or_ne i j) <;> simp_all [mem_O_locProd,
    v_uniformizer_inv_mul_le_one_iff, -map_mul, one_lt_inv_iff₀]⟩, u⟩)))⟩
  grw [measure_iUnion_fintype_le, sum_le_card_nsmul _ _ (.ofReal (S.b ^ 10)⁻¹) fun w _ ↦ ?_,
    card_univ, card_coe, k, card_biUnion_le_card_mul _ _ 2 (by grind),
    ← ofReal_nsmul, ← ofReal_inv_of_pos (by bound)]
  gcongr; simp [S.card_chosenPlaces, field]; bound [S.f_le_b]
  rw [volume_setOf_mul_mem, md_eq_inv_genIndex, genIndex_eq_inv_prod_norm,
    Fintype.prod_eq_single w] <;> simp +contextual [norm_locField_eq_q_zpow, -FinPlace.q_bounds]
  cases' mem_biUnion.1 (k w.2) with p; grw [S.le_levelPrime p.1]; grind [chosenPlaces_q, q_star]
```
