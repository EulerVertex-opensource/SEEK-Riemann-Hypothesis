---
type: definition
title: "Finite discrete modules annihilated by n, fixed by Q, with injective shifted action"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.FiniteKilledFixedInj"
  module: "Lib.Adelic.Cartan.ProjectiveModules"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Cartan/ProjectiveModules.lean"
  lines: "31-31"
  statement_hash: "e7979cf6243b"
  proof_hash: "2a58bc69aa04"
---

## Statement

Let $`R`$ be a commutative ring and $`G`$ a group equipped with a topology. Take $`n\in\mathbb N`$, a subgroup $`Q\le G`$, an element $`z\in G`$, and $`m\in\mathbb N`$. Let $`A`$ be a discrete $`G`$-module over $`R`$. Its data consist of an underlying set $`V`$ with an abelian group structure under addition, an $`R`$-module structure, a topology on $`V`$ that is discrete, and a representation $`\rho:G\to\mathrm{End}_R(V)`$, where the endomorphism monoid uses composition. The map $`(g,a)\mapsto\rho(g)(a)`$ from $`G\times V`$ to $`V`$ is jointly continuous for the product topology.

We say that $`A`$ is finite, killed by $`n`$, fixed by $`Q`$, and has $`\rho(z)-m`$ injective, exactly when all four conditions hold:

1. The underlying set $`V`$ is finite.
2. For every $`a\in V`$, $`n\cdot a=0`$, where $`n\cdot a`$ denotes repeated addition.
3. For every $`g\in G`$ with $`g\in Q`$ and every $`a\in V`$, $`\rho(g)(a)=a`$; that is, $`Q`$ acts trivially on $`A`$.
4. The underlying function $`V\to V`$ of the $`R`$-linear endomorphism $`\rho(z)-m\mathrm{id}_V`$ is injective. Here $`m\mathrm{id}_V`$ is the image of the natural number $`m`$ in the endomorphism ring, so the function sends $`a`$ to $`\rho(z)(a)-m\cdot a`$. For $`m=0`$ this is $`\rho(z)`$, and for $`n=0`$ condition 2 is automatic.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Cartan/ProjectiveModules.lean#L31-L31)

```lean
/-- The G-module A is finite, killed by n, fixed by the subgroup Q, and the endomorphism z − m
of A (z in G, m a natural number) is injective. -/
def FiniteKilledFixedInj := Finite A ∧ (∀ a : A, n • a = 0) ∧ A.TrivialOn Q ∧ Injective ⇑(A.ρ z - m)
```
