---
type: definition
title: "Rapid decay datum in the mixed Fock model"
status: draft
depends_on: [grh_weighted_norm, grh_fock_space, grh_real_measure]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsRapidDatum"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "40-40"
  statement_hash: "739eead906c6"
  proof_hash: "7d08e067fa08"
uses_definitions: []
---

## Statement

A vector $`v`$ in the Fock space is rapid if all its polynomially weighted $`L^1`$-norms are finite.

**Scope and conventions.** Let $`\iota`$ be a finite set, $`\varepsilon : \iota \to \mathbb{Z}^\times`$ a sign assignment, and $`v \in \mathcal F_\varepsilon`$, the [Fock space](grh_fock_space.md). We regard $`v`$ as a function $`y \mapsto v(y)`$ on $`\mathbb C^\iota`$, with the [normalized measure](grh_real_measure.md) $`\mu_\iota`$. The norm $`\|\cdot\|_e`$ is the extended nonnegative real norm, valued in $`[0,\infty]`$. For $`N \in \mathbb{N}`$ the [weighted norm](grh_weighted_norm.md) is

```math
\|v\|_{(N)} = \int^{-}_{y} (1 + \|y\|_e)^N \, \|v(y)\|_e \, d\mu_\iota(y) \in [0,\infty],
```

where $`\int^-`$ is the lower Lebesgue integral of $`[0,\infty]`$-valued functions.

**Definition.** We say that $`v`$ is rapid if

```math
\forall N \in \mathbb{N},\qquad \|v\|_{(N)} \neq \infty .
```

The quantifier is over all natural numbers $`N`$, and the condition is finiteness of each weighted integral.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L40-L40)

```lean
def IsRapidDatum := ∀ N, weightedNorm N v ≠ ⊤
```
