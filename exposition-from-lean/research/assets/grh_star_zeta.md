---
type: lemma
title: "CM conjugation inverts the chosen root of unity"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_root_zeta]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_e, grh_parameters_zeta]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.star_ζ"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "185-187"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`s\in\mathbb N`$. Let $`N_1=N_1(P,s)`$ be the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$, let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K(P)=\mathbb Q(i\sqrt d)`$, and let $`\zeta=\zeta(P,s)\in E`$ be its [chosen primitive](../definitions/grh_parameters_zeta.md) $`N_1`$-th root of unity. Then complex conjugation $`a\mapsto\bar a`$ on the CM field $`E`$ satisfies

```math
\bar\zeta=\zeta^{-1}.
```

## Proof

By [the primitivity](grh_is_primitive_root_zeta.md) of $`\zeta`$, $`\zeta^{N_1}=1`$ with $`N_1>0`$. Let $`\varphi\colon E\hookrightarrow\mathbb C`$ be any of the chosen embeddings and put $`z=\varphi(\zeta)`$. Then $`z^{N_1}=1`$, so $`|z|=1`$ and $`\bar z=z^{-1}`$. Since every embedding of a CM field intertwines CM conjugation with complex conjugation,

```math
\varphi(\bar\zeta)=\overline{z}=z^{-1}=\varphi(\zeta^{-1}),
```

and injectivity of $`\varphi`$ gives $`\bar\zeta=\zeta^{-1}`$.

## Formalization

```lean
@[simp] lemma Parameters.star_ζ : star (P.ζ s) = (P.ζ s)⁻¹
```
