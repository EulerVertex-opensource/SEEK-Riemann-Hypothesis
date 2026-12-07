---
type: lemma
title: "Roots of a label are roots of unity with bounded Frobenius periods"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsLabel.root_pow_eq_one"
  module: "Lib.GaloisRep.LocalGlobal.TameExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/TameExponent.lean"
  lines: "49-55"
  statement_hash: "be67e64bd7a0"
  proof_hash: "1887815a53d1"
---

## Statement

Let $`E`$ be a number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, and let $`w`$ be a finite place of $`E`$. Write $`k_w`$ for the residue field of the completion $`E_w`$ and $`q_w=|k_w|`$. Let $`K`$ be a field equipped with a $`k_w`$-algebra structure. For $`c\in k_w[X]`$ and $`r\in\mathbb N`$, suppose that $`c`$ is a label of degree $`r`$: it is monic and squarefree, has degree $`r`$, and has nonzero constant coefficient. For every $`x\in K`$ at which $`c`$ evaluates to zero via the given algebra structure, one has

```math
x^{q_w^{r!}-1}=1,
```

and there exists a natural number $`d`$ with $`1\le d\le r`$ such that

```math
x^{q_w^d-1}=1.
```

The exponents are natural numbers. Both powers of $`q_w`$ from which $`1`$ is subtracted are at least $`2`$.

## Proof

Since $`c`$ has nonzero constant coefficient, $`x\ne0`$, and $`x`$ generates an extension $`k_w(x)`$ whose degree $`d`$ is the degree of its minimal polynomial, a factor of $`c`$, so $`1\le d\le r`$. The field $`k_w(x)`$ has $`q_w^d`$ elements, so $`x^{q_w^d-1}=1`$, and since $`d`$ divides $`r!`$, also $`x^{q_w^{r!}-1}=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/TameExponent.lean#L49-L55)

```lean
/-- Let c be a label of degree r over the residue field k_w and x a root of c in K. Then
x^{q_w^{r!} − 1} = 1, and x^{q_w^d − 1} = 1 for some d with 1 ≤ d ≤ r. -/
lemma IsLabel.root_pow_eq_one {c : (ResField w)[X]} {r} (h : IsLabel r c) {x : K} (hx : aeval x c =
    0) : x ^ (w.q ^ (r)! - 1) = 1 ∧ ∃ d ∈ Set.Icc 1 r, x ^ (w.q ^ d - 1) = 1 :=
  have i := minpoly.irreducible ⟨c, h.1, hx⟩
  by grind [card_ResField, aroots_pow_eq_frobenius_orbit i (j := 1) (K := K), aeval_def,
    eval₂_at_zero, map_eq_zero,
    IsLabel, pow_pred_eq_one_iff, root_pow_card_pow_eq_self_iff, minpoly.aeval, dvd_factorial,
    i.natDegree_pos, natDegree_le_natDegree, minpoly.min, one_lt_pow₀ w.one_lt_q]
```
