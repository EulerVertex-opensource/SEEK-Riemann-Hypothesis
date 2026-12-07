---
type: definition
title: "Damped power function r^k · min(1,r)^6"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "dampedPower"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "68-68"
  statement_hash: "614d8493b592"
  proof_hash: "ca1cd3cb6944"
---

## Statement

For $`k\in\mathbb N`$ and $`r\in\mathbb R`$, we write $`r^k\min(1,r)^6`$ for the damped power: the $`k`$-th power of the real number $`r`$ multiplied by the sixth power of $`\min(1,r)`$.

**Scope and conventions.** Here $`k\in\mathbb{N}`$ and $`r\in\mathbb{R}`$, and both powers are powers with natural-number exponents; the exponent $`6`$ is a natural number. The expression is read as $`r^k\cdot(\min(1,r))^6`$. No positivity assumption is made on $`r`$. For $`r\le 0`$ the value is still $`r^k\,r^6`$.

```math
r^k\min(1,r)^6 \;=\; r^{k}\cdot\bigl(\min(1,r)\bigr)^{6}.
```

Explicitly, the value is $`r^{k}`$ for $`r\ge 1`$. For $`r<1`$ the value is $`r^{k+6}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L68-L68)

```lean
def dampedPower k (r : ℝ) := r ^ k * min 1 r ^ 6
```
