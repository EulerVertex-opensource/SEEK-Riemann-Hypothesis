---
type: definition
title: "The base-field unit homomorphism into the invariant units"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteUnits.ofBase"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "56-57"
  statement_hash: "c5c1c97c3ee5"
  proof_hash: "57675e911fca"
---

## Statement

Let $`\Gamma`$ be a group, let $`K`$ and $`\Omega`$ be fields, and let $`\iota\colon K\to\Omega`$ be the structure map of a $`K`$-algebra structure on $`\Omega`$. Suppose $`\Gamma`$ acts on $`\Omega`$ by ring automorphisms and that its action commutes with the scalar action of $`K`$, so that $`\gamma\cdot(\iota(k)x)=\iota(k)(\gamma\cdot x)`$ for every $`\gamma\in\Gamma`$, $`k\in K`$, and $`x\in\Omega`$. Write both unit groups additively, with zero given by the unit $`1`$ and addition given by multiplication of units. We write

```math
K^\times\hookrightarrow(\Omega^\times)^\Gamma
```

for the following additive group homomorphism. The codomain is the invariant submodule of the $`\mathbb Z`$-linear representation $`\rho_{\Omega^\times}`$ on the unit group induced by the action on $`\Omega^\times`$; its elements are the units fixed by every $`\gamma\in\Gamma`$. The map sends a unit $`a\in K^\times`$ to the unit $`\iota(a)`$, whose inverse is $`\iota(a^{-1})`$, since $`\iota`$ preserves the two inverse identities for $`a`$. For each $`\gamma\in\Gamma`$, scalar compatibility at $`x=1`$ and $`\gamma\cdot 1=1`$ give $`\gamma\cdot\iota(a)=\iota(a)`$, so $`\iota(a)`$ is invariant. The map preserves zero and addition because $`\iota(1)=1`$ and $`\iota(ab)=\iota(a)\iota(b)`$ for all $`a,b\in K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L56-L57)

```lean
/-- The homomorphism from K^× to the Γ-invariants of Ω^× (both written additively) induced by
the map K → Ω. -/
def DiscreteUnits.ofBase [SMulCommClass Γ K Ω] : Additive Kˣ →+ (@unitsRep Γ Ω _ _ _).invariants :=
  .codRestrict (map (algebraMap K Ω)).toAdditive _ fun _ _ ↦ ext (smul_algebraMap ..)
```
