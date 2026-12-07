---
type: lemma
title: "Trivial intersection of the floor subgroup and the block unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eq_one_of_mem_floorGroup_inf"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "145-146"
  statement_hash: "57d2350da929"
  proof_hash: "a55225a2a0af"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be any $`A`$-valued square matrix indexed by $`\kappa\sqcup\{z\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and $`\varrho`$ hyperbolic pairs, and let $`U(J_T)=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$ on this full index set, with $`g^*`$ denoting the conjugate transpose. For every $`l\in\mathbb N`$, every $`g\in U(J_T)`$, and every $`j\in\mathbb N`$, if $`g\in H_l\cap\mathcal N_{< j}`$ and either $`j\le l`$ or $`\varrho\le l`$, then $`g=1`$.

Here $`H_l`$ consists of the elements of $`U(J_T)`$ whose column at each index of floor less than $`l`$ is the corresponding identity column. The subgroup $`\mathcal N_{< j}`$ consists of the elements of $`U(J_T)`$ with $`g_{xy}=\delta_{xy}`$ whenever $`\lambda_j(x)\ge\lambda_j(y)`$, where $`\lambda_j(x)`$ is the level of $`x`$ if its floor is less than $`j`$, and $`\varrho`$ otherwise. For $`0\le a<\varrho`$, the two indices of hyperbolic pair $`a`$ both have floor $`a`$ and have levels $`a`$ and $`2\varrho-a`$, respectively. Every middle index has level $`\varrho`$. The floors of $`z`$ and the indices in $`\kappa`$ are $`\varrho`$ and $`\varrho+1`$, respectively.

## Proof

Columns of floor below $`l`$ are identity columns since $`g\in H_l`$. Every other column $`y`$ has $`\lambda_j(y)=\varrho`$: if $`j\le l`$ its floor is at least $`j`$, and if $`\varrho\le l`$ it is a middle index. So $`\mathcal N_{< j}`$ gives identity entries in the rows $`x`$ with $`\lambda_j(x)\ge\varrho`$. The remaining rows are the first-block indices $`x=e_{a+1}`$ of hyperbolic pairs $`a`$ with $`a< j`$ and $`a< l`$. There, with $`v`$ the coordinate vector at the corresponding last-block index $`e^*_{a+1}`$ (floor $`a< l`$, so $`gv=v`$) and $`u_y`$ the coordinate vector at column $`y`$, preservation of the form gives $`g_{xy}=v^*J_T g u_y=(gv)^*J_T g u_y=v^*J_T u_y=\delta_{xy}`$. Hence $`g=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L145-L146)

```lean
lemma eq_one_of_mem_floorGroup_inf (k : g ∈ GT l ⊓ unipotentBelow j) (h : j ≤ l ∨ 𝔰.ϱ ≤ l) :
  g = 1 := by ext;push_cast;grind
```
