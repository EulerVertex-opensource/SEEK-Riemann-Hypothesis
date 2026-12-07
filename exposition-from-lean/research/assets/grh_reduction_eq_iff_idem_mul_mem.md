---
type: lemma
title: "Split-level reduction as an adelic integrality condition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_split_level_reduction, grh_residue_over_n, grh_is_split_level, grh_eval_places, grh_residue_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.reduction_eq_iff_idem_mul_mem"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "395-396"
  statement_hash: "e9573461b193"
  proof_hash: "83970a177588"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`P`$ be a finite set of finite places of $`E`$ and let $`N`$ be a prime natural number. Assume that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$, with split-level data $`\Lambda`$. Thus $`\bar w\notin P`$ for every $`w\in P`$, each $`w\in P`$ has residue-field cardinality $`N`$ and $`N`$ is a uniformizer in $`E_w`$, and for every finite place $`w`$ the prime ideal corresponding to $`w`$ contains $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Write $`E_w`$ for the completion at $`w`$, $`\mathcal O_w`$ for its valuation ring, $`\mathbb A_{E,f}`$ for the finite adele ring, and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`\mathrm{red}_\Lambda\colon\prod_{w\in P}\mathcal O_w\to(\mathbb Z/N\mathbb Z)^P`$ be the [componentwise residue reduction](../definitions/grh_is_split_level_reduction.md), with each residue field identified with $`\mathbb Z/N\mathbb Z`$ by the unital ring isomorphism. Let $`e_P`$ be the finite adele with component $`1`$ on $`P`$ and $`0`$ elsewhere. For $`c\in(\mathbb Z/N\mathbb Z)^P`$, let $`a(c)`$ be the [finite adele](../definitions/grh_residue_over_n.md) whose component at $`w\in P`$ is $`\widetilde c_w/N`$ in $`E_w`$, where $`\widetilde c_w`$ is the least nonnegative representative of $`c_w`$, and whose other components are zero.

For every $`x\in\prod_{w\in P}\mathcal O_w`$, $`c\in(\mathbb Z/N\mathbb Z)^P`$, and $`u\in\mathbb A_{E,f}`$ such that the image of $`x`$ in $`\prod_{w\in P}E_w`$ is the restriction of $`Nu`$ to $`P`$, one has

```math
\mathrm{red}_\Lambda(x)=c\quad\Longleftrightarrow\quad e_P\bigl(u-a(c)\bigr)\in\widehat{\mathcal O}_E.
```

## Proof

For each $`w\in P`$, the [residue map](../definitions/grh_residue_at_2.md) at $`w`$ sends $`x`$ to the class of $`x_w`$ modulo the maximal ideal $`\mathfrak m_w`$ of $`\mathcal O_w`$. The unital residue-field isomorphism sends the class of $`\widetilde c_w`$ to $`c_w`$, since it sends each natural number to its class modulo $`N`$. By injectivity of this isomorphism, $`\mathrm{red}_\Lambda(x)=c`$ holds exactly when $`x_w-\widetilde c_w\in\mathfrak m_w`$ for every $`w\in P`$. At each such place $`N`$ is a uniformizer, so $`\mathfrak m_w=N\mathcal O_w`$. Membership of the difference in this ideal is equivalent to $`(x_w-\widetilde c_w)/N\in\mathcal O_w`$, or equivalently to $`v_w((x_w-\widetilde c_w)/N)\le 1`$ for the multiplicative valuation $`v_w`$ on $`E_w`$.

Restriction to $`P`$ evaluates an adele at its components, by definition. The assumed equality therefore gives $`x_w=Nu_w`$ in $`E_w`$ for every $`w\in P`$. Each $`E_w`$ has characteristic zero, and $`N`$ is prime, so its image in $`E_w`$ is nonzero. Hence in each such completion

```math
\frac{x_w-\widetilde c_w}{N}=u_w-\frac{\widetilde c_w}{N}.
```

Since finite adele operations are componentwise, the definitions of $`e_P`$ and $`a(c)`$ give $`u_w-\widetilde c_w/N`$ as the component of $`e_P(u-a(c))`$ at each $`w\in P`$, and zero as its component at every $`w\notin P`$. All components outside $`P`$ are therefore integral. By the definition of $`\widehat{\mathcal O}_E`$, membership in it is equivalent to integrality at every finite place, which here is exactly the condition at the places in $`P`$ obtained from the valuation criterion. This proves both implications. The argument covers $`P=\varnothing`$, when the component conditions on $`P`$ are vacuous and the supported adele is zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L395-L396)

```lean
lemma reduction_eq_iff_idem_mul_mem {x c u} (e : x.1 = evalPlaces P (N * u)) : reduction x = c ↔
  idem P * (u - residueOverN c) ∈ Ô E := by simp_all [reduction_eq_iff, sub_div]
```
