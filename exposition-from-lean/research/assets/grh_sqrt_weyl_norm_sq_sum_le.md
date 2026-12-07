---
type: lemma
title: "Finite-sum triangle inequality for the twisted Weyl norm"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def]
uses_definitions: [grh_weyl_index, grh_weyl_norm_sq, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sqrt_weylNormSq_sum_le"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "84-86"
  statement_hash: "eca9b271999f"
  proof_hash: "7cd6c995e8bb"
---

## Statement

Let $`T`$ and $`n`$ be finite sets and let $`\kappa:T\to(\mathbb N\to\mathbb N)`$. Write $`I=I_{n,\kappa}`$ for the [Weyl index set](../definitions/grh_weyl_index.md). An element of $`I`$ assigns to each $`\tau\in T`$ a filling from the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md), with row set $`n`$ and column data $`\kappa(\tau)`$. The underlying fillings assign an element of $`n`$ to each position in each of the $`\kappa(\tau)(h)`$ columns of height $`h`$, for $`0\le h<|n|`$.

Let $`G=G_{n,\kappa}`$ be the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md) for the constant row family $`\tau\mapsto n`$ and the data $`\kappa`$. For $`u:I\to\mathbb C`$, set

```math
Q(u)=\mathrm{Re}\!\left(\sum_{i,j\in I}\overline{u(i)}\,G_{ij}\,u(j)\right),
```

where the entries of $`G`$ are viewed in $`\mathbb C`$. This is the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) $`Q(u)=\|u\|_{G_{n,\kappa}}^2`$, and the real square root is taken to be zero on negative inputs.

Let $`\sigma:\mathbb C\to\mathbb C`$ be a ring automorphism. For any set $`\alpha`$, finite subset $`s\subseteq\alpha`$, and family $`f:\alpha\to(I\to\mathbb C)`$,

```math
\sqrt{Q\!\left(\sigma\circ\left(\sum_{a\in s}f(a)\right)\right)}
\le \sum_{a\in s}\sqrt{Q(\sigma\circ f(a))}.
```

The sum of functions is pointwise, and an empty sum is zero.

## Proof

Since $`\sigma`$ is additive, $`\sigma\circ\sum_{a\in s}f(a)=\sum_{a\in s}\sigma\circ f(a)`$. Because $`T`$ and $`n`$ are finite sets and $`\kappa\colon T\to(\mathbb N\to\mathbb N)`$, [positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md) applies with place set $`T`$, constant row family $`\tau\mapsto n`$, and multiplicities $`\kappa`$. Thus $`G`$ (viewed entrywise in $`\mathbb C`$) is Hermitian and $`\langle u,u\rangle:=\sum_{i\in I}\overline{u(i)}(Gu)_i`$ is real and strictly positive for every nonzero $`u\in\mathbb C^I`$ (and $`0`$ when $`u=0`$). Consequently, $`\langle u,v\rangle:=\sum_{i,j\in I}\overline{u(i)}\,G_{ij}\,v(j)`$ defines a Hermitian inner product on $`\mathbb C^I`$ with $`Q(u)=\mathrm{Re}\langle u,u\rangle=\langle u,u\rangle\ge 0`$, so $`\sqrt Q`$ is the induced norm on $`\mathbb C^I`$. Applying the triangle inequality for this norm to the finite sum $`\sum_{a\in s}(\sigma\circ f(a))`$ yields the claimed bound (an empty sum gives $`0\le0`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L84-L86)

```lean
lemma sqrt_weylNormSq_sum_le {α} s (f : α → WeylIndex n κ → ℂ) : √(weylNormSq (σ ∘ ∑ a ∈ s, f a)) ≤
    ∑ a ∈ s, √(weylNormSq (σ ∘ f a)) :=
  sqrt_weylNormSq_le_of_dual σ (by simp_all [dotProduct_sum, norm_sum_le_of_le])
```
