---
type: lemma
title: "The quadratic character $\\chi_K$ takes the value $1$ at $2$ when $d \\equiv 7 \\pmod 8$"
status: draft
source:
  kind: note
depends_on: [grh_chi_k_eq_legendre_sym]
uses_definitions: [grh_prime_seven_mod_eight, grh_chi_k_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "QuadField.chiK_two"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "42-43"
---

## Statement

Let $`d`$ be a [prime congruent](../definitions/grh_prime_seven_mod_eight.md) to $`7`$ modulo $`8`$, and let $`p \in \mathbb{N}`$. If $`p = 2`$, then the [quadratic character](../definitions/grh_chi_k_2.md) $`\chi_K`$ modulo $`d`$ satisfies

```math
\chi_K(p) = 1.
```

## Proof

Substituting $`p = 2`$ and applying the [agreement](../assets/grh_chi_k_eq_legendre_sym.md) of $`\chi_K`$ with the Legendre symbol, we have $`\chi_K(2) = \left(\frac{2}{d}\right)`$. By the second supplement to quadratic reciprocity (`legendreSym.at_two`), $`\left(\frac{2}{d}\right) = \chi_8(d)`$, where $`\chi_8(m)=(-1)^{(m^2-1)/8}`$ for odd integers $`m`$. Thus $`\chi_8(d)=1`$ since $`d\equiv 7\pmod 8`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L42-L43)

```lean
lemma QuadField.chiK_two : p = 2 →
  chiK d p = 1 := by grind [chiK_eq_legendreSym, PrimeSevenModEight, at_two, χ₈_nat_eq_if_mod_eight]
```
