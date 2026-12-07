---
type: definition
title: "Weil scalar of a divided lattice"
status: draft
depends_on: [grh_divided_lattice, grh_aux_pair_2, grh_aux_pair_a, grh_space_char, grh_det_on_2]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedLattice.weilScalar"
  module: "New.Rows.GluedFormTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/GluedFormTheta.lean"
  lines: "164-165"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with Weil data, $`O`$ an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$ with set of chosen places $`S_O`$, and $`L`$ a [divided lattice](grh_divided_lattice.md) for $`O`$ with point $`\gamma_L`$. Let
```math
\delta_L=\det\nolimits_{S_O}(\gamma_L)\in\mathbb A_E^\times
```
be the [determinant idele supported](grh_det_on_2.md) on $`S_O`$: component $`\det(\gamma_{L,w})`$ at $`w\in S_O`$ and $`1`$ at all other places. Let $`a_O`$ be the [character](grh_aux_pair_a.md) of $`O`$ and $`\chi_{a_O,|r|}`$ its [twisted base change](grh_space_char.md) with $`k=|r|`$. For an idele $`x`$ let
```math
|x|_{\mathbb A}=\Bigl(\prod_{v\mid\infty}|x_v|^2\Bigr)\prod_{w<\infty}\|x_w\|_w ,
```
the idele module (the finite product of the normalized absolute values of the completions); it is a positive real number. The Weil scalar of $`L`$ is the complex number
```math
\beta_L=\frac{\chi_{a_O,|r|}(\delta_L)}{\bigl(\sqrt{|\delta_L|_{\mathbb A}}\bigr)^{|r|}} .
```
Since $`\chi_{a_O,|r|}(\delta_L)`$ lies on the unit circle and $`|\delta_L|_{\mathbb A}>0`$, one has $`\beta_L\ne0`$.

## Formalization

```lean
noncomputable def DividedLattice.weilScalar : ℂ := let δ := detOn (Set.range O.chosenPlace) L.γ.1
                      (O.a.spaceChar (Fintype.card r)).1 δ / √(ideleAbs δ) ^ Fintype.card r
```
