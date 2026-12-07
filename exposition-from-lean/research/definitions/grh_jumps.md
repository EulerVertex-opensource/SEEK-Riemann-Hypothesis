---
type: definition
title: "Multiset of jumps attached to a weight and a complex embedding"
status: draft
depends_on: [grh_cm_type_2, grh_weight_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "jumps"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "153-155"
  statement_hash: "a422553f5534"
  proof_hash: "0f84e3329b27"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](grh_cm_type_2.md), given by a choice of complex embedding $`\Phi_v\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$ of $`E`$. A [weight](grh_weight_2.md) $`\kappa=(\kappa_1,\kappa_2)`$ assigns to each infinite place $`v`$ a function $`\kappa_1(v,\cdot)\colon\mathbb N\to\mathbb N`$ giving the number of columns of each height, and an integer $`\kappa_2(v)`$ giving the determinant exponent.

For $`N\in\mathbb N`$ and a complex embedding $`\sigma\colon E\hookrightarrow\mathbb C`$, let $`v`$ be the infinite place induced by $`\sigma`$. For each $`j\in\{0,\ldots,N-1\}`$, form the integer

```math
u_j=\kappa_2(v)+\sum_{j< h< N}\kappa_1(v,h)+(N-1-j),
```

where $`h`$ ranges over natural numbers and the column counts are viewed as integers. We write $`J_{\kappa,N}(\sigma)`$ for the multiset of jumps attached to $`\kappa`$, $`N`$ and $`\sigma`$: it contains one entry for each such $`j`$, given by

```math
\begin{cases}
N-1-u_j, & \sigma=\Phi_v,\\
u_j, & \sigma\ne\Phi_v.
\end{cases}
```

Equal entries are counted with multiplicity. The multiset is empty when $`N=0`$, and an empty sum is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L153-L155)

```lean
/-- The multiset, over 1 ≤ j ≤ N, of j − 1 − λ_j if σ = Φ_v, else λ_j + N − j; v the place of σ,
λ_j = κ.2 v + ∑_{j≤h<N} κ.1 v h. -/
noncomputable def jumps {E : Type} [Field E] [CMType E] (κ : Weight E) N σ :=
  (Multiset.range N).map fun j ↦ let u := κ.2 (.mk σ) + ∑ h ∈ .Ioo j N, κ.1 (.mk σ) h + (N - 1 - j)
  ite (σ = Φ (.mk σ)) (N - 1 - u) u
```
