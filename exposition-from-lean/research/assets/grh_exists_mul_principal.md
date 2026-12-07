---
type: lemma
title: "A principal cross-product among pairs of prime ideals"
status: draft
source:
  kind: note
  location: "Appendix A, item A.341 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "exists_mul_principal"
  module: "New.Data.DataExist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/DataExist.lean"
  lines: "41-45"
---

## Statement

Let $`K`$ be a number field, let $`\mathcal O_K`$ be its ring of integers, and put $`h=|\mathrm{Cl}(\mathcal O_K)|`$. Let $`I,J:\{0,\ldots,h\}\to\Sigma_f(K)`$ be two indexed families of finite places, identified with their underlying nonzero prime ideals of $`\mathcal O_K`$. Suppose that for every $`i\in\{0,\ldots,h\}`$ the ideal $`I_iJ_i`$ is principal. Then there exist $`i,j\in\{0,\ldots,h\}`$ such that $`i\ne j`$ and $`I_iJ_j`$ is principal. No distinctness of the ideals within either family is assumed.

## Proof

For a finite place $`v`$, write $`c(v)`$ for the class of its underlying nonzero ideal in $`\mathrm{Cl}(\mathcal O_K)`$, as defined by the ideal class map. Since $`\mathcal O_K`$ is a Dedekind domain, the product of two nonzero ideals is nonzero. Multiplicativity of the ideal class map and the characterization of principal ideals as those with trivial ideal class give, for any finite places $`v,w`$,

```math
(vw)\text{ is principal}\quad\Longleftrightarrow\quad c(v)c(w)=1,
```

where $`vw`$ denotes the product of the underlying ideals.

The map $`i\mapsto c(I_i)`$ has a domain of cardinality $`h+1`$ and a codomain of cardinality $`h`$. Thus the pigeonhole principle, applied to these cardinalities, supplies indices $`i\ne j`$ with $`c(I_i)=c(I_j)`$. The hypothesis at index $`j`$ gives $`c(I_j)c(J_j)=1`$. Consequently,

```math
c(I_i)c(J_j)=c(I_j)c(J_j)=1.
```

The equivalence above now shows that $`I_iJ_j`$ is principal, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/DataExist.lean#L41-L45)

```lean
lemma exists_mul_principal {K} [Field K] [NumberField K] {I J : Fin (classNumber K + 1) → FinPlace
  K} (H : ∀ i, ((I i).1 * (J i).1).IsPrincipal) : ∃ i j, i ≠ j ∧ ((I i).1 * (J j).1).IsPrincipal :=
  let c (v : FinPlace K) := mk0 ⟨_, mem_nonZeroDivisors_of_ne_zero v.3⟩
  have e v w : _ ↔ c v * c w = 1 := by rw [← map_mul, mk0_eq_one_iff]
  by simp_all; grind [Fintype.exists_ne_map_eq_of_card_lt (c ∘ I) (card_fin _).ge]
```
