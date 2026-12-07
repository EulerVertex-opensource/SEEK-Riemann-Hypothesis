---
type: lemma
title: "Multiplication by the idempotent of the places dividing a modulus preserves reduction"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_2, grh_modulus_reduction, grh_modulus_places, grh_modulus_generator]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Modulus.reduction_idem_mul"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "115-116"
---

## Statement

Let $`E`$ be a CM number field, let $`\mathfrak{m}`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, and let $`e_{\mathfrak{m}} = \mathrm{idem}(\mathfrak{m}.\mathrm{places}) \in \widehat{\mathcal{O}}_E`$ be the idempotent supported at the [places dividing](../definitions/grh_modulus_places.md) $`\mathfrak{m}`$. Then for every $`x \in \widehat{\mathcal{O}}_E`$, the [adelic reduction map](../definitions/grh_modulus_reduction.md) satisfies

```math
\mathfrak{m}.\mathrm{reduction}(e_{\mathfrak{m}} x) = \mathfrak{m}.\mathrm{reduction}(x).
```

## Proof

At every place $`w \in \mathfrak{m}.\mathrm{places}`$, the component of $`e_{\mathfrak{m}}`$ is $`1`$, so $`(e_{\mathfrak{m}} x)_w = x_w`$. Write $`\rho`$ for reduction modulo $`\mathfrak m`$, let $`t`$ be the [chosen idele generator](../definitions/grh_modulus_generator.md), and set $`d=e_{\mathfrak m}x-x\in\widehat{\mathcal O}_E`$. At each $`w`$ dividing $`\mathfrak m`$, we have $`d_w=0`$, so $`(t^{-1}d)_w=0`$. At every other finite place $`w`$, the generator satisfies $`t_w=1`$, so $`(t^{-1}d)_w=d_w`$ is integral. Thus $`t^{-1}d\in\widehat{\mathcal O}_E`$, and the generator's kernel criterion gives $`\rho(d)=0`$. By additivity, $`\rho(e_{\mathfrak m}x)-\rho(x)=\rho(d)=0`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L115-L116)

```lean
lemma reduction_idem_mul : 𝔪.reduction (⟨_, idem_mem_Ô 𝔪.places⟩ * x) = 𝔪.reduction x :=
  𝔪.reduction_congr (by aesop)
```
