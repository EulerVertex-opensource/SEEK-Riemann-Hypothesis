---
type: definition
title: "Fixed field of the mod-N cyclotomic character"
status: draft
source:
  kind: note
  location: "Appendix A, item A.209 of the paper"
depends_on: [grh_fixed_field_of, grh_cyclo_gal_group]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "cycloField"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "150-150"
---

## Statement

For each natural number $`N\ne 0`$, $`K_N`$ is the intermediate field of the fixed algebraic closure $`\Omega=\overline{\mathbb Q}`$ over $`\mathbb Q`$ fixed by the kernel of the mod-$`N`$ cyclotomic character.

Precisely, let $`G=\mathrm{Aut}_{\mathbb Q}(\Omega)`$, acting on $`\Omega`$ by evaluation, and let $`\chi_N`$ be the modular cyclotomic character composed with the homomorphism taking each element of $`G`$ to its underlying ring automorphism. Then

```math
K_N
:=\Omega^{\ker\chi_N}
=\{x\in\Omega:\ \forall\sigma\in G,\ \chi_N(\sigma)=1\ \Longrightarrow\ \sigma(x)=x\}
\ \in\mathcal L_{\mathrm{fld}}(\mathbb Q,\Omega).
```

This set carries the field operations inherited from $`\Omega`$ and contains the canonical image of $`\mathbb Q`$, and $`\mathcal L_{\mathrm{fld}}(\mathbb Q,\Omega)`$ denotes the lattice of intermediate fields of $`\Omega/\mathbb Q`$. The symbol $`1`$ denotes the identity in the character's multiplicative target. The parameter $`N`$ ranges over all nonzero natural numbers, including $`N=1`$.

Deeper direct dependencies in the upstream formalization, whose natural-language translations are omitted from the paper (available in full in the companion repository and offline Proof Atlas).

- [Fixed field of a subgroup](grh_fixed_field_of.md)
- [Kernel of the cyclotomic character modulo N](grh_cyclo_gal_group.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L150-L150)

```lean
noncomputable abbrev cycloField := fixedFieldOf (cycloGalGroup N)
```
