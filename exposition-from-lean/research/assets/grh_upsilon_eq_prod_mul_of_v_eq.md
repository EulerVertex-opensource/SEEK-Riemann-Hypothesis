---
type: lemma
title: "Splitting character values for ideles with matching finite valuations"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_a, grh_splitting_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "upsilon_eq_prod_mul_of_v_eq"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "91-94"
  statement_hash: "f09dc7ae7db7"
  proof_hash: "b0c7a5847355"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`\upsilon`$ be a [splitting character](../definitions/grh_splitting_char.md) of $`E`$. Let $`x\in\mathbb A_E^\times`$ be an idele and $`y\in\mathbb A_{E,f}^\times`$ a finite idele. Write $`x_\infty`$ and $`x_f`$ for the infinite and finite parts of $`x`$, and let $`(1,y)`$ be the image of $`y`$ under the inclusion of the finite ideles, the idele with component $`1`$ at every infinite place. For each finite place $`w`$, write $`v_w`$ for the multiplicative valuation on the completion $`E_w`$. If $`v_w(x_f(w))=v_w(y(w))`$ for every finite place $`w`$, then, as an equality in $`\mathbb C`$,

```math
\upsilon(x)=\left(\prod_{w\mid\infty}\frac{x_\infty(w)}{|x_\infty(w)|}\right)\upsilon((1,y)),
```

where the product is over the infinite places of $`E`$ and $`|\cdot|`$ is the complex modulus.

## Proof

The idele $`z=x\,(1,y)^{-1}`$ has infinite part $`x_\infty`$ and finite components $`x_f(w)y(w)^{-1}`$ of valuation $`1`$, so every finite component of $`z`$ is a local integer unit. The defining property of a splitting character gives $`\upsilon(z)=\prod_{w\mid\infty}x_\infty(w)/|x_\infty(w)|`$, and multiplicativity, $`\upsilon(x)=\upsilon(z)\,\upsilon((1,y))`$, gives the formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L91-L94)

```lean
lemma _root_.upsilon_eq_prod_mul_of_v_eq {x : (𝔸 E)ˣ} y (h : ∀ w, v (x.1.2 w) = v (y.1 w)) : υ.1 x =
  (∏ w, x.1.1 w / ‖x.1.1 w‖) * υ.1 (finIdeleIncl y) := by
  simpa [mul_inv_eq_iff_eq_mul₀] using υ_unit (x * finIdeleIncl y⁻¹) (coe_idelesUnitOff_empty.le
              (by simpa [idelesUnitOff, Units.ext_iff, field]))
```
