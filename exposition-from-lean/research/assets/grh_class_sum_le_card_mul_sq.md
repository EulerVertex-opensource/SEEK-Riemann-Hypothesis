---
type: lemma
title: "Upper bound for the class sum from a square-root bound"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classSum_le_card_mul_sq"
  module: "Lib.GLn.Dual.ClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/ClassSum.lean"
  lines: "112-113"
  statement_hash: "9f560323cc0f"
  proof_hash: "5d73ce983500"
---

## Statement

Let $`G`$ be a group equipped with a topology, and let $`\Gamma`$ and $`K`$ be subgroups of $`G`$. Assume that $`K`$ is open and compact, that the double-coset space $`\Gamma\backslash G/K`$ is finite, and that $`\Gamma\cap gKg^{-1}`$ is finite for every $`g\in G`$. Let $`f\colon G\to\mathbb R`$ and $`M\in\mathbb R`$. If $`\sqrt{f(g)}\le M`$ for every $`g\in G`$, then the [stabilizer-weighted sum over double cosets](../definitions/grh_class_sum.md) satisfies

```math
\Sigma_{\Gamma\backslash G/K}(f)
=\sum_{c\in\Gamma\backslash G/K}\frac{f(g_c)}{|\Gamma\cap g_cKg_c^{-1}|}
\le |\Gamma\backslash G/K|\,M^2,
```

where $`g_c`$ is a fixed representative of $`c`$. The square root is the real square root, with the convention that it is zero on negative inputs.

## Proof

Since $`\sqrt{f(g)}\le M`$ forces $`M\ge0`$, we have $`f(g)\le M^2`$ for every $`g`$, trivially when $`f(g)<0`$. Each $`d_c=|\Gamma\cap g_cKg_c^{-1}|`$ is a positive integer, so every term satisfies $`f(g_c)/d_c\le M^2`$, and summing over the $`|\Gamma\backslash G/K|`$ double cosets gives the bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/ClassSum.lean#L112-L113)

```lean
lemma classSum_le_card_mul_sq {f M} (h : ∀ g, √(f g) ≤ M) : classSum Γ K f ≤ Nat.card (DoubleCosets
  Γ K) * M ^ 2 := by simp_all [Real.sqrt_le_iff]; grw [(h _).2, Nat.cast_inv_le_one]; simp
```
