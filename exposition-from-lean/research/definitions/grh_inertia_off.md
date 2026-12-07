---
type: definition
title: "Cyclotomic Galois elements in inertia away from a specified set of primes"
status: draft
depends_on: []
uses_definitions: [grh_inertia_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inertiaOff"
  module: "Lib.Cyclotomic.Kolyvagin.Components"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/Components.lean"
  lines: "28-29"
  statement_hash: "b7e44e31f53d"
  proof_hash: "0ac8a4e43f0d"
---

## Statement

Let $`\Omega`$ be a fixed algebraic closure of $`\mathbb Q`$. Let $`N,\ell\in\mathbb N`$ with $`N\ne 0`$, and let $`T`$ be a finite set of natural primes. For each valuation subring $`A`$ of $`\Omega`$, write $`v_A`$ for its associated multiplicative valuation and $`I_A`$ for its inertia subgroup in $`\mathrm{Gal}(\Omega/\mathbb Q)`$. Thus $`I_A`$ consists of the automorphisms $`\sigma`$ that stabilize $`A`$ and satisfy $`v_A(\sigma(x)-x)<1`$ for every $`x\in\Omega`$ with $`v_A(x)\le 1`$.

We write $`I^{(T)}_{N,\ell}`$ for the set of those $`\sigma\in\mathrm{Gal}(\Omega/\mathbb Q)`$ for which there exists a valuation subring $`A`$ of $`\Omega`$ such that

```math
\sigma\in\mathrm{Gal}(\Omega/\mathbb Q(\zeta_N)),\qquad v_A(\ell)=1,\qquad \sigma\in I_A,\qquad \forall r\in T,\ \neg\bigl(v_A(r)<1\bigr).
```

Here $`\mathrm{Gal}(\Omega/\mathbb Q(\zeta_N))`$ is the subgroup fixing the $`N`$-th roots of unity in $`\Omega`$, and $`\ell`$ and each underlying prime number $`r`$ are viewed in $`\Omega`$ via the natural embedding. The parameter $`\ell`$ ranges over all natural numbers. If $`T`$ is empty, the last condition is vacuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/Components.lean#L28-L29)

```lean
/-- The elements of Gal(Ω/ℚ(μ_N)) lying in the inertia group of some place above neither l nor
any prime of T. -/
def inertiaOff (N l : ℕ) [NeZero N] (T : Finset Nat.Primes) := {i | ∃ A, (i ∈ cycloGalGroup N ∧
  A.valuation l = 1 ∧ i ∈ inertiaGroup _ A) ∧ ∀ r ∈ T, ¬A.valuation (r : Ω) < 1}
```
