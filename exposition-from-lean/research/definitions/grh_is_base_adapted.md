---
type: definition
title: "Adaptedness of a splitting in adelic coordinates"
status: draft
depends_on: [grh_space_2, grh_splitting, grh_is_ortho_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsBaseAdapted"
  module: "Lib.Weil.MixedModel.AdaptedSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdaptedSplitting.lean"
  lines: "88-90"
  statement_hash: "6470835cd717"
  proof_hash: "4b837f4104fe"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,m,p`$ be finite index sets, let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$, and let $`V`$ and $`V'`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,m,t)`$, with Gram matrices $`J,J'`$ and adelic frames $`x,x'`$, respectively. The Gram matrix in each adelic frame is diagonal with entries given by its sign function at every infinite place and is the identity at the finite places.

Let $`D\in\mathrm{Spl}_p(V',V)`$ be a [splitting](grh_splitting.md) of $`V'`$ over $`V`$ indexed by $`p`$. Its matrices $`k,l\in\mathrm{Mat}_{m\times p}(E)`$ and $`i\in\mathrm{Mat}_{m\times n}(E)`$ satisfy

```math
k^*J'k=0,\qquad l^*J'l=0,\qquad l^*J'k=I_p,\qquad i^*J'i=J,\qquad i^*J'k=0,\qquad i^*J'l=0,\qquad |m|=|n|+2|p|.
```

Write $`A_{\mathbb A}`$ for the entrywise image of a matrix $`A`$ under the diagonal embedding $`E\to\mathbb A_E`$, using the chosen embeddings at the infinite places. In standard adelic coordinates set

```math
L=(x')^{-1}l_{\mathbb A},\qquad K=(x')^{-1}k_{\mathbb A},\qquad \iota=(x')^{-1}i_{\mathbb A}x.
```

Form the matrix $`M=[\,L\mid K\mid\iota\,]`$ with row set $`m`$ and column set $`C=(p\sqcup p)\sqcup n`$, in the displayed block order. We say that $`D`$ is base-adapted if $`M`$ is [orthonormal at infinity and integral](grh_is_ortho_integral.md), that is, both of the following conditions hold.

- For every infinite place $`w`$ of $`E`$, the complex matrix $`M_w`$ obtained by evaluating each entry at $`w`$ satisfies $`M_w^*M_w=I_C`$, where $`*`$ denotes conjugate transpose.
- For every $`a\in m`$ and $`b\in C`$, the finite adelic component of $`M_{ab}`$ belongs to $`\widehat{\mathcal O}_E`$, the subring of finite adeles integral at every finite place of $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdaptedSplitting.lean#L88-L90)

```lean
/-- The splitting is adapted: the adelic frame (l, k, ι) has orthonormal columns at every
infinite place and integral entries at every finite place. -/
class IsBaseAdapted {m p : Type} [Fintype n] [Fintype m] [Fintype p] {s t} {V' : Space E m t} {V :
  Space E n s} (D : V'.Splitting V p) where
  isOrthoIntegral : IsOrthoIntegral ((D.lAdelic.fromCols D.kAdelic).fromCols D.iAdelic)
```
