---
type: definition
title: "Chowla–Selberg constant of a prime d: Euler's constant minus the real part of the logarithmic derivative at 1 of the entire Legendre-symbol L-function"
status: draft
depends_on: [grh_entire_l]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "chowlaSelbergConst"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "35-35"
  statement_hash: "b6d870c00925"
  proof_hash: "96ca2dc6a5e0"
uses_definitions: []
---

## Statement

**Description.** For a prime $`d`$, $`C_{\mathrm{CS}}(d)`$ is the real number $`\gamma-\mathrm{Re}\big(\Lambda_{\psi_d}'(1)/\Lambda_{\psi_d}(1)\big)`$, where $`\Lambda_{\psi_d}`$ is the entire version of the Dirichlet $`L`$-function of the Legendre symbol modulo $`d`$.

**Scope and conventions.** Let $`d\in\mathbb N`$ be prime. Let $`\gamma`$ be the Euler–Mascheroni constant. Let $`\mathbf 1`$ be the trivial Dirichlet character modulo $`1`$ with values in $`\mathbb C`$.

- $`\chi_K`$ is the quadratic character $`\left(\frac{\cdot}{\mathbb Z/d\mathbb Z}\right)`$ of $`\mathbb Z/d\mathbb Z`$, the Legendre symbol $`\left(\frac{\cdot}{d}\right)`$, an integer-valued Dirichlet character modulo $`d`$.
- $`\psi_d:=\mathbf 1\chi_K`$ is the quadratic twist of $`\mathbf 1`$, a character modulo $`1\cdot d`$. It is the product of the character modulo $`1\cdot d`$ induced by $`\mathbf 1`$ (along $`1\mid 1\cdot d`$) and the character modulo $`1\cdot d`$ induced (along $`d\mid 1\cdot d`$) by $`\chi_K`$ with values pushed to $`\mathbb C`$ through $`\mathbb Z\to\mathbb C`$.
- For a character $`\chi`$ modulo $`M`$ (with $`M\neq 0`$), the [entire](grh_entire_l.md) $`L`$-function $`L^{\mathrm{ent}}(\chi,\cdot):\mathbb C\to\mathbb C`$, abbreviated $`\Lambda_\chi`$, is

  $`\displaystyle \Lambda_\chi(s)=L^{\mathrm{ent}}(\chi,s)=\begin{cases}L_1^{(M)}(s), & \chi=\mathbf 1_M,\\ L(\chi,s), & \chi\neq\mathbf 1_M.\end{cases}`$

  Here $`L_1^{(M)}`$ is the function equal to $`(s-1)L(\chi_{0,M},s)`$ for $`s\neq 1`$, where $`\chi_{0,M}=\mathbf 1_M`$ is the trivial character modulo $`M`$, and to $`\prod_{p\mid M}(1-p^{-1})`$ at $`s=1`$ (the value at $`s=1`$ is redefined).
- The logarithmic derivative of $`f:\mathbb C\to\mathbb C`$ is the function $`f'/f`$. The derivative $`f'(s)`$ is taken to be $`0`$ where $`f`$ is not differentiable, and division by $`0`$ is $`0`$. The definition assumes neither differentiability nor a nonzero denominator.

**Definition.** We write
```math
C_{\mathrm{CS}}(d):=\gamma-\mathrm{Re}\!\left(\frac{\Lambda_{\psi_d}'(1)}{\Lambda_{\psi_d}(1)}\right)\in\mathbb R,
```
where the quotient is the value at $`1`$ of $`\Lambda_{\psi_d}'/\Lambda_{\psi_d}`$ with the conventions above. The constant is defined for every prime $`d`$. No oddness hypothesis is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L35-L35)

```lean
def chowlaSelbergConst := .eulerMascheroniConstant - (logDeriv (entireL (@quadTwist 1 1 d _)) 1).re
```
