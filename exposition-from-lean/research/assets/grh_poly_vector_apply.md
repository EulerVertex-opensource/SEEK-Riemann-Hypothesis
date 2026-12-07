---
type: lemma
title: "Pointwise evaluation of a polynomial Fock vector"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_poly_vector, grh_hol_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "polyVector_apply"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "90-91"
  statement_hash: "d239a44b88d4"
  proof_hash: "3825546115d9"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$. For every multivariate polynomial $`P\in\mathbb C[X_i\mid i\in\iota]`$ and every $`x\in\mathbb C^\iota`$, the underlying function of the Fock-space vector $`v_P\in\mathcal F_\varepsilon`$ given by the [polynomial vector map](../definitions/grh_poly_vector.md) has value
```math
v_P(x)=P\bigl(\zeta_\varepsilon(x)\bigr)\exp\!\left(-\frac12\sum_{i\in\iota}|x_i|^2\right),
```
where $`P(\zeta_\varepsilon(x))`$ denotes substitution of $`\zeta_\varepsilon(x)_i`$ for $`X_i`$. Here $`\zeta_\varepsilon(x)_i=\overline{x_i}`$ if $`\varepsilon_i=1`$ and $`\zeta_\varepsilon(x)_i=x_i`$ if $`\varepsilon_i=-1`$.

## Proof

This holds by definition: $`v_P`$ is the function $`x\mapsto P(\zeta_\varepsilon(x))\varphi^\circ_\infty(x)`$, where $`\zeta_\varepsilon`$ is the [holomorphic coordinate map](../definitions/grh_hol_coord.md) with the stated coordinates, and the Gaussian vacuum is $`\varphi^\circ_\infty(x)=\exp(-\tfrac12\sum_{i\in\iota}\overline{x_i}x_i)`$ with $`\overline{x_i}x_i=|x_i|^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L90-L91)

```lean
@[simp] lemma polyVector_apply P x : polyVector ε P x =
  MvPolynomial.eval (holCoord ε x) P * realVac x := rfl
```
