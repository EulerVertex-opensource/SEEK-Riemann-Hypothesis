---
type: lemma
title: "The inverse of the finite idele α is integral at every finite place"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_gen_ne_zero]
uses_definitions: [grh_parameters_alpha, grh_parameters_2, grh_tower_deg, grh_rel_different_gen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.inv_α_mem"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "207-207"
  statement_hash: "1e162735c783"
  proof_hash: "c75018c541db"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, set $`K=\mathbb Q(i\sqrt d)`$ and let $`E=E(P,s)`$ be the cyclotomic extension of $`K`$ with order $`N_1=N_1(P,s)=N_0\cdot3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md). Let $`\zeta`$ be the chosen primitive $`N_1`$-th root of unity in $`E`$, put $`\delta=\delta_{E/K}=\Phi_{N_1}'(\zeta)\in\mathcal O_E`$, the [relative different generator](../definitions/grh_rel_different_gen.md), and let $`c_0\in\mathcal O_E`$ be the image of $`(1+i\sqrt d)/2`$. The [finite idele](../definitions/grh_parameters_alpha.md) $`\alpha=\alpha(P,s)`$ has component $`\delta^{-1}`$ at each nonzero prime ideal $`w`$ of $`\mathcal O_E`$ containing $`c_0`$, and component $`1`$ at every other finite place. Then the underlying finite adele of $`\alpha^{-1}`$ belongs to $`\widehat{\mathcal O}_E`$, the subring of finite adeles integral at every finite place of $`E`$.

## Proof

The element $`\delta`$ is nonzero by [nonvanishing of the relative different generator](grh_rel_different_gen_ne_zero.md). Fix a finite place $`w`$ and write $`\delta_w`$ for its image in the completion $`E_w`$. The homomorphism $`E\to E_w`$ is a unital map of fields, so $`\delta_w`$ is nonzero. The idempotent used in the definition of $`\alpha`$ has component $`1`$ if $`c_0\in w`$ and $`0`$ otherwise. With $`\iota`$ the diagonal embedding of $`E`$, the unital multiplicative map $`x\mapsto e\,\iota(x)+(1-e)`$ sends the unit $`\delta^{-1}`$ to $`\alpha`$. Thus $`\alpha`$ has component $`\delta_w^{-1}`$ if $`c_0\in w`$ and $`1`$ otherwise. Since evaluation at $`w`$ is a ring homomorphism, it sends the inverse of a unit to the inverse of its image. The $`w`$-component of $`\alpha^{-1}`$ is therefore $`\delta_w`$ if $`c_0\in w`$ and $`1`$ otherwise.

The element $`\delta_w`$ is integral over $`\mathbb Z`$: the image of a monic polynomial over $`\mathbb Z`$ satisfied by $`\delta`$ gives a monic equation for $`\delta_w`$. Every integer has $`w`$-adic absolute value at most $`1`$, since the valuation subring contains $`1`$ and hence the image of $`\mathbb Z`$. If $`|\delta_w|_w>1`$ and the monic equation has degree $`m`$, every term of degree $`j< m`$ has absolute value at most $`|\delta_w|_w^j<|\delta_w|_w^m`$. The ultrametric inequality then makes the absolute value of the sum of the lower-degree terms strictly smaller than that of $`\delta_w^m`$, contradicting the equation. Hence $`|\delta_w|_w\le 1`$, so $`\delta_w`$ lies in the local ring of integers. The other possible component, $`1`$, also lies in that ring. As $`w`$ was arbitrary, $`\alpha^{-1}`$ lies in the intersection of the inverse images of the local rings of integers under the evaluation maps. This intersection is the subring $`\widehat{\mathcal O}_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L207-L207)

```lean
lemma Parameters.inv_α_mem : (P.α s)⁻¹.1 ∈ Ô _ := by aesop
```
