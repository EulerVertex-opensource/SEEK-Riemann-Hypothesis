---
type: definition
title: "When a natural number is served"
status: draft
depends_on: [grh_is_short_prime, grh_data_o0, grh_ceil_log_m]
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsServed"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "57-57"
  statement_hash: "486b95fc34f8"
  proof_hash: "1fe9fea3910e"
---

## Statement

Let $`P`$ be a parameter tuple and $`D\in\mathrm{Data}(P)`$ an admissible datum. Write $`N_0`$ and $`d`$ for the base cyclotomic parameter and the prime of $`P`$, and $`s`$ and $`m`$ for the exponent and the number of theta lifts of $`D`$. For any $`p\in\mathbb N`$, let $`o_0(p)`$ be the [multiplicative order](grh_data_o0.md) in $`(\mathbb Z/N_0\mathbb Z)^\times`$ of the reduction of the unit modulo $`N_1(s)`$ represented by the integer $`-p`$. When $`p`$ is not coprime to $`N_1(s)`$, use the identity unit instead, so $`o_0(p)=1`$.

We say that $`p`$ is served if

```math
\chi_K(p)=-1
\quad\land\quad
\neg\bigl(m\mid\max(p-1,0)\ \lor\ m\mid(p+1)\bigr)
\quad\land\quad
 o_0(p)\text{ is odd}
\quad\land\quad
 o_0(p)\le r_p.
```

Here $`\chi_K(p)=\left(\frac{p}{d}\right)`$ is the integer-valued Legendre symbol. The second condition says that $`p`$ [is not short](grh_is_short_prime.md). The number $`r_p`$ is the [ceiling logarithm](grh_ceil_log_m.md) of $`m`$ to base $`p`$: for $`p>1`$, it is the least $`k\in\mathbb N`$ with $`m\le p^k`$. At $`p=0`$ and $`p=1`$, $`p`$ is not served because $`m`$ divides the truncated difference $`\max(p-1,0)=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L57-L57)

```lean
/-- p is served if (p|d) = −1, p is not short, and the order o₀ of −p modulo N₀ is odd and at most
𝔯 = `Data.ceilLogM` p; so −p^e ≡ 1 modulo N₀ for some odd e ≤ 𝔯. -/
def IsServed := chiK P.d p = -1 ∧ ¬D.IsShortPrime p ∧ Odd (D.o₀ p) ∧ D.o₀ p ≤ D.ceilLogM p
```
