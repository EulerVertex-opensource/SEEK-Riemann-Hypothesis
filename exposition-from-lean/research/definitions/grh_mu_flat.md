---
type: definition
title: "The chosen adelic character of weight −w₀ and trivial tame part"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_e, grh_data_omega, grh_data_w, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.muFlat"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "101-101"
  statement_hash: "5b22a3256773"
  proof_hash: "01a530ddcc8e"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, with the CM type given by the chosen embeddings over $`K`$. We write $`\mu_{\mathrm{flat}}`$ for the continuous homomorphism from the group $`U(1)(\mathbb A)`$ of norm-one adeles of $`E`$ to the unit circle defined below. It takes the value $`1`$ on every element of this group that lies in the diagonal image of $`E`$.

The definition selects, by choice, the character supplied by [the existence of a character with prescribed weight and tame part](../assets/grh_exists_char_has_weight.md), at the natural numbers $`a=1`$ and $`n=0`$. In the sense of [weights and tame residue characters](grh_has_weight.md), the selected character has integer weight $`v\mapsto -w_0(v)`$ on the infinite places of $`E`$. Here $`w_0(v)`$ is the [weight](grh_data_w.md) of $`D`$ at $`v`$ at stage $`j=0`$, and this natural-number value is viewed in $`\mathbb Z`$ before negation.

The tame family is $`\omega^0`$, the zeroth power of the family $`\omega`$ of [residue characters](grh_data_omega.md). At each finite place $`w`$ its value is the identity $`\mathbf 1_w`$ among the complex-valued multiplicative characters of $`k_w`$, where $`k_w`$ is the residue field of the ring of integers of $`E_w`$. Thus the set of finite places with nontrivial tame character is empty, hence finite. For every $`u\in U(1)(\mathbb A)`$ whose finite part $`u_f`$ is integral at every finite place, the selected character satisfies the following identity in $`\mathbb C`$:

```math
\mu_{\mathrm{flat}}(u)
=\left(\prod_{v\mid\infty}u_v^{-w_0(v)}\right)
 \left(\prod_{w\text{ finite}}^{\mathrm f}\mathbf 1_w\bigl(\mathrm{red}_w(u_f)\bigr)\right).
```

Here $`u_v`$ is the complex coordinate at $`v`$ for the specified CM type, $`\mathrm{red}_w`$ is the reduction modulo $`w`$, which takes the $`w`$-coordinate of an integral finite adele and reduces it to $`k_w`$, and $`\prod^{\mathrm f}`$ is the finite-support product, which multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L101-L101)

```lean
/-- A fixed character of U(1)(𝔸), trivial on rational points, of weight −w₀ (`Data.w` at j =
0) and trivial tame part. -/
def muFlat := (D.exists_char_hasWeight 1 0).choose
```
