---
type: definition
title: "Determinant theta kernel on the finite unitary group of the identity form"
status: draft
depends_on: [grh_mod_kernel, grh_std_space_2, grh_aut_char, grh_modulus_2]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "detKernel"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "24-25"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](grh_weil_data.md), and let $`\Phi`$ be its set of infinite places. Let $`n`$ be a finite index set, let $`\alpha\in\widehat{[U(1)]}`$ be a [character of the norm-one adeles](grh_aut_char.md), let $`c\colon\Phi\to\mathbb N`$, let $`\mathfrak m`$ be a [modulus](grh_modulus_2.md) of $`E`$, and let $`\Psi\colon\mathrm{Mat}_{n\times n}(\mathcal O_E/\mathfrak m)\to\mathbb C`$. Write $`I_n`$ for the [standard definite space](grh_std_space_2.md) on $`n`$ (identity Gram matrix and frame), $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$ for its finite adelic unitary group, and $`G(I_n)`$ for its full adelic unitary group (a unitary matrix at each infinite place times an element of $`G_f(E,n)`$). Let

```math
P_c=\prod_{\tau\in\Phi}\det\bigl(X_{\tau,i,j}\bigr)_{i,j\in n}^{\,c(\tau)}\in\mathbb C\bigl[X_{\tau,i,j}:\tau\in\Phi,\ i,j\in n\bigr],
```

the product over the infinite places of the $`c(\tau)`$-th powers of the determinants of the $`n\times n`$ matrices of variables at $`\tau`$.

The determinant kernel is the function on $`G_f(E,n)`$

```math
\Theta^{\det}_{n,\alpha,c,\mathfrak m}[\Psi](h)=\theta^{I_n,I_n}_{\alpha,\alpha}[\Psi,P_c]\bigl(1,(1,h)\bigr),\qquad h\in G_f(E,n),
```

where $`\theta^{I_n,I_n}_{\alpha,\alpha}[\Psi,P_c]`$ is the [theta kernel modulo](grh_mod_kernel.md) $`\mathfrak m`$ of the pair $`(I_n,I_n)`$ with characters $`\alpha,\alpha`$, residue-matrix function $`\Psi`$ and polynomial $`P_c`$, evaluated at the identity of $`G(I_n)`$ in the first variable and at the element $`(1,h)\in G(I_n)`$ (identity at every infinite place, $`h`$ at the finite places) in the second.
