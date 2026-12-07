---
type: definition
title: "Jet size jet(j) = log j! − j·log(Ω/g)"
status: draft
depends_on: [grh_g_prod, grh_parameters_2, grh_data_2, grh_big_omega, grh_chowla_selberg_const, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.jetSize"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "147-147"
  statement_hash: "58cce79022e0"
  proof_hash: "8492c21e92a7"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) ($`N_0,d\in\mathbb N`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, $`N_0\nmid d+1`$) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$, with exponent $`s`$. For $`j\in\mathbb N`$, we write $`\mathrm{jet}(j)`$ for the jet size, the real number

```math
\mathrm{jet}(j)=\log(j!)-j\,\log\bigl(\Omega_{\mathrm{arch}}(P,s)/g\bigr).
```

Here $`\log`$ is the real logarithm, and $`\Omega_{\mathrm{arch}}(P,s)=\exp(C_{\mathrm{CS}})\cdot 2\pi/\mathrm{rd}_E`$ is the [archimedean constant divided by the root discriminant](grh_big_omega.md), where $`C_{\mathrm{CS}}=\gamma-\mathrm{Re}\,(L'/L)(1,\chi)`$ is the [Chowla–Selberg constant](grh_chowla_selberg_const.md) of $`d`$, with $`\chi`$ the Legendre symbol modulo $`d`$. Further, $`\mathrm{rd}_E`$ is the root discriminant of $`E=K(\zeta_{N_1})`$, where $`K=\mathbb Q(i\sqrt d)`$ is viewed as a subfield of $`\mathbb C`$ and $`N_1=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$ is the product of $`N_0`$ and the [tower degree](grh_tower_deg.md). Here $`g=g_0g_1`$ is the [product of the two level primes](grh_g_prod.md) of $`D`$, a natural number viewed as a real number. The division $`\Omega_{\mathrm{arch}}(P,s)/g`$ is real division. Other components of $`D`$ enter only through $`s`$ and $`g`$. At $`j=0`$ the value is $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L147-L147)

```lean
/-- For a natural number j, the real number log j! − j·log(Ω/g), with Ω = `Parameters.bigOmega` and
g = g₀g₁. -/
def jetSize := log (Nat.factorial j) - j * (P.bigOmega D.s / D.gProd).log
```
