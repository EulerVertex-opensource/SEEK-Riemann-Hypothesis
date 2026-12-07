---
type: definition
title: "The indexed norm-one adelic character"
status: draft
depends_on: [grh_mu_flat, grh_upsilon_u1, grh_data_h, grh_data_chi, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.μ₀"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "210-210"
  statement_hash: "9affb750eb3a"
  proof_hash: "b3b7dc794523"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Let $`s\in\mathbb N`$ be the exponent of $`D`$, and write $`E=E(P,s)`$ for the associated [CM field](grh_data_e.md) with its specified CM type. Let $`h=2r^8`$ be the [gap](grh_data_h.md) of $`D`$, where $`r`$ is the row rank. For each $`j\in\mathbb N`$, we write $`\mu_j^0`$ for the continuous circle-valued character of the norm-one adelic group $`U(1)(\mathbb A)`$ of $`E`$, trivial on the points in the diagonal image of $`E`$, defined below. Let $`\mu_{\mathrm{flat}}`$ be the fixed [chosen character of weight](grh_mu_flat.md) $`-w_0`$ and trivial tame part, where $`w_0=w(0,\cdot)`$ is the stage-zero weight, and let $`\chi`$ be the fixed [chosen character of weight zero and tame part](grh_data_chi.md) $`\omega`$. For each pair $`(P,s)`$, the [construction of Weil data](../assets/grh_gap_inst_weil_data_e.md) on $`E(P,s)`$ fixes a Weil datum. Write $`\upsilon`$ for its splitting character and $`\upsilon_{U(1)}`$ for its [restriction to the norm-one ideles](grh_upsilon_u1.md). The same $`\upsilon_{U(1)}`$ is used for every $`j`$. The defining formula is

```math
\mu_j^0=\mu_{\mathrm{flat}}\bigl(\upsilon_{U(1)}^{-h}\chi\bigr)^j.
```

Products and powers are pointwise. The exponent $`-h`$ is taken in $`\mathbb Z`$, so $`\upsilon_{U(1)}^{-h}=(\upsilon_{U(1)}^{-1})^h`$. The outer exponent $`j`$ is a natural number, including $`j=0`$, for which $`\mu_0^0=\mu_{\mathrm{flat}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L210-L210)

```lean
/-- The character μ_j⁰ = μ♭(υ^{−h}χ)^j of U(1)(𝔸), with μ♭ = `Data.muFlat`, χ = `Data.χ`, υ
the restricted splitting character and h the gap. -/
def μ₀ := D.muFlat * (WeilData.upsilonU1 ^ (-D.h : ℤ) * D.χ) ^ j
```
