---
type: lemma
title: "A unit skew difference implies tameness at level $m$ for $p=2$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameAtLevel.of_skew"
  module: "Lib.GaloisRep.Hilbert90.TameDescent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/TameDescent.lean"
  lines: "39-41"
  statement_hash: "2b0368f14484"
  proof_hash: "144d9215dbdb"
---

## Statement

Let $`R`$ be a commutative ring, let $`\sigma\colon R\to R`$ be a unital ring endomorphism, and let $`m,x\in R`$. Suppose $`\sigma^2=\mathrm{id}_R`$, $`x-\sigma(x)`$ is a unit, and $`\sigma(m)=m`$. Then $`\sigma`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`2`$ at level $`m`$. This means that $`\sigma(m)=m`$, there exists $`e\in R`$ such that $`m\mid\bigl(\sum_{i=0}^{1}\sigma^i(e)-1\bigr)`$, $`\sigma^2=\mathrm{id}_R`$, $`0<2`$, and for every natural number $`i`$ with $`0< i<2`$ and every prime ideal $`P\subseteq R`$, the condition $`\sigma^i(y)-y\in P`$ for all $`y\in R`$ implies $`m\in P`$. The powers of $`\sigma`$ are taken under composition.

## Proof

Let $`d=x-\sigma(x)`$. Then $`\sigma(d)=-d`$, so $`\sigma(d^{-1})=-d^{-1}`$, and $`e=xd^{-1}`$ satisfies $`e+\sigma(e)=(x-\sigma(x))d^{-1}=1`$, giving the divisibility condition. For $`i=1`$, a prime ideal containing every $`\sigma(y)-y`$ would contain the unit $`d`$, which is impossible, so the prime-ideal condition holds vacuously.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/TameDescent.lean#L39-L41)

```lean
/-- If a ring endomorphism σ of a commutative ring R has σ² = 1, some x − σ(x) is a unit, and
σ(m) = m, then σ acts tamely at level m with p = 2 (`IsTameAtLevel`). -/
lemma IsTameAtLevel.of_skew (h : σ ^ 2 = 1) (u : IsUnit (x - σ x)) : σ m = m → IsTameAtLevel σ 2
  m := (⟨·, u.exists_right_inv.imp' (x * ·) fun z e ↦ ⟨0, by simp_all [range]; grind [map_one σ]⟩,
  h, by simp, fun 1 _ _ _ H ↦ mem_of_dvd _ (neg_sub x _ ▸ u.neg.dvd) (H x)⟩)
```
