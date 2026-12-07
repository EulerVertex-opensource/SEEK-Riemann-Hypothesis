---
type: lemma
title: "Splitting an amplitude sum over a subset and its complement"
status: draft
source:
  kind: note
depends_on: [grh_summable_amplitude]
uses_definitions: [grh_side_2, grh_amplitude_sum, grh_cm_type_2, grh_stably_unram, grh_shape_2, grh_filling_2, grh_filling_is_admissible, grh_filling_classes, grh_g_res, grh_terms_over, grh_amplitude]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.amplitudeSum_split"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "30-32"
  statement_hash: "34a9afeb8d8e"
  proof_hash: "a6a3be22fcac"
---

## Statement

Let $`E`$ be a field equipped with a [CM type](../definitions/grh_cm_type_2.md), and assume that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md) and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$ that is [admissible](../definitions/grh_filling_is_admissible.md). For arbitrary subsets $`T,U\subseteq G_S(E)`$ and either [side](../definitions/grh_side_2.md) $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$,
```math
A_{S,\sigma,T}
=
A_{S,\sigma,T\cap U^{\mathrm c}}
+
A_{S,\sigma,T\cap U}.
```
Here $`A_{S,\sigma,T}`$ is the [amplitude sum](../definitions/grh_amplitude_sum.md), the complement is taken in $`G_S(E)`$, and addition is pointwise. Explicitly, for every $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, and $`c'\in\mathcal C_S`$, where $`\mathcal C_S`$ is the set of [classes](../definitions/grh_filling_classes.md) of $`S`$ and $`\mathsf G_S`$ its [residue group at the chosen places](../definitions/grh_g_res.md), put $`D=\mathcal T(c,s,c')`$, the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. Then
```math
\sum_{\gamma\in T\cap D} A_{S,\sigma}(c,c',\gamma)
=
\sum_{\gamma\in (T\cap U^{\mathrm c})\cap D} A_{S,\sigma}(c,c',\gamma)
+
\sum_{\gamma\in (T\cap U)\cap D} A_{S,\sigma}(c,c',\gamma).
```
Here $`A_{S,\sigma}(c,c',\gamma)`$ is the [Bessel amplitude](../definitions/grh_amplitude.md), and all amplitudes use the same choice $`\sigma`$. These sums are the unconditional sums over the indicated sets that define $`A_{S,\sigma,T}`$; they are summable under the stated hypotheses.

## Proof

Fix $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, and $`c'\in\mathcal C_S`$. Write $`D=\mathcal T(c,s,c')`$ and set
```math
X=(T\cap U^{\mathrm c})\cap D,
\qquad Y=(T\cap U)\cap D.
```
Every element of $`T\cap D`$ either belongs to $`U`$ or does not, so $`T\cap D=X\cup Y`$. Moreover, $`X\cap Y=\varnothing`$, because membership in the intersection would require both membership and nonmembership in $`U`$.

Apply the [absolute summability of Bessel amplitudes over a reduction fiber](grh_summable_amplitude.md) with the subset parameter $`T\cap U^{\mathrm c}`$, and then with $`T\cap U`$. It gives summability of the amplitude families indexed by $`X`$ and $`Y`$, respectively. Thus the sum over the disjoint union splits as the sum of the two sums:
```math
\sum_{\gamma\in X\cup Y}A_{S,\sigma}(c,c',\gamma)
=
\sum_{\gamma\in X}A_{S,\sigma}(c,c',\gamma)
+
\sum_{\gamma\in Y}A_{S,\sigma}(c,c',\gamma).
```
Replacing $`X\cup Y`$ by $`T\cap D`$ is justified by equality of the indexing sets. Unfolding the definition of $`A_{S,\sigma,T}`$ now gives the asserted pointwise equality. Since $`c,s,c'`$ were arbitrary, this proves the stated equality of functions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L30-L32)

```lean
lemma amplitudeSum_split [Side] : S.amplitudeSum T = S.amplitudeSum (T ∩ Uᶜ) + S.amplitudeSum
  (T ∩ U) := funext₃ fun _ _ _ ↦ (tsum_congr_set_coe _ (by grind)).trans
  ((summable_amplitude ..).tsum_union_disjoint (by grind) (summable_amplitude ..))
```
