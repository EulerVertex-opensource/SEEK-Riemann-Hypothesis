---
type: definition
title: "Cayley-chart measure on the unitary group of a Hermitian involution"
status: draft
depends_on: [grh_cayley_density, lib_unitary_group_volume, grh_cayley_denom, grh_cayley_chart, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "haarU"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "47-48"
  statement_hash: "7f3a2faa98bd"
  proof_hash: "44f67917050d"
uses_definitions: []
---

## Statement

Let $`n`$ be a finite index set, let $`d=|n|`$, and let $`J\in M_n(\mathbb C)`$ satisfy $`J^*=J`$ and $`J^2=I`$. Write

```math
U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}.
```

For $`y\in M_n(\mathbb R)`$, let $`\mathrm{sk}(y)`$ be the [skew-Hermitian matrix](grh_skew_of_real.md) of $`y`$, given by $`\mathrm{sk}(y)_{aa}=\mathrm i y_{aa}`$ and, for $`a\ne b`$, by

```math
\mathrm{sk}(y)_{ab}=\frac{(1+\mathrm i)y_{ab}-(1-\mathrm i)y_{ba}}{\sqrt{2}}.
```

Set

```math
B_J(y)=I-\tfrac12 J^{-1}\mathrm{sk}(y),\qquad
\Omega_J=\{y:\det B_J(y)\ne0\},\qquad
\mathrm{vol}U(d)=\prod_{k=0}^{d-1}\frac{2\pi^{k+1}}{k!},
```

so that $`B_J(y)`$ is the [Cayley denominator](grh_cayley_denom.md) and $`\mathrm{vol}U(d)`$ is the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md). The product is $`1`$ when $`d=0`$. Let $`\lambda`$ be product Lebesgue measure on the real matrix entries and define the density

```math
w_J(y)=\max\!\left(\frac{\bigl((|\det J|\,|\det B_J(y)|^2)^d\bigr)^{-1}}{\mathrm{vol}U(d)},0\right)\in[0,\infty],
```

whose numerator is the [Cayley density](grh_cayley_density.md) $`D_J(y)`$. Here the reciprocal at zero is defined to be zero. Let $`\iota_J`$ be the inclusion of $`\Omega_J`$ into the real matrix space. Let $`C_J\colon\Omega_J\to U(J)`$ be the restriction of the [Cayley chart](grh_cayley_chart.md) to $`\Omega_J`$, with matrix value $`C_J(y)=2B_J(y)^{-1}-I`$. We write $`d\mu_J`$ for the measure on $`U(J)`$ defined by

```math
d\mu_J=(C_J)_*\bigl(\iota_J^*(w_J\,d\lambda)\bigr).
```

The pullback along $`\iota_J`$ restricts the measure $`w_J\,d\lambda`$ to $`\Omega_J`$, and the pushforward along $`C_J`$ sends that measure to $`U(J)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L47-L48)

```lean
/-- The image under Cayley's chart of Lebesgue measure with density `cayleyDensity` divided by vol
U(n), on the y with det(`cayleyDenom` J y) ≠ 0; for hermitian involutions J, the compact dual
Haar measure. -/
def haarU := ((volume.withDensity (.ofReal <| cayleyDensity J · / volU (card n))).comap (↑)).map
    ({y | (cayleyDenom J y).det ≠ 0}.domRestrict (cayleyChart J))
```
