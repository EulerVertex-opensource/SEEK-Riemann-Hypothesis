---
type: definition
title: "Determinant theta class sum attached to a character and a tame part"
status: draft
depends_on: [grh_det_kernel, grh_std_class_sum, grh_char_of_tame_part, grh_modulus_2, lib_unitary_group_hermitian_adelic]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "detPeriod"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "29"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a Weil datum, let $`\Phi`$ be its set of infinite places, let $`n`$ be a finite index set, $`\alpha\in\widehat{[U(1)]}`$, $`c\colon\Phi\to\mathbb N`$, and $`\mathfrak m`$ a [modulus](grh_modulus_2.md) of $`E`$. Let $`\psi=(\psi_w)_w`$ be a family of complex-valued multiplicative characters of the residue fields $`k_w`$, indexed by all finite places $`w`$ of $`E`$, and let $`\chi_\psi=\prod_{w\mid\mathfrak m}\psi_w`$ be the [character](grh_char_of_tame_part.md) of $`\mathcal O_E/\mathfrak m`$ attached to the tame part. Let $`K_0\le G_f(E,n)`$ be the [stabilizer of the standard lattice](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the elements of the finite adelic unitary group of the identity form lying in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Write $`\Gamma=\Gamma_{I_n,f}`$ for the image of the rational unitary group of the identity form under the entrywise map to the finite adeles.

The determinant period is the complex number

```math
\Lambda_n(\alpha,c,\mathfrak m,\psi)=\sum_{\Gamma\backslash G_f(E,n)/K_0}\Theta^{\det}_{n,\alpha,c,\mathfrak m}\bigl[x\mapsto\chi_\psi(\det x)\bigr],
```

the [class sum for the standard definite space](grh_std_class_sum.md) at level $`K_0`$ of the [determinant kernel](grh_det_kernel.md) $`h\mapsto\Theta^{\det}_{n,\alpha,c,\mathfrak m}[\Psi](h)`$ with residue-matrix function $`\Psi(x)=\chi_\psi(\det x)`$ for $`x\in\mathrm{Mat}_{n\times n}(\mathcal O_E/\mathfrak m)`$.
