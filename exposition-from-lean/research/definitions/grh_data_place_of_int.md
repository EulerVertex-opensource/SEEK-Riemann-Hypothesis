---
type: definition
title: "Infinite place of E attached to an integer ν"
status: draft
depends_on: [grh_data_phi, grh_parameters_2, grh_data_2, grh_tower_deg, grh_data_e, grh_place_mul_equiv, grh_place_of_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.placeOfInt"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "113-113"
  statement_hash: "8172b9f40269"
  proof_hash: "28aca62311f7"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md), so $`P`$ consists of natural numbers $`N_0`$ and $`d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$ and $`N_0\nmid d+1`$. Let $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$. Let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$, and let $`s`$ be its exponent. Put $`N_1=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md). Let $`E=K(\zeta_{N_1})`$ be the [field attached](grh_data_e.md) to $`D`$, and let $`\Phi=V_E^\infty`$ be its [set of infinite places](grh_data_phi.md). The group $`\Phi`$ is commutative, and the [cyclotomic isomorphism](grh_place_mul_equiv.md) $`\mathrm{cyc}\colon\Phi\xrightarrow{\sim}(\mathbb Z/N_1\mathbb Z)^\times`$ is a group isomorphism, namely the identification of $`\Phi`$ with $`\mathrm{Gal}(E/K)`$ followed by the cyclotomic character.

For an integer $`\nu`$, we write $`\sigma_\nu\in\Phi`$ for the infinite place attached to $`\nu`$. It is the [infinite place](grh_place_of_int.md) $`\mathrm{cyc}^{-1}(\nu)`$ associated to $`\nu`$ at stage $`s`$, which is defined as follows.
- If the image $`\bar\nu`$ of $`\nu`$ in $`\mathbb Z/N_1\mathbb Z`$ is a unit, then $`\sigma_\nu=\mathrm{cyc}^{-1}(\bar\nu)`$. This is the case exactly when $`\gcd(\nu,N_1)=1`$.
- Otherwise $`\sigma_\nu=1`$, the identity element of the group $`\Phi`$.

From $`D`$, only the exponent $`s`$ (and hence $`E`$ and $`\Phi`$) enters the formula. The scales $`\log x`$, $`\log b`$, $`\log x_1`$, the numbers $`m`$ and $`r`$, the thick places, $`g`$, $`\pi_G`$ and their constraints are not used.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L113-L113)

```lean
/-- The infinite place of E named by the class of the integer ν modulo N₁ if ν is prime to N₁,
and the identity place otherwise. -/
abbrev placeOfInt : D.Φ := P.placeOfInt _ j
```
