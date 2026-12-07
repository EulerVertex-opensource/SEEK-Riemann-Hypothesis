---
type: definition
title: "Lifting functions on residue matrices at split level"
status: draft
depends_on: [grh_lift_integral_fn, grh_is_split_level_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.liftFn"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "121-123"
  statement_hash: "7c55f040f4ab"
  proof_hash: "0edf3003334a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Let $`P`$ be a finite set of finite places of $`E`$, viewed as nonzero prime ideals of its ring of integers, and let $`N`$ be a prime natural number. Assume the split-level conditions, with split-level data $`\Lambda`$: for every $`w\in P`$, its conjugate $`\bar w`$ lies outside $`P`$, its absolute norm is $`N`$, and the image of $`N`$ in the completion $`E_w`$ has multiplicative valuation $`\exp(-1)`$. For every finite place $`w`$ of $`E`$, the image of $`N`$ in the ring of integers of $`E`$ belongs to the prime ideal $`w`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Let $`n`$ and $`n'`$ be finite index sets, with $`n'`$ indexing rows and $`n`$ indexing columns. Write $`A=\prod_{w\in P}E_w`$, $`R=\prod_{w\in P}\mathcal O_{E_w}\subseteq A`$, and $`B=(\mathbb Z/N\mathbb Z)^P`$, where $`\mathcal O_{E_w}`$ is the valuation ring of $`E_w`$. For each $`w\in P`$, let $`k_w`$ be its residue field and let $`\iota_w\colon k_w\xrightarrow{\sim}\mathbb Z/N\mathbb Z`$ be the inverse of the prime-field isomorphism $`\mathbb Z/N\mathbb Z\xrightarrow{\sim}k_w`$. The [reduction map](grh_is_split_level_reduction.md) $`\mathrm{red}_\Lambda\colon R\to B`$ is given by $`\mathrm{red}_\Lambda(x)_w=\iota_w(x_w\bmod\mathfrak m_w)`$, where $`\mathfrak m_w`$ is the maximal ideal of $`\mathcal O_{E_w}`$.

We write $`\mathrm{infl}_\Lambda`$ for the $`\mathbb C`$-linear map from the space of all functions $`\mathrm{Mat}_{n'\times n}(B)\to\mathbb C`$ to the space of all functions $`\mathrm{Mat}_{n'\times n}(A)\to\mathbb C`$, both with pointwise operations, defined for every input function $`f`$ and every $`M\in\mathrm{Mat}_{n'\times n}(A)`$ by

```math
(\mathrm{infl}_\Lambda f)(M)=
\begin{cases}
f\bigl((\mathrm{red}_\Lambda(M_{ij}))_{i\in n',\,j\in n}\bigr), & \text{if }M_{ij}\in R\text{ for every }i\in n',\,j\in n,\\
0, & \text{otherwise}.
\end{cases}
```

Thus $`\mathrm{infl}_\Lambda`$ is the [lift by zero outside the subring](grh_lift_integral_fn.md) $`\mathrm{infl}_\pi`$ for $`\pi=\mathrm{red}_\Lambda`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L121-L123)

```lean
/-- The linear map sending a function f on matrices over (ℤ/N)^P to the function equal to f(S
mod N) on integral matrices S over ∏_{w∈P} E_w and 0 elsewhere. -/
@[simps! -isSimp] abbrev liftFn := liftIntegralFn (m := n') (n := n) Λ.reduction
```
