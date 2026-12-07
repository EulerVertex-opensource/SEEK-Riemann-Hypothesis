---
type: definition
title: "The constant Ω"
status: draft
depends_on: [grh_chowla_selberg_const, grh_parameters_e, grh_parameters_2, grh_tower_deg, grh_entire_l]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.bigOmega"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "87-87"
  statement_hash: "8dc4cd4d5225"
  proof_hash: "c8965aee16e4"
uses_definitions: []
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](grh_parameters_2.md), so $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$ and $`N_0\nmid d+1`$. Let $`s`$ be a natural number. Let $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$ be the subfield of $`\mathbb C`$ attached to $`d`$. Let $`N_1=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md) of $`s`$. Let $`E=E(P,s)=K(\zeta_{N_1})`$ be the [cyclotomic extension](grh_parameters_e.md) of $`K`$, which is $`K`$ adjoined a primitive $`N_1`$-th root of unity. Let $`\chi=\mathbf 1\chi_K`$ be the twist of the trivial character $`\mathbf 1`$ of level $`1`$: the trivial character with its level changed to $`d`$, multiplied by the Legendre-symbol character $`\chi_K=\left(\frac{\cdot}{d}\right)`$ (the quadratic character modulo $`d`$, mapped into $`\mathbb C`$). So $`\chi`$ is the Legendre character, a Dirichlet character of level $`1\cdot d`$. Let $`L^{\mathrm{ent}}(\chi,\cdot)`$ be the [entire](grh_entire_l.md) $`L`$-function of $`\chi`$: it is $`L(\cdot,\chi)`$ when $`\chi\neq 1`$, and the continuation of $`(z-1)L(z,\chi)`$ when $`\chi=1`$. The [Chowla–Selberg constant](grh_chowla_selberg_const.md) is $`C_{\mathrm{CS}}(d)=\gamma-\mathrm{Re}\bigl(L^{\mathrm{ent}\prime}(\chi,1)/L^{\mathrm{ent}}(\chi,1)\bigr)`$, where $`\gamma`$ is the Euler–Mascheroni constant. We write $`\Omega_{\mathrm{arch}}(P,s)\in\mathbb R`$ for

```math
\Omega_{\mathrm{arch}}(P,s)=\exp\bigl(C_{\mathrm{CS}}(d)\bigr)\cdot\frac{2\pi}{\mathrm{rd}(E)}.
```

Here $`\mathrm{rd}(E)=|\mathrm{disc}E|^{1/[E:\mathbb Q]}`$ is the root discriminant of the number field $`E`$, as a real number. In words, $`\Omega_{\mathrm{arch}}(P,s)=\exp\bigl(\gamma-\mathrm{Re}L'/L(1,\chi_K)\bigr)\cdot 2\pi/\mathrm{rd}(E)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L87-L87)

```lean
/-- The real number Ω = exp(γ − Re L′/L(1, χ_K))·2π/rd_E, with γ Euler's constant and rd_E the
root discriminant of E. -/
def bigOmega := (chowlaSelbergConst P.d).exp * (2 * .pi / rootDiscr (P.E s))
```
