---
type: lemma
title: "Membership criterion for the integer subring of a finite product of local completions"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_loc_prod_2, grh_semilocal_field, grh_loc_int_2, grh_uniformizer_2, grh_is_valuation_pair]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_O_locProd"
  module: "Lib.General.NumberTheory.LocalProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/LocalProduct.lean"
  lines: "25-25"
---

## Statement

Let $`E`$ be a number field and $`P`$ a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. For an element $`x`$ of the [finite product of local completions](../definitions/grh_loc_prod_2.md) $`\prod_{w \in P} E_w`$, equipped with its componentwise [semilocal field](../definitions/grh_semilocal_field.md) structure,

```math
x \in O \iff \forall w \in P,\ v_w(x_w) \le 1,
```

where $`O`$ is the integer subring of the semilocal field $`\prod_{w \in P} E_w`$.

## Proof

For each $`w\in P`$, let $`\pi_w(x)=x_w`$ be the coordinate projection and let $`\mathcal O_w`$ be the [valuation ring of the completion](../definitions/grh_loc_int_2.md) $`E_w`$. Take $`O`$ to be the intersection of the inverse images $`\pi_w^{-1}(\mathcal O_w)`$, so its underlying set is $`\prod_{w\in P}\mathcal O_w`$. The finite product of the completions is a locally compact Polish ring. On its Borel sets take the product of the local additive Haar measures normalized by $`\mathrm{vol}_w(\mathcal O_w)=1`$. This is an additive Haar measure, and $`O`$ is compact and open as a finite product of compact open sets. Its volume is the product of the local volumes, hence one. The tuple of [chosen uniformizers](../definitions/grh_uniformizer_2.md) is a unit of the product ring lying in $`O`$. Each uniformizer has multiplicative valuation less than one, so its powers tend to zero, and the powers of the tuple tend to zero coordinatewise.

For the [valuation-pair condition](../definitions/grh_is_valuation_pair.md), take any two tuples $`a,b`$. Set $`e_w=0`$ if $`v_w(a_w)\ge v_w(b_w)`$ and $`e_w=1`$ otherwise. Then $`e\in O`$ and $`e^2=e`$. The coordinate $`c_w`$ of $`c=a-e(a-b)`$ is the selected input of larger or equal valuation. If $`c_w\ne0`$, both $`a_w/c_w`$ and $`b_w/c_w`$ have valuation at most one, so $`a_w,b_w\in\mathcal O_w c_w`$. If $`c_w=0`$, both inputs vanish and zero coefficients suffice. Assembling the local coefficients gives $`a,b\in Oc`$, hence $`Oa+Ob\subseteq Oc`$.

By the construction of $`O`$, $`x\in O`$ exactly when $`x_w\in\mathcal O_w`$ for every $`w\in P`$, which by definition means $`v_w(x_w)\le 1`$ for every such $`w`$. When $`P`$ is empty, the intersection is the whole product and the coordinate condition is vacuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/LocalProduct.lean#L25-L25)

```lean
lemma mem_O_locProd {x : LocProd P} : x ∈ SemilocalField.O ↔ ∀ i, v (x i) ≤ 1 := Set.mem_univ_pi
```
