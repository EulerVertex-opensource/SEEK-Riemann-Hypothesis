---
type: lemma
title: "Weight and tame part of the norm-one adelic character $\\mu_j^0$"
status: draft
source:
  kind: note
depends_on: [grh_mu_flat_has_weight, grh_chi_has_weight, grh_splitting_char_u1_weights]
uses_definitions: [grh_data_mu_0, grh_data_w, grh_data_omega, grh_upsilon_u1, grh_aut_char, grh_parameters_2, grh_data_2, grh_data_e, grh_mu_flat, grh_data_chi, grh_data_h, grh_has_weight, grh_data_b1, grh_data_b2, grh_data_h2, grh_splitting_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mu₀_hasWeight"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "213-215"
  statement_hash: "252acb1553fb"
  proof_hash: "e8950d131e09"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`j\in\mathbb N`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$ with its specified CM type. Write $`\upsilon_{U(1)}`$ for the [restriction of the splitting character](../definitions/grh_upsilon_u1.md) supplied by the Weil data of $`E`$ to the norm-one adeles $`U(1)(\mathbb A)`$. With the fixed characters $`\mu_{\mathrm{flat}}`$ (the [chosen character of weight](../definitions/grh_mu_flat.md) $`-w_0`$ and trivial tame part) and $`\chi`$ (the [chosen character of weight zero and tame part](../definitions/grh_data_chi.md) $`\omega`$) in $`\widehat{[U(1)]}`$, the group of [continuous characters of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md), and the [gap](../definitions/grh_data_h.md) $`h`$ of $`D`$, set

```math
\mu_j^0=\mu_{\mathrm{flat}}\bigl(\upsilon_{U(1)}^{-h}\chi\bigr)^j,
```

the [indexed norm-one adelic character](../definitions/grh_data_mu_0.md).

The character $`\mu_j^0`$ [has weight](../definitions/grh_has_weight.md) $`v\mapsto -w_j(v)`$ on the infinite places of $`E`$, where the natural-number values of the [weight](../definitions/grh_data_w.md) $`w_j`$ are viewed as integers before negation. Its tame part is the family $`w\mapsto\omega_w^{j}`$, where $`\omega=(\omega_w)_w`$ is the family of [residue characters](../definitions/grh_data_omega.md) and the power is taken pointwise in the groups of residue characters, with exponent $`j`$ viewed as an integer.

More explicitly, only finitely many finite places $`w`$ have $`\omega_w^j\ne 1`$. For every $`u\in U(1)(\mathbb A)`$ whose finite part $`u_f`$ is integral, the following identity holds in $`\mathbb C`$:

```math
\mu_j^0(u)=\left(\prod_{v\mid\infty}u_v^{-w_j(v)}\right)\prod_w^{\mathrm{fin}}\omega_w^j\bigl(\mathrm{red}_w(u_f)\bigr).
```

Here $`\mathrm{red}_w`$ reduces the $`w`$-component of the integral finite adele to the residue field of $`E_w`$, and $`\prod^{\mathrm{fin}}`$ denotes the finite-support product over the finite places, which multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ otherwise.

## Proof

By [the weight](grh_mu_flat_has_weight.md) of $`\mu_{\mathrm{flat}}`$, $`\mu_{\mathrm{flat}}`$ has weight $`-w_0`$ and trivial tame part. By [the weight](grh_chi_has_weight.md) of $`\chi`$, $`\chi`$ has weight zero and tame part $`\omega`$. Let $`u`$ be a norm-one adele with integral finite part $`u_f`$. Since CM conjugation preserves the integral finite adeles, $`u_f^{-1}=\overline{u_f}`$ is also integral. Thus $`u_f`$ is a unit of the integral finite adele ring, so the [unit formula for the splitting character](../definitions/grh_splitting_char.md) applies. At each infinite place $`u_v\overline{u_v}=1`$, hence $`|u_v|=1`$ and the formula gives $`\upsilon_{U(1)}(u)=\prod_{v\mid\infty}u_v`$. Every finite reduction of $`u_f`$ is nonzero, so each trivial residue character takes value $`1`$ there. This gives constant weight $`1`$ and trivial tame part as in [part 1 of the splitting-character weight formula](grh_splitting_char_u1_weights.md). Applying part 2 with the integer exponent $`-h`$ gives constant weight $`-h`$ and trivial tame part for $`\upsilon_{U(1)}^{-h}`$.

The product rule for weights adds the weights and multiplies the tame parts pointwise. Thus $`\upsilon_{U(1)}^{-h}\chi`$ has constant weight $`-h`$ and tame part $`\omega`$. By the power rule for weights, raising this character to the integer power $`j`$ multiplies its weight by $`j`$ and gives tame part $`\omega^j`$. Since $`j`$ is a natural number, that integer power agrees with the natural power in the definition of $`\mu_j^0`$, including at $`j=0`$. Applying the product rule again with $`\mu_{\mathrm{flat}}`$ gives weight $`v\mapsto -w_0(v)-jh`$ and tame part $`1\cdot\omega^j=\omega^j`$.

For each infinite place $`v`$, let $`b(v)`$ be the [thick-place base weight](../definitions/grh_data_b1.md) $`b_1`$ if $`v\in\mathrm{Thick}`$, the finite set of thick places of $`D`$, and the [nonthick base weight](../definitions/grh_data_b2.md) $`b_2`$ otherwise. By definition of the weight, $`w_j(v)=b(v)+jh+h_2`$, with $`h_2`$ the [half-gap](../definitions/grh_data_h2.md), so $`w_0(v)=b(v)+h_2`$. Viewing these identities in $`\mathbb Z`$, $`-w_0(v)-jh=-w_j(v)`$. Hence $`\mu_j^0`$ has weight $`-w_j`$ and tame part $`\omega^j`$, which gives both the finiteness assertion and the stated evaluation formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L213-L215)

```lean
/-- For every natural number j, the character μ_j⁰ of U(1)(𝔸) has weight −w_j and tame part ω^j. -/
lemma mu₀_hasWeight : (D.μ₀ j).HasWeight (-D.w j ·) (D.ω ^ (j : ℤ)) := by
  convert! D.muFlat_hasWeight.mul
    (((WeilData.hasWeight_upsilonU1_zpow _).mul D.chi_hasWeight).zpow j) <;> simp; grind
```
