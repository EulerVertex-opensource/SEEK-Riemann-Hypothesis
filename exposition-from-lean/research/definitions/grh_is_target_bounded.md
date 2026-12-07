---
type: definition
title: "Uniform polynomial growth of the pair theta kernel in the first variable"
status: draft
depends_on: [grh_pair_theta, grh_space_height, grh_weil_data, grh_aut_char, grh_space_hom, grh_pair_weil, grh_base_lattice, grh_arch_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTargetBounded"
  module: "Lib.Weil.DualPair.ThetaIntegralLaws"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/ThetaIntegralLaws.lean"
  lines: "54-54"
  statement_hash: "dc4dbc358fef"
  proof_hash: "4c6a1475a763"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be pointed Hermitian spaces of types $`(n,s)`$ and $`(n',s')`$, respectively. A space of type $`(I,t)`$ consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ such that $`x^*Jx`$, with $`J`$ embedded in the adeles, equals $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite places.

Write $`G(E,t)`$ for the product of one copy of the complex unitary group of $`\mathrm{diag}(t)`$ at each infinite place and the group of invertible matrices over the finite adeles satisfying $`u^*u=1`$. Write $`\widehat{[U(1)]}`$ for the group of [continuous circle-valued characters of the norm-one adeles](grh_aut_char.md) that are trivial on the rational norm-one elements. Let $`f\in\mathcal S(\mathrm{Hom}(S,T))`$, the adelic Heisenberg $`L^1`$ Banach model for the pointed [Hom space](grh_space_hom.md). This Hom space has index set $`n'\times n`$, signs $`s'(i)s(j)`$, Gram matrix $`J_T\otimes J_S^{-\mathsf T}`$, and adelic frame $`x_T\otimes x_S^{-\mathsf T}`$. The [pair theta kernel](grh_pair_theta.md) $`\theta^{S,T}_{\alpha,\beta}(f)(g,h)`$ is the value of the theta functional of this Hom space on $`\omega_{\alpha,\beta}(g,h)f`$, where $`\omega_{\alpha,\beta}`$ is the [character-twisted pair Weil representation](grh_pair_weil.md).

For $`g\in G(E,s)`$, let $`S\cdot g=(J_S,x_Sg)`$ be the moved space and define

```math
\lambda_{S\cdot g}=\inf\bigl(\{1\}\cup\{\|(x_{S\cdot g}^{-1}y)_\infty\|:y\in L_{S\cdot g},\ y\ne 0\}\bigr),\qquad
\mathrm{ht}_S(g)=\lambda_{S\cdot g}^{-1}.
```

Here $`x_{S\cdot g}=x_Sg`$, the lattice vectors range over the [base lattice](grh_base_lattice.md) $`L_{S\cdot g}`$ and are measured in the [archimedean coordinates](grh_arch_coords.md) of the moved space, and the real inverse uses the convention $`0^{-1}=0`$. Thus $`\mathrm{ht}_S`$ is the [height](grh_space_height.md).

We say that $`f`$ is target-bounded (for $`S`$ and $`T`$) if there exist $`B\in\mathbb N`$ and $`C\in\mathbb R`$ such that for every $`\alpha,\beta\in\widehat{[U(1)]}`$, every $`g\in G(E,s)`$, and every $`h\in G(E,s')`$,

```math
\bigl|\theta^{S,T}_{\alpha,\beta}(f)(g,h)\bigr|\le C\,\mathrm{ht}_S(g)^B.
```

The exponent is a natural-number power, with $`B=0`$ allowed. The same $`B`$ and $`C`$ apply to all characters and all pairs $`(g,h)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/ThetaIntegralLaws.lean#L54-L54)

```lean
/-- There are B and C with |θ^{S,T}_{α,β}(f)(g,h)| ≤ C·ht(g)^B for all characters α, β and all
g, h: polynomial growth in g, uniformly in h. -/
def IsTargetBounded f := ∃ B C, ∀ α β g h, ‖pairTheta S T α β f (g, h)‖ ≤ C * S.height g ^ B
```
