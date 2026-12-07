---
type: lemma
title: "Cover multiplicity is invariant under left translation by the subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cover_multiplicity]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "coverMultiplicity_smul"
  module: "New.Seesaw.IntegralAsCosetSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAsCosetSum.lean"
  lines: "19-21"
  statement_hash: "6c798a8a31ce"
  proof_hash: "906b403b676d"
---

## Statement

Let $`H`$ be a group, let $`S,A,J\le H`$, and let $`T`$ be a finite subset of the left coset space $`H/J=\{hJ:h\in H\}`$. Write $`K=S\cap A`$ as a subgroup of $`S`$, and use the left action $`s\cdot(hJ)=(sh)J`$. For $`t\in H/J`$, let $`\mathrm{mult}_{S,A}(T,t)`$ be the [cover multiplicity](../definitions/grh_cover_multiplicity.md), the natural cardinality of $`\{rK:r\in S,\ r^{-1}\cdot t\in T\}`$, with natural cardinality defined to be zero for an infinite set. Then for every $`p\in S`$ and every $`t\in H/J`$,

```math
\mathrm{mult}_{S,A}(T,p\cdot t)=\mathrm{mult}_{S,A}(T,t).
```

## Proof

Fix $`p\in S`$ and $`t\in H/J`$. For $`u\in H/J`$, write $`C_u=\{rK:r\in S,\ r^{-1}\cdot u\in T\}`$. Left multiplication by $`p`$ defines a bijection of $`S/K`$ sending $`rK`$ to $`(pr)K`$. Indeed, $`(pr)K=p(rK)`$ as subsets of $`S`$, so the map is independent of the representative, and left multiplication by $`p^{-1}`$ is its inverse.

For every $`r\in S`$, the group inverse law and the action law give

```math
(pr)^{-1}\cdot(p\cdot t)=(r^{-1}p^{-1})\cdot(p\cdot t)=r^{-1}\cdot t.
```

Thus every witness $`r`$ for membership in $`C_t`$ gives a witness $`pr`$ for membership in $`C_{p\cdot t}`$. Conversely, if $`s\in S`$ witnesses membership in $`C_{p\cdot t}`$, set $`r=p^{-1}s`$. Then $`s=pr`$, and the same identity gives $`r^{-1}\cdot t=s^{-1}\cdot(p\cdot t)\in T`$. Hence the coset bijection restricts to a bijection from $`C_t`$ onto $`C_{p\cdot t}`$. If these sets are finite, the bijection gives equal cardinalities. If they are infinite, both natural cardinalities are zero. This proves the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAsCosetSum.lean#L19-L21)

```lean
lemma coverMultiplicity_smul (p : S) t : coverMultiplicity S A T (p • t) =
  coverMultiplicity S A T t := by rw [coverMultiplicity, ← ncard_smul_set p⁻¹,
  ← image_smul_comm] <;> simp [coverMultiplicity, ← preimage_smul, mul_smul]
```
