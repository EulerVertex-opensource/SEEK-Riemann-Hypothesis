---
type: lemma
title: "Weight and trivial tame part of the character μ♭"
status: draft
source:
  kind: note
depends_on: [grh_exists_char_has_weight]
uses_definitions: [grh_mu_flat, grh_data_w, grh_parameters_2, grh_data_2, grh_data_e, grh_has_weight, grh_data_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.muFlat_hasWeight"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "108-108"
  statement_hash: "8398d9524126"
  proof_hash: "b8154c178a24"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$. The fixed continuous circle-valued character $`\mu_{\mathrm{flat}}`$ of the norm-one adeles of $`E`$, trivial on rational points (the [chosen character of weight](../definitions/grh_mu_flat.md) $`-w_0`$ and trivial tame part), has weight $`v\mapsto -w_0(v)`$ on the infinite places $`v`$ of $`E`$, where $`w_0(v)=w(0,v)\in\mathbb N`$ is the [weight](../definitions/grh_data_w.md) at stage $`0`$, viewed in $`\mathbb Z`$. Its tame part is the family $`\psi_w=1`$ of trivial multiplicative characters of the residue fields $`k_w`$ at all finite places $`w`$ of $`E`$.

In the sense of [weights and tame residue characters](../definitions/grh_has_weight.md), this says that $`\{w:\psi_w\ne 1\}`$ is finite and that, for every norm-one adele $`u=(u_\infty,u_f)`$ whose finite part is integral at every finite place,
```math
\mu_{\mathrm{flat}}(u)=\left(\prod_{v\mid\infty}u_v^{-w_0(v)}\right)\left(\prod_w^{\mathrm f}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right).
```
Here $`u_v`$ is the complex component at the infinite place $`v`$ for the chosen CM type, $`\mathrm{red}_w`$ is the reduction modulo $`w`$, which reduces the integral finite part to $`k_w`$, and $`\prod^{\mathrm f}`$ denotes the finite-support product, which multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ otherwise.

## Proof

Apply the [existence of a character with prescribed weight and tame part](grh_exists_char_has_weight.md) to $`D`$ with the natural-number arguments $`a=1`$ and $`n=0`$. It gives a character with weight $`v\mapsto (-1)\cdot w_0(v)`$ in $`\mathbb Z`$ and tame family $`\omega^0`$, where $`\omega`$ is the family of [residue characters](../definitions/grh_data_omega.md). By definition, $`\mu_{\mathrm{flat}}`$ is the witness selected from this very existence statement, so it satisfies both conditions of having this weight and this tame family.

For every infinite place $`v`$, multiplication by $`-1`$ in $`\mathbb Z`$ sends $`w_0(v)`$ to its negative. The weight functions are thus equal pointwise. Moreover $`\omega^0=1`$ in the monoid of families of residue characters, whose identity is the trivial character at each finite place. Substituting these two equalities gives the required evaluation formula and finiteness condition. The set of finite places with nontrivial tame character is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L108-L108)

```lean
/-- The character μ♭ = `Data.muFlat` of U(1)(𝔸) has weight σ ↦ −w₀(σ) and trivial tame part. -/
lemma muFlat_hasWeight : D.muFlat.HasWeight (-D.w 0 ·) 1 := by grind [muFlat, pow_zero]
```
