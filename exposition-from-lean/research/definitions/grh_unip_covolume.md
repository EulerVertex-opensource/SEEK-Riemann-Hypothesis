---
type: definition
title: "Unipotent covolume of the filling data"
status: draft
depends_on: [grh_shape_k, grh_filling_g, grh_volud4, grh_frame_scale_prod]
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.unipCovolume"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "156-157"
  statement_hash: "32164721a848"
  proof_hash: "17a4fccf4fef"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$. Write $`N`$ for its distinguished prime, $`g_0,g_1`$ for its two level primes, and $`g=g_0g_1`$ for the [level element](grh_filling_g.md). Set $`k=|\kappa|`$ for the [number of indices](grh_shape_k.md) and $`f=\#\mathrm{Inf}(E)=|V_E^\infty|`$ for the number of infinite places. The exponent $`d`$ in the definition is

```math
d=\sum_{a\in\{0,\ldots,\varrho-1\}}\bigl(a+(k+1)+a\bigr)=\varrho(\varrho+k),
```

with the index set empty when $`\varrho=0`$.

Let $`D_E`$ be the discriminant of $`E`$ and $`r_2`$ its number of complex infinite places. The normalization for the volume of the ring $`\widehat{\mathcal O}_E`$ of integral finite adeles is the [constant](grh_volud4.md) $`\mathrm{vol}_{\widehat{\mathcal O}}(E)=2^{r_2}/\sqrt{|D_E|}`$. Write $`\kappa_v`$ for the real frame parameter of $`S`$ used in the frame scale at the infinite place $`v`$. The squared frame scale at index $`a`$ is $`\kappa_v^{2(\varrho-a)}/N`$, so the [weighted product of squared frame scales](grh_frame_scale_prod.md) is

```math
\Lambda^{\mathrm{fr}}_S=\prod_{v\in V_E^\infty}\prod_{a=0}^{\varrho}\left(\frac{\kappa_v^{2(\varrho-a)}}{N}\right)^{k+2(\varrho-a)}.
```

The inner product includes both endpoints, so each difference $`\varrho-a`$ is nonnegative. We write $`d_{\mathrm{unip}}(S)`$ for the unipotent covolume of $`S`$, the real number defined by

```math
d_{\mathrm{unip}}(S)=\left(\frac{g^{2d+\varrho}}{N^k}\right)^f\frac{1}{\mathrm{vol}_{\widehat{\mathcal O}}(E)^d}\bigl(\sqrt{\sqrt{|D_E|}}\bigr)^{\varrho}\frac{1}{\Lambda^{\mathrm{fr}}_S}.
```

The quotients use real arithmetic, with natural-number scalars viewed in $`\mathbb R`$ and the convention $`x/0=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L156-L157)

```lean
/-- The number (g^(ϱ(2(ϱ+k)+1))/N^k)^f · vol(Ô)^(−ϱ(ϱ+k)) · |D_E|^(ϱ/4) / `frameScaleProd`, k = |κ|,
f the number of infinite places; it serves as the covolume ν of 𝖴_c(g) in 𝖴_∞. -/
def unipCovolume := let d := ∑ a ∈ .range 𝔰.ϱ, (a + (𝔰.k + 1) + a); (S.g ^ (2 * d + 𝔰.ϱ) /
             S.N ^ 𝔰.k) ^ numInfPlaces E / volÔ E ^ d * √√|discr E| ^ 𝔰.ϱ / S.frameScaleProd
```
