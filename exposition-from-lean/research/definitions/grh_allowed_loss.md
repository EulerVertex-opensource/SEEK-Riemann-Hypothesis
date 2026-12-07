---
type: definition
title: "Allowed loss at a natural-number index"
status: draft
depends_on: [grh_nonsplit_primes, grh_data_n_2, grh_data_b, grh_data_loss, grh_data_f]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.allowedLoss"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "83-84"
  statement_hash: "f087eb8b847b"
  proof_hash: "49c9f97a19c9"
---

## Statement

For fixed parameters $`P`$ and $`D\in\mathrm{Data}(P)`$, we write $`\mathrm{err}_D:\mathbb N\to\mathbb R`$ for the allowed loss. It assigns three times the loss to indices in $`\mathcal P_{\mathrm{ns}}`$, and otherwise assigns $`4mfb`$ at the distinguished index $`N`$ and zero elsewhere:
```math
\mathrm{err}_D(p)=
\begin{cases}
3\mathrm{loss}_D(p),&p\in \mathcal P_{\mathrm{ns}},\\
4mfb,&p\notin \mathcal P_{\mathrm{ns}}\ \text{and }p=N,\\
0,&p\notin \mathcal P_{\mathrm{ns}}\ \text{and }p\ne N,
\end{cases}
\qquad(p\in\mathbb N),
```
where $`\mathcal P_{\mathrm{ns}}`$ is the [set of primes below](grh_nonsplit_primes.md) $`x_1`$ at which $`\chi_K`$ is not $`1`$,
```math
\mathcal P_{\mathrm{ns}}=\{p\in\mathbb N:p<\lceil x_1\rceil_+,\ p\text{ is prime},\ \chi_K(p)\ne1\},
```
with $`\chi_K`$ the quadratic character modulo the prime $`d`$ of $`P`$, and $`\mathrm{loss}_D`$ is the [loss](grh_data_loss.md),
```math
\mathrm{loss}_D(p)=f\,(\log b)^2
\left(\frac{a}{p}\begin{cases}
m,&m\mid\max(p-1,0)\ \text{or }m\mid(p+1),\\
1,&\text{otherwise}.
\end{cases}\right).
```
Here $`m`$ is the number of theta lifts of $`D`$, $`a`$ is its rounded weight scale, $`x_1=\exp(\log x_1)`$ and the [scale](grh_data_b.md) $`b`$ $`=\exp(\log b)`$ are scales of $`D`$ given by their stored logarithms, and $`f`$ is the number of infinite places of the field $`E`$ attached to $`D`$. The notation $`\lceil x\rceil_+`$ denotes the natural-number ceiling. Divisibility is in $`\mathbb N`$, and subtraction in the short-prime condition is truncated at zero. Natural numbers in the real-valued products and quotient are viewed as real numbers; real division by zero has value zero. The symbol $`N`$ denotes the [chosen prime level](grh_data_n_2.md) of $`D`$. The first branch takes precedence even when $`p=N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L83-L84)

```lean
noncomputable def allowedLoss p :=
  ite (p ∈ D.nonsplitPrimes) (3 * D.loss p) (ite (p = D.N) (4 * D.m * D.f * D.b) 0)
```
