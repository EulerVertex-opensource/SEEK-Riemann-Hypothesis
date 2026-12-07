---
type: definition
title: "Local loss at a natural-number index"
status: draft
depends_on: [grh_data_k, grh_data_b1, grh_g_prod, grh_lambda_loss, grh_data_h2, grh_parameters_2, grh_data_2, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "loss"
  module: "New.Selmer.DeterminantBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DeterminantBound.lean"
  lines: "78-79"
  statement_hash: "df9907c7d201"
  proof_hash: "b07a7fd0b3c3"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P`$, each [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and each $`l\in\mathbb N`$, we write $`\mathrm{loss}(l)\in\mathbb R_{\ge 0}`$ for the local loss defined as follows; $`D`$ is implicit.

Let $`m`$ and $`r`$ be the natural-number entries of $`D`$, let $`g_0`$ and $`g_1`$ be its two primes, and put

```math
k=\max\{r+1-m,0\},\qquad h_2=r^8,\qquad g=g_0g_1.
```

These are [the rank](grh_data_k.md) $`k`$, [the quantity](grh_data_h2.md) $`h_2`$, and [the product of the two primes](grh_g_prod.md). Write $`N_1`$ for the cyclotomic order of $`D`$, and $`x`$ and $`b`$ for the scales of $`D`$, with $`x=\exp(\log x)`$ for the stored logarithm $`\log x`$. The [rounding function](grh_round_up.md) and the two numbers it defines are

```math
R_D(y)=N_1\max\!\left\{\left\lceil\frac{y}{N_1}\right\rceil,0\right\}\quad(y\in\mathbb R),\qquad a=R_D(xb),\qquad b_1=R_D(a/x).
```

The quotients in this line are real quotients, with division by zero assigned the value zero; $`b_1`$ is [the base weight](grh_data_b1.md) $`b_1`$. Write $`v_l(n)`$ for the exponent of $`l`$ in $`n`$, taken as a total function on pairs of natural numbers. For prime $`l`$ and positive $`n`$ it is the usual exponent. The same function applies at $`l=0`$, $`l=1`$, and composite $`l`$, and $`v_l(0)=0`$. For $`h',b',l\in\mathbb N`$, set

```math
\mathrm{loss}_\lambda(h',b',l)=v_l\!\left((2b')!\left(\prod_{\substack{j\in\mathbb N\\\max\{b'-30h'^3,0\}< j\le b'+30h'^3}} j\right)^{h'^3}\right),
```

where an empty product is $`1`$; this is the [lambda loss](grh_lambda_loss.md). The local loss is

```math
\mathrm{loss}(l)=10^6\,\frac{m}{k}\left(b_1v_l(g)+\mathrm{loss}_\lambda(h_2,b_1,l)\right).
```

The arithmetic in this last formula is in $`\mathbb R_{\ge 0}`$ after casting the natural-number quantities. In particular, $`m/k`$ is the nonnegative-real quotient and has value zero when $`k=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DeterminantBound.lean#L78-L79)

```lean
/-- The local loss at l: 10⁶(m/k)(b₁·v_l(g) + lam), with lam = `lambdaLoss` at h₂, b₁ and l. -/
def loss (l : ℕ) :
  NNReal := 10 ^ 6 * (D.m / D.k * (D.b₁ * padicValNat l D.gProd + lambdaLoss D.h₂ D.b₁ l))
```
