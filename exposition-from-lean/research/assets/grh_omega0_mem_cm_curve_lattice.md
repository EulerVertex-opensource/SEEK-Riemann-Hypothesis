---
type: lemma
title: "The chosen CM period belongs to the period lattice"
status: draft
source:
  kind: note
depends_on: [grh_lattice_module_cm_curve]
uses_definitions: [grh_parameters_2, grh_parameters_cm_curve, grh_parameters_omega_0, grh_scaled_ideal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.omega₀_mem_cmCurve_lattice"
  module: "New.Curve.FrameSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FrameSections.lean"
  lines: "76-77"
  statement_hash: "92ce1fb3cfb1"
  proof_hash: "1920e025f00c"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), with natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Write $`C_P`$ for the [chosen CM datum](../definitions/grh_parameters_cm_curve.md) and $`\Omega_0=\Omega_0(P)`$ for the [chosen complex unit](../definitions/grh_parameters_omega_0.md), viewed as a complex number. Then $`\Omega_0\in\Lambda_{C_P}`$, the period lattice of $`C_P`$.

## Proof

Set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`\mathcal O_K`$ be its ring of integers. The conditions on $`P`$ make $`d`$ a prime congruent to $`7`$ modulo $`8`$, so the period lattice $`\Lambda_{C_P}`$ can be regarded as an $`\mathcal O_K`$-submodule on the same underlying set. By [the computation of the period lattice of the chosen CM datum](grh_lattice_module_cm_curve.md), this submodule is the [scaled fractional ideal](../definitions/grh_scaled_ideal.md) $`\Omega_0\,(1)`$, where $`(1)`$ is the unit fractional ideal. By the description of membership in a scaled fractional ideal, membership of $`\Omega_0`$ in that submodule is equivalent to the existence of an element $`y`$ in the unit fractional ideal with $`\Omega_0 y=\Omega_0`$, using the inclusion $`K\subseteq\mathbb C`$ for the product. The unit fractional ideal is $`\mathcal O_K`$ viewed inside $`K`$, so it contains $`y=1`$, which satisfies the equality. Since the submodule has underlying set $`\Lambda_{C_P}`$, this gives $`\Omega_0\in\Lambda_{C_P}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/FrameSections.lean#L76-L77)

```lean
/-- The period Ω₀ lies in the lattice of the CM datum 𝓔 (`Parameters.cmCurve`). -/
lemma Parameters.omega₀_mem_cmCurve_lattice : ↑P.Ω₀ ∈ P.cmCurve.Λ :=
  (latticeModule_cmCurve ▸ QuadField.mem_scaledIdeal).2 (by simp)
```
