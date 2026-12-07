---
type: lemma
title: "Determinant of a polynomial evaluated at the negative of a matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "det_aeval_neg_eq_prod_roots"
  module: "Lib.GaloisRep.Pseudocharacter.FibreSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Pseudocharacter/FibreSum.lean"
  lines: "57-60"
---

## Statement

Let $`k`$ be an algebraically closed field, $`n`$ a finite index type, $`A \in M_n(k)`$ a square matrix, and $`q \in k[X]`$ a polynomial. Then
```math
\det\bigl(q(-A)\bigr) = \prod_{x \in \mathrm{roots}(\chi_A)} q(-x),
```
where the product runs over the multiset of roots of the characteristic polynomial $`\chi_A`$ of $`A`$, counted with multiplicity.

## Proof

Because $`k`$ is algebraically closed, $`q`$ splits completely into a product of a constant and linear factors $`X - c`$ (generated multiplicatively by constants and linear polynomials). Both sides are multiplicative in $`q`$, so it suffices to check constants and linear factors. For a constant $`q = c`$, $`\det(c I_n) = c^{|n|} = \prod_{x \in \mathrm{roots}(\chi_A)} c`$ since $`\chi_A`$ is monic of degree $`|n|`$ and splits over $`k`$. For a linear factor $`q = X - c`$, $`\det(-A - c I_n) = (-1)^{|n|} \det(c I_n + A)`$ — equivalently, for $`X + c`$ we have $`\det(c I_n - A) = \chi_A(c) = \prod_{x \in \mathrm{roots}(\chi_A)} (c - x)`$, which matches $`\prod_x q(-x)`$ for $`q = X + c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Pseudocharacter/FibreSum.lean#L57-L60)

```lean
lemma det_aeval_neg_eq_prod_roots q : (aeval (-A) q).det = (A.charpoly.roots.map (q.eval <|
  -·)).prod := by refine Submonoid.closure_induction_left ?_ ?_ (splits q) <;> simp_all [or_imp,
  forall_and, ← (splits _).eval_eq_prod_roots_of_monic, charpoly_monic, card_roots_eq_natDegree,
  neg_add_eq_sub, eval_charpoly, algebraMap]
```
