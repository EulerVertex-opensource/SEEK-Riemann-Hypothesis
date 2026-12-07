---
type: definition
title: "Weight of the first prefixes of a sequence of units"
status: draft
depends_on: [grh_gen_index_2, grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finHeadWeight"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "145-146"
  statement_hash: "0b9e260af25f"
  proof_hash: "b409613a1b9a"
---

## Statement

Let $`A`$ be a [semilocal field](grh_semilocal_field.md). Thus $`A`$ is a Polish, locally compact commutative topological ring with its Borel measurable structure and a specified additive Haar measure $`\mu`$. The structure specifies a compact open subring $`O\subseteq A`$ with $`\mu(O)=1`$ and a unit $`\varpi\in A^\times`$ whose underlying element belongs to $`O`$ and whose powers tend to zero. The subring satisfies the valuation-pair axiom: for every $`a,b\in A`$ there is an idempotent $`e\in O`$ such that $`Oa+Ob\subseteq O(a-e(a-b))`$.

For $`K,i\in\mathbb N`$ and $`p\colon\mathbb N\to A^\times`$, let $`D_l=\prod_{a=0}^{l}p(a)`$, with each unit viewed as an element of $`A`$. Write $`\mathrm{ind}_A`$ for the [generalised index](grh_gen_index_2.md), the real-valued multiplicative character that sends a unit $`d`$ to the reciprocal of the factor by which multiplication by $`d`$ scales additive Haar measure, and sends a nonunit to zero. We write $`\Lambda^{\mathrm{fin}}_K(i,p)`$ for the real-valued weight

```math
\Lambda^{\mathrm{fin}}_K(i,p)=\prod_{l=0}^{i-1}\begin{cases}
\bigl(\sqrt{\mathrm{ind}_A(D_l)}\bigr)^K,&D_l\in O,\\
0,&D_l\notin O.
\end{cases}
```

Here the square root is the nonnegative real square root, since every $`D_l`$ is a unit and $`\mathrm{ind}_A(D_l)>0`$. The empty product is $`1`$ when $`i=0`$. When $`K=0`$, each prefix in $`O`$ contributes $`1`$ and each prefix outside $`O`$ still contributes $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L145-L146)

```lean
/-- The product over l < i of [R : D_l R]^(K/2), D_l = p_0⋯p_l, which is taken to be 0 as soon
as some D_l is not in R. -/
def finHeadWeight {A} [SemilocalField A] K i (p : ℕ → Aˣ) := ∏ l ∈ .range i,
  let D := ∏ a ∈ .range (l + 1), (p a).1; if D ∈ SemilocalField.O then √(genIndex D) ^ K else 0
```
