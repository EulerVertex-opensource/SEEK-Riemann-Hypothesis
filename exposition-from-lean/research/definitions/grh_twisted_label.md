---
type: definition
title: "Polynomial labels twisted by inverse tame characters"
status: draft
depends_on: [grh_char_name, grh_faithful_char, grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "twistedLabel"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "86-87"
  statement_hash: "2d1af8cf0eb6"
  proof_hash: "8e632ef646e1"
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_e, grh_formalization_conventions]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, and let $`E`$ be [its CM field](grh_data_e.md). Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. For each $`i\in I_{\mathrm{ch}}`$, the index set of the chosen places of $`O`$, write $`w_i=w^{\mathrm{ch}}_i`$ for the chosen finite place and $`k_i=k_{w_i}`$ for the residue field of the completion $`E_{w_i}`$. Take any family of polynomial labels $`c_i\in k_i[X]`$.

For each $`i`$, let $`\psi_i`$ be the complex-valued tame character of $`O`$ at $`w_i`$, and let $`\omega_{k_i}`$ be the [chosen faithful multiplicative character](grh_faithful_char.md) of an algebraic closure $`\overline{k_i}`$. The isomorphism $`\mathrm{name}_{\omega_{k_i}}`$ [naming multiplicative characters by units](grh_char_name.md) takes complex-valued multiplicative characters of $`k_i`$ to units in $`k_i^\times`$. Its inverse sends a unit $`a`$ to the restriction of $`\omega_{k_i}^e`$ to $`k_i`$, where $`e`$ is a natural number satisfying $`\omega_{k_i}(a)=\exp(2\pi\mathrm{i}/(|k_i|-1))^e`$, with $`a`$ viewed in $`\overline{k_i}`$.

Set $`u_i=\mathrm{name}_{\omega_{k_i}}(\psi_i)^{-1}\in k_i^\times`$. Equivalently, $`u_i`$ is the unit assigned to $`\psi_i^{-1}`$. We write $`\tilde c_i`$ for the twisted label

```math
\tilde c_i=c_i^{(u_i)}\in k_i[X],
```

where for a unit $`a\in k_i^\times`$, viewed as a nonzero element of $`k_i`$, the polynomial $`c^{(a)}`$ is given by

```math
c^{(a)}(X)=a^{\deg_{\mathbb N} c}c(X/a).
```

The exponent uses natural-number polynomial degree by item 19 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The formula sends the zero polynomial to zero and fixes every constant polynomial. For nonzero $`c`$, it scales each root by $`a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L86-L87)

```lean
/-- The label c_i with its roots multiplied by the element of the residue field that labels the
character ψ_w⁻¹, w the i-th chosen place of O and ψ the tame part of its character. -/
def twistedLabel i :=
  (c i).scaleRoots (charName (faithfulChar (ResField (O.chosenPlace i))) (O.ψ _)⁻¹).1
```
