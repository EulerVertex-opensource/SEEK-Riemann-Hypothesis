---
type: lemma
title: "The lower Lie part lies in the unitary Lie algebra"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lower_lie_part, grh_lower_mask, grh_entry_mask]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lowerLiePart_mem_unitaryLie"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "30-31"
  statement_hash: "85ca345c5656"
  proof_hash: "827527234851"
---

## Statement

Let $`I`$ be a finite index set. For every pair of functions $`\varepsilon,\varepsilon'\colon I\to\mathbb Z^\times=\{\pm1\}`$, every function $`o\colon I\to\mathbb Z`$, every $`c\in\mathbb C`$, and every $`Z\in\mathbb C^{I\times I}`$, let $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)_{i\in I}`$ be the diagonal matrix of signs and define
```math
N_{ij}=\mathbf 1_{\{o(j)< o(i),\;\varepsilon'(i)=\varepsilon'(j)\}}Z_{ij}+c\,\mathbf 1_{\{i=j\}}Z_{ij}\qquad(i,j\in I).
```
Then the [lower Lie part](../definitions/grh_lower_lie_part.md) $`X=L_{\varepsilon,\varepsilon',o,c}(Z)=N-J_\varepsilon N^*J_\varepsilon`$ belongs to the real subspace $`\mathfrak u(J_\varepsilon)=\{Y\in\mathbb C^{I\times I}:Y^*J_\varepsilon+J_\varepsilon Y=0\}`$ (see infinitesimal isometries), where $`*`$ denotes conjugate transpose.

## Proof

Since $`J_\varepsilon`$ is real diagonal with $`J_\varepsilon^*=J_\varepsilon`$ and $`J_\varepsilon^2=I`$, we have $`X^*=N^*-J_\varepsilon NJ_\varepsilon`$, so
```math
X^*J_\varepsilon+J_\varepsilon X=N^*J_\varepsilon-J_\varepsilon N+J_\varepsilon N-N^*J_\varepsilon=0.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean#L30-L31)

```lean
lemma lowerLiePart_mem_unitaryLie c Z : lowerLiePart ε ε' o c Z ∈ unitaryLie (signMatrix ε) :=
  ext (by simp [lowerLiePart, signMatrix]; ring; norm_cast; simp)
```
