---
type: lemma
title: "Invariance of a coset representative sum under left translation"
status: draft
source:
  kind: note
  location: "Appendix A, item A.198 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "sum_out_mul"
  module: "Lib.PadicHodge.Crystalline.NonUnitalUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/NonUnitalUnits.lean"
  lines: "14-17"
---

## Statement

Let $`G`$ be a group, let $`B`$ be an additive commutative monoid, and let $`H`$ be a subgroup of $`G`$ such that the set $`G/H`$ of left cosets is finite. For each coset $`q`$, write $`r(q)\in G`$ for its chosen representative. Let $`f:G\to B`$ satisfy $`f(xy)=f(x)`$ for every $`x\in G`$ and every $`y\in H`$. Then, for every $`a\in G`$,

```math
\sum_{q\in G/H} f\bigl(a r(q)\bigr)=\sum_{q\in G/H} f\bigl(r(q)\bigr).
```

## Proof

Fix $`a\in G`$. Left multiplication induces a permutation $`T_a:G/H\to G/H`$, given by $`T_a(gH)=(ag)H`$. This is well defined because replacing $`g`$ by $`gh`$ with $`h\in H`$ leaves $`(ag)H`$ unchanged. Its inverse is $`T_{a^{-1}}`$.

For each $`q\in G/H`$, the coset $`T_a(q)`$ is represented by $`a r(q)`$. The chosen representative of this coset is thus obtained by right multiplication by some $`h_q\in H`$, so that

```math
r(T_a(q))=(a r(q))h_q.
```

The assumed right $`H`$-invariance of $`f`$, applied with $`x=a r(q)`$ and $`y=h_q`$, therefore yields

```math
f(r(T_a(q)))=f((a r(q))h_q)=f(a r(q)).
```

Summing these equalities and reindexing the finite sum by the permutation $`T_a`$ gives

```math
\sum_{q\in G/H}f(a r(q))
=\sum_{q\in G/H}f(r(T_a(q)))
=\sum_{q\in G/H}f(r(q)).
```

The reindexing is valid in any additive commutative monoid because a permutation changes only the order of summation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/NonUnitalUnits.lean#L14-L17)

```lean
lemma sum_out_mul {G B} [Group G] [AddCommMonoid B] (H : Subgroup G) [Fintype (G ⧸ H)]
    (f : G → B) (hf : ∀ᵉ (x) (y ∈ H), f (x * y) = f x) a : ∑ q : G ⧸ H, f (a * q.out) = ∑ q : G ⧸ H,
    f q.out := Fintype.sum_equiv (MulAction.toPerm a) _ _
    (a • ·.out |> QuotientGroup.mk_out_eq_mul H |>.rec (by aesop (erase smul_eq_mul)))
```
