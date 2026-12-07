---
type: definition
title: "Product of a cyclotomic character power and a Dirichlet character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char, grh_cyc_char_mod]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycPowDirichlet"
  module: "Lib.Cyclotomic.Kolyvagin.Components"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Kolyvagin/Components.lean"
  lines: "17-18"
---

## Statement

Let $`\Omega`$ be a fixed algebraic closure of $`\mathbb{Q}`$.

Let $`O`$ be a commutative $`\mathbb{Z}_\ell`$-algebra for a prime $`\ell`$, let $`N \neq 0`$ and $`e`$ be natural numbers, and let $`\psi : (\mathbb{Z}/N\mathbb{Z})^\times \to O^\times`$ be a Dirichlet character modulo $`N`$ with values in $`O`$. The character $`\mathrm{cycPowDirichlet}(\ell, e, \psi) : \mathrm{Gal}(\Omega/\mathbb{Q}) \to O^\times`$ is the product
```math
g \longmapsto \chi_\ell(g)^e \cdot \psi\bigl(\mathrm{cycCharMod}_\Omega(N)(g)\bigr),
```
where $`\chi_\ell : \mathrm{Gal}(\Omega/\mathbb{Q}) \to O^\times`$ is the $`\ell`$-adic [cyclotomic character](../definitions/grh_cyc_char.md) composed with $`\mathbb{Z}_\ell^\times \to O^\times`$, and $`\mathrm{cycCharMod}_\Omega(N) : \mathrm{Gal}(\Omega/\mathbb{Q}) \to (\mathbb{Z}/N\mathbb{Z})^\times`$ is the [cyclotomic character modulo](../definitions/grh_cyc_char_mod.md) $`N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Kolyvagin/Components.lean#L17-L18)

```lean
noncomputable def cycPowDirichlet :=
  cycCharIn (Γ := Gal(Ω/ℚ)) O Ω l ^ e * ψ.toUnitHom.comp (cycCharMod Ω N)
```
