---
type: definition
title: "Value of a unitary Hecke character at the chosen local uniformizer"
status: draft
depends_on: [grh_hecke_char, grh_uniformizer_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HeckeChar.atUnif"
  module: "Lib.ClassField.HeckeCharacter.CharacterDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/CharacterDefs.lean"
  lines: "39-39"
  statement_hash: "cf7719cea42b"
  proof_hash: "127179921a6f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding of $`E`$ inducing that place. Let $`\chi\in\widehat{C}_E`$ be a [unitary Hecke character](grh_hecke_char.md) of $`E`$, meaning a continuous circle-valued homomorphism on the idèle group that is trivial on principal idèles. Let $`w`$ be a finite place of $`E`$, corresponding to a nonzero prime ideal of its ring of integers.

Write $`\varpi_w\in E_w^\times`$ for the [fixed uniformizer](grh_uniformizer_2.md) of the completion $`E_w`$. It is a chosen element of $`E_w`$ whose multiplicative valuation is $`\exp(-1)`$, regarded as a unit. Let $`a_w=[\varpi_w]_w`$ be the finite idèle with component $`\varpi_w`$ at $`w`$ and component $`1`$ at every other finite place. We write $`\chi(\varpi_w)`$ for the complex number

```math
\chi(\varpi_w)=\chi_f(a_w)\in\mathbb C.
```

Here $`\chi_f`$ is the finite part of $`\chi`$: it evaluates $`\chi`$ after adjoining component $`1`$ at every infinite place and views the resulting circle value as an element of $`\mathbb C^\times`$, and $`\chi(\varpi_w)`$ is the underlying complex number of that unit.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/CharacterDefs.lean#L39-L39)

```lean
/-- The value of the Hecke character χ at the local idele given by the chosen uniformiser at the
finite place w. -/
def HeckeChar.atUnif (χ : HeckeChar E) w := (χ.finPart (locIdele w (uniformizer w))).1
```
