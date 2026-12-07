---
type: lemma
title: "Reciprocity of splitting-character values at conjugate finite places"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_at_unif_zpow]
uses_definitions: [grh_uniformizer_2, grh_at_unif, grh_splitting_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "upsilon_atUnif_mul_star"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "101-103"
  statement_hash: "953a9c08c1f7"
  proof_hash: "ca1297df58df"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Suppose $`E`$ is equipped with a [splitting character](../definitions/grh_splitting_char.md) $`\upsilon`$. Thus $`\upsilon`$ is a continuous circle-valued character of $`\mathbb A_E^\times`$, trivial on the diagonally embedded $`E^\times`$, with $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ for every idele $`x`$. Whenever every finite component of $`x`$ is a local integer unit, it satisfies $`\upsilon(x)=\prod_{\tau}x_\tau/|x_\tau|`$, where $`\tau`$ runs over the infinite places.

For each finite place $`u`$, let $`\varpi_u\in E_u^\times`$ be its [chosen uniformizer](../definitions/grh_uniformizer_2.md) and write $`\upsilon(\varpi_u)`$ for [the value](../definitions/grh_at_unif.md) of $`\upsilon`$ at the chosen uniformizer: the complex value of $`\upsilon`$ on the full idele with component $`\varpi_u`$ at $`u`$ and $`1`$ at every other place. For every finite place $`w`$, writing $`\bar w`$ for its conjugate under CM conjugation, one has

```math
\upsilon(\varpi_w)\,\upsilon(\varpi_{\bar w})=1.
```

## Proof

Let $`x`$ be the idele with component $`\varpi_w`$ at $`w`$ and $`1`$ elsewhere, so $`\upsilon(x)=\upsilon(\varpi_w)`$. Its conjugate $`\bar x`$ has component $`\bar\varpi_w`$ at $`\bar w`$ and $`1`$ elsewhere, and $`\bar\varpi_w`$ is a uniformizer of $`E_{\bar w}`$, hence equals $`\varpi_{\bar w}`$ times a local unit; since $`\upsilon`$ takes the value $`1`$ on ideles whose infinite components are $`1`$ and whose finite components are local units, $`\upsilon(\bar x)=\upsilon(\varpi_{\bar w})`$. Therefore $`\upsilon(\varpi_w)\upsilon(\varpi_{\bar w})=\upsilon(x)\upsilon(\bar x)=\upsilon(x)\upsilon(x)^{-1}=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L101-L103)

```lean
lemma _root_.upsilon_atUnif_mul_star : υ.atUnif w * υ.atUnif (star w) = 1 :=
  have := upsilon_eq_atUnif_zpow (star w) (x := star (locFullIdele w (uniformizer w))); by simp_all
    [υ_star, star_singleAdele, HeckeChar.atUnif, HeckeChar.finPart, locIdele, field]
```
