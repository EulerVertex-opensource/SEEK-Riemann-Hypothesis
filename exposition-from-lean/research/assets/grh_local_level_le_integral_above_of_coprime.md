---
type: lemma
title: "Local level inclusion for coprime integers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_local_level, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localLevel_le_integralAbove_of_coprime"
  module: "New.Seesaw.IntegralAway"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAway.lean"
  lines: "26-27"
  statement_hash: "24a02c3da60b"
  proof_hash: "35ee0d5fd294"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Let $`q,\ell\in\mathbb N`$ and let $`n`$ be a finite index set. Assume $`\gcd(\ell,q)=1`$.

For a finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its nonzero prime ideal in the ring of integers $`\mathcal O_E`$, let $`E_w`$ be the completion, and let $`\mathcal O_w`$ be its ring of integers. Let $`G_f(E,n)`$ be the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of $`n`$-indexed invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose for the CM involution. Write $`g_w`$ for the component of $`g`$ in $`\mathrm{GL}_n(E_w)`$. View $`\mathrm{GL}_n(\mathcal O_w)`$ as the subgroup of matrices whose entries and whose inverse's entries lie in $`\mathcal O_w`$.

With ideal membership of $`q`$ and $`\ell`$ interpreted via their images in $`\mathcal O_E`$, the following inclusion of subgroups of $`G_f(E,n)`$ holds:

```math
\{g\in G_f(E,n): \forall w,\ q\notin\mathfrak p_w \implies g_w\in\mathrm{GL}_n(\mathcal O_w)\}
\subseteq
\{g\in G_f(E,n): \forall w,\ \ell\in\mathfrak p_w \implies g_w\in\mathrm{GL}_n(\mathcal O_w)\},
```

where both quantifiers over $`w`$ range over the finite places of $`E`$. In the notation of [local level subgroups](../definitions/grh_local_level.md), the left side is $`K_S`$ for $`S=\{w:q\notin\mathfrak p_w\}`$, and the right side is the level subgroup $`K_\ell`$ integral above $`\ell`$.

## Proof

Take $`g`$ in the subgroup on the left and fix a finite place $`w`$ with $`\ell\in\mathfrak p_w`$. By Bézout's identity there are integers $`a,b`$ with $`a\ell+bq=1`$. This equality also holds in $`\mathcal O_E`$ under the canonical map from $`\mathbb Z`$. If $`q`$ belonged to $`\mathfrak p_w`$, closure of the ideal under multiplication by elements of $`\mathcal O_E`$ and under addition would give $`1=a\ell+bq\in\mathfrak p_w`$. This contradicts the properness of the prime ideal. Thus $`q\notin\mathfrak p_w`$, and the defining condition on $`g`$ gives $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$. Since $`w`$ was arbitrary among the finite places with $`\ell\in\mathfrak p_w`$, $`g`$ lies in the subgroup on the right.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAway.lean#L26-L27)

```lean
lemma localLevel_le_integralAbove_of_coprime (hl : l.Coprime q) : localLevel n {w : FinPlace E
  | ↑q ∉ w.1} ≤ integralAbove n l := fun _ h w ↦ h w ∘ w.2.notMem_of_isCoprime_of_mem hl.cast
```
