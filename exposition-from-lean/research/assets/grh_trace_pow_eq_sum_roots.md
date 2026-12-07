---
type: lemma
title: "Trace of a matrix power as a sum over characteristic roots"
status: draft
source:
  kind: note
depends_on: [grh_det_aeval_neg_eq_prod_roots]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "trace_pow_eq_sum_roots"
  module: "Lib.GaloisRep.Pseudocharacter.FibreSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Pseudocharacter/FibreSum.lean"
  lines: "62-65"
---

## Statement

Let $`k`$ be an algebraically closed field, $`n`$ a finite index type, $`A \in M_n(k)`$ a square matrix, and $`m \in \mathbb{N}`$. Then
```math
\mathrm{tr}(A^m) = \sum_{x \in \mathrm{roots}(\chi_A)} x^m,
```
where the sum runs over the multiset of roots of the characteristic polynomial $`\chi_A`$ of $`A`$, counted with multiplicity.

## Proof

For every $`t \in k`$, applying the [determinant formula for polynomials](grh_det_aeval_neg_eq_prod_roots.md) of $`-A`$ to $`q(X) = t - (-X)^m`$ gives
```math
\chi_{A^m}(t) = \det(t I_n - A^m) = \prod_{x \in \mathrm{roots}(\chi_A)} (t - x^m).
```
Since $`k`$ is infinite (being algebraically closed), this polynomial identity implies $`\chi_{A^m}(X) = \prod_{x \in \mathrm{roots}(\chi_A)} (X - x^m)`$, so the multiset of roots of $`\chi_{A^m}`$ is $`\{x^m : x \in \mathrm{roots}(\chi_A)\}`$. Since the trace of a matrix over an algebraically closed field equals the sum of the roots of its characteristic polynomial, $`\mathrm{tr}(A^m) = \sum_{x \in \mathrm{roots}(\chi_A)} x^m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Pseudocharacter/FibreSum.lean#L62-L65)

```lean
lemma trace_pow_eq_sum_roots m : (A ^ m).trace = (A.charpoly.roots.map (· ^ m)).sum := by
  rw [trace_eq_sum_roots_charpoly, (charpoly _).funext, roots_multiset_prod_X_sub_C]
  simpa [eval_charpoly, eval_multiset_prod] using!
    (det_aeval_neg_eq_prod_roots A <| C · - (-X) ^ m :)
```
