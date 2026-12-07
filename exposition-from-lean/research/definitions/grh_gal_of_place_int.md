---
type: definition
title: "Action of an infinite place’s Galois automorphism on the ring of integers"
status: draft
depends_on: [grh_parameters_e, grh_gal_of_place, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.galOfPlaceInt"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "24-24"
  statement_hash: "6a9e4086a9f5"
  proof_hash: "8ceb4ff50dfa"
uses_definitions: []
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=K(\zeta)`$ be the [cyclotomic extension](grh_parameters_e.md), where $`\zeta`$ is a primitive root of unity of order $`N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ (the [tower degree](grh_tower_deg.md) at $`s`$, with $`\lfloor\log_3 0\rfloor`$ read as $`0`$). Let $`\Phi_s`$ be the set of infinite places of $`E`$, with the group structure used by the [isomorphism](grh_gal_of_place.md) $`v\mapsto\sigma_v`$ from $`\Phi_s`$ to $`\mathrm{Gal}(E/K)`$, under which the place indexed by $`a`$ corresponds to the automorphism sending $`\zeta`$ to $`\zeta^a`$.

For each $`v\in\Phi_s`$, we write $`\sigma_v\colon\mathcal O_E\to\mathcal O_E`$, again, for the unital ring endomorphism given by restriction of $`\sigma_v`$ to $`\mathcal O_E`$. Explicitly, for the inclusion $`\iota\colon\mathcal O_E\hookrightarrow E`$ and every $`x\in\mathcal O_E`$,

```math
\iota\bigl(\sigma_v(x)\bigr)=\sigma_v\bigl(\iota(x)\bigr).
```

The right-hand side is integral over $`\mathbb Z`$ because $`\sigma_v`$ fixes the coefficients of every monic polynomial in $`\mathbb Z[T]`$. The restriction preserves $`0`$, $`1`$, addition, and multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L24-L24)

```lean
/-- The ring endomorphism of 𝓞_E given by the element σ_v of Gal(E/K) attached to the infinite
place v. -/
noncomputable def galOfPlaceInt v := MulSemiringAction.toRingHom _ (𝓞 (P.E s)) (P.galOfPlace s v)
```
