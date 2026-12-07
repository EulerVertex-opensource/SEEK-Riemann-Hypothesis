---
type: definition
title: "Chosen period for the unit fractional ideal"
status: draft
depends_on: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.Ω₀"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "37-38"
  statement_hash: "b2b8fe8b8f71"
  proof_hash: "b85fda3ca1df"
uses_definitions: [grh_parameters_cm_curve]
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`\mathcal O_K`$ be its ring of integers, embedded in $`\mathbb C`$. Since $`16\mid 18480\mid N_0`$ and $`N_0\mid 2(d+1)`$, we have $`8\mid d+1`$, hence $`d\equiv 7\pmod 8`$.

Apply [the existence of a CM datum whose lattice is a scaling of a given invertible fractional ideal](../assets/grh_exists_lattice_module_eq_scaled_ideal.md) to the identity element of the group of invertible fractional ideals of $`K`$, whose underlying fractional ideal is $`\mathcal O_K`$. This gives

```math
\exists\,C\ \text{a CM datum for } d,\quad \exists u\in\mathbb C^\times,\quad \Lambda_C=u\mathcal O_K
```

as an equality of $`\mathcal O_K`$-submodules of $`\mathbb C`$, where $`\Lambda_C`$ is the period lattice of $`C`$ regarded as an $`\mathcal O_K`$-module and $`u\mathcal O_K=\{ua:a\in\mathcal O_K\}`$. The outer witness in this specialization is the [chosen CM datum](grh_parameters_cm_curve.md) $`C_P`$. For this $`C_P`$, choose a witness $`u\in\mathbb C^\times`$ to $`\Lambda_{C_P}=u\mathcal O_K`$ and denote it by $`\Omega_0(P)`$, or $`\Omega_0`$ when $`P`$ is fixed. It is a unit of $`\mathbb C`$: a nonzero complex number $`\omega`$ together with an inverse $`v`$, with $`\omega v=v\omega=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/PeriodDefs.lean#L37-L38)

```lean
/-- A chosen nonzero complex number with the lattice of 𝓔 equal to Ω₀𝓞_K. -/
noncomputable def Parameters.Ω₀ (P : Parameters) :=
  (@QuadField.exists_latticeModule_eq_scaledIdeal P.d _ 1).choose_spec.choose
```
