---
type: definition
title: "Profinite Ring Predicate"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsProfiniteRing"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "358-359"
  statement_hash: "7f104386cf28"
  proof_hash: "ff80534d38dd"
---

## Statement

Let $`R`$ be a commutative ring. We say that $`R`$ is profinite if for every sequence $`x\colon\mathbb N\to R`$ there exists exactly one $`L\in R`$ such that, for every nonzero $`M\in\mathbb N`$, the divisibility relation

```math
(M\cdot 1_R)\mid x(N)-L
```

holds for $`N`$ eventually along a fixed hyperfilter (a free ultrafilter) $`\mathcal U`$ on $`\mathbb N`$, meaning that the set of indices satisfying the relation belongs to $`\mathcal U`$. Equivalently, for each such $`M`$, the difference $`x(N)-L`$ belongs to the principal ideal $`(M\cdot 1_R)R`$ eventually along $`\mathcal U`$. The nonzero condition is on the natural number $`M`$. If its image in $`R`$ is zero, the corresponding condition is eventual equality $`x(N)=L`$ along the same filter.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L358-L359)

```lean
/-- Every sequence in R has a unique limit along the hyperfilter on ℕ, for the topology given by
the ideals MR, M a nonzero natural number. -/
def IsProfiniteRing R [CommRing R] := ∀ x : ℕ → R, ∃! L, ∀ M ≠ 0, ∀ᶠ N in .hyperfilter ℕ,
  M.cast ∣ x N - L
```
