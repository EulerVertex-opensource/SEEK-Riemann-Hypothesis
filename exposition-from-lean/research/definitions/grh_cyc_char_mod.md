---
type: definition
title: "Cyclotomic character modulo $N$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycCharMod"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "38-39"
---

## Statement

Let $`\Gamma`$ be a group acting by ring automorphisms on a field $`\Omega`$, and let $`N`$ be a nonzero natural number such that $`\Omega`$ contains all $`N`$-th roots of unity (specifically, the group $`\mu_N(\Omega)`$ of $`N`$-th roots of unity in $`\Omega`$ has cardinality $`N`$). The *cyclotomic character modulo $`N`$&#8203;* is the group homomorphism
```math
\mathrm{cycCharMod}_\Omega(N) : \Gamma \longrightarrow (\mathbb{Z}/N\mathbb{Z})^\times
```
obtained by composing the action homomorphism $`\Gamma \to \mathrm{Aut}(\Omega)`$ with the modular cyclotomic character $`\mathrm{Aut}(\Omega) \to (\mathbb{Z}/N\mathbb{Z})^\times`$ recording the action on $`\mu_N(\Omega)`$, so that $`g \cdot \zeta = \zeta^{\mathrm{cycCharMod}_\Omega(N)(g)}`$ for every $`g \in \Gamma`$ and $`\zeta \in \mu_N(\Omega)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L38-L39)

```lean
def cycCharMod N [NeZero N] [HasEnoughRootsOfUnity Ω N] := (modularCyclotomicCharacter
  Ω (HasEnoughRootsOfUnity.natCard_rootsOfUnity Ω N)).comp (MulSemiringAction.toRingAut Γ Ω)
```
