---
type: lemma
title: "The volume exponent of the complex level is $s$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_volume_exponent, grh_real_place_sizes, grh_shape_k]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.volumeExponent_eq"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "32-33"
  statement_hash: "0af4d8e900ae"
  proof_hash: "5f7c512f8a63"
---

## Statement

Let $`s\in\mathbb N`$ and let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$ for the identity-form summand $`X_0`$, and a distinguished element $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group of the form with these $`\varrho`$ hyperbolic planes, the identity form on $`X_0`$, and Gram entry $`-1`$ on the remaining line. Let $`I`$ be a finite index set, let $`F\colon G_1\to\mathbb C^I`$ be continuous for the Euclidean norm on $`\mathbb C^I`$, and let $`\rho,b\in\mathbb R`$. Let $`\mathrm{rep}\colon U(\mathbb C^\kappa)\to U(\mathbb C^I)`$ be a homomorphism between the unitary groups of the identity forms, let $`F_0\colon G_1\to\mathbb C^I`$ be continuous, and let $`n\in\mathbb N`$. Assume that $`h`$ witnesses that $`F`$ is a cut Bessel function for $`(\mathrm{rep},\rho,s,b,F_0,n)`$. If $`L_{\mathbb C}`$ is the complex level constructed from the size component of $`h`$, which states that $`(\rho,s,b)`$ satisfies the [real-place size conditions](../definitions/grh_real_place_sizes.md) for $`\mathfrak s`$, then the natural-number [volume exponent](../definitions/grh_volume_exponent.md) $`s_{L_{\mathbb C}}`$ of $`L_{\mathbb C}`$ is $`s`$.

## Proof

Write $`N=\varrho+1`$. By construction, the level $`L_{\mathbb C}`$ has index set $`\iota=\{i\in\kappa:i\ne k_0\}`$ and level parameter $`m=0`$. The disjoint decomposition $`\kappa=\iota\sqcup\{k_0\}`$ gives $`|\iota|+1=|\kappa|`$. The size condition $`k=s+3N+2`$ of the numerical component of $`h`$ gives $`|\kappa|=s+3N+2`$, since $`k`$ is the [cardinality](../definitions/grh_shape_k.md) of $`\kappa`$. Cancelling $`1`$ from $`|\iota|+1=(s+3N+1)+1`$ gives $`|\iota|=s+3N+1`$.

By definition, $`s_{L_{\mathbb C}}`$ is $`|\iota|-(3N+1+m)`$ with subtraction in $`\mathbb N`$, truncated at zero. With $`m=0`$, the subtrahend is $`3N+1`$. The identity $`|\iota|=s+(3N+1)`$ shows that the subtrahend is at most $`|\iota|`$. Hence the natural-number difference is exactly $`s`$, by cancellation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L32-L33)

```lean
lemma volumeExponent_eq : hF.complexLevel.volumeExponent =
  s := by simp [Level.volumeExponent, hF.k_eq]
```
