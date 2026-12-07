---
type: lemma
title: "Membership in the submodule of solutions to a set of relations"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_obeying, grh_rel_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_obeying"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "84-84"
  statement_hash: "b4807e9b3c9c"
  proof_hash: "d0d2e764b2b2"
---

## Statement

Let $`O`$ be a commutative ring, let $`\Gamma`$ be a set, let $`n`$ be a finite index set, and let $`B`$ be an $`O`$-module. Write $`B^n`$ for the module of functions $`n\to B`$. Let $`R`$ be any set of finitely supported functions $`f\colon\Gamma\to\mathrm{Mat}_{n\times n}(O)`$, and let $`c\colon\Gamma\to B^n`$. For each such $`f`$, write $`d\mapsto f\cdot d`$ for the [evaluation](../definitions/grh_rel_eval.md), the $`O`$-linear map from functions $`\Gamma\to B^n`$ to $`B^n`$ given by
```math
f\cdot d=\sum_{\gamma\in\mathrm{supp}(f)} f(\gamma)d(\gamma),
```
where matrices act on $`B^n`$ by matrix multiplication using the $`O`$-action on $`B`$. Then $`c`$ belongs to the [submodule](../definitions/grh_obeying.md) $`R^\perp_B`$ of solutions if and only if $`f\cdot c=0`$ in $`B^n`$ for every $`f\in R`$.

## Proof

By definition $`R^\perp_B`$ is the intersection of the kernels of the maps $`d\mapsto f\cdot d`$ for $`f\in R`$, which is the whole module when $`R`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L84-L84)

```lean
lemma mem_obeying : c ∈ obeying R B ↔ ∀ f ∈ R, relEval B f c = 0 := by simp [obeying]
```
