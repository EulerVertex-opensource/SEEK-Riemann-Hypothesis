---
type: definition
title: "Staircase weight"
status: draft
depends_on: [grh_fock_dual_pair_std]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "staircaseWeight"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "183-184"
  statement_hash: "07be84d0a431"
  proof_hash: "e2d30d41a9cd"
---

## Statement

Let $`n`$ be a finite index set of cardinality $`N`$, and let $`r`$ be any index set. Given $`s\colon r\to\mathbb Z^\times`$, $`o\colon r\to\mathbb N`$, $`k\colon\mathbb Z^\times\times\mathbb N\to\mathbb N`$, $`\gamma\in\mathbb Z`$, and $`c\in r`$, we write $`w^{\mathrm{st}}_{k,\gamma}(c)`$ (with $`n,s,o`$ fixed) for the integer staircase weight at $`c`$, defined by

```math
w^{\mathrm{st}}_{k,\gamma}(c)
=\gamma+N\mathbf 1_{\{s(c)=-1\}}
-s(c)\sum_{\substack{j\in\mathbb N\\o(c)< j< N}}k(s(c),j).
```

The units $`\mathbb Z^\times`$ are the signs $`\{1,-1\}`$ and are viewed as integers in the formula. The cardinality and the summands are also viewed as integers, and an empty sum is zero. The vacuum term starts at $`\gamma+N`$ and subtracts the number of indices $`i\in n`$ for which $`(-1)s(c)\cdot 1\ne 1`$. This count is $`N`$ when $`s(c)=1`$ and zero when $`s(c)=-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L183-L184)

```lean
/-- The integer γ + n·[s_c = −1] − s_c ∑_{o(c)<j<n} k(s_c, j): the weight at the basis vector c
of a staircase with k(η, j) minors of size j and sign η. -/
def staircaseWeight n [Fintype n] {r} (s o : r → _) (k : _ → ℕ → ℕ) γ c :=
  (std (R := n) 1 s 0 γ).swap.vacuumWeight (s c) - s c * ∑ j ∈ Ioo (o c) (Fintype.card n), k (s c) j
```
