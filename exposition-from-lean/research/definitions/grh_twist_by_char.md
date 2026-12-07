---
type: definition
title: "Twist of a matrix representation by a character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "twistByChar"
  module: "Lib.GaloisRep.Pseudocharacter.FibreSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Pseudocharacter/FibreSum.lean"
  lines: "24-25"
---

## Statement

Let $`k`$ be a field, $`G`$ a group, and $`m`$ a finite index type. Given a character $`\mu : G \to k^\times`$ and a matrix representation $`R : G \to \mathrm{GL}_m(k)`$, the *twisted representation* $`\mathrm{twistByChar}(\mu, R) : G \to \mathrm{GL}_m(k)`$ is the group homomorphism
```math
g \longmapsto \mu(g) \cdot R(g).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Pseudocharacter/FibreSum.lean#L24-L25)

```lean
noncomputable abbrev twistByChar := MonoidHom.mk' (fun g ↦ μ g • R g) (by aesop (add simp
        smul_mul_smul))
```
