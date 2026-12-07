---
type: definition
title: "Infinite places with trivial class modulo $N_0$"
status: draft
depends_on: [grh_data_phi, grh_parameters_2, grh_data_2, grh_place_mul_equiv, grh_gal_of_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.tops"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "127-127"
  statement_hash: "a9a23fb1fdfd"
  proof_hash: "5bbcb6069aac"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) for $`P`$. Write $`N_0`$ and $`d`$ for the two natural numbers of $`P`$ and $`s`$ for the exponent of $`D`$, and set $`N_1=N_0\,3^{\ell_3(s)+5}2^s`$, where $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s>0`$ and $`\ell_3(0)=0`$. Let $`E=K(\zeta)`$, where $`K=\mathbb Q(i\sqrt d)`$ and $`\zeta`$ is a primitive $`N_1`$-th root of unity. Write $`\Phi`$ for the [set of infinite places](grh_data_phi.md) of $`E`$.

Let $`\mathrm{cyc}\colon\Phi\to(\mathbb Z/N_1\mathbb Z)^\times`$ be the [cyclotomic identification](grh_place_mul_equiv.md), obtained by identifying each place $`v`$ with the automorphism $`\sigma_v\in\mathrm{Gal}(E/K)`$ via the [isomorphism from infinite places to the Galois group](grh_gal_of_place.md) and then applying the cyclotomic character. Since $`N_0\mid N_1`$, reduction modulo $`N_0`$ induces a homomorphism $`\rho\colon(\mathbb Z/N_1\mathbb Z)^\times\to(\mathbb Z/N_0\mathbb Z)^\times`$. We write $`\mathrm{Tops}`$ for the finite subset of tops of $`D`$,

```math
\mathrm{Tops}=\{\tau\in\Phi\mid \rho(\mathrm{cyc}(\tau))=1\},
```

where $`1`$ is the identity in $`(\mathbb Z/N_0\mathbb Z)^\times`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L127-L127)

```lean
/-- The tops: the infinite places of E whose class in (ℤ/N₁)^× is congruent to 1 modulo N₀. -/
def tops : Finset D.Φ := {τ | P.placeClass (P.N₀.dvd_mul_right _) τ = 1}
```
