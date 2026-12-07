---
type: lemma
title: "The number of prime ideals dividing $\\pi$ equals the number of infinite places"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_pi_places, grh_mem_pi_places, grh_n_mod_eq_one, grh_pi_mul_star, grh_nonempty_infinite_place_equiv_fin_place]
uses_definitions: [grh_pi_places, grh_data_f, grh_data_pi, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_piPlaces"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "35-38"
  statement_hash: "95d37d778867"
  proof_hash: "891a51acebf6"
---

## Statement

For every [parameter datum](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, let $`E`$ be the associated CM number field and $`\pi\in\mathcal O_E`$ the [chosen algebraic integer](../definitions/grh_data_pi.md). The finite set $`\mathcal P_\pi`$ of nonzero prime ideals of $`\mathcal O_E`$ containing $`\pi`$ (the [finite places dividing](../definitions/grh_pi_places.md) $`\pi`$) has cardinality $`f`$, the [number of infinite places](../definitions/grh_data_f.md) of $`E`$.

## Proof

Let $`s`$ be the exponent of $`D`$ and $`N`$ its chosen prime level. By definition $`N`$ is prime, and by the [congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md), $`N\equiv 1\pmod{N_1(s)d}`$, where $`d`$ is the prime of $`P`$. [The chosen algebraic integer times its conjugate equals the level](grh_pi_mul_star.md): $`\pi\overline\pi=N`$ in $`\mathcal O_E`$, with the bar denoting CM conjugation and $`N`$ viewed in $`\mathcal O_E`$. Thus $`c=1`$ satisfies the two conditions $`\pi\overline\pi=Nc`$ and $`\gcd(N,c)=1`$ of [the correspondence between infinite places and finite places above a split prime](grh_nonempty_infinite_place_equiv_fin_place.md). Applying that correspondence with $`p=N`$ and $`a=\pi`$ gives a bijection from the infinite places of the field $`E`$ attached to $`P`$ at $`s`$ to the finite places whose prime ideals contain both $`\pi`$ and $`N`$.

By the [description of membership](grh_mem_pi_places.md) in $`\mathcal P_\pi`$, a finite place lies in $`\mathcal P_\pi`$ exactly when its prime ideal contains $`\pi`$. Every such ideal also contains $`N`$, since it contains the product $`\pi\overline\pi=N`$. Conversely, an ideal containing both $`\pi`$ and $`N`$ contains $`\pi`$, so its place lies in $`\mathcal P_\pi`$. The identity on the underlying places therefore identifies the target of the bijection with the elements of $`\mathcal P_\pi`$. Taking cardinalities gives $`\lvert \mathcal P_\pi\rvert=f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L35-L38)

```lean
/-- The number of primes w of E dividing π equals f, the number of infinite places of E. -/
lemma card_piPlaces : #D.piPlaces = D.f := by
  simpa [and_iff_left_of_imp (D.isSplitLevel_piPlaces.natCast_mem _), ← mem_piPlaces] using
                (P.nonempty_infinitePlace_equiv_finPlace D.N_modEq_one (a :=
    D.π) ⟨1, by simp [π_mul_star]⟩).some.cardinal_eq.symm
```
