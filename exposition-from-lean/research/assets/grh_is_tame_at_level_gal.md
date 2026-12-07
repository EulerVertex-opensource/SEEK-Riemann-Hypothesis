---
type: lemma
title: "Galois automorphisms are tame at level one with exponent equal to their order"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_tame_at_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isTameAtLevel_gal"
  module: "Lib.GaloisRep.Hilbert90.TameDescent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Hilbert90/TameDescent.lean"
  lines: "30-33"
  statement_hash: "0d3e83467240"
  proof_hash: "268c3097b46f"
---

## Statement

Let $`K`$ and $`L`$ be fields with a $`K`$-algebra structure on $`L`$. Let $`\sigma\in\mathrm{Gal}(L/K)=\mathrm{Aut}_K(L)`$, and assume that $`\mathrm{Gal}(L/K)`$ is finite. Put $`p=\mathrm{ord}(\sigma)`$. Then the underlying ring endomorphism of $`\sigma`$ is [tame](../definitions/grh_is_tame_at_level.md) of order $`p`$ at level $`1`$. Explicitly, $`\sigma(1)=1`$, there exists $`e\in L`$ such that $`1`$ divides $`\left(\sum_{i=0}^{p-1}\sigma^i(e)\right)-1`$ in $`L`$, $`\sigma^p=\mathrm{id}_L`$, and $`p>0`$. Moreover, for every $`i\in\mathbb N`$ with $`0< i< p`$ and every prime ideal $`P`$ of $`L`$, if $`\sigma^i(x)-x\in P`$ for every $`x\in L`$, then $`1\in P`$. Powers of endomorphisms are taken under composition, with zeroth power the identity.

## Proof

At level $`1`$, the conditions $`\sigma(1)=1`$ and the divisibility by $`1`$ (with $`e=0`$) are trivial, and $`\sigma^p=\mathrm{id}_L`$ with $`p>0`$ because $`\mathrm{Gal}(L/K)`$ is finite. The only prime ideal of the field $`L`$ is $`0`$, and for $`0< i< p`$ we have $`\sigma^i\ne\mathrm{id}_L`$, so the hypothesis $`\sigma^i(x)-x\in P`$ for all $`x`$ never holds.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Hilbert90/TameDescent.lean#L30-L33)

```lean
/-- If Gal(L/K) is finite, every K-automorphism σ of the field L is tame (`IsTameAtLevel`) at level
1, with exponent the order of σ. -/
lemma isTameAtLevel_gal {K L} [Field K] [Field L] [Algebra K L] (σ : Gal(L/K)) [Finite Gal(L/K)] :
    @IsTameAtLevel L _ σ (orderOf σ) 1 := by
  simp_all [IsTameAtLevel, ← AlgEquiv.coe_pow, ↓orderOf_pos, eq_bot_of_prime]
  grind +extAll [pow_ne_one_of_lt_orderOf, AlgEquiv.one_apply]
```
