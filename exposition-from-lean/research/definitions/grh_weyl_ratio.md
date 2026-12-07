---
type: definition
title: "Ratio of two Weyl elements of the same length"
status: draft
depends_on: [grh_split_gram, grh_weyl_elem]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylRatio"
  module: "New.RealPlace.Size"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/Size.lean"
  lines: "29-29"
  statement_hash: "9089d4665c82"
  proof_hash: "0e936192501e"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with an involution $`c\mapsto\overline c`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is distinguished. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, where $`z`$ is the additional middle index. The group $`G_T`$ consists of the invertible matrices $`g`$ on the full basis satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose and $`J_T`$ is the [split Gram matrix](grh_split_gram.md) with middle block $`T`$ and identity pairings between the two copies of the hyperbolic indices $`0,\ldots,\varrho-1`$.

For any $`j\in\mathbb N`$ and any $`p,q\colon\mathbb N\to A^\times`$, where $`A^\times`$ is the group of units of $`A`$, let $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ be the [Weyl elements](grh_weyl_elem.md) of length $`j`$. We write $`w_q^{-1}w_p`$ for their ratio:

```math
w_q^{-1}w_p=w_{T,j}(q)^{-1}\,w_{T,j}(p)\in G_T.
```

For $`r=p`$ or $`r=q`$, the length-$`j`$ Weyl element $`w_r`$ acts on each existing hyperbolic pair $`(e_a,e_a^*)`$ with $`a< j`$ by sending $`e_a`$ to $`r(a)e_a^*`$ and $`e_a^*`$ to $`\overline{r(a)}^{-1}e_a`$. It fixes all other basis vectors. The inverses of the conjugated coefficients exist because the coefficients are units. The parameter $`j`$ is unrestricted, so the action uses exactly the pairs with $`a<\min(j,\varrho)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/Size.lean#L29-L29)

```lean
/-- The element w_q⁻¹w_p of the unitary group of V over A, for the Weyl elements w_p, w_q of
length j. -/
noncomputable def weylRatio j p q := (weylElem j q)⁻¹ * (weylElem j p : T.G)
```
