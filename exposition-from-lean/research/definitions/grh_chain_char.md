---
type: definition
title: "Chain character μ_j⁰ϑ^j of U(1)(𝔸) used for lift j of a chain"
status: draft
depends_on: [grh_data_2, grh_lift_char, grh_parameters_n1, grh_aut_char, grh_g_prod, grh_data_n_2, grh_data_mu_0, grh_mu_flat, grh_data_chi, grh_upsilon_u1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chainChar"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "32-32"
  statement_hash: "2d8d878afd23"
  proof_hash: "144014fc704b"
uses_definitions: []
---

## Statement

Fix parameters $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$. Let $`E=K(\zeta)`$ be the CM field of $`D`$, where $`\zeta`$ is a primitive root of unity of order $`N_1(s)=3^{a_s}2^sN_0`$ (the [cyclotomic order](grh_parameters_n1.md)) and $`s`$ is the exponent of $`D`$, with the CM type given by $`P`$ at $`s`$. Let $`\widehat{[U(1)]}`$ be the [group of continuous circle-valued characters](grh_aut_char.md) of $`U(1)(\mathbb A)`$, the norm-one adeles of $`E`$, that are trivial on elements coming from $`E`$. Let $`\vartheta`$ be a tame character of $`D`$: an element $`\vartheta_{\mathrm{aut}}`$ of $`\widehat{[U(1)]}`$ of weight $`0`$, with tame part $`\psi`$ supported on a finite set $`Q`$ of finite places whose norms are prime to $`gN`$, with $`Q`$ disjoint from its conjugate. Here $`g`$ is the [product of the two level primes](grh_g_prod.md) and $`N`$ is the [chosen prime level](grh_data_n_2.md). For a natural number $`j`$, we write $`\mu_j^0\vartheta^j`$ for the chain character

```math
\mu_j^0\vartheta^j:=\mu_j(\vartheta^j)=\mu_j^0\cdot(\vartheta^j)_{\mathrm{aut}},
```

computed in the group $`\widehat{[U(1)]}`$, where $`\mu_j(\vartheta^j)`$ is the [lift character](grh_lift_char.md) of index $`j`$ of the tame character $`\vartheta^j`$. Here $`\vartheta^j`$ is the tame character with the same $`Q`$, underlying character $`\vartheta_{\mathrm{aut}}^j`$, and tame part $`\psi^j`$. The factor $`\mu_j^0`$, the [indexed norm-one adelic character](grh_data_mu_0.md), is defined as $`\mu_{\mathrm{flat}}\cdot(\upsilon_{U(1)}^{-h}\chi)^j`$, where $`\mu_{\mathrm{flat}}`$ is the [chosen character of weight](grh_mu_flat.md) $`-w_0`$ with trivial tame part, $`\chi`$ is the [chosen weight-zero character](grh_data_chi.md) of $`D`$, $`\upsilon_{U(1)}`$ is the [restriction of the splitting character to the norm-one ideles](grh_upsilon_u1.md), and $`h`$ is the weight gap of $`D`$. Both multiplications are pointwise products of characters, which is the group law of $`\widehat{[U(1)]}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L32-L32)

```lean
/-- For a tame character ϑ and a natural number j, the character μ_j⁰ϑ^j of U(1)(𝔸), used for
lift j of a chain; μ_j⁰ = `Data.μ₀` j. -/
noncomputable abbrev Data.chainChar (D : Data P) ϑ j := D.liftChar (.pow ϑ j) j
```
