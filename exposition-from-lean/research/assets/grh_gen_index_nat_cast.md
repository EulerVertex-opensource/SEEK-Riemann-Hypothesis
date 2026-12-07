---
type: lemma
title: "Generalized index of a natural number in the finite adeles of a CM field"
status: draft
source:
  kind: note
depends_on: [lib_product_formula, grh_gen_index_algebra_map, grh_finrank_eq_two_mul_card_infinite_place]
uses_definitions: [grh_gen_index_2, grh_af, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "genIndex_natCast"
  module: "Lib.General.Algebra.LatticeComplement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/LatticeComplement.lean"
  lines: "26-29"
  statement_hash: "84254d33464a"
  proof_hash: "16eacebf7347"
---

## Statement

Let $`E`$ be a CM number field, let $`\mathbb A_{E,f}`$ be its ring of finite adeles, and let $`r=\#\mathrm{Inf}(E)`$ be the number of infinite places of $`E`$. Write $`\mathrm{ind}_{\mathbb A_{E,f}}`$ for the [generalized index](../definitions/grh_gen_index_2.md), the real-valued multiplicative character on $`\mathbb A_{E,f}`$ given on units by the reciprocal of the additive Haar character and on nonunits by $`0`$. For every $`k\in\mathbb N`$,
```math
\mathrm{ind}_{\mathbb A_{E,f}}\bigl(k\text{ viewed in }\mathbb A_{E,f}\bigr)=\bigl((k\text{ viewed in }\mathbb R)^r\bigr)^2.
```

## Proof

The image of $`k`$ in $`\mathbb A_{E,f}`$ is $`\iota(k)`$, the diagonal image of $`k\in E`$. By [the index of a principal finite adele](grh_gen_index_algebra_map.md), which is the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) in the normalization of the generalized index, we get $`\mathrm{ind}_{\mathbb A_{E,f}}(\iota(k))=|\mathrm{N}_{E/\mathbb Q}(k)|=k^{[E:\mathbb Q]}`$. This includes $`k=0`$, where both sides vanish. A CM field is totally imaginary, so each of its $`r`$ infinite places is complex and $`[E:\mathbb Q]=2r`$. Hence the index is $`k^{2r}=(k^r)^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/LatticeComplement.lean#L26-L29)

```lean
lemma genIndex_natCast [NumberField.IsCMField E]
    (k : ℕ) : genIndex (k : 𝔸f E) = (k ^ numInfPlaces E) ^ 2 := by
  simpa [Algebra.norm_natCast, finrank_eq_two_mul_card_infinitePlace, pow_mul'] using
    genIndex_algebraMap (k : E)
```
