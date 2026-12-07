---
type: definition
title: "Additive subgroup of weighted finite adelic translations"
status: draft
depends_on: []
uses_definitions: [grh_af, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedTranslations"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "46-48"
  statement_hash: "5d08dfd64224"
  proof_hash: "89b373db3a33"
---

## Statement

Let $`E`$ be a number field, let $`\iota`$ be any index set, let $`q\in\mathbb N`$, and let $`d\colon\iota\to\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. For a finite place $`w`$, write $`\mathfrak p_w`$ for its nonzero prime ideal in the ring of integers $`\mathcal O_E`$ and $`v_w`$ for the multiplicative valuation on the $`w`$-component. We write $`\mathcal T_q(d)`$ for the additive subgroup of $`\mathbb A_{E,f}^\iota`$ of weighted finite adelic translations, with carrier

```math
\bigl\{x\in\mathbb A_{E,f}^\iota : \forall i\in\iota,\ \forall w\text{ a finite place of }E,\quad q\notin\mathfrak p_w\ \Longrightarrow\ v_w\bigl((d_i x_i)_w\bigr)\le 1\bigr\}.
```

Here $`q`$ is viewed in $`\mathcal O_E`$, $`d_i x_i`$ is the product in the finite adele ring, and $`(d_i x_i)_w`$ is its $`w`$-component. The set contains the zero vector and is closed under pointwise addition and pointwise negation. When $`q=0`$, every $`\mathfrak p_w`$ contains $`q`$, so the carrier is the entire ambient group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L46-L48)

```lean
/-- The group of finite adelic vectors x such that d_i x_i is integral at every place not
dividing q, for each index i. -/
def weightedTranslations (d : ι → 𝔸f E) : AddSubgroup (ι → 𝔸f E) :=
  ⟨⟨⟨{x | ∀ i (w : FinPlace E), ↑q ∉ w.1 → Valued.v
  ((d i * x i) w) ≤ 1}, by simp_all [-map_mul, mul_add, Valued.v.map_add_le]⟩, by simp⟩, by simp⟩
```
