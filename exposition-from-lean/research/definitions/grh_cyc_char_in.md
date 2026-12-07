---
type: definition
title: "The $\\ell$-adic cyclotomic character with values in the units of an algebra"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycCharIn"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "137-137"
---

## Statement

Let $`\Gamma`$ act on a field $`\Omega`$ by ring automorphisms, let $`\ell`$ be a prime number, and let $`O`$ be a commutative $`\mathbb{Z}_\ell`$-algebra. The $`\ell`$-adic cyclotomic character $`\chi_{\ell,O}\colon\Gamma\to O^\times`$ is the composition of the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) $`\mathrm{cycChar}_\ell \colon \Gamma \to \mathbb{Z}_\ell^\times`$ with the induced homomorphism on units $`\mathbb{Z}_\ell^\times \to O^\times`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L137-L137)

```lean
abbrev cycCharIn := (map (algebraMap _ O).1).comp (cycChar (Γ := Γ) Ω l)
```
