---
type: definition
title: "Normalisation of a Galois representation by a character twist"
status: draft
depends_on: [grh_chi_one_inv, grh_padic_iso, grh_aux_pair_2, grh_upsilon_u1, grh_has_weight_to_algebraic, grh_avatar]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "normalisedRep"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "82-82"
  statement_hash: "9418667dc3b0"
  proof_hash: "d011bcae5fb2"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime, $`P`$ a parameter record, $`D`$ admissible data for $`P`$ with CM field $`E`$, and $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$ the [chosen identification](grh_padic_iso.md). Let $`r,n`$ be finite index sets, $`O`$ an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$, and $`R\in\mathrm{Hom}(G_E,\mathrm{GL}_n(\overline{\mathbb Q}_\ell))`$ an $`\ell`$-adic Galois representation. We write $`R^{\mathrm{norm}}_O`$ for the normalised representation: the twist of $`R`$ by the [normalizing character](grh_chi_one_inv.md) $`\chi_{O,\ell}^{-1}`$.

Put $`K=\overline{\mathbb Q}_\ell`$. With the character
```math
\chi_{O,\ell}^{-1}
=\mathrm{av}_\ell\bigl((a_O^{-1})^{\mathrm{alg}}_{-|r|,0}\bigr),
```
the definition is
```math
R^{\mathrm{norm}}_O:\mathrm{Gal}(\overline E/E)\longrightarrow\mathrm{GL}_n(K),
\qquad g\longmapsto\chi_{O,\ell}^{-1}(g)\,R(g).
```
Here $`\chi_{O,\ell}^{-1}(g)\in K^\times`$ acts by scalar multiplication on the invertible matrix $`R(g)`$, $`n`$ is the matrix index set, and $`|r|`$ is the cardinality of $`r`$; the parameter $`-|r|`$ is its negative in $`\mathbb Z`$. The character $`a_O`$ of the auxiliary pair is $`\upsilon_{U(1)}^{\#\varepsilon_O^{-1}(-1)}`$, the power of the [splitting character on the norm-one ideles](grh_upsilon_u1.md) by the number of indices at which the signs $`\varepsilon_O`$ of $`O`$ equal $`-1`$. The inverse $`a_O^{-1}`$ carries its weight, $`\nu^{\mathrm{alg}}_{k,j}`$ is the [algebraic Hecke character attached to a character](grh_has_weight_to_algebraic.md) $`\nu`$ with weight for the integer parameters $`k=-|r|`$ and $`j=0`$, and $`\mathrm{av}_\ell`$ is the $`\ell`$-adic [avatar](grh_avatar.md) of an algebraic Hecke character; these are precisely the constructions in the displayed definition. No continuity or self-duality hypothesis on $`R`$ is imposed by this definition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L82-L82)

```lean
abbrev normalisedRep := twistByChar (m := n) (chiOneInv O) R
```
