---
type: lemma
title: "The period lattice of the chosen CM datum"
status: draft
source:
  kind: note
depends_on: [grh_exists_lattice_module_eq_scaled_ideal]
uses_definitions: [grh_scaled_ideal, grh_parameters_omega_0, grh_parameters_cm_curve, grh_parameters_2, grh_cm_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.latticeModule_cmCurve"
  module: "New.Curve.FrameSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FrameSections.lean"
  lines: "72-73"
  statement_hash: "570ea28b4c33"
  proof_hash: "2ff725cc230a"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), where $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`\mathcal O_K`$ be its ring of integers. Write $`C_P`$ for the [chosen CM datum](../definitions/grh_parameters_cm_curve.md) and $`\Omega_0=\Omega_0(P)\in\mathbb C^\times`$ for its [chosen scaling factor](../definitions/grh_parameters_omega_0.md). Then the period lattice $`\Lambda_{C_P}`$, regarded as an $`\mathcal O_K`$-submodule of $`\mathbb C`$, satisfies
```math
\Lambda_{C_P}=\Omega_0\mathcal O_K=\{\Omega_0 a:a\in\mathcal O_K\}.
```

## Proof

The conditions on $`P`$ give $`d\equiv 7\pmod 8`$, so [the existence of a CM datum whose lattice is a scaling of a given invertible fractional ideal](grh_exists_lattice_module_eq_scaled_ideal.md) applies. Write $`(1)`$ for the unit fractional ideal and apply that theorem to it. It gives a [CM datum](../definitions/grh_cm_lattice.md) $`C'`$ for $`d`$ and an element $`u\in\mathbb C^\times`$ with
```math
\Lambda_{C'}=u\,(1),
```
where $`u\,\mathfrak a`$ denotes the [scaled fractional ideal](../definitions/grh_scaled_ideal.md). The definition of $`C_P`$ selects the first witness from this very existence statement. For the selected datum, the statement then gives the existence of a scaling factor. The definition of $`\Omega_0`$ selects the witness from this second existential statement, and its defining property yields
```math
\Lambda_{C_P}=\Omega_0\,(1).
```
Here $`\Lambda_{C_P}`$ is regarded as an $`\mathcal O_K`$-module, and its underlying set is the period lattice $`\Lambda_{C_P}`$. The fractional ideal $`(1)`$ is $`\mathcal O_K`$ inside $`K`$. In the scaled ideal $`\Omega_0\,(1)`$, it is mapped into $`\mathbb C`$ by the inclusion $`K\hookrightarrow\mathbb C`$ and multiplied, as a submodule, by the $`\mathcal O_K`$-span of $`\Omega_0`$. Every element of that product is a finite sum of terms $`(b\Omega_0)a`$ with $`a,b\in\mathcal O_K`$, hence belongs to $`\Omega_0\mathcal O_K`$. Conversely, each $`\Omega_0 a`$ is the product of $`\Omega_0`$ in the span and $`a`$ in the image of the unit ideal. This identifies the right-hand submodule with $`\Omega_0\mathcal O_K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/FrameSections.lean#L72-L73)

```lean
lemma Parameters.latticeModule_cmCurve : P.cmCurve.latticeModule =
  QuadField.scaledIdeal _ (P.Ω₀, 1) := by grind [Ω₀, cmCurve]
```
