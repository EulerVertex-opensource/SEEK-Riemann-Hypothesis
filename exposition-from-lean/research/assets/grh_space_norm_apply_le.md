---
type: lemma
title: "Pointwise bound by the norm of the theta functional"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_theta, grh_space_u3f1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.norm_apply_le"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "220-220"
  statement_hash: "8dfe82d64fa8"
  proof_hash: "3d8180048ac3"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and Weil data. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a Hermitian space with a chosen adelic point for $`E`$, $`n`$ and $`s`$, whose Gram matrix is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`\mathbb A_E`$ for the adele ring of $`E`$, $`\mathcal S(V)`$ for the adelic Heisenberg vacuum model with its $`L^1`$ norm, and $`\theta_V\colon\mathcal S(V)\to\mathbb C`$ for the continuous linear theta functional. For every $`x\in\mathbb A_E^n`$ and every $`f\in\mathcal S(V)`$, the complex value $`f(x)`$ in the theta-function realization satisfies
```math
|f(x)|\leq \|\theta_V\|_{\mathrm{op}}\,\|f\|.
```

## Proof

Since $`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)`$ and $`\varrho_V(0)`$ is the identity, $`f(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)f)=\theta_V(\varrho_V(x)f)`$. Hence $`|f(x)|\le\|\theta_V\|_{\mathrm{op}}\,\|\varrho_V(x)f\|=\|\theta_V\|_{\mathrm{op}}\,\|f\|`$, because the Heisenberg operators are isometries.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L220-L220)

```lean
lemma norm_apply_le : ‖f x‖ ≤ ‖V.θ‖ * ‖f‖ := by simpa using V.θ.le_opNorm (V.ϱ x f)
```
