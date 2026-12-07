---
type: lemma
title: "Rank twist under a hyperbolic splitting"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_splitting, grh_rank_twist, grh_upsilon_u1, grh_weil_data, grh_aut_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "rankTwist_eq_mul_of_splitting"
  module: "Lib.SiegelWeil.Tower.LargeSideConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean"
  lines: "39-40"
  statement_hash: "c13dbb369aa2"
  proof_hash: "38e34b11422c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$, and let $`W\in\mathrm{Space}(E,n,s)`$ and $`W'\in\mathrm{Space}(E,n',s')`$. Here $`\mathrm{Space}(E,n,s)`$ consists of a matrix $`J\in E^{n\times n}`$ and an adelic point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

Let $`b`$ be a finite index set and let $`\nu\in\widehat{[U(1)]}`$, the group of [continuous circle-valued characters of the norm-one adeles](../definitions/grh_aut_char.md) $`U(1)(\mathbb A)`$ that are trivial on rational points. Write $`\upsilon_{U(1)}`$ for the [restriction of the Weil-data splitting character](../definitions/grh_upsilon_u1.md) to this norm-one group, and write $`\nu\,\upsilon_{U(1)}^{\lfloor |m|/2\rfloor}`$ for the [rank twist](../definitions/grh_rank_twist.md) of $`\nu`$ by a finite index set $`m`$, with character multiplication pointwise.

For every [splitting](../definitions/grh_splitting.md) $`A\in\mathrm{Spl}_b(W',W)`$, one has

```math
\nu\,\upsilon_{U(1)}^{\lfloor |n'|/2\rfloor}=\nu\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}\,\upsilon_{U(1)}^{|b|}.
```

Such a splitting consists of matrices $`k,l\in E^{n'\times b}`$ and $`i\in E^{n'\times n}`$, with $`k^*J'k=l^*J'l=0`$, $`l^*J'k=I_b`$, $`i^*J'i=J`$, $`i^*J'k=i^*J'l=0`$, and $`|n'|=|n|+2|b|`$, where $`J'`$ and $`J`$ are the matrices of $`W'`$ and $`W`$ and $`*`$ denotes conjugate transpose.

## Proof

A splitting satisfies $`|n'|=|n|+2|b|`$, so $`\lfloor|n'|/2\rfloor=\lfloor|n|/2\rfloor+|b|`$, and the identity follows from the power law for characters.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean#L39-L40)

```lean
lemma rankTwist_eq_mul_of_splitting (A : W'.Splitting W b) : rankTwist ν n' = rankTwist ν n *
  upsilonU1 ^ card b := by simp [rankTwist, mul_assoc, pow_add, A.card_eq, Nat.add_mul_div_left]
```
