---
type: lemma
title: "Reduction modulo a modulus recovers the matrix from its chosen lift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lift_mod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "reductionK₀_liftMod"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "38-39"
  statement_hash: "a80ba9b1955e"
  proof_hash: "4e78d2111435"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite index set. Let $`\mathfrak m`$ be a nonzero ideal of the ring of integers $`\mathcal O_E`$ such that, for every finite prime $`w`$, $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\bar w`$. Write $`K_0`$ for the stabilizer of the standard integral lattice in the finite adelic unitary group for the identity Hermitian form. Let $`\mathrm{red}_{\mathfrak m}\colon K_0\to\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ be the reduction modulo $`\mathfrak m`$, which applies the chosen ring reduction to each matrix entry. For every $`g\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$, the [chosen lift](../definitions/grh_lift_mod.md) $`\widetilde g\in K_0`$ satisfies

```math
\mathrm{red}_{\mathfrak m}\bigl(\widetilde g\bigr)=g.
```

## Proof

By definition, $`\widetilde g`$ is a chosen witness of the lifting statement for $`g`$, which provides an element of $`K_0`$ with prescribed support whose reduction is $`g`$. The asserted equality is the second property of that witness.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L38-L39)

```lean
@[simp] lemma reductionK₀_liftMod (g : GL n 𝔪.ResRing) : 𝔪.reductionK₀ (liftMod g) =
  g := by grind [liftMod]
```
