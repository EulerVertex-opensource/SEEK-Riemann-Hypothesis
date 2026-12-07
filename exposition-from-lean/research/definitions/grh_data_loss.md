---
type: definition
title: "Allowed loss at a natural-number index"
status: draft
depends_on: [grh_data_f, grh_data_a, grh_is_short_prime]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.loss"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "39-39"
  statement_hash: "3bc811abe7c6"
  proof_hash: "3158490db2a7"
---

## Statement

For any parameters $`P`$, admissible data $`D\in\mathrm{Data}(P)`$, and $`p\in\mathbb N`$, let $`m`$ be the natural-number modulus of $`D`$ (its number of theta lifts) and $`L=\log b`$ the stored logarithm of the scale $`b=\exp(L)`$. Let $`f`$ be the [number of infinite places](grh_data_f.md) of the cyclotomic field $`E`$ attached to $`D`$ over $`K=\mathbb Q(i\sqrt{d})`$, where $`d`$ is the prime of $`P`$. With $`x=\exp(\log x)`$ and $`N=N_1(s)`$, where $`s`$ is the exponent of $`D`$, the natural number $`a`$ [↗](grh_data_a.md) is $`N\lceil xb/N\rceil_{\mathbb N}`$, where the natural ceiling is the ordinary ceiling truncated below at zero.

We write $`\mathrm{loss}_D(p)`$ for the real-valued loss at $`p`$:

```math
\mathrm{loss}_D(p)=fL^2\left(\frac{a}{p}\begin{cases}
m & \text{if } m\mid\max(p-1,0)\text{ or }m\mid(p+1),\\
1 & \text{otherwise}.
\end{cases}\right).
```

In the loss formula, $`f,a,p,m`$ are viewed as real numbers, and division by zero gives zero. The divisibility test uses natural numbers. Its first branch is the condition that $`p`$ [is short](grh_is_short_prime.md), which applies to every natural number $`p`$. At $`p=0`$, the test is true because $`m\mid 0`$, and the loss is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L39-L39)

```lean
/-- The unit of allowed loss at p: fa(log b)²/p, multiplied by m if p is short, that is, p ≡ ±1
modulo m. -/
def loss := D.f * D.logB ^ 2 * (D.a / p * ite (D.IsShortPrime p) D.m 1)
```
