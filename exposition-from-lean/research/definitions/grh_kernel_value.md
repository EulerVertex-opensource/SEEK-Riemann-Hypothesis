---
type: definition
title: "One-row Schur-jet kernel value at finite adelic points"
status: draft
depends_on: [grh_schur_jet, grh_l_value_data_aux_pair, grh_jet_series, grh_weil_data, grh_l_value_data, grh_is_conj_apart, grh_has_weight, grh_upsilon_u1, grh_poly_vector, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_schur_2, grh_schur_det_exp, grh_pair_theta_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.kernelValue"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "110-111"
  statement_hash: "dacde0392fc6"
  proof_hash: "4fa9a59205ad"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`\Sigma`$ be the set of infinite places of $`E`$, let $`I`$ be a finite index set of cardinality $`N`$, and let $`J`$ be a singleton. Take [level, jet and character data](grh_l_value_data.md) $`\mathcal X`$ for $`(E,I)`$. This datum includes two finitely indexed families of finite places whose combined family is [conjugate-apart](grh_is_conj_apart.md) (injective, with $`\overline{w_i}\ne w_j`$ for all $`i,j`$), jet degrees $`d_\tau\in\mathbb N`$ for $`\tau\in\Sigma`$, and a continuous circle-valued character $`\mu`$ of the norm-one adeles that is trivial on rational points. Its tame residue characters $`\psi_w`$ are trivial outside the two families, and the [weight condition](grh_has_weight.md) requires that on norm-one adeles with integral finite part, $`\mu`$ equals the product of the archimedean coordinate powers with integer exponents $`-(d_\tau+\lfloor N/2\rfloor)`$ and the tame character values on the finite reductions. The datum also requires $`N>1`$.

The [auxiliary pair](grh_l_value_data_aux_pair.md) $`O_{\mathcal X}`$ of $`\mathcal X`$ has source the standard definite line $`W=I_1`$ and target the standard definite space $`I_N`$ with coordinates indexed by $`I`$. Put $`V=\mathrm{Hom}(W,I_N)`$. Its one-row weight is given by the column multiplicities $`\kappa_\tau(1)=d_\tau`$ and $`\kappa_\tau(i)=0`$ for every $`i\in\mathbb N`$ with $`i\ne1`$. The source has sign $`+1`$, so the auxiliary pair's characters are $`a=1`$ and $`b=\mu\,\upsilon_{U(1)}^{\lfloor N/2\rfloor}`$. Here $`\upsilon_{U(1)}`$ denotes the [splitting character on norm-one ideles](grh_upsilon_u1.md). Let $`\omega`$ be the representation component of the [theta kernel of the auxiliary pair](grh_pair_theta_kernel.md) $`O_{\mathcal X}`$ on the adelic Weil model $`\mathcal S(V)`$. In the standard frames of $`W`$ and $`I_N`$, for adelic unitary points $`\widetilde g`$ of $`W`$ and $`\widetilde h`$ of $`I_N`$, the operator $`\omega(\widetilde g,\widetilde h)`$ is the Weil operator on $`\mathcal S(V)`$ associated to $`M\mapsto \widetilde h M\widetilde g^{-1}`$, multiplied by $`a(\det\widetilde h)b(\det\widetilde g)^{-1}`$. The model $`\mathcal S(V)`$ is the Banach space of integrable functions fixed by the adelic vacuum integral operator, with the $`L^1`$ norm.

Take $`c\in\mathbb C`$, $`f\in\mathcal S(V)`$, $`g\in G_f(E,J)`$, and $`h\in G_f(E,I)`$, in that order. For a finite index set $`A`$, $`G_f(E,A)`$ consists of the invertible matrices over the finite adeles of $`E`$, indexed by $`A`$, that satisfy $`u^*u=1`$. Set $`f_{g,h}=\omega(\widetilde g,\widetilde h)f`$ with $`\widetilde g=(1,g)`$ and $`\widetilde h=(1,h)`$, using the archimedean identity in both adelic group factors. Form the formal power series $`F=T_{V,c}f_{g,h}`$, the [scaled formal theta Taylor series](grh_jet_series.md), in the variables $`z_{\tau,b,a}`$ indexed by $`\Sigma\times I\times J`$. For each multi-index $`\alpha`$, its coefficient is

```math
[z^\alpha]F=\frac{c^{|\alpha|}}{\alpha!}\,\theta_V\bigl(I_V(v_\alpha)(f_{g,h})\bigr),
```

where $`|\alpha|`$ is the sum of its entries, $`\alpha!`$ is the product of their factorials, $`v_\alpha`$ is the [Fock vector](grh_poly_vector.md) of the monomial $`z^\alpha`$, and $`\theta_V`$ and $`I_V`$ are the theta functional and the integrated Heisenberg action of $`V`$. The scalar $`c`$ may be zero, with $`c^0=1`$.

For $`A=I,J`$, let $`\mathcal T_A=I_{A,\kappa}`$ be the set of [families of chosen standard tableaux](grh_weyl_index_fam.md) for the constant family $`\tau\mapsto A`$. Its elements choose, at each $`\tau`$, a filling from the finite set $`\mathcal T^{\mathrm{std}}(A,|A|,\kappa_\tau)`$ of [chosen standard tableaux](grh_std_tableau.md), selected among the [standard tableau sets](grh_is_std_tableau_set.md), with entries in $`A`$, column heights $`0\le i<|A|`$, and $`\kappa_\tau(i)`$ columns of height $`i`$. Let $`S_\kappa(z)`$ be the polynomial [Schur matrix](grh_schur_2.md) for the formal $`I\times J`$ matrices $`z_\tau`$. Its rows are indexed by $`\mathcal T_I`$ and its columns by $`\mathcal T_J`$. For $`A\in\{I,J\}`$, let $`Y_\tau^A`$ be the matrix of indeterminates with rows indexed by $`A`$ and columns indexed by $`\mathbb N`$. For each row, $`S_\kappa`$ uses [row substitution](grh_row_subst.md) to replace $`Y_\tau^I`$ by $`z_\tau Y_\tau^J`$ in the corresponding basis polynomial and applies a chosen section of the coordinate map for the $`J`$-side basis polynomials multiplied by the determinant powers given by the [Schur determinant exponents](grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau`$.

We write $`\mathsf K_{\mathcal X,c}(f;g,h)`$ for the kernel value, the complex-valued function on $`\mathcal T_I`$ given, for $`T\in\mathcal T_I`$, by

```math
\mathsf K_{\mathcal X,c}(f;g,h)(T)
=\sum_{U\in\mathcal T_J}\ \sum_{\alpha\in\mathrm{supp} S_\kappa(z)_{T,U}}
\alpha!\,[z^\alpha]S_\kappa(z)_{T,U}\,[z^\alpha]F.
```

The inner sum pairs each polynomial entry with $`F`$ by the factorial-weighted jet pairing, as in the [entrywise jet map](grh_schur_jet.md) $`\mathcal J_\kappa`$. The outer sum multiplies the resulting matrix by the column vector whose entries are all $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L110-L111)

```lean
/-- The jets of the one-row weight of X, derivatives scaled by c, of the datum f moved by the
finite points (g, h) of U(1) × U(n). -/
noncomputable def LValueData.kernelValue c f g h :=
  schurJet X.auxPair.κ (jetSeries _ c (X.auxPair.pairThetaKernel.ω ((1, g), 1, h) f)) *ᵥ 1
```
