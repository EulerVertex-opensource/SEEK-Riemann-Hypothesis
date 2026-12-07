---
type: lemma
title: "The continuous multilinear product of polynomial vectors is the polynomial vector of the product of renamed polynomials"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_pi_tensor_2, grh_poly_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "piTensor_polyVector"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "172-173"
  statement_hash: "5aa27c4fe43c"
  proof_hash: "a69971b32422"
---

## Statement

Let $`\iota`$ and $`T`$ be finite index sets and $`\varepsilon\colon\iota\to\{\pm1\}`$. Put $`\widetilde\varepsilon(\tau,i)=\varepsilon(i)`$ on $`T\times\iota`$. For each $`\tau\in T`$ let $`P_\tau\in\mathbb C[X_i : i\in\iota]`$. Let $`v_P\in\mathcal F_\varepsilon`$ be the image of $`P`$ under the [polynomial vector map](../definitions/grh_poly_vector.md), the element of the Fock space $`\mathcal F_\varepsilon`$ given by $`x\mapsto P(\zeta_\varepsilon(x))\exp(-|x|^2/2)`$, where $`\zeta_\varepsilon(x)_i`$ is $`\overline{x_i}`$ if $`\varepsilon_i=1`$ and $`x_i`$ otherwise. Let $`(v_\tau)_\tau\mapsto\bigotimes_\tau v_\tau`$ be the [continuous multilinear product map](../definitions/grh_pi_tensor_2.md) $`\mathcal F_\varepsilon^T\to\mathcal F_{\widetilde\varepsilon}`$ sending $`(v_\tau)`$ to $`x\mapsto\prod_\tau v_\tau(x_\tau)`$, where $`x_\tau=(x(\tau,i))_i`$. For $`\tau\in T`$, let $`\sigma_\tau\colon\mathbb C[X_i : i\in\iota]\to\mathbb C[X_{(\tau',i)} : (\tau',i)\in T\times\iota]`$ be the renaming of variables $`X_i\mapsto X_{(\tau,i)}`$. Then

```math
\bigotimes_\tau v_{P_\tau}=v_{\prod_\tau\sigma_\tau P_\tau}\quad\text{in }\mathcal F_{\widetilde\varepsilon}.
```

## Proof

Fock vectors are determined by their values, so compare both sides at $`x\colon T\times\iota\to\mathbb C`$. Since $`\zeta_{\widetilde\varepsilon}(x)(\tau,i)=\zeta_\varepsilon(x_\tau)_i`$, evaluation at a point is a ring homomorphism, and $`(\sigma_\tau P_\tau)(\zeta_{\widetilde\varepsilon}(x))=P_\tau(\zeta_\varepsilon(x_\tau))`$, while $`\exp(-|x|^2/2)=\prod_\tau\exp(-|x_\tau|^2/2)`$, both sides equal $`\prod_\tau P_\tau(\zeta_\varepsilon(x_\tau))\exp(-|x_\tau|^2/2)`$; empty products are $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L172-L173)

```lean
lemma piTensor_polyVector (P : T → _) : piTensor (polyVector ε <| P ·) = ∏ τ,
  rename (τ, ·) (P τ) := by aesop
```
