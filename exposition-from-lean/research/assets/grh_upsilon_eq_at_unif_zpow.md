---
type: lemma
title: "Splitting character value when the finite valuation is trivial away from one place"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_prod_mul_of_v_eq]
uses_definitions: [grh_a, grh_splitting_char, grh_uniformizer_2, grh_at_unif]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "upsilon_eq_atUnif_zpow"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "96-99"
  statement_hash: "4609c8ecf199"
  proof_hash: "87d81a739d3b"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`E`$ carry a [splitting character](../definitions/grh_splitting_char.md) structure with Hecke character $`\upsilon`$. For each finite place $`u`$, write $`v_u`$ for the multiplicative valuation on the completion $`E_u`$, with values in the multiplicative copy of $`\mathbb Z`$ with zero adjoined. On nonzero valuation values, $`\log`$ is the inverse of $`\exp\colon\mathbb Z\to\exp(\mathbb Z)`$ in this value group. For every finite place $`w`$ and every idele $`x=(x_\infty,x_f)\in\mathbb A_E^\times`$, suppose $`v_u(x_{f,u})=1`$ for every finite place $`u\ne w`$. Then, as an equality in $`\mathbb C`$,

```math
\upsilon(x)=\left(\prod_{\tau\text{ an infinite place of }E}\frac{x_{\infty,\tau}}{|x_{\infty,\tau}|}\right)\upsilon(\varpi_w)^{-\log(v_w(x_{f,w}))}.
```

Here $`\varpi_w\in E_w^\times`$ is the [chosen uniformizer](../definitions/grh_uniformizer_2.md) with $`v_w(\varpi_w)=\exp(-1)`$, and $`\upsilon(\varpi_w)`$ is [the value](../definitions/grh_at_unif.md) of $`\upsilon`$ at the chosen uniformizer, that is, the value of $`\upsilon`$ on the idele with component $`\varpi_w`$ at $`w`$ and $`1`$ at every other place, including every infinite place.

## Proof

Put $`n=-\log(v_w(x_{f,w}))`$ and let $`y\in\mathbb A_{E,f}^\times`$ be the finite idele with component $`\varpi_w^n`$ at $`w`$ and $`1`$ elsewhere. Then $`v_u(x_{f,u})=v_u(y_u)`$ for every finite place $`u`$: at $`w`$ because $`v_w(\varpi_w^n)=\exp(-n)=v_w(x_{f,w})`$, and elsewhere both sides are $`1`$. The formula for $`\upsilon(x)`$ when the finite valuations of $`x`$ agree with those of a finite idele $`y`$ gives $`\upsilon(x)=\bigl(\prod_\tau x_{\infty,\tau}/|x_{\infty,\tau}|\bigr)\upsilon((1,y))`$, and $`\upsilon((1,y))=\upsilon(\varpi_w)^n`$ by multiplicativity of $`\upsilon`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L96-L99)

```lean
lemma _root_.upsilon_eq_atUnif_zpow {x : (𝔸 E)ˣ} (h : ∀ u ≠ w, v (x.1.2 u) = 1) :
    υ.1 x = (∏ w, x.1.1 w / ‖x.1.1 w‖) * υ.atUnif w ^
    (-log (v (x.1.2 w))) := by simpa using! upsilon_eq_prod_mul_of_v_eq (locIdele w (_⁻¹ ^ (v
  (ideleAt w (x.map (.snd ..))).1).log)) (by simp +contextual [← and_forall_ne w, h, -map_inv]; rfl)
```
