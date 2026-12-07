---
type: definition
title: "Entry sign with truncated subtraction"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.entrySign"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "289-289"
  statement_hash: "cae1e1ab203d"
  proof_hash: "cae1e1ab203d"
---

## Statement

We write $`\mathrm{sgn}_{o,j}(a)`$ for the entry sign, a function $`\mathbb N\times\mathbb N\times\mathbb N\to\mathbb Z^\times`$, $`(o,j,a)\mapsto\mathrm{sgn}_{o,j}(a)`$, where $`\mathbb N`$ includes zero and $`\mathbb Z^\times=\{1,-1\}`$ is the group of integer units. For $`o,j,a\in\mathbb N`$, its defining equations, in clause order, are

```math
\mathrm{sgn}_{o,j}(a)=
\begin{cases}
-\mathrm{sgn}_{o-1,0}(a), & o\ge 1\text{ and }j=0,\\
(-1)^{o+a+\min(\max(a-o,0),j)}, & o=0\text{ or }j>0.
\end{cases}
```

Here $`\max(a-o,0)`$ expresses truncated natural-number subtraction. When $`j=0`$, the recursion starts at $`\mathrm{sgn}_{0,0}(a)=(-1)^a`$ and changes the sign once at each successor, so $`\mathrm{sgn}_{o,0}(a)=(-1)^{o+a}`$. Thus the power formula in the second clause also gives the value for every triple. Each output unit has the displayed sign as both its integer value and its inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L289-L289)

```lean
/-- The sign (−1)^{o + a + min(a − o, j)} of natural numbers o, j, a, with a − o truncated at
zero. -/
def entrySign : ℕ → ℕ → ℕ → ℤˣ | o + 1, 0, a => -entrySign o 0 a | o, j, a => (-1) ^ (o + a + min (a - o) j)
```
