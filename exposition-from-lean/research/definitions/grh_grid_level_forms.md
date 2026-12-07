---
type: definition
title: "Forms of principal congruence level on the grid node $`Z_{i,0}`$"
status: draft
depends_on: [grh_grid_space, grh_grid_kernel, grh_grid_level_gen, grh_grid_index, grh_grid_signs, grh_grid_param, grh_type_kernel, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridLevelForms"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "112-113"
  statement_hash: "e368265d2369"
  proof_hash: "5747c3a6f202"
uses_definitions: [grh_principal_level, grh_space_form]
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and let $`i\in\mathbb N`$. Let $`E`$ be the CM field of $`D`$, let $`I_i=I_{\mathrm{true}}(0,i)`$ be the [index set of the grid node](grh_grid_index.md), and let $`\sigma_i=\epsilon^{0}_{\mathrm{true},0,i}`$ be the [signs at the grid node](grh_grid_signs.md). At the [grid node](grh_data_node.md) $`(\mathrm{true},0,i)`$, which represents $`Z_{i,0}`$, the offset-zero [framed Hermitian space](grh_grid_space.md) is $`V_i=V_{\mathrm{true}}(0,i)`$. Write $`G_{\infty,i}=G_\infty(E,\sigma_i)`$ for the product over the infinite places of the complex unitary groups of $`\mathrm{diag}(\sigma_i)`$, $`G_{f,i}=G_f(E,I_i)`$ for the finite adelic unitary group of the identity matrix, and $`G_i=G_{\infty,i}\times G_{f,i}`$.

Let $`\lambda_i=l^{0}_{\mathrm{true},0,i}`$ be the [doubled parameter at the grid node](grh_grid_param.md). The kernel $`e_i\colon G_{\infty,i}\to\mathbb C`$ is the [archimedean kernel at the grid node](grh_grid_kernel.md) $`e^-_{\mathrm{true}}(0,i)=e_{-\lambda_i,\sigma_i}`$, the [type kernel](grh_type_kernel.md) of the negated parameter, using the negated-parameter member of the kernel pair. Write $`V_i=(J_i,x_i)`$ and let $`\Gamma_{V_i}`$ be the image of $`U(J_i)(E)`$ in $`G_i`$ under $`u\mapsto x_i^{-1}u x_i`$, with $`u`$ embedded diagonally in adelic coordinates. The ambient [space of forms of type](grh_space_form.md) $`e_i`$ $`\mathcal A(V_i,e_i)`$ consists of continuous functions $`F\colon G_i\to\mathbb C`$ that are left invariant under $`\Gamma_{V_i}`$ and right invariant under $`\{1\}\times K`$ for some open subgroup $`K\le G_{f,i}`$. These functions must also admit a real bound $`C`$ with $`\|F(x)\|\le C`$ for every $`x\in G_i`$ and satisfy $`R_\infty(e_i)F=F`$ whenever $`e_i`$ is integrable, where $`R_\infty`$ is the right convolution over the archimedean unitary group.

Set $`a_D=\overline{\pi_G}^{\,b_1}\in\mathcal O_E`$, the [grid-level generator](grh_grid_level_gen.md), where $`\overline{\pi_G}`$ is the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$ and $`b_1`$ is the thick-place base weight of $`D`$. Let $`\widehat{\mathcal O}_E`$ be the finite adeles integral at every finite place and $`K_0=G_{f,i}\cap\mathrm{GL}_{I_i}(\widehat{\mathcal O}_E)`$. The principal congruence level is

```math
K(a_D)=\{k\in K_0\mid (k-1)_{uv}\in a_D\widehat{\mathcal O}_E\text{ for every }u,v\in I_i\},
```

where $`a_D`$ acts through its image in the finite adeles. We write $`\mathcal F^{\mathrm{lev}}_{\mathrm{true}}(0,i)`$ for the complex submodule

```math
\bigl\{F\in \mathcal A(V_i,e_i)\mid F(x(1,k))=F(x)\text{ for every }k\in K(a_D)\text{ and every }x\in G_i\bigr\}.
```

This is the level space for finite right translation and the trivial character of $`K(a_D)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L112-L113)

```lean
/-- The forms on Z_{i,0} of the type of `Data.GridForm` fixed by the principal level of
`Data.gridLevelGen`. -/
abbrev gridLevelForms i :=
  levelSpace ((gridSpace ..).formRep (D.gridKernel true 0 i true)) (principalLevel _ D.gridLevelGen)
```
