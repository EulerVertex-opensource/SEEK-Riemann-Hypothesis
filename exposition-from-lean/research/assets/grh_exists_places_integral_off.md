---
type: lemma
title: "Cofinal conjugation-stable sets of places with simultaneous integrality"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_star_stable, grh_rat_integral_off, grh_g_idele, grh_integral_off, grh_lat_basis, grh_int_gl_2, grh_af, grh_bessel_index, grh_cm_type_2, grh_filling_2, grh_fin_place, grh_loc_int_2, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Filling.exists_places_integralOff"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "63-67"
  statement_hash: "32ffc96adc4c"
  proof_hash: "6f491358611e"
---

## Statement

Let $`E`$ be a field equipped with a [CM type](../definitions/grh_cm_type_2.md), let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for this field and shape. Write $`\mathbb A_{E,f}`$ for the [finite adele ring](../definitions/grh_af.md) and $`\iota:E\to\mathbb A_{E,f}`$ for its canonical embedding. For a finite set $`T`$ of [finite places](../definitions/grh_fin_place.md), put
```math
O_T=\{a\in\mathbb A_{E,f}:a_w\in\mathcal O_{E_w}\text{ for every }w\notin T\},\qquad R_T=\iota^{-1}(O_T),
```
where $`\mathcal O_{E_w}`$ is the [ring of integers](../definitions/grh_loc_int_2.md) in the completion at $`w`$. Thus $`O_T`$ is the [ring of finite adeles integral outside](../definitions/grh_integral_off.md) $`T`$, and $`R_T`$ is the [ring](../definitions/grh_rat_integral_off.md) of $`T`$-integers of $`E`$.

Let $`B=B^{\mathrm{lat}}(\bar\pi)`$ be the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$, viewed as an invertible matrix over $`\mathbb A_{E,f}`$ indexed by $`I_{\mathrm{Bessel}}`$, the [Bessel basis index set](../definitions/grh_bessel_index.md) of the shape. Write $`\iota^\times(g)`$ for the [finite idele](../definitions/grh_g_idele.md) obtained by embedding the product $`g`$ of the two level primes of $`S`$, and write $`N_S`$ for the image in $`E`$ of the prime $`N`$ in the filling datum $`S`$.

For every finite subset $`T_0\subseteq E^\times`$ and every finite set $`A`$ of finite places of $`E`$, there exists a finite set $`T\supseteq A`$ satisfying the following conditions.

- The set $`T`$ is [stable under CM conjugation](../definitions/grh_star_stable.md), so $`w\in T`$ implies $`\overline w\in T`$, where $`\overline w`$ denotes the conjugate place of $`w`$.
- For every $`t\in T_0`$, the underlying field elements of both $`t`$ and $`t^{-1}`$ belong to $`R_T`$.
- The underlying finite adele of $`(\iota^\times(g))^{-1}`$ belongs to $`O_T`$.
- $`B`$ belongs to the [image of the general linear group](../definitions/grh_int_gl_2.md) over $`O_T`$, namely the image of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(O_T)`$ in $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb A_{E,f})`$.
- $`N_S^{-1}\in R_T`$.

Thus these conditions hold cofinally among finite sets of finite places, ordered by inclusion. The last inverse is taken in $`E`$ with the convention $`0^{-1}=0`$.

## Proof

Fix $`T_0`$ and $`A`$. Consider the finite family of finite adeles consisting of $`\iota(t)`$ and $`\iota(t^{-1})`$ for $`t\in T_0`$, the underlying adele of $`(\iota^\times(g))^{-1}`$, every entry of $`B`$ and $`B^{-1}`$, and $`\iota(N_S^{-1})`$. This family is finite because $`T_0`$ and the matrix index set $`I_{\mathrm{Bessel}}`$ are finite.

Each adele $`a`$ in this family has integral components outside a finite set $`F_a`$. Hence $`a\in O_U`$ whenever $`U`$ is a finite set containing $`F_a`$. Take the finite union
```math
F=A\cup\bigcup_a F_a,
```
and set
```math
T=F\cup\{\overline w:w\in F\}.
```
Then $`T`$ is finite and contains $`A`$ and every $`F_a`$. If $`w\in F`$, then $`\overline w\in T`$ by construction. If $`w=\overline v`$ for some $`v\in F`$, the involutivity of conjugation gives $`\overline w=v\in T`$. Hence $`T`$ is conjugation-stable.

Every adele in the chosen family belongs to $`O_T`$. By the definition of the preimage $`R_T`$, this proves the required assertions for $`t`$, $`t^{-1}`$, and $`N_S^{-1}`$. It also proves the required integrality of the underlying adele of the inverse of $`\iota^\times(g)`$.

Finally, all entries of $`B`$ and $`B^{-1}`$ lie in $`O_T`$. By the entrywise characterization of the image of a general linear group over a subring, this condition is equivalent to membership in the image over $`O_T`$. Indeed, these two matrices can be regarded as matrices over the subring $`O_T`$, and their inverse identities remain valid there because the subring inclusion is injective. Thus $`B`$ has the required general linear group membership. Since $`A`$ was arbitrary, the conditions hold cofinally.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L63-L67)

```lean
lemma exists_places_integralOff (T₀ : Finset Eˣ) : ∃ᶠ T in .atTop, T.StarStable ∧
  (∀ t ∈ T₀, ↑t ∈ ratIntegralOff T ∧ ↑t⁻¹ ∈ ratIntegralOff T) ∧ Fact (↑S.gIdele⁻¹ ∈ integralOff T) ∧
  S.latBasis ∈ intGL _ (integralOff T) ∧ (S.N : E)⁻¹ ∈ ratIntegralOff T :=
  (Filter.frequently_atTop.2 fun T ↦ ⟨T ∪ T.image star, by simp, ⟨by aesop⟩⟩).and_eventually
  (by simp [mem_intGL, eventually_mem_integralOff, fact_iff])
```
