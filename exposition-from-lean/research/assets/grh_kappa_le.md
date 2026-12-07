---
type: lemma
title: "Upper bound for the modified column count"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_kappa, grh_data_k, grh_data_w, grh_data_h, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.κ_le"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "80-81"
  statement_hash: "ccc37c2776c5"
  proof_hash: "11be10265d46"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with attached field $`E`$. For every infinite place $`\tau`$ of $`E`$ and every $`q,a\in\mathbb N`$, let $`k`$ be the [rank](../definitions/grh_data_k.md) of $`D`$, $`h`$ its [gap](../definitions/grh_data_h.md), and $`w_1(\tau)`$ its [weight](../definitions/grh_data_w.md) at $`\tau`$ for $`j=1`$. Write $`\mathbf 1_{\{Q\}}`$ for the natural number equal to $`1`$ when $`Q`$ holds and $`0`$ otherwise. Then, with $`\kappa_\tau(q)`$ the [number of columns of height](../definitions/grh_data_kappa.md) $`q`$ at $`\tau`$,

```math
\begin{cases}
a & \text{if } q=1,\\
\kappa_\tau(q) & \text{if } q\ne 1
\end{cases}
\le a\,\mathbf 1_{\{q=1\}}+w_1(\tau)\,\mathbf 1_{\{q=k\}}+h.
```

## Proof

If $`q=1`$, the left-hand side is $`a`$, and the right-hand side is $`a`$ plus two nonnegative terms. This also covers $`q=k=1`$.

Suppose $`q\ne 1`$ and $`q=k`$. Put $`t=5r`$, where $`r`$ is the row rank of $`D`$. By the definition of $`\kappa_\tau`$, the left-hand side is the natural-number subtraction of $`\lfloor(k+t+1)/2\rfloor`$ from $`w_1(\tau)`$. This subtraction is truncated at zero, so its value is at most $`w_1(\tau)`$. The right-hand side is $`w_1(\tau)+h`$, which is at least $`w_1(\tau)`$.

Finally, suppose $`q\ne 1`$ and $`q\ne k`$. Both indicator terms vanish. If $`k< q`$ and $`t+1`$ divides $`q-k`$, the definition gives $`\kappa_\tau(q)=\max\{h-(t+1),0\}`$, which is at most $`h`$. Otherwise $`\kappa_\tau(q)=0`$, also at most $`h`$. Here $`q-k`$ agrees with ordinary subtraction under the test $`k< q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L80-L81)

```lean
lemma κ_le a : ite (h = 1) a (D.κ τ h) ≤ ite (h = 1) a 0 + ite (h = D.k) (D.w 1 τ) 0 + D.h := by
  grind [κ]
```
