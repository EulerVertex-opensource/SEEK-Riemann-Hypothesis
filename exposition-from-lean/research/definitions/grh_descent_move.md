---
type: definition
title: "Theta descent along a grid edge with a prescribed residue matrix"
status: draft
depends_on: [grh_grid_index, grh_grid_modulus, grh_grid_form, grh_mod_descent, grh_grid_char, grh_grid_harmonic, grh_m_fold_twist, grh_data_u1d52a, grh_grid_space, grh_grid_kernel, grh_space_form, grh_space_is_form, grh_is_joint_harmonic, grh_data_w, grh_pair_theta_ker, grh_form_lift, grh_mod_datum, grh_poly_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.descentMove"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "161-163"
  statement_hash: "6b9cbce8b4cb"
  proof_hash: "19309b79bf7a"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum, $`D`$ an admissible datum for $`P`$ with number of theta lifts $`m`$, and $`\vartheta\in\mathrm{Twist}^{(m)}`$ an $`m`$-fold [twist](grh_m_fold_twist.md). Thus $`\vartheta`$ is a twist whose local tame characters satisfy $`\psi_w^j\ne1`$ for every $`j\in\{1,\ldots,m\}`$ and every $`w`$ in its set $`Q`$. Let $`E`$ be the CM field of $`D`$ and let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md), given by the [level modulus](grh_data_u1d52a.md) $`\mathfrak m_D(\vartheta,b_1,\mathrm{true})`$. Write $`R=\mathcal O_E/\mathfrak m_\vartheta`$.

For each Boolean $`z`$ and each $`a,b\in\mathbb N`$, write $`I=I_z(a,b)`$ and $`J=I_z(a,b+1)`$ for the [index sets of the grid nodes](grh_grid_index.md). Let $`S=V_z(a,b)`$ and $`T=V_z(a,b+1)`$ be the [framed Hermitian spaces at these grid nodes](grh_grid_space.md), at offset zero. Put $`e_S=e^-_z(a,b)`$ and $`e_T=e^-_z(a,b+1)`$, the [archimedean kernels at the grid nodes](grh_grid_kernel.md). These are the archimedean type kernels for the negatives of the respective doubled grid parameters at offset zero. The [space of forms](grh_space_form.md) $`\mathcal A(S,e_S)`$ consists of the [bounded automorphic forms of type](grh_space_is_form.md) $`e_S`$ on $`S`$, and likewise for $`T`$.

For every matrix $`y\in\mathrm{Mat}_{J\times I}(R)`$, we write $`\theta^*_{z,a,b}(y)`$ for the descent move, the complex-linear map

```math
\theta^*_{z,a,b}(y)\colon
\mathcal F_z(a,b+1)\longrightarrow \mathcal F_z(a,b),
```

between the [spaces of forms at the grid nodes](grh_grid_form.md), that is, from $`\mathcal A(T,e_T)`$ to $`\mathcal A(S,e_S)`$. Its finite datum is the function $`\delta_y`$ on $`\mathrm{Mat}_{J\times I}(R)`$ with value $`1`$ at $`y`$ and $`0`$ at every other matrix.

Set $`c=\neg z`$. For each finite index set $`A`$, the [grid character](grh_grid_char.md) $`\chi_A=\mu^{c}_{\vartheta,b,A}`$ is

```math
\chi_A=\mu^0_{b+1}\begin{cases}
\vartheta^{b+1}\,\upsilon_{U(1)}^{\lfloor |A|/2\rfloor},& c=\mathrm{true},\\
\upsilon_{U(1)}^{\lceil |A|/2\rceil},& c=\mathrm{false},
\end{cases}
```

where the power of the twist is read as its underlying automorphic character and $`\upsilon_{U(1)}`$ is the restriction of the chosen splitting character to the norm-one ideles. Let $`H=P^{\mathrm{grid}}_{0,\mathrm{false},c,b}\bigl((z,a,b),(z,a,b+1)\bigr)`$ be the [grid polynomial](grh_grid_harmonic.md). This is the product over the infinite places $`\tau`$ of $`E`$ of the chosen polynomials in the variables indexed by $`\{\tau\}\times J\times I`$. In the notation of [joint harmonicity](grh_is_joint_harmonic.md), the local standard datum is $`\mathrm{std}(\sigma_T,\sigma_S,\gamma_I(\tau),-\gamma_J(\tau))`$ and the two parameters are $`\lambda_T(\tau),-\lambda_S(\tau)`$, where $`\sigma_S,\sigma_T`$ and $`\lambda_S,\lambda_T`$ are the offset-zero grid signs and doubled grid parameters. Here $`\gamma_A(\tau)=\lfloor(|A|+\mathbf 1_{c=\mathrm{false}})/2\rfloor-w_{b+1}(\tau)`$, with $`w_{b+1}(\tau)`$ the [weight at the infinite place](grh_data_w.md) $`\tau`$ and the subtraction in $`\mathbb Z`$. The local polynomial is an arbitrary choice where the joint-harmonic predicate has no witness.

The defining formula is

```math
\theta^*_{z,a,b}(y)
=\Theta^{\mathrm{form}}_{K^{\mathrm{swap}}}\!\left(v_H\otimes\delta_y\otimes\varphi^\circ,\ \cdot\ \right),
\qquad K=\mathcal K^{S,T}_{\chi_I,\chi_J}.
```

Here $`K`$ is the [theta kernel for the pair of adelic unitary groups](grh_pair_theta_ker.md) of $`S`$ and $`T`$, and $`\Theta^{\mathrm{form}}`$ is the [chosen bilinear theta lift on spaces of forms](grh_form_lift.md), taken from forms of type $`e_T`$ to forms of type $`e_S`$. The swap exchanges the two group arguments of the Weil representation and keeps the theta functional on $`\mathrm{Hom}(S,T)`$. The [modulus datum](grh_mod_datum.md) $`v_H\otimes\delta_y\otimes\varphi^\circ`$ for $`\mathfrak m_\vartheta`$ has archimedean factor the [polynomial vector](grh_poly_vector.md) $`v_H`$, the finite factor named by $`\delta_y`$ at the places dividing $`\mathfrak m_\vartheta`$, and the vacuum elsewhere. The archimedean factor is $`H(\zeta(x))\exp(-\lVert x\rVert^2/2)`$, where $`\zeta`$ conjugates the positive-sign coordinates and leaves the negative-sign coordinates unchanged. The signs on $`J\times I`$ are the products of the signs on the two factors, repeated at each infinite place. The map $`\Theta^{\mathrm{form}}`$ uses the chosen linear left inverses of the inclusions of the source rapid-function subspace and the target form space. It agrees with the ordinary theta lift on a rapid input whose lift belongs to the target form space.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L161-L163)

```lean
/-- The descent of forms from node (a, b + 1) to node (a, b) of grid z, with the indicator of
the matrix y modulo 𝔪 = `Data.gridModulus` as finite datum. -/
def descentMove (y : Matrix (D.GridIndex z a (b + 1)) (D.GridIndex z a b) (gridModulus ϑ).ResRing) :
  D.GridForm z a (b + 1) →ₗ[ℂ] D.GridForm z a b
  := modDescent _ _ (gridChar ϑ (!z) b) (D.gridHarmonic 0 false (!z) b ..) (Pi.single y 1) ..
```
