---
type: lemma
title: "The Arrow Product of Two Vacuum Vectors"
status: draft
source:
  kind: note
depends_on: [grh_star_norm_neg_one_mul_self, grh_map_vac_elem, grh_hom_signs_sum_target, grh_box_prod_vac_elem]
uses_definitions: [grh_arrow_product, grh_space_hom, grh_vac_elem, grh_cm_type_2, grh_weil_data, grh_space_2, grh_flip_space, grh_flip_sum, grh_std_map, grh_flip_coords, grh_norm_neg_one, grh_stably_unram, grh_hom_signs, grh_box_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "arrowProduct_vacElem"
  module: "Lib.Weil.DualPair.TwoEdgesOnePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/TwoEdgesOnePair.lean"
  lines: "130-131"
  statement_hash: "766b2c370d9d"
  proof_hash: "66103001f549"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), and equip it with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',\iota''`$ be finite index sets with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on the respective sets, valued in $`\mathbb Z^\times=\{1,-1\}`$. Let $`V,V',V''`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) with the respective index sets and sign functions. Write $`\mathrm{Hom}(S,T)`$ for the [Hom space](../definitions/grh_space_hom.md), $`V^-`$ for the [opposite space](../definitions/grh_flip_space.md) with its prescribed adelic frame, and $`\varphi^\circ_W`$ for the [vacuum vector](../definitions/grh_vac_elem.md) in the adelic Weil model $`\mathcal S(W)`$. The bounded complex-bilinear [arrow product](../definitions/grh_arrow_product.md) satisfies

```math
\varphi^\circ_{\mathrm{Hom}(V,V')}\star\varphi^\circ_{\mathrm{Hom}(V',V'')}
=\varphi^\circ_{\mathrm{Hom}(V',V^-\oplus V'')}.
```

The equality is in $`\mathcal S(\mathrm{Hom}(V',V^-\oplus V''))`$, where $`V^-\oplus V''`$ is the [flipped orthogonal sum](../definitions/grh_flip_sum.md).

## Proof

Put $`A=\mathrm{Hom}(V,V')`$, $`B=\mathrm{Hom}(V',V'')`$, $`C=\mathrm{Hom}(V',V^-)`$, and $`H=\mathrm{Hom}(V',V^-\oplus V'')`$. In the definition of the arrow product, the first argument is transported by the map $`T\colon\mathcal S(A)\to\mathcal S(C)`$, the [semilinear transport](../definitions/grh_std_map.md) along the [adelic coordinate flip](../definitions/grh_flip_coords.md) with $`c`$ the [chosen unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$ and with the identity twist on $`\mathbb C`$. The equality $`\bar c c=-1`$ required by the coordinate flip is [the norm identity](grh_star_norm_neg_one_mul_self.md) for $`c`$, which applies because the Weil datum includes that $`E`$ [is stably unramified](../definitions/grh_stably_unram.md). The other required equality is that the signs of $`V^-`$ are $`-\varepsilon`$, which holds by the definition of $`V^-`$. Thus, since [adelic coordinate transport preserves the vacuum vector](grh_map_vac_elem.md), $`T(\varphi^\circ_A)=\varphi^\circ_C`$.

The box product in the arrow product uses the bijection

```math
(\iota\times\iota')\sqcup(\iota''\times\iota')\;\longrightarrow\;(\iota\sqcup\iota'')\times\iota'
```

that sends $`(i,j)`$ in the first summand to $`(i,j)`$ with $`i`$ in the first summand of $`\iota\sqcup\iota''`$, and $`(k,j)`$ in the second to $`(k,j)`$ with $`k`$ in the second summand. By the formula for the [product sign vector](../definitions/grh_hom_signs.md), pulling back the signs of $`H`$ gives $`(-\varepsilon(i))\varepsilon'(j)`$ and $`\varepsilon''(k)\varepsilon'(j)`$ on the two summands. These are exactly the signs of $`C`$ and $`B`$, respectively. This is the [compatibility of Hom signs with a decomposition of the target](grh_hom_signs_sum_target.md). For this [box product](../definitions/grh_box_prod.md), [the box product of vacuum vectors is the vacuum vector](grh_box_prod_vac_elem.md): $`\varphi^\circ_C\boxtimes\varphi^\circ_B=\varphi^\circ_H`$.

By definition, $`f\star g=Tf\boxtimes g`$. Substituting the two input vacua and applying the transport and box product identities yields the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/TwoEdgesOnePair.lean#L130-L131)

```lean
@[simp] lemma arrowProduct_vacElem : arrowProduct (V.hom V').vacElem (V'.hom V'').vacElem =
  vacElem _ := by simp
```
