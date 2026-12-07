---
type: definition
title: "Point descent between consecutive nodes of a grid"
status: draft
depends_on: [grh_grid_form, grh_mod_descent, grh_grid_char, grh_grid_harmonic, grh_inclusion_datum, grh_triangle_modulus, grh_m_fold_twist, grh_grid_index, grh_grid_space, grh_grid_kernel, grh_data_u1d52a, grh_data_mu_0, grh_joint_harmonic, grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_form_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.pointDescent"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "148-150"
  statement_hash: "722b6a1bf585"
  proof_hash: "cf85aac4e4b8"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D`$ for $`P`$, and an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$. Let $`E`$ be the CM field of $`D`$. For every Boolean $`z`$ and every $`b\in\mathbb N`$, let $`I=I_z(0,b)`$ and $`J=I_z(0,b+1)`$ be the [index sets of the grid nodes](grh_grid_index.md). The block-index recursion gives $`J=I\sqcup\{0,\ldots,\max(t-\delta_z,0)-1\}`$, where $`t=5r`$ for the row rank $`r`$ of $`D`$, and $`\delta_z`$ is $`0`$ for false and $`1`$ for true.

Let $`S=V_z(0,b)`$ and $`T=V_z(0,b+1)`$ be the [framed Hermitian spaces at the grid nodes](grh_grid_space.md), at offset zero, with index sets $`I`$ and $`J`$. Let $`e_S=e^-_z(0,b)`$ and $`e_T=e^-_z(0,b+1)`$ be the [archimedean kernels at the grid nodes](grh_grid_kernel.md). At each node this is the type kernel for the negative of the node's doubled parameter, with the node's signs. The space $`\mathcal A(V,e)`$ consists of bounded automorphic functions $`F`$ for $`V`$ satisfying $`R_\infty(e)F=F`$ whenever $`e`$ is integrable, where $`R_\infty`$ is the right convolution over the archimedean unitary group. We write $`\delta_{\vartheta,z,b}`$ for the point descent, a complex-linear map from $`\mathcal A(T,e_T)=\mathcal F_z(0,b+1)`$ to $`\mathcal A(S,e_S)=\mathcal F_z(0,b)`$, the [spaces of forms at the grid nodes](grh_grid_form.md).

Use the level modulus $`\mathfrak m^{\triangle}_{z,\vartheta}`$, the [triangle modulus](grh_triangle_modulus.md), and the residue ring $`R=\mathcal O_E/\mathfrak m^{\triangle}_{z,\vartheta}`$. For $`z=\mathrm{false}`$ the modulus is the [level modulus](grh_data_u1d52a.md) $`\mathfrak m_D(\vartheta,1,\mathrm{true})`$, using the underlying tame character of $`\vartheta`$. For $`z=\mathrm{true}`$ it is $`\mathfrak m_D(\mathbf 1_{\mathrm{tame}},b_1,\mathrm{true})`$, using the trivial twist. Both use the final Boolean argument $`\mathrm{true}`$ of the level modulus. Let $`\Psi=\mathbf 1_{\binom{1}{0}}\colon\mathrm{Mat}_{J\times I}(R)\to\mathbb C`$ be the [indicator of the canonical inclusion matrix](grh_inclusion_datum.md): it is $`1`$ at the standard inclusion matrix $`\binom{\mathrm{Id}_I}{0}`$ and $`0`$ at every other matrix.

For each finite index set $`A`$, take the [grid character](grh_grid_char.md) $`\chi_A=\mu^{\neg z}_{\vartheta,b,A}`$ of the norm-one adeles, trivial on rational points. With $`\upsilon_{U(1)}`$ the restriction of the chosen splitting character and $`\mu^0_{b+1}`$ the [indexed norm-one adelic character](grh_data_mu_0.md) of $`D`$, this is $`\mu^0_{b+1}\vartheta^{b+1}\upsilon_{U(1)}^{\lfloor |A|/2\rfloor}`$ if $`z`$ is false and $`\mu^0_{b+1}\upsilon_{U(1)}^{\lceil |A|/2\rceil}`$ if $`z`$ is true. Use the complex [grid polynomial](grh_grid_harmonic.md) $`H=P^{\mathrm{grid}}_{0,\mathrm{false},\neg z,b}\bigl((z,0,b),(z,0,b+1)\bigr)`$ in the variables indexed by $`V_E^\infty\times(J\times I)`$. It uses the grid weights for $`(\neg z,b)`$ and the offset-zero signs and doubled parameters at $`S`$ and $`T`$, with the parameter signs prescribed by the [product of chosen joint harmonic polynomials](grh_joint_harmonic.md) $`P^{\mathrm{harm}}`$. At each infinite place that construction chooses a polynomial satisfying its joint harmonic predicate when one exists and uses an arbitrary choice otherwise.

Set $`K=\mathcal K^{S,T}_{\chi_I,\chi_J}`$, the [theta kernel for the pair of adelic unitary groups](grh_pair_theta_ker.md), and let $`\phi=v_H\otimes\Psi\otimes\varphi^\circ`$ be the [modulus datum](grh_mod_datum.md) for $`\mathfrak m^{\triangle}_{z,\vartheta}`$ in the adelic Weil model of $`\mathrm{Hom}(S,T)`$. Here the [polynomial vector](grh_poly_vector.md) $`v_H`$ uses the Hom signs at every infinite place and multiplies $`H`$ evaluated in Fock coordinates by the Gaussian $`\exp(-\|x\|^2/2)`$. A Fock coordinate is $`\overline{x_i}`$ at a positive sign and $`x_i`$ at a negative sign. The finite part is the datum named by $`\Psi`$ at the places dividing $`\mathfrak m^{\triangle}_{z,\vartheta}`$, with the vacuum elsewhere. The defining formula is

```math
\delta_{\vartheta,z,b}
=\bigl(|\mathrm{GL}_I(R)|\text{ viewed in }\mathbb C\bigr)\,
\Theta^{\mathrm{form}}_{K^{\mathrm{swap}}}(\phi,\,\cdot\,),
```

with $`\Theta^{\mathrm{form}}`$ taken from forms of type $`e_T`$ to forms of type $`e_S`$. The swapped kernel exchanges the two unitary group arguments in the Weil representation and keeps the same theta functional. The [chosen bilinear theta lift](grh_form_lift.md) $`\Theta^{\mathrm{form}}`$ uses the chosen linear left inverses in its definition and agrees with the theta lift on rapid input forms whose lifts have the required target type.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L148-L150)

```lean
/-- The descent from node (0, b+1) to (0, b) whose datum is the indicator of the standard
inclusion modulo `Data.triangleModulus`, times the order of GL modulo `Data.triangleModulus` at (0,
b). -/
def pointDescent z b : D.GridForm z 0 (b + 1) →ₗ[ℂ] D.GridForm z 0 b := (triangleOrder z ϑ b : ℂ) •
  modDescent _ _ (gridChar ϑ (!z) b) (D.gridHarmonic 0 false (!z) b z 0 b 0 (b + 1))
  (inclusionDatum (triangleModulus z ϑ).ResRing) ..
```
