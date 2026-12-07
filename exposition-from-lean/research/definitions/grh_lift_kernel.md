---
type: definition
title: "The full-level theta kernel for the lift from the definite line"
status: draft
depends_on: [grh_theta_kernel_2, grh_l_value_data_aux_pair, grh_upsilon_u1, grh_aut_char, grh_weil_data, grh_l_value_data, grh_std_space_2, grh_has_weight, grh_is_lift_weight, grh_weyl_index, grh_pair_weil_finite, grh_jet_series, grh_schur_jet, grh_integrated, grh_space_theta, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.liftKernel"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "128-129"
  statement_hash: "a444c4fb87ec"
  proof_hash: "db14c250e2ff"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set of cardinality $`N`$ and let $`\mathcal X`$ be a [level, jet, and character datum for a definite unitary lift](grh_l_value_data.md) over $`E`$ indexed by $`n`$. In particular, $`N>1`$, and $`\mathcal X`$ supplies a natural-number jet degree $`d_\tau`$ at each infinite place $`\tau`$, a continuous circle-valued character $`\mu`$ of the norm-one adeles trivial on rational points, and tame residue characters $`\psi_w`$. The weight of $`\mu`$ at $`\tau`$ is the integer $`-(d_\tau+\lfloor N/2\rfloor)`$, and $`\psi_w`$ is trivial outside the finite places specified by $`\mathcal X`$.

Let $`I_1`$ and $`I_n`$ be the [standard definite Hermitian spaces](grh_std_space_2.md) indexed by the one-point set $`\{*\}`$ and by $`n`$, each with identity Gram matrix and identity adelic frame. Put $`H=\mathrm{Hom}(I_1,I_n)`$ with its induced Hermitian form and frame. The space of kernel data is $`S=\mathcal W_f(H)`$, the complex span in the adelic Weil model $`\mathcal S(H)`$ of the vacuum translates under the finite Heisenberg operators. The level is the whole source group $`K=U(I_1)(\mathbb A_f)`$.

At each $`\tau`$, the [auxiliary pair](grh_l_value_data_aux_pair.md) $`O_{\mathcal X}`$ has $`d_\tau`$ positive columns of height $`1`$ and zero columns at every other positive height, with its positive column multiplicity also zero at height $`0`$. All negative column multiplicities are zero. Thus $`\kappa_\tau(1)=d_\tau`$ and $`\kappa_\tau(i)=0`$ for every $`i\in\mathbb N`$ with $`i\ne1`$. The determinant-exponent functions for the source and target coordinate representations are both zero. Write $`\upsilon_{U(1)}`$ for the [restriction of the splitting character to the norm-one ideles](grh_upsilon_u1.md). The two characters for the Weil action are $`a=1`$ and $`b=\mu\,\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$. They have [weights](grh_has_weight.md) $`0`$ and $`\tau\mapsto-d_\tau`$, respectively, with respective tame families $`1`$ and $`\psi`$. The [lift-weight condition](grh_is_lift_weight.md) is [the one that holds for every such datum](../assets/grh_l_value_data_is_lift_weight.md) $`\mathcal X`$, for the one-point source, target $`n`$, column datum $`\kappa`$, character weight $`\tau\mapsto-d_\tau`$, and source exponent $`0`$.

For $`m=1,n`$, set $`V_m=\mathbb C^{I_{m,\kappa}}`$, where the [Weyl index set](grh_weyl_index.md) $`I_{m,\kappa}`$ consists of the families of chosen standard fillings at the infinite places. We write $`\mathcal K_{\mathcal X}`$ for the [theta kernel](grh_theta_kernel_2.md) $`k^\theta_1`$ of these data at complex scale $`1`$. Its representation $`\omega`$ is the [finite adelic Weil representation](grh_pair_weil_finite.md) $`\omega^f_{a,b}`$ for $`(I_1,I_n)`$ on $`S`$. In other words, for $`g\in U(I_1)(\mathbb A_f)`$ and $`h\in U(I_n)(\mathbb A_f)`$, it restricts the pair Weil action of $`((1,g),(1,h))`$ to $`S`$, using identity infinite components. Its jet matrix is the complex-linear map $`J\colon S\to\mathrm{Hom}_{\mathbb C}(V_1,V_n)`$ given by
```math
J=\mathrm{lin}\circ\mathcal J_\kappa\circ T_{H,1}\circ\iota,
```
where $`\iota`$ is the inclusion in $`\mathcal S(H)`$, $`T_{H,1}`$ is the [scaled theta jet series](grh_jet_series.md) at scale $`1`$, $`\mathcal J_\kappa`$ is the [Schur jet matrix](grh_schur_jet.md), and $`\mathrm{lin}`$ turns a matrix into its linear map on column vectors. Explicitly, the coefficient at the multi-index $`\alpha`$ in the series for $`f\in S`$ is $`\theta_H(I_H(v_\alpha)\iota f)/\alpha!`$, where $`v_\alpha`$ is the Fock vector of the monomial $`z^\alpha`$, $`I_H`$ is the [integrated Heisenberg representation](grh_integrated.md), $`\theta_H`$ is the [theta functional](grh_space_theta.md), and $`\alpha!`$ is the product of the component factorials. The variables are indexed by an infinite place, a target index, and the one-point source index. The map $`\mathcal J_\kappa`$ applies the formal jet pairing to the series along each entry of the Schur matrix in these variables, with target fillings indexing the rows and source fillings indexing the columns.

The equivariance condition asserts that for every $`\gamma\in U(I_1)(E)`$, $`\delta\in U(I_n)(E)`$, $`f\in S`$, and $`v\in V_1`$,
```math
J\bigl(\omega(\gamma_f,\delta_f)f\bigr)\bigl(\rho_1(\gamma)v\bigr)=\rho_n(\delta)\bigl(J(f)v\bigr),
```
where $`\gamma_f,\delta_f`$ are the finite adelic images and $`\rho_m=\rho^{I_m}_{\kappa,0}`$ is the [weight representation](grh_weight_rep.md) of weight $`(\kappa,0)`$ on $`I_m`$, obtained from the infinite components of the rational points. The open-stabilizer condition asserts that for every $`f\in S`$, the subgroup of $`k\in U(I_1)(\mathbb A_f)\times U(I_n)(\mathbb A_f)`$ satisfying $`\omega(qk)f=\omega(q)f`$ for every $`q`$ in that product is open in the product. This is equivalently the subgroup fixing $`f`$ under $`\omega`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L128-L129)

```lean
/-- The theta kernel `thetaKernel` from I_1 to I_n for the weight and characters of the
auxiliary pair of X, with scale 1 and level all of U(1)(𝔸_f). -/
noncomputable abbrev LValueData.liftKernel :=
  thetaKernel X.isLiftWeight 1 X.a_hasWeight X.b_hasWeight ⊤
```
