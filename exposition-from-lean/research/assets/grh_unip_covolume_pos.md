---
type: lemma
title: "Positivity of the unipotent covolume"
status: draft
source:
  kind: note
depends_on: [grh_frame_scale_prod_pos]
uses_definitions: [grh_unip_covolume, grh_filling_2, grh_frame_scale_prod, grh_volud4]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.unipCovolume_pos"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "384-384"
  statement_hash: "5fb462119358"
  proof_hash: "7c02c439196e"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. For every [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`(E,\mathfrak s)`$, the [unipotent covolume](../definitions/grh_unip_covolume.md) $`d_{\mathrm{unip}}(S)`$ is strictly positive.

## Proof

Write $`k=|\kappa|`$, let $`f`$ be the number of infinite places of $`E`$, and put $`d=\sum_{a=0}^{\varrho-1}(a+(k+1)+a)`$, with the empty sum equal to zero. Let $`N`$ be the prime of $`S`$, let $`g_i`$ for $`i\in\{0,1\}`$ be its level primes, and set $`g=g_0g_1`$. Write $`D_E=\mathrm{disc}(E)`$ and let $`\Lambda^{\mathrm{fr}}_S`$ be the [weighted product of squared frame scales](../definitions/grh_frame_scale_prod.md). Unfolding the definition of $`d_{\mathrm{unip}}(S)`$ gives

```math
d_{\mathrm{unip}}(S)=\left(\frac{(g^{{2d+\varrho}}/N^k)^f}{\mathrm{vol}_{\widehat{\mathcal O}}(E)^d}\,\bigl(\sqrt{\sqrt{|D_E|}}\bigr)^\varrho\right)\bigg/\Lambda^{\mathrm{fr}}_S,
```

where $`g`$ and $`N`$ are viewed as real numbers in this formula.

By the defining properties of $`S`$, the numbers $`N`$, $`g_0`$, and $`g_1`$ are prime. Each is therefore positive, so $`g`$ is positive as well. Their real casts preserve strict positivity. Positive real numbers have positive natural powers, including the zeroth power, and therefore $`(g^{2d+\varrho}/N^k)^f>0`$.

The discriminant of a number field is nonzero, so $`|D_E|>0`$. Thus both $`\sqrt{|D_E|}`$ and $`\sqrt{\sqrt{|D_E|}}`$ are positive. If $`r_2`$ denotes the number of complex places of $`E`$, the definition of the [volume constant](../definitions/grh_volud4.md) $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ gives its real value as $`2^{r_2}/\sqrt{|D_E|}`$. Both terms of this quotient are positive, so $`\mathrm{vol}_{\widehat{\mathcal O}}(E)^d>0`$. Dividing by this positive power and multiplying by the positive power $`(\sqrt{\sqrt{|D_E|}})^\varrho`$ shows that the entire numerator in parentheses is positive. Finally, by [positivity of the frame scale product](grh_frame_scale_prod_pos.md), $`\Lambda^{\mathrm{fr}}_S>0`$. The final quotient of positive numbers is therefore positive, which proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L384-L384)

```lean
lemma unipCovolume_pos : 0 < S.unipCovolume := div_pos (by bound) S.frameScaleProd_pos
```
