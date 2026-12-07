---
type: definition
title: "Integer grid weight at an infinite place"
status: draft
depends_on: [grh_data_w, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridWeight"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "60-60"
  statement_hash: "05e514082413"
  proof_hash: "106c70c15f50"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter package and $`D`$ admissible data for $`P`$. Given a Boolean $`c`$, a natural number $`\ell`$, a finite set $`n`$ of cardinality $`N`$, and an infinite place $`\tau\in\Phi=V_E^\infty`$ of the CM field $`E`$ of $`D`$, we write $`\mathrm{wt}_{c,\ell}(n)(\tau)`$ for the integer

```math
\mathrm{wt}_{c,\ell}(n)(\tau)
=\left\lfloor\frac{N+\varepsilon(c)}{2}\right\rfloor-w_{\ell+1}(\tau)\in\mathbb Z,
```

where $`\varepsilon(c)=0`$ if $`c`$ is true and $`\varepsilon(c)=1`$ if $`c`$ is false. The division by $`2`$ is natural-number floor division. Its result and the natural-number weight $`w_{\ell+1}(\tau)`$ are viewed as integers before subtraction. Thus the first term is $`\lfloor N/2\rfloor`$ for true and $`\lceil N/2\rceil`$ for false. The formula also applies when $`n`$ is empty.

Here $`E`$ is the field of $`P`$ at the exponent $`s`$ of $`D`$, and for each $`j\in\mathbb N`$ the place weight, the [weight at an infinite place](grh_data_w.md), is

```math
w_j(\tau)=
\begin{cases}
b_1+jh+h_2,&\tau\in \mathrm{Thick},\\
b_2+jh+h_2,&\tau\notin \mathrm{Thick},
\end{cases}
\qquad h_2=r^8,\quad h=2h_2,
```

where $`r`$ is the row rank of $`D`$ and $`\mathrm{Thick}`$ is its set of thick places. The two base weights are $`b_1=N_1\lceil (a/x)/N_1\rceil`$ and $`b_2=N_1\lceil (a/x_1)/N_1\rceil`$, obtained by [rounding up](grh_round_up.md) $`a/x`$ and $`a/x_1`$, where $`a`$, $`x`$ and $`x_1`$ are the scales of $`D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L60-L60)

```lean
/-- The weight at τ of the character `Data.gridChar`: ⌊|n|/2⌋ − w_{l+1}(τ) if c is true, ⌈|n|/2⌉ −
w_{l+1}(τ) if c is false. -/
def gridWeight c l (n : Type) [Fintype n] τ := (((card n + (!c).toNat) / 2 :) - D.w (l + 1) τ : ℤ)
```
