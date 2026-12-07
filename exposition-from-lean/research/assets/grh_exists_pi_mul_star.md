---
type: lemma
title: "The level prime is a norm from the CM field"
status: draft
source:
  kind: note
depends_on: [grh_n_mod_eq_one, grh_exists_i_c0]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_cyclo_conductor]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.exists_pi_mul_star"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "173-175"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with [attached CM field](../definitions/grh_data_e.md) $`E`$ and [chosen prime level](../definitions/grh_data_n_2.md) $`N`$. Then there is $`\pi\in\mathcal O_E`$ with

```math
\pi\,\overline\pi=N\qquad\text{in }\mathcal O_E,
```

where the bar denotes complex conjugation.

## Proof

By [the congruence of the level](grh_n_mod_eq_one.md), $`N\equiv1\pmod{N_1d}`$, where $`N_1d`$ is the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md). Since $`18480\mid N_0\mid N_1d`$ and $`4\mid18480`$, we get $`N\equiv1\pmod 4`$. As $`N`$ is prime, Fermat's two-square theorem gives $`a,b\in\mathbb N`$ with $`N=a^2+b^2`$. The field $`E`$ contains a primitive $`N_1`$th root of unity, and $`5040=2^4\cdot3^2\cdot5\cdot7`$ divides $`N_1=N_0\,3^{\ell_3(s)+5}2^s`$, so $`E`$ is stably unramified. Hence [the existence](grh_exists_i_c0.md) of $`i`$ and $`\omega`$ gives $`i\in\mathcal O_E`$ with $`i^2=-1`$ and $`\overline i=-i`$. Put $`\pi=a+bi\in\mathcal O_E`$. Then $`\overline\pi=a-bi`$ and $`\pi\overline\pi=a^2-b^2i^2=a^2+b^2=N`$.

## Formalization

```lean
lemma exists_pi_mul_star : ∃ π : 𝓞 D.E, π * star π = D.N :=
```
