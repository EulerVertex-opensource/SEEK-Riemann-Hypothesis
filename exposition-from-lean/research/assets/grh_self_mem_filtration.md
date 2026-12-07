---
type: lemma
title: "The generating vector belongs to every stage of the filtration"
status: draft
source:
  kind: note
depends_on: [grh_filtration_mono]
uses_definitions: [grh_filtration]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "GlModule.self_mem_filtration"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "75-75"
  statement_hash: "2fd2e29bf142"
  proof_hash: "06dbc4d0f371"
---

## Statement

Let $`I`$ be a finite index set and $`M`$ a complex vector space. Let $`\rho`$ be a $`\mathfrak{gl}_I(\mathbb C)`$-module structure on $`M`$, given by a complex-linear map from $`I\times I`$ matrices to $`\mathrm{End}_{\mathbb C}(M)`$ that preserves commutators. For every $`\varepsilon\colon I\to\mathbb Z^\times`$, every $`x\in M`$, and every $`s\in\mathbb N`$, one has

```math
x\in M_s,
```

where $`(M_s)_{s\in\mathbb N}`$ is the [filtration](../definitions/grh_filtration.md) of $`(\rho,\varepsilon,x)`$. Here $`M_0`$ is the intersection of all complex subspaces containing $`x`$ and invariant under $`E_{ab}`$ for all $`a,b\in I`$ with $`\varepsilon(a)=\varepsilon(b)`$. The map $`E_{ab}=\rho(e_{ab})`$ is the action of the matrix $`e_{ab}`$, which has a single $`1`$ at $`(a,b)`$ and zeros elsewhere. Each successor stage is the sum of the preceding stage and the images of that stage under $`E_{ab}`$ for all $`a,b\in I`$.

## Proof

Every subspace in the family defining $`M_0`$ contains $`x`$, so $`x\in M_0`$, and $`M_0\subseteq M_s`$ by monotonicity of the filtration.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L75-L75)

```lean
lemma self_mem_filtration : x ∈ ρ.filtration ε x s := filtration_mono bot_le (by simp_all!)
```
