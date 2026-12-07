---
type: definition
title: "Multiplicative character from a chosen exponent"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaChar"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "34-34"
  statement_hash: "2ecebf0042b0"
  proof_hash: "8a5f44735431"
---

## Statement

Let $`K`$ be a field, let $`T`$ be a complex-valued multiplicative character of $`K`$, and let $`Q\in\mathbb N`$. Such a character is a map $`K\to\mathbb C`$ that preserves multiplication, sends $`1`$ to $`1`$, and vanishes on nonunits, which in a field means it sends $`0`$ to $`0`$.

For each $`x\in K`$, we write $`\theta_x`$ for the multiplicative character defined by

```math
\zeta_Q=\exp\!\left(\frac{2\pi i}{\max(Q-1,0)}\right),\qquad
 a_x=\varepsilon\bigl(a\in\mathbb N\mid T(x)=\zeta_Q^a\bigr),\qquad
 \theta_x=T^{a_x}.
```

The denominator is the truncated subtraction $`\max(Q-1,0)`$ in $`\mathbb N`$, viewed in $`\mathbb C`$. Complex division by zero is defined to be zero, so $`\zeta_Q=1`$ for $`Q=0`$ or $`Q=1`$. The choice operator $`\varepsilon`$ selects a natural number satisfying the displayed predicate if one exists and returns an unspecified natural number otherwise.

The power $`T^{a_x}`$ is taken in the monoid of multiplicative characters. Thus $`\theta_x(y)=T(y)^{a_x}`$ for $`y\in K^\times`$, and $`\theta_x(0)=0`$. In particular, if $`a_x=0`$, then $`\theta_x`$ is the character that is $`1`$ on $`K^\times`$ and $`0`$ at $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L34-L34)

```lean
/-- The character θ_x = T^a of K, where a is a chosen natural number with T(x) =
exp(2πi/(Q−1))^a. -/
def thetaChar x := T ^ epsilon (T x = .exp (2 * π * .I / (Q - 1 :)) ^ ·)
```
