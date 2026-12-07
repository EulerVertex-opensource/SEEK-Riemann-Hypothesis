---
type: definition
title: "Chain of theta lifts along the definite end of the grid"
status: draft
depends_on: [grh_chain_2, grh_end_kernel, grh_end_datum, grh_end_to_alg_form, grh_m_fold_twist, grh_grid_modulus, grh_node_index, grh_grid_index, grh_end_weight_data, grh_alg_form, grh_weyl_index, grh_weight_rep, grh_grid_space, grh_type_kernel, grh_grid_param, grh_grid_signs, grh_ds_kernel, grh_is_hc_param_2, grh_vacuum_scale, grh_vacuum_datum, grh_theta_kernel_2, grh_is_lift_weight, grh_jet_scale, grh_grid_char, grh_end_level, grh_node_level, grh_kernel_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endChain"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "230-230"
  statement_hash: "9b16b4d771ba"
  proof_hash: "b285aff4e88b"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D\in\mathrm{Data}(P)`$, and an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}(D)`$, where $`m`$ is the number of theta lifts of $`D`$. Let $`E`$ be the CM field of $`D`$. Let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$, write $`\mathfrak m_\vartheta`$ also for its underlying ideal, and put $`R=\mathcal O_E/\mathfrak m_\vartheta`$. Take an edge tuple $`S`$ for $`\vartheta`$. For every ordered pair of grid nodes $`(p,q)`$, each a triple in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, the tuple gives a matrix $`S(p,q)`$ over $`R`$ whose columns are indexed by the [basis index set](grh_node_index.md) $`I_p`$ and whose rows are indexed by $`I_q`$.

Choose $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`j\in\mathbb N`$. Write $`p_i=(z,i,m)`$ and $`I_i=I_z(i,m)`$, the [index set](grh_grid_index.md) of $`p_i`$. Let $`\kappa=\kappa^{\mathrm{end}}_z`$ and $`(e_i)_{i\ge0}=(e^{\mathrm{end}}_{z,i})_{i\ge0}`$ be the weight components of the [end weight data](grh_end_weight_data.md) for $`D,z`$. Here $`\kappa`$ gives a natural-number column multiplicity for each infinite place of $`E`$ and each natural-number height, and each $`e_i`$ is an integer-valued function on the infinite places of $`E`$. Put $`A_i=\mathcal A^{\mathrm{sm}}_{\kappa,e_i}(I_i)`$, the space of [algebraic forms](grh_alg_form.md) of weight $`(\kappa,e_i)`$. Its elements are functions $`\phi`$ on the finite adelic unitary group of the standard definite space on $`I_i`$, valued in $`\mathbb C^{I_{I_i,\kappa}}`$, where $`I_{I_i,\kappa}`$ is the [Weyl index set](grh_weyl_index.md). They have open right stabilizer and satisfy $`\phi(\gamma_f g)=\rho_i(\gamma)\phi(g)`$ for each rational unitary element $`\gamma`$, where $`\gamma_f`$ is its finite adelic image and $`\rho_i`$ is the [weight representation](grh_weight_rep.md) of weight $`(\kappa,e_i)`$ of the standard space.

Take $`F\in\mathcal A(V,u)`$, where $`V=V_z(0,m)`$ is the [Hermitian space at the grid node](grh_grid_space.md) $`(z,0,m)`$ with offset $`0`$, and $`u`$ is the [product kernel over the infinite places](grh_type_kernel.md)

```math
u=e_{-l^{0}_{z,0,m},\ \epsilon^{0}_{z,0,m}},
```

formed from the negative of the [doubled Harish–Chandra parameter](grh_grid_param.md) $`l^{0}_{z,0,m}`$ and the [signs](grh_grid_signs.md) $`\epsilon^{0}_{z,0,m}`$ at that node. The minus sign negates the integer parameter at each infinite place and each basis index. Writing $`\ell=-l^{0}_{z,0,m}`$, the type kernel is the product $`u(x)=\prod_w e_{\ell_w/2}(x_w)`$ of the corresponding [discrete-series kernels](grh_ds_kernel.md) over the infinite places, where each local factor has Harish–Chandra parameter $`\ell_w/2`$ (half the doubled parameter $`\ell_w`$, with local Flensted–Jensen coefficient $`\psi_{\ell_w/2}`$). The space $`\mathcal A(V,u)`$ consists of bounded automorphic functions for $`V`$ satisfying $`R_\infty(u)F=F`$ whenever $`u`$ is integrable, where $`R_\infty(u)`$ is right convolution by $`u`$. Set $`\phi_0=\phi_F\in A_0`$, the [algebraic form attached](grh_end_to_alg_form.md) to $`F`$ at the definite endpoint, formed for $`V`$ with domain $`\mathcal A(V,u)`$ and the stage-zero certificate from the end weight data that $`\ell`$ is [twice the Harish–Chandra parameter](grh_is_hc_param_2.md).

For each $`i\in\mathbb N`$, let $`V_i^{\mathrm{std}}`$ be the standard definite space on $`I_i`$. The datum $`\Phi_i`$ is the following element of the finite Weil subspace on $`\mathrm{Hom}(V_i^{\mathrm{std}},V_{i+1}^{\mathrm{std}})`$:

```math
\Phi_i=c_{\mathrm{vac}}^{\,|I_{i+1}|\,|I_i|}\,\bigl(\mathbf 1_{\{S(p_i,p_{i+1})\}}\otimes\varphi^\circ\bigr).
```

Here $`c_{\mathrm{vac}}`$ is the [vacuum scaling factor](grh_vacuum_scale.md) of $`P`$ at the exponent $`s`$ of $`D`$. The indicator is $`1`$ at the single matrix $`S(p_i,p_{i+1})`$ and $`0`$ at every other matrix with rows $`I_{i+1}`$ and columns $`I_i`$ over $`R`$. The [vacuum datum](grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$, formed for the pair $`V_i^{\mathrm{std}},V_{i+1}^{\mathrm{std}}`$ and the modulus $`\mathfrak m_\vartheta`$, lifts the function $`\Psi`$ from residue matrices and applies the naming operation to the vacuum $`\varphi^\circ`$ at the places of $`\mathfrak m_\vartheta`$.

Let $`k_i=k^{\mathrm{end}}_{z,i}`$ be the [theta kernel for the end step](grh_end_kernel.md). This is the [theta kernel](grh_theta_kernel_2.md) $`k^\theta_c`$ for the standard definite pair at stages $`i,i+1`$, formed with the stage-$`i`$ certificate from the end weight data that the weight is a [lift weight](grh_is_lift_weight.md), the scale $`\mathrm{per}_P`$ of [Taylor expansion](grh_jet_scale.md) at the exponent $`s`$ of $`D`$, and the [grid characters](grh_grid_char.md) $`\mu^{z}_{\vartheta,i,I_i}`$ and $`\mu^{z}_{\vartheta,i,I_{i+1}}`$ in that order. Its source level $`K_i=K^{\mathrm{end}}_{z,i}`$, the [level at the end node](grh_end_level.md), consists of the elements of the standard integral finite adelic unitary subgroup whose reduction modulo $`\mathfrak m_\vartheta`$ lies in the [residue level subgroup](grh_node_level.md) $`\bar K_{\vartheta,p_i}`$. The [theta lift](grh_kernel_lift.md) $`L_i=\Theta_{k_i}(\Phi_i)\colon A_i\to A_{i+1}`$ of $`k_i`$ sends $`\phi`$ to the form whose value at $`h`$ is the class integral of

```math
g\longmapsto \mathcal J_{k_i}\bigl(\omega(g,h)\Phi_i\bigr)\bigl(\phi(g)\bigr)
```

over the source finite adelic unitary group modulo the source rational unitary points acting on the left, with volume normalized by $`\mathrm{vol}(K_i)=1`$. Here $`\mathcal J_{k_i}`$ is the jet matrix of $`k_i`$ and $`\omega`$ is the Weil representation of $`k_i`$.

Define $`\phi_{i+1}=L_i(\phi_i)`$. We write $`\Theta^{S,\mathrm{end}}_{z,j}(F)`$ for $`\phi_j\in A_j`$, the chain of theta lifts along the definite end of the grid. For $`j>0`$ this applies $`L_0`$ first and $`L_{j-1}`$ last. At $`j=0`$ the empty composite is the identity on $`A_0`$, so the value is $`\phi_F`$. The definition applies to every natural number $`j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L230-L230)

```lean
abbrev endChain j F := chain (endKernel ϑ z) (endDatum S z) j (D.endToAlgForm z F)
```
