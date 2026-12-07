---
type: definition
title: "Lift of a tame character to a norm-one adelic character"
status: draft
depends_on: [grh_data_mu_0, grh_data_tame_char, grh_parameters_2, grh_data_2, grh_data_e, grh_aut_char, grh_has_weight, grh_data_n_2, grh_mu_flat, grh_data_chi, grh_data_omega, grh_upsilon_u1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftChar"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "218-218"
  statement_hash: "492cad189f35"
  proof_hash: "74e407d757c6"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Let $`s`$ be the tower exponent of $`D`$ and $`E=K(\zeta)`$ its [CM field](grh_data_e.md), where $`K`$ is the quadratic field of $`P`$ and $`\zeta`$ is a primitive root of unity of order $`N_1`$. Use the CM type specified by $`P`$ at $`s`$. Write $`U(1)(\mathbb A_E)=\{u\in\mathbb A_E:uu^*=1\}`$, where $`*`$ is the adelic CM involution. The group $`\widehat{[U(1)]}`$ of [automorphic characters](grh_aut_char.md) of $`E`$ consists of continuous homomorphisms from $`U(1)(\mathbb A_E)`$ to the unit circle that take the value $`1`$ on every norm-one adele in the diagonal image of $`E`$.

A [tame character](grh_data_tame_char.md) $`\vartheta`$ for $`D`$ consists of an underlying character $`\vartheta_{\mathrm{aut}}\in\widehat{[U(1)]}`$, a finite set $`Q`$ of finite places of $`E`$, and a family $`(\psi_w)_w`$ of complex-valued multiplicative characters of the residue fields at the finite places. The weight-zero condition, that $`\vartheta_{\mathrm{aut}}`$ has [weight](grh_has_weight.md) $`0`$ and tame part $`\psi`$, requires $`\{w:\psi_w\ne 1\}`$ to be finite and requires the following equality for every $`u\in U(1)(\mathbb A_E)`$ whose finite part $`u_f`$ is integral at every finite place.
```math
\vartheta_{\mathrm{aut}}(u)=\prod_w^{\mathrm{fin}}\psi_w(\mathrm{red}_w(u_f)).
```
Here $`\mathrm{red}_w`$ denotes the reduction to the residue field at $`w`$. The finite-support product multiplies the factors different from $`1`$, with value $`1`$ if there are infinitely many such factors. It is further required that $`\psi_w=1`$ for every $`w\notin Q`$, that $`\bar w\notin Q`$ for every $`w\in Q`$, and that
```math
\gcd\!\left(g_0g_1N,\prod_{w\in Q}q_w\right)=1,
```
where $`\bar w`$ is the conjugate place, $`g_0,g_1`$ are the two level primes of $`D`$, $`N`$ is the [chosen prime level](grh_data_n_2.md), and $`q_w`$ is the absolute norm of $`w`$, equivalently the size of its residue field.

For such a $`\vartheta`$ and each $`j\in\mathbb N`$, we write $`\mu_j\in\widehat{[U(1)]}`$ for the lift of $`\vartheta`$, defined by
```math
\mu_j=\mu_j^0\,\vartheta_{\mathrm{aut}},\qquad
\mu_j^0=\mu_{\mathrm{flat}}\bigl(\upsilon_{U(1)}^{-h}\chi\bigr)^j,
```
where $`\mu_j^0`$ is the [indexed norm-one adelic character](grh_data_mu_0.md). Here $`\mu_{\mathrm{flat}}`$ is the fixed [chosen character of weight](grh_mu_flat.md) $`-w_0`$ with trivial tame part, $`\chi`$ is the fixed [chosen character of weight zero](grh_data_chi.md) with tame part the family $`\omega`$ of [residue characters](grh_data_omega.md), and $`\upsilon_{U(1)}`$ is the [restriction of the splitting character](grh_upsilon_u1.md) from the specified Weil data for $`E`$ to the norm-one ideles. The gap is $`h=2r^8`$, with $`r`$ the row rank of $`D`$. Multiplication and powers are pointwise in the character group. The exponent $`-h`$ is taken in $`\mathbb Z`$, and at $`j=0`$ the lift is $`\mu_{\mathrm{flat}}\vartheta_{\mathrm{aut}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L218-L218)

```lean
/-- For a tame character ϑ and a natural number j, the character μ_j⁰ϑ of U(1)(𝔸). -/
def liftChar ϑ j := D.μ₀ j * TameChar.toAutChar ϑ
```
