---
type: definition
title: "Weighted sample total with a common cardinality sum"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSampleTotal"
  module: "Lib.General.LinearAlgebra.SmoothMatrices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/SmoothMatrices.lean"
  lines: "68-69"
  statement_hash: "77df6cf5dfab"
  proof_hash: "6f84de391600"
---

## Statement

Let $`P`$ and $`A`$ be sets, let $`M(x,y)\subseteq A`$ for every $`x,y\in P`$, let $`F\colon P\to\mathbb C`$, and let $`c,a\in\mathbb C`$. Write $`\#S`$ for the natural-number cardinality of a set $`S`$ if it is finite, and for $`0`$ if it is infinite. In particular, $`\#\varnothing=0`$. We say that $`a`$ is a sample total of $`F`$ for $`M`$ with constant $`c`$ if and only if there exists a single finitely supported weight function $`w\colon P\to\mathbb C`$ such that
```math
a=\sum_{x\in\mathrm{supp}(w)}w(x)F(x)
```
and, for every $`y\in P`$ satisfying
```math
\forall x\in P\;\forall g\in M(x,y),\qquad F(x)\ne 0,
```
one has
```math
\sum_{x\in\mathrm{supp}(w)}w(x)\,\#M(x,y)=c.
```
Here $`\mathrm{supp}(w)=\{x\in P:w(x)\ne 0\}`$, and the natural-number cardinalities in the sum are viewed as complex numbers. The condition on $`y`$ ranges over all $`x\in P`$ and is vacuous at any $`x`$ with $`M(x,y)=\varnothing`$. The support may be empty, in which case both sums are zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/SmoothMatrices.lean#L68-L69)

```lean
/-- a = ∑ w_i F(p_i) for finitely many weighted points p_i, and ∑ w_i #M(p_i, y) = c for every y
such that F(x) ≠ 0 whenever M(x, y) is nonempty. -/
def IsSampleTotal {P A} (M : P → P → Set A) F c a := ∃ w, a = w.lift ℂ ℂ P F ∧
  ∀ y, (∀ x, ∀ g ∈ M x y, F x ≠ 0) → lift ℂ ℂ P (fun x ↦ (M x y).ncard) w = c
```
