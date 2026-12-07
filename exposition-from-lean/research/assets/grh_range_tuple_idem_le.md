---
type: lemma
title: "Range inclusion for a good tuple idempotent"
status: draft
source:
  kind: note
depends_on: [grh_is_central_proj_e0, grh_tuple_idem_orthogonal, grh_class_number_le]
uses_definitions: [grh_good_tuple_families, grh_data_e0, grh_parameters_2, grh_data_2, grh_row_index, grh_chosen_place, grh_data_chosen, grh_tuple_idem, grh_fin_place, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.range_tupleIdem_le"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "62-65"
  statement_hash: "0a07a3346eb3"
  proof_hash: "5d9f9c667ac2"
---

## Statement

Let $`P`$ be admissible parameters and $`D`$ admissible data for $`P`$. Write $`R=I_{Y_0}`$ for the set of row indices, let $`I=\sum_i \mathcal P^{D}(i)`$ be the dependent index set of chosen places, write $`k_w`$ for the residue field at $`\mathop{w_D^{\mathrm{ch}}}(w)`$, and put

```math
G=\prod_{w\in I}\mathrm{GL}(R,k_w),\qquad A=\mathbb C[G].
```

Let $`U`$ be a complex inner product space, with its normed additive commutative group structure. For a polynomial family $`b\in\prod_{w\in I}k_w[X]`$, write

```math
e_b=e^{\otimes}(R,b)\in A,
\qquad e_0=\sum_{b\in \mathcal T^{\mathrm{good}}}e_b.
```

For every complex algebra homomorphism $`f:A\to\mathrm{End}_{\mathbb C}(U)`$ and every $`c\in\prod_{w\in I}k_w[X]`$, if $`c\in \mathcal T^{\mathrm{good}}`$, then

```math
\mathrm{range}(f(e_c))\subseteq\mathrm{range}(f(e_0)).
```

Here endomorphisms are complex linear maps. No finite-dimensionality or completeness assumption on $`U`$ is imposed.

## Proof

Fix $`P,D,U,f,c`$ as in the statement and suppose $`c\in S:=\mathcal T^{\mathrm{good}}`$. The row index set $`R`$ is finite by [Definition A.311](../definitions/grh_row_index.md). Put $`E=E_D`$ and $`\mathcal O=\mathcal O_E`$, and let $`g_i`$ be the $`i`$-th level prime of $`D`$ ([Definition A.373](../definitions/grh_data_2.md)). For each $`i\in\{0,1\}`$, the integral basis used in the proof of [Lemma A.21](grh_class_number_le.md) identifies the additive group of $`\mathcal O/g_i\mathcal O`$ with $`(\mathbb Z/g_i\mathbb Z)^{[E:\mathbb Q]}`$, which is finite. By the definition of chosen finite places above $`g_i`$, each $`v\in\mathcal P^D(i)`$ corresponds to a nonzero prime ideal $`\mathfrak p_v\supseteq g_i\mathcal O`$. Distinct such places give distinct prime ideals of the finite quotient $`\mathcal O/g_i\mathcal O`$. Hence each $`\mathcal P^D(i)`$ is finite, and so is their tagged disjoint union $`I`$.

Fix $`w=(i,v)\in I`$. The ring $`\mathcal O/\mathfrak p_v`$ is a quotient of $`\mathcal O/g_i\mathcal O`$, so it is a finite integral domain and hence a field. Put $`B=\mathcal O_{\mathfrak p_v}`$. Since $`\mathcal O`$ is Dedekind ([Definition A.97](../definitions/grh_fin_place.md)), $`B`$ is the discrete valuation ring of the place $`v`$, with maximal ideal $`\mathfrak p_v B`$. Write $`\nu_v`$ for its normalized additive valuation on $`E`$ and take a uniformizer $`\pi`$ of $`B`$. The $`\mathfrak p_v B`$-adic topology on $`B`$ is the topology induced by $`\nu_v`$.

The $`\mathfrak p_v B`$-adic completion of $`B`$ is its closure in $`E_v`$. This closure is $`\mathcal O_{E_v}`$, the closed unit ball for the extended valuation ([Definition A.105](../definitions/grh_loc_int_2.md)). Indeed, $`B`$ lies in that ball, and every point of the ball is a limit of elements of $`E`$ by density. Approximants sufficiently close to the point also have nonnegative valuation and hence lie in $`B`$. The extended valuation still has value group $`\mathbb Z`$, since for any nonzero element a sufficiently close approximant has the same valuation. Thus the maximal ideal of $`\mathcal O_{E_v}`$ is $`\pi\mathcal O_{E_v}=\mathfrak p_v\mathcal O_{E_v}`$.

Localizing $`\mathcal O/\mathfrak p_v`$ at the images of elements of $`\mathcal O\setminus\mathfrak p_v`$ leaves it unchanged, since those images are units. Also, $`B\to\mathcal O_{E_v}/\pi\mathcal O_{E_v}`$ is surjective by density, as each coset of the open ideal $`\pi\mathcal O_{E_v}`$ meets $`B`$. The kernel is $`\pi B`$, since an element of $`B`$ lies in $`\pi\mathcal O_{E_v}`$ exactly when its valuation is at least one. Therefore

```math
k_w=\mathcal O_{E_v}/\mathfrak p_v\mathcal O_{E_v}
\cong B/\mathfrak p_v B
\cong \mathcal O/\mathfrak p_v.
```

In particular, every $`k_w`$ is finite.

[Lemma A.182](grh_tuple_idem_orthogonal.md) now gives $`e_b^2=e_b`$ for every polynomial family $`b`$ and $`e_be_d=0`$ for $`b\ne d`$. The set $`S`$ is finite by [Definition A.322](../definitions/grh_good_tuple_families.md). Since $`c\in S`$, distributing the product gives

```math
e_c e_0=\sum_{b\in S}e_c e_b=e_c^2=e_c.
```

By [Lemma A.403](grh_is_central_proj_e0.md), the coefficients of $`e_0`$ are invariant under conjugation. Conjugation by a group element permutes the group basis and preserves these coefficients, so it fixes $`e_0`$. Consequently $`e_0`$ commutes with every group basis element and hence with $`e_c`$. Therefore $`e_0e_c=e_c`$.

Since $`f`$ preserves multiplication and multiplication in $`\mathrm{End}_{\mathbb C}(U)`$ is composition,

```math
f(e_c)=f(e_0e_c)=f(e_0)\circ f(e_c).
```

For any $`y\in\mathrm{range}(f(e_c))`$, choose $`u\in U`$ with $`y=f(e_c)(u)`$. Then $`y=f(e_0)(f(e_c)(u))`$ belongs to $`\mathrm{range}(f(e_0))`$, proving the inclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L62-L65)

```lean
lemma Data.range_tupleIdem_le {f : _ →ₐ[ℂ] End ℂ U} {c} (h : c ∈ D.goodTupleFamilies) :
    (f (tupleIdem _ c)).range ≤ (f D.e₀).range := by
  erw [← tupleIdem_orthogonal.mul_sum_of_mem h, D.isCentralProj_e₀.2.commute, map_mul]
  apply range_comp_le_range
```
