---
type: definition
title: "Theta lift along a grid step with a single residue matrix"
status: draft
depends_on: [grh_grid_index, grh_grid_modulus, grh_grid_form, grh_mod_lift, grh_grid_char, grh_grid_harmonic, grh_grid_space, grh_grid_param, grh_type_kernel, grh_space_is_form, grh_data_u1d52a, grh_grid_weight, grh_joint_harmonic, grh_is_joint_harmonic, grh_pair_theta_ker, grh_poly_vector, grh_mod_datum, grh_form_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftMove"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "167-169"
  statement_hash: "4483f718e559"
  proof_hash: "2f094f3746e4"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum, $`D`$ an admissible datum for $`P`$, and $`\vartheta`$ an $`m`$-fold twist of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Thus $`\vartheta`$ is a twist whose tame component $`\psi_w`$ satisfies $`\psi_w^h\ne 1`$ for every natural number $`1\le h\le m`$ and every $`w`$ in its tame set $`Q(\vartheta)`$. Let $`z`$ be a Boolean and $`a,b\in\mathbb N`$. Let $`E`$ be the CM field of $`D`$, let $`I=I_z(a,b)`$ and $`J=I_z(a+1,b)`$ be the [index sets of the grid nodes](grh_grid_index.md), and take the [Hermitian spaces with adelic frames at the grid nodes](grh_grid_space.md)

```math
S=V_z(a,b),\qquad T=V_z(a+1,b).
```

Write $`s_S,s_T`$ for their offset-zero sign functions and $`\lambda_S=l^{0}_{z,a,b}`$, $`\lambda_T=l^{0}_{z,a+1,b}`$ for their offset-zero [doubled parameters](grh_grid_param.md). The source and target form spaces are $`\mathcal A(S,e_S)`$ and $`\mathcal A(T,e_T)`$, where $`e_S=e_{-\lambda_S,s_S}`$ and $`e_T=e_{-\lambda_T,s_T}`$ are [type kernels](grh_type_kernel.md). Each is the complex vector space of [bounded automorphic forms](grh_space_is_form.md) of the corresponding type.

Let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md), the [level modulus](grh_data_u1d52a.md) $`\mathfrak m_D(\vartheta,b_1,\mathrm{true})`$: the product of the chosen prime ideals above $`g`$ raised to $`b_1`$, times the product of the prime ideals in $`Q(\vartheta)`$. For each $`y\in\mathrm{Mat}_{J\times I}(\mathcal O_E/\mathfrak m_\vartheta)`$, define $`\delta_y(M)`$ to be $`1`$ if $`M=y`$ and $`0`$ otherwise. We write $`\theta_{z,a,b}(y)`$ for the complex-linear map assigned to $`y`$,

```math
\theta_{z,a,b}(y)=\Theta^{S\to T}_{H,\delta_y}\colon \mathcal A(S,e_S)\longrightarrow \mathcal A(T,e_T),
```

the [theta lift with polynomial and residue-ring data](grh_mod_lift.md) for $`\mathfrak m_\vartheta`$ and the following character family and polynomial; in the notation of the [spaces of forms at the grid nodes](grh_grid_form.md), $`\theta_{z,a,b}(y)\colon\mathcal F_z(a,b)\to\mathcal F_z(a+1,b)`$. For every finite index set $`n`$, let $`\chi(n)=\mu^{z}_{\vartheta,a,n}`$ be the [grid character](grh_grid_char.md). This is a continuous circle-valued character of the norm-one adeles, trivial on rational points. If $`z`$ is true it is $`\mu^0_{a+1}\vartheta^{a+1}\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$, with the twist power taken on its underlying automorphic character. If $`z`$ is false it is $`\mu^0_{a+1}\upsilon_{U(1)}^{\lceil |n|/2\rceil}`$. Here $`\upsilon_{U(1)}`$ is the restriction of the Weil splitting character to the norm-one ideles. The two characters in the theta kernel are $`\chi(I)`$ and $`\chi(J)`$, in that order.

The polynomial is the [grid polynomial](grh_grid_harmonic.md) $`H=P^{\mathrm{grid}}_{0,\mathrm{true},z,a}\bigl((z,a,b),(z,a+1,b)\bigr)`$ in the complex variables indexed by $`V_E^\infty\times(J\times I)`$. Put $`\gamma_S=\mathrm{wt}_{z,a}(I)`$ and $`\gamma_T=\mathrm{wt}_{z,a}(J)`$, the [grid weights](grh_grid_weight.md). At each infinite place $`w`$, take the polynomial chosen in the [product of joint harmonic polynomials](grh_joint_harmonic.md), which is [jointly harmonic](grh_is_joint_harmonic.md) for the standard datum $`\mathrm{std}(s_T,s_S,\gamma_S(w),-\gamma_T(w))`$ and parameters $`(-\lambda_T(w),\lambda_S(w))`$ in that order. The choice is arbitrary if there is no witness. Relabel its variables by inserting $`w`$ and multiply the resulting polynomials over all infinite places to obtain $`H`$.

Explicitly, the map is

```math
\Theta^{\mathrm{form}}_{K}\bigl(v_H\otimes\delta_y\otimes\varphi^\circ,\ \cdot\ \bigr),\qquad K=\mathcal K^{S,T}_{\chi(I),\chi(J)},
```

taken from forms of type $`e_S`$ to forms of type $`e_T`$. Here $`K`$ is the [theta kernel for the pair of adelic unitary groups](grh_pair_theta_ker.md); it uses the pair Weil representation and the theta functional on the model for $`\mathrm{Hom}(S,T)`$. The vector $`v_H`$ is the [polynomial vector](grh_poly_vector.md) of $`H`$ for the signs $`\varepsilon`$: the polynomial evaluated in the Fock coordinates, multiplied by $`\exp(-\lVert x\rVert^2/2)`$. The sign at $`(w,j,i)`$ is $`\varepsilon(w,j,i)=s_T(j)s_S(i)`$, and the Fock coordinate is $`\overline{x_{w,j,i}}`$ for positive sign and $`x_{w,j,i}`$ for negative sign. The [modulus datum](grh_mod_datum.md) $`v_H\otimes\delta_y\otimes\varphi^\circ`$ combines this archimedean vector with the matrix indicator named at the places dividing $`\mathfrak m_\vartheta`$ and the vacuum elsewhere. The [chosen bilinear theta lift](grh_form_lift.md) $`\Theta^{\mathrm{form}}_K`$ uses a linear left inverse of the inclusion of rapid functions on the source side and a linear left inverse of the inclusion of the target form space on the output side. It agrees with the usual theta lift when the input is rapid and its lift lies in the target form space. The definition applies to every residue matrix and every natural pair $`(a,b)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L167-L169)

```lean
/-- The lift of forms from node (a, b) to node (a + 1, b) of grid z, with the indicator of the
matrix y modulo 𝔪 as finite datum. -/
def liftMove (y : Matrix (D.GridIndex z (a + 1) b) (D.GridIndex z a b) (gridModulus ϑ).ResRing) :
  D.GridForm z a b →ₗ[ℂ] D.GridForm z (a + 1) b
  := modLift _ _ (gridChar ϑ z a) (D.gridHarmonic 0 true z a ..) (Pi.single y 1) ..
```
