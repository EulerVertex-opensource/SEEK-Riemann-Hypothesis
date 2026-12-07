---
type: definition
title: "Theta kernel for a step along the definite grid"
status: draft
depends_on: [grh_end_weight_data, grh_theta_kernel_2, grh_jet_scale, grh_grid_char, grh_grid_weight, grh_grid_tame_part, grh_lift_char, grh_data_w, grh_lift_tame_part, grh_end_level, grh_end_index, grh_grid_index, grh_std_space_2, grh_is_lift_weight, grh_period_factor, grh_grid_modulus, grh_node_level, grh_space_finite_part, grh_weyl_index, grh_weight_rep, grh_kernel_2, grh_pair_weil_finite, grh_jet_series, grh_schur_jet]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endKernel"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "192-193"
  statement_hash: "31802d1526c6"
  proof_hash: "0f9e83612204"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, $`\vartheta_1`$ an $`m`$-fold twist of $`D`$, and $`z\in\{\mathrm{false},\mathrm{true}\}`$. Write $`E`$ for the CM field of $`D`$, $`m`$ for its number of theta lifts, and let $`\Phi_E`$ be the set of infinite places of $`E`$. For every $`j\in\mathbb N`$, put $`I_j=I_z(j,m)`$, the [index set of the terminal grid node](grh_end_index.md) $`(z,j,m)`$, which is the [index set](grh_grid_index.md) of that grid node, and let $`V_j`$ be the [standard definite space](grh_std_space_2.md) over $`E`$ on $`I_j`$, the definite Hermitian space with identity Gram matrix and standard adelic frame.

Use the column multiplicities $`\kappa=\kappa^{\mathrm{end}}_z\colon\Phi_E\times\mathbb N\to\mathbb N`$ and integer exponents $`e_j=e^{\mathrm{end}}_{z,j}\colon\Phi_E\to\mathbb Z`$ fixed by the [end weight data](grh_end_weight_data.md) of grid $`z`$. For the step from $`(j,m)`$ to $`(j+1,m)`$, set $`e_b=\mathrm{wt}_{z,j}(I_{j+1})`$ and $`e_a=\mathrm{wt}_{z,j}(I_j)`$, the [grid weights](grh_grid_weight.md). The witness in the end weight data gives that $`(\kappa,e_b,e_j)`$ is a [lift weight](grh_is_lift_weight.md) from $`I_j`$ to $`I_{j+1}`$, and that $`e_a=e_{j+1}`$. The lift-weight condition says that $`|I_j|<|I_{j+1}|`$, that $`\kappa(\tau,h)=0`$ whenever $`|I_j|< h<|I_{j+1}|`$, and that $`e_j(\tau)=e_b(\tau)+\kappa(\tau,|I_j|)`$ at each $`\tau\in\Phi_E`$.

Take the two automorphic characters $`a=\mu^{z}_{\vartheta_1,j,I_j}`$ and $`b=\mu^{z}_{\vartheta_1,j,I_{j+1}}`$, the [grid characters](grh_grid_char.md), in that order. For either index set $`I`$, the grid character is $`\mu^0_{j+1}\chi\,\upsilon_{U(1)}^{\lfloor (|I|+\mathbf 1_{z=\mathrm{false}})/2\rfloor}`$, where $`\chi=\vartheta_1^{j+1}`$ for $`z=\mathrm{true}`$ and $`\chi=1`$ for $`z=\mathrm{false}`$, and $`\upsilon_{U(1)}`$ is the splitting character restricted to the norm-one adeles. Both characters use the [tame part](grh_grid_tame_part.md) $`\psi^{z}_{\vartheta_1,j}`$. The two applications of the weight property of grid characters give the weights $`e_a`$ and $`e_b`$, respectively. Use $`e_a=e_{j+1}`$ to read the first weight certificate at $`e_{j+1}`$.

Set $`c=\mathrm{per}_P=\varpi_s\sqrt{2\pi/\sqrt{d}}/\Omega_0`$, the [Taylor expansion scale](grh_jet_scale.md) at the exponent $`s`$ of $`D`$, where $`\varpi_s`$ is the [normalized period factor](grh_period_factor.md), $`d`$ is the prime of $`P`$, and $`\Omega_0`$ is a complex unit attached to $`P`$. Let $`K=K^{\mathrm{end}}_{z,j}`$, the [level at the end node](grh_end_level.md) $`(z,j,m)`$: the subgroup of the standard integral level $`K_0\subset G_f(E,I_j)`$ whose reduction modulo the [grid modulus](grh_grid_modulus.md) $`\mathfrak m_{\vartheta_1}`$ lies in the [residue level subgroup](grh_node_level.md) $`\bar K_{\vartheta_1,(z,j,m)}`$.

Put $`H=\mathrm{Hom}(V_j,V_{j+1})`$, with coordinates indexed by $`I_{j+1}\times I_j`$, and let $`S=\mathcal W_f(H)`$ be its [finite part](grh_space_finite_part.md). Thus $`S`$ is the complex span in the adelic Weil model $`\mathcal S(H)`$ of the translates of the vacuum by the finite Heisenberg operators. Put $`W_i=\mathbb C^{I_{I_i,\kappa}}`$, the space of complex-valued functions on the [Weyl index set](grh_weyl_index.md) $`I_{I_i,\kappa}`$ of families of chosen standard fillings over the infinite places. Write $`\rho_i=\rho^{V_i}_{\kappa,e_i}`$ for the [weight representation](grh_weight_rep.md), the rational unitary group action on $`W_i`$.

We write $`k^{\mathrm{end}}_{z,j}`$ for the element of the set $`\mathcal K^{I_j,I_{j+1}}_{\kappa,e_j,e_{j+1}}(K,S)`$ of [abstract theta kernels](grh_kernel_2.md) obtained from the [theta kernel of the standard definite pair](grh_theta_kernel_2.md) $`k^\theta_c`$, formed with the lift-weight witness, scale $`c`$, the two weight certificates in the order $`a,b`$, and level $`K`$. Its representation $`\omega`$ on $`S`$ is the [finite Weil representation of the pair](grh_pair_weil_finite.md) $`\omega^f_{a,b}`$ for $`V_j,V_{j+1}`$. On a finite adelic pair $`(g,h)`$, this is the restriction to $`S`$ of the pair Weil action at $`((1,g),(1,h))`$.

Its complex-linear jet map $`J\colon S\to\mathrm{Hom}_{\mathbb C}(W_j,W_{j+1})`$ is given by

```math
J(f)v=\bigl[\mathcal J_\kappa(T_{H,c}f)\bigr]v,
```

where $`f`$ is viewed in $`\mathcal S(H)`$ before applying the [scaled theta jet series](grh_jet_series.md) $`T_{H,c}`$. The formal Taylor series $`T_{H,c}f`$ has variables indexed by $`\Phi_E\times(I_{j+1}\times I_j)`$. Its coefficient at a multi-index $`\alpha`$ is $`c^{|\alpha|}/\alpha!`$ times the theta functional of the integrated product of the Fock vector of the monomial $`X^\alpha`$ with $`f`$. Here $`\alpha!`$ is the product of the factorials of the entries of $`\alpha`$. The [Schur jet matrix](grh_schur_jet.md) $`\mathcal J_\kappa(T_{H,c}f)`$ consists of the jets of this series along the entries of the Schur matrix with column data $`\kappa`$. Its rows are indexed by $`I_{I_{j+1},\kappa}`$ and its columns by $`I_{I_j,\kappa}`$. It acts on $`v`$ by ordinary matrix–vector multiplication.

The equivariance condition requires, for every rational unitary pair $`\gamma\in U(V_j)(E)`$ and $`\delta\in U(V_{j+1})(E)`$, every $`f\in S`$, and every $`v\in W_j`$,

```math
J\bigl(\omega(\gamma_f,\delta_f)f\bigr)\bigl(\rho_j(\gamma)v\bigr)
=\rho_{j+1}(\delta)\bigl(J(f)v\bigr),
```

where $`\gamma_f`$ and $`\delta_f`$ are the images under the standard finite adelic embeddings. The open-stabilizer condition requires that for each $`f\in S`$ the subgroup of elements $`k\in G_f(E,I_j)\times G_f(E,I_{j+1})`$ with $`\omega(gk)f=\omega(g)f`$ for every $`g`$ in the product group be open. Equivalently, the stabilizer of each $`f`$ under $`\omega`$ is open.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L192-L193)

```lean
/-- The theta kernel of weight `Data.endWeightData` and scale per from the node (j, m) to (j+1, m)
of grid z, between algebraic forms of the levels `Data.endLevel`; per = `Parameters.jetScale`. -/
def endKernel := have h := (endWeightData z).2.2.1 b'; thetaKernel h.1 (1 * P.jetScale D.s)
       (h.2 ▸ gridChar_hasWeight ϑ₁ ..) (gridChar_hasWeight ϑ₁ ..) (endLevel ϑ₁ z b')
```
