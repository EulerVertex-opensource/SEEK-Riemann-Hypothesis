---
type: lemma
title: "The Constant Polynomial One Gives the Gaussian Vacuum"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_poly_vector, grh_vac_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "polyVector_one"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "94-94"
  statement_hash: "d12926af34df"
  proof_hash: "b98c6bf57ad6"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ be a choice of signs. In the Fock space $`\mathcal F_\varepsilon`$, the image of the constant polynomial $`1\in\mathbb C[X_i\mid i\in\iota]`$ under the [polynomial vector map](../definitions/grh_poly_vector.md) is the [vacuum vector](../definitions/grh_vac_vector.md):

```math
v_1=\varphi^\circ_\varepsilon.
```

The vacuum vector has underlying function $`x\mapsto \exp(-\tfrac12\sum_{i\in\iota}|x_i|^2)`$ on $`\mathbb C^\iota`$.

## Proof

Both vectors have value $`\varphi^\circ_\infty(x)=\exp(-\tfrac12\sum_{i\in\iota}|x_i|^2)`$ at every $`x\in\mathbb C^\iota`$: for $`v_1`$ because the constant polynomial $`1`$ evaluates to $`1`$, and for $`\varphi^\circ_\varepsilon`$ by definition. Fock vectors are determined by their values.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L94-L94)

```lean
/-- The Fock vector v_1 of the constant polynomial 1 is the Gaussian vacuum exp(−|x|²/2). -/
@[simp] lemma polyVector_one : polyVector ε 1 = vacVector := by aesop
```
