---
type: definition
title: "Chosen bijection from infinite places to selected finite places"
status: draft
depends_on: [grh_data_phi, grh_chosen_place, grh_parameters_2, grh_data_2, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chosenEquiv"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "18-19"
  statement_hash: "e2b8a59f5e9b"
  proof_hash: "291ffb1e55b6"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P`$, each [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and each $`i\in\{0,1\}`$, let $`s`$ be the exponent of $`D`$, $`d`$ the prime of $`P`$, $`K=K(P)`$ the [imaginary quadratic field](grh_parameters_k.md) of $`P`$, and $`E=K(\zeta)`$ with $`\zeta`$ a primitive root of unity of order $`N_1=N_1(P,s)`$. Write $`g_i`$ for the $`i`$-th level prime of $`D`$, and let $`a=\overline{\pi_G}\in\mathcal O_E`$ be the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G\in\mathcal O_K`$ under the canonical map $`\mathcal O_K\to\mathcal O_E`$. Let $`\Phi`$ be the [set of infinite places](grh_data_phi.md) of $`E`$. We write $`v\mapsto\mathfrak p_{i,v}`$ for the bijection, with its inverse, of the form

```math
\Phi\xrightarrow{\sim}\{\mathfrak p\subseteq\mathcal O_E\mid \mathfrak p\text{ is a nonzero prime ideal},\ a\in\mathfrak p,\ g_i\cdot 1_{\mathcal O_E}\in\mathfrak p\},\qquad v\longmapsto\mathfrak p_{i,v},
```

whose image is the set of [chosen finite places above](grh_chosen_place.md) $`g_i`$.

It is a fixed choice among these bijections; that such a bijection exists is [the existence of a bijection between the infinite places and the finite places containing](../assets/grh_nonempty_infinite_place_equiv_fin_place.md) $`a`$ and a prime $`p`$, applied with the natural prime $`p=g_i`$, the congruence $`g_i\equiv 1\pmod{N_1d}`$ satisfied by the level primes, and the [coprime cofactor](../assets/grh_exists_cofactor.md): there is a $`c\in\mathbb N`$ with $`a\overline a=(g_i\cdot 1_{\mathcal O_E})(c\cdot 1_{\mathcal O_E})`$ and $`\gcd(g_i,c)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L18-L19)

```lean
/-- A chosen bijection from the infinite places of E to the chosen places above g_i. -/
def chosenEquiv : D.Φ ≃ D.ChosenPlace i :=
  (Parameters.nonempty_infinitePlace_equiv_finPlace (g_modEq_one ..) D.exists_cofactor).some
```
