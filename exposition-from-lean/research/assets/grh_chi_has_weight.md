---
type: lemma
title: "The character χ has weight zero and tame part ω"
status: draft
source:
  kind: note
depends_on: [grh_exists_char_has_weight]
uses_definitions: [grh_data_chi, grh_data_omega, grh_parameters_2, grh_data_2, grh_data_e, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chi_hasWeight"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "111-111"
  statement_hash: "9a351ac72ce2"
  proof_hash: "f9c2231d4366"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$ with its specified CM type, let $`\chi`$ be the [selected character](../definitions/grh_data_chi.md), a continuous circle-valued character of the norm-one adeles of $`E`$ that is trivial on rational points, and let $`\omega_w`$ be the specified [residue character](../definitions/grh_data_omega.md) of the residue field at each finite place $`w`$ of $`E`$.

Then $`\chi`$ [has weight](../definitions/grh_has_weight.md) the zero function on the infinite places of $`E`$ and tame part $`\omega`$. Explicitly, the set of finite places $`w`$ for which $`\omega_w`$ differs from the trivial multiplicative character is finite. For every norm-one adele $`u`$ whose finite part $`u_f`$ is integral, one has the equality in $`\mathbb C`$

```math
\chi(u)=\prod_{w\text{ finite}}^{\mathrm f}\omega_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

Here $`\mathrm{red}_w`$ is the reduction modulo $`w`$ of the local component of the integral finite adele. The finite product $`\prod^{\mathrm f}`$ multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ when there are infinitely many.

## Proof

Apply [the existence of a character with prescribed weight and tame part](grh_exists_char_has_weight.md) to $`D`$ with the natural-number arguments $`a=0`$ and $`n=1`$. It gives an automorphic character of weight $`v\mapsto -0\cdot w_0(v)`$, with the natural number $`w_0(v)`$ viewed in $`\mathbb Z`$, and tame part $`\omega^1`$. By definition, $`\chi`$ is the witness selected from this very existence statement, so these weight and tame-part data hold for $`\chi`$ itself.

At each infinite place $`v`$, the displayed weight is zero by negation of zero and multiplication by zero. Thus it is the zero function. Also $`\omega^1=\omega`$. The selected witness therefore has weight $`0`$ and tame part $`\omega`$.

The finiteness requirement in the definition of having a weight gives the stated finiteness of the set of places where $`\omega_w`$ differs from the trivial character. For each $`u`$ with integral finite part, its product formula gives the stated finite product multiplied by the archimedean product $`\prod_{v\mid\infty}u_v^0`$. Every factor of that archimedean product is $`1`$, since an integer zeroth power is $`1`$, so the product is $`1`$. This yields the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L111-L111)

```lean
/-- The character χ = `Data.χ` of U(1)(𝔸) has weight 0 and tame part ω = `Data.ω`. -/
lemma chi_hasWeight : D.χ.HasWeight 0 D.ω := by rw [Pi.zero_def]; grind [χ, pow_one]
```
