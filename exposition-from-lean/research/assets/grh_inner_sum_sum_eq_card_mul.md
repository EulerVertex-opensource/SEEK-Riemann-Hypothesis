---
type: lemma
title: "Inner product of group-indexed sums with translation-invariant pairings"
status: draft
source:
  kind: note
  location: "Appendix A, item A.463 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "inner_sum_sum_eq_card_mul"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "22-23"
---

## Statement

Let $`G`$ be a finite group and let $`H`$ be a complex inner product space. For any functions $`u,v:G\to H`$ and $`f:G\to\mathbb C`$, assume that

```math
\forall a\in G\;\forall b\in G,\qquad \langle u(a),v(b)\rangle_{\mathbb C}=f(a^{-1}b).
```

Then

```math
\left\langle\sum_{a\in G}u(a),\sum_{a\in G}v(a)\right\rangle_{\mathbb C}
=|G|\sum_{c\in G}f(c),
```

where all sums range over every element of $`G`$, and $`|G|`$ on the right is regarded as a complex number. The complex inner product is conjugate-linear in its first argument and linear in its second.

## Proof

Additivity of the inner product in each argument gives

```math
\left\langle\sum_{a\in G}u(a),\sum_{b\in G}v(b)\right\rangle_{\mathbb C}
=\sum_{a\in G}\sum_{b\in G}\langle u(a),v(b)\rangle_{\mathbb C}
=\sum_{a\in G}\sum_{b\in G}f(a^{-1}b).
```

For each fixed $`a\in G`$, the map $`b\mapsto a^{-1}b`$ is a bijection of $`G`$, with inverse $`c\mapsto ac`$. This is the bijectivity of left multiplication by $`a^{-1}`$. Reindexing the finite sum by this bijection yields

```math
\sum_{b\in G}f(a^{-1}b)=\sum_{c\in G}f(c).
```

Consequently the outer sum consists of $`|G|`$ copies of the same complex number, so

```math
\sum_{a\in G}\sum_{b\in G}f(a^{-1}b)
=\sum_{a\in G}\left(\sum_{c\in G}f(c)\right)
=|G|\sum_{c\in G}f(c).
```

Combining these equalities proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L22-L23)

```lean
lemma inner_sum_sum_eq_card_mul f (h : ∀ a b, ⟪u a, v b⟫_ℂ = f (a⁻¹ * b)) : ⟪∑ a, u a, ∑ a, v a⟫_ℂ =
  card G * univ.sum f := by simp [↓sum_inner, inner_sum, h, (Group.mulLeft_bijective _).sum_comp]
```
