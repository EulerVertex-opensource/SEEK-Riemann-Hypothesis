---
type: definition
title: "Product kernel over the infinite places"
status: draft
depends_on: [grh_g_inf_2, grh_hc_param_2, grh_ds_kernel, grh_ds_coeff, grh_formal_degree, grh_cm_type_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "typeKernel"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "135-135"
  statement_hash: "f50abab931f6"
  proof_hash: "b529a4b3bf39"
uses_definitions: []
---

## Statement

Let $`E`$ be a field equipped with a CM type, $`n`$ a finite index set, $`l:V_E^\infty\to(n\to\mathbb Z)`$ a family of [Harish-Chandra parameters](grh_hc_param_2.md) indexed by the infinite places, $`s:n\to\mathbb Z^\times`$ a sign function, and $`x\in G_\infty(E,s)`$, the [archimedean unitary group](grh_g_inf_2.md). For each $`w`$ write $`l(w)=2\lambda_w`$. We write $`e_{l,s}`$ for the type kernel, the complex-valued product of the [discrete-series kernels](grh_ds_kernel.md) with parameters $`l(w)`$ over all infinite places of $`E`$:
```math
e_{l,s}(x)
:=\prod_{w\in V_E^\infty}
e_{\lambda_w}(x(w))\in\mathbb C.
```
Here the domains are
```math
J_s=\mathrm{diag}(s(i))_{i\in n},\qquad
U(J_s)=\{g\in\mathrm{GL}_n(\mathbb C):g^*J_sg=J_s\},\qquad
G_\infty(E,s)=\{x:V_E^\infty\to U(J_s)\}.
```
The signs are integer units, hence $`\pm1`$, viewed in $`\mathbb C`$, and $`g^*`$ denotes conjugate transpose. Infinite places are the real-valued absolute values induced by embeddings $`E\hookrightarrow\mathbb C`$. The Harish-Chandra parameters for $`s`$ are exactly the elements of $`\mathbb Z^n`$, so no additional restriction on $`l(w)`$ is imposed. For a parameter $`a=2\lambda\in\mathbb Z^n`$, the kernel is
```math
e_{\lambda}(g)
=\deg_\lambda\,
\overline{\psi_{\lambda}(g)},\qquad
\deg_\lambda
=\left(\int_{g\in U(J_s)}\lVert\psi_{\lambda}(g)\rVert^2\right)^{-1},
```
where $`\psi_\lambda`$ is the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md) and $`\deg_\lambda`$ is the [formal degree](grh_formal_degree.md), using the measure on $`U(J_s)`$ fixed in the definition of the formal degree and viewing the real formal degree in $`\mathbb C`$. The integral is assigned zero when its integrand is not integrable, and the inverse of zero is zero; no integrability or nonvanishing hypothesis is added. The product is finite, with empty product equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L135-L135)

```lean
abbrev _root_.typeKernel (l : _ → n → ℤ) (s : n → _) (x : GInf E s) := ∏ w, dsKernel (l w) (x w)
```
