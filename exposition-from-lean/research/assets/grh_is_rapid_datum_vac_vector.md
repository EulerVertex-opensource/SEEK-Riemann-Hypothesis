---
type: lemma
title: "All weighted norms of the Fock vacuum are finite"
status: draft
source:
  kind: note
depends_on: [grh_poly_vector_one, grh_weighted_norm_poly_vector_ne_top]
uses_definitions: [grh_is_rapid_datum, grh_fock_space, grh_vac_vector, grh_weighted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isRapidDatum_vacVector"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "55-56"
  statement_hash: "423da2c95c98"
  proof_hash: "b74e26fcfced"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$ be any sign function. In the Fock space $`\mathcal F_\varepsilon`$ on $`\mathbb C^\iota`$, the [vacuum vector](../definitions/grh_vac_vector.md) is the Gaussian $`\varphi^\circ_\varepsilon(y)=\exp\!\bigl(-\tfrac12\sum_{i\in\iota}|y_i|^2\bigr)`$. For every $`N\in\mathbb N`$, its [weighted norm](../definitions/grh_weighted_norm.md) is finite:

```math
\int_{\mathbb C^\iota}(1+\|y\|_\infty)^N\,|\varphi^\circ_\varepsilon(y)|\,d\mu_\iota(y)<\infty.
```

Here $`\mu_\iota`$ is Lebesgue measure divided by $`\pi^{|\iota|}`$, and the integral is the nonnegative Lebesgue integral with values in $`[0,\infty]`$. The supremum norm is zero on the empty coordinate space.

## Proof

The vacuum $`\varphi^\circ_\varepsilon`$ is the polynomial vector of the constant polynomial $`1`$, and a polynomial times a Gaussian has finite moments of every order: $`\int_{\mathbb C^\iota}(1+\|y\|_\infty)^N\exp(-\tfrac12\sum_i|y_i|^2)\,d\mu_\iota(y)<\infty`$, since the integrand is a polynomially bounded function times a Gaussian.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L55-L56)

```lean
lemma isRapidDatum_vacVector : IsRapidDatum (vacVector : fockSpace ε) :=
  polyVector_one.subst (weightedNorm_polyVector_ne_top · 1)
```
