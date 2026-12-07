---
type: definition
title: "Forms fixed by the principal level at the chosen places"
status: draft
depends_on: [grh_type_kernel, grh_param_w, grh_data_chosen, lib_unitary_group_hermitian_adelic, grh_row_index, grh_space_2, grh_space_form, grh_ds_kernel, grh_g_inf_2, grh_row_parameter, grh_basis_number, grh_chosen_place, grh_pi_g_bar, grh_level_of_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.principalForms"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "105-106"
  statement_hash: "be360f5fa204"
  proof_hash: "8ccac2b01023"
uses_definitions: [grh_form_rep]
---

## Statement

Let $`D`$ be admissible data for parameters $`P`$, with CM field $`E`$ and [row index set](grh_row_index.md) $`I_Y`$. Let $`\varepsilon:I_Y\to\mathbb Z^\times`$ be a sign function and $`V`$ a [Hermitian space with an adelic point](grh_space_2.md) over $`E`$ on $`I_Y`$ with signs $`\varepsilon`$. We write $`\mathcal F_D(V)`$ for the principal forms on $`V`$: the complex submodule of the space $`\mathcal A(V,e)`$ of [forms of type](grh_space_form.md) $`e`$ fixed by the level subgroup defined by identity reduction at every chosen place.

Define
```math
e:G_\infty(E,\varepsilon)\longrightarrow\mathbb C,\qquad e(x)=\prod_{\tau\in V_E^\infty}e_{\lambda_\tau}\bigl(x(\tau)\bigr),\qquad 2\lambda_\tau=l_W(\tau),
```
the [product kernel over the infinite places](grh_type_kernel.md) $`e=e_{l_W,\varepsilon}`$, built from the [discrete-series kernels](grh_ds_kernel.md) $`e_\lambda`$. Here $`G_\infty(E,\varepsilon)=\prod_{\tau\in V_E^\infty}U(\mathrm{diag}(\varepsilon))`$ is the [archimedean unitary group](grh_g_inf_2.md), with $`U`$ the sign unitary group, and the [doubled row parameter](grh_param_w.md) is
```math
l_W(\tau)(i)=2\,l^{\mathrm{row}}_\tau\bigl(\beta(i)\bigr),
```
with $`l^{\mathrm{row}}_\tau`$ the [row parameter](grh_row_parameter.md) and $`\beta`$ the [numbering of the basis indices](grh_basis_number.md). Let $`I=\bigsqcup_i\mathcal P_i`$ and, for $`a=(i,w)\in I`$, let $`w(a)=w`$ be the [underlying finite place](grh_data_chosen.md) of $`a`$, so that $`\mathbf w=(w(a))_{a\in I}`$. Here $`\mathcal P_i`$ is the set of [chosen places](grh_chosen_place.md): finite places whose prime ideals contain both $`\overline{\pi_G}`$ [↗](grh_pi_g_bar.md) and the image in $`\mathcal O_E`$ of $`g_i`$. Define the [level subgroup](grh_level_of_2.md)
```math
K=K(\mathbf w,\{1\})
=\left\{h\in K_0(E,I_Y):\ \forall a\in I,\ \mathrm{red}_{w(a)}(h)=1\right\},
```
viewed as a subgroup of the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,I_Y)`$ through the inclusion of the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0(E,I_Y)`$, where $`\mathrm{red}_w`$ is the reduction modulo $`w`$. The symbol $`\{1\}`$ denotes the trivial subgroup of $`\prod_{a\in I}\mathrm{GL}_{I_Y}(k_{w(a)})`$, where $`k_w`$ is the residue field at $`w`$.

With $`R_{V,e}:G_f(E,I_Y)\to\mathrm{End}_{\mathbb C}(\mathcal A(V,e))`$ the finite-adelic right translation, the exact definition is
```math
\mathcal F_D(V)
=\left\{F\in\mathcal A(V,e):\ \forall h\in K,\ R_{V,e}(h)F=F\right\}
\ \leq_{\mathbb C}\ \mathcal A(V,e).
```
Addition and complex scalar multiplication are inherited from $`\mathcal A(V,e)`$. This is the level space whose character is the constant-one character composed with the reduction homomorphism $`\mathrm{red}_{\mathbf w}|_K:K\to\{1\}`$, so its value is $`1`$ for every $`h\in K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L105-L106)

```lean
abbrev principalForms :=
  levelSpace (V.formRep (typeKernel D.paramW s)) _ (.comp 1 (levelOf.reduction D.chosen ⊥))
```
