---
type: definition
title: "Algebraic theta-kernel form at a fixed finite adelic point"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_l_value_data_aux_pair, grh_kernel_value, grh_lift_kernel, grh_l_value_data, grh_is_conj_apart, grh_aux_datum, grh_vacuum_datum, grh_form_v, grh_pair_theta_kernel, grh_weight_rep, grh_conj_weyl_rep, grh_aux_level_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.kernelForm"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "137-142"
  statement_hash: "8a8829d5cc1f"
  proof_hash: "1d8bf16338f9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and Weil data. Let $`n`$ be a finite index set, set $`N=\#n`$, and fix [level, jet and character data](grh_l_value_data.md) $`\mathcal X`$ for $`(E,n)`$. The datum $`\mathcal X`$ includes $`N>1`$, the two finite indexed families of chosen and twist places, which are [conjugate-apart](grh_is_conj_apart.md) (the combined family $`(w_i)`$ is injective and $`\overline{w_i}\ne w_j`$ for all $`i,j`$), the jet degrees $`d_\tau`$ at the infinite places, and a unitary automorphic character $`\mu`$ of weight $`-(d_\tau+\lfloor N/2\rfloor)`$ with tame part $`(\psi_w)_w`$ trivial off the two families. Write $`O=O_{\mathcal X}`$ for the [auxiliary pair](grh_l_value_data_aux_pair.md) of $`\mathcal X`$. Its source space is the standard definite line $`I_1`$, its target is the standard definite space $`I_n`$ with identity Gram matrix and standard lattice, and its inclusion $`u_O`$ picks the basis index $`i_0=u_O(*)`$. The target weight $`(\kappa,e)`$ has $`\kappa_\tau(1)=d_\tau`$, $`\kappa_\tau(i)=0`$ for all other $`i\in\mathbb N`$, and $`e_\tau=0`$.

Write $`G_f(E,r)=\{u\in\mathrm{GL}_r(\mathbb A_{E,f}):u^*u=I_r\}`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), with $`r=1`$ indexed by the one-point set. Let $`L=\mathrm{Hom}(I_1,I_n)`$ and let $`\Upsilon=\Upsilon_O`$ be its [auxiliary finite Weil datum](grh_aux_datum.md). More explicitly, if $`M`$ and $`Q`$ are the products of the chosen and twist prime ideals, respectively, $`\Upsilon`$ is the [vacuum datum](grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ at modulus $`M^2Q`$ of the following function $`\Psi`$ on residue columns. Reduce the column at each indexed place. If every chosen-place reduction equals the standard basis column at index $`i_0`$, take the product over the twist indices of $`\psi_w`$ evaluated at the $`i_0`$-entry of the reduced column. Otherwise the value is zero. Each $`\psi_w`$ is a multiplicative character of the residue field, with value zero at zero.

For each $`g\in G_f(E,1)`$, we write $`K_{\mathcal X,g}`$ for the element of the space $`\mathcal F_V`$ of [algebraic forms at auxiliary level](grh_form_v.md) with underlying function $`F_g`$ given, for all $`h\in G_f(E,n)`$, by
```math
F_g(h)=\mathcal J_{\kappa}\!\left(T_1\!\left(\omega\bigl((1,g),(1,h)\bigr)\Upsilon\right)\right)\mathbf 1.
```
Here $`\omega`$ is the action of the [theta kernel](grh_pair_theta_kernel.md) $`\mathcal K_O`$ for the pair $`(I_1,I_n)`$ with the splitting characters $`a`$ and $`b`$ of $`O`$. The two entries $`1`$ in its argument are the respective archimedean identities. The coefficient at $`z^\alpha`$ in the scale-one series $`T_1 f`$ is the theta functional of the integrated monomial Fock vector $`v_\alpha`$ with datum $`f`$, divided by $`\alpha!=\prod_j\alpha_j!`$. The Schur jet $`\mathcal J_\kappa`$ applies the jet pairing to the entries of the Schur matrix of weight $`\kappa`$. Its rows are indexed by families of the chosen standard fillings for $`n`$ and its columns by the corresponding families for the one-point set. The input vector $`\mathbf 1`$ has every source coordinate equal to one, so $`F_g(h)`$ is a complex coordinate vector on the target families of fillings.

Membership in $`\mathcal F_V`$ requires three conditions. Smoothness: the stabilizer of $`F_g`$ under right translation in $`G_f(E,n)`$ is open. Rational covariance: for every $`\gamma\in U(I_n)(E)`$ and every $`h\in G_f(E,n)`$,
```math
F_g(\gamma_f h)=\rho^{I_n}_{\kappa,e}(\gamma)F_g(h),
```
where $`\gamma_f`$ is the finite adelic image of $`\gamma`$ and $`\rho^{I_n}_{\kappa,e}`$ is the [weight representation](grh_weight_rep.md) on the target coordinate space, obtained from the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$ through the archimedean image of $`\gamma`$.

Level: let $`H`$ be the subgroup of residue-matrix families whose chosen-place components fix the standard basis column at index $`i_0`$ and whose twist-place components preserve the span of the remaining basis vectors. Let $`K`$ be the subgroup of the standard lattice stabilizer in $`G_f(E,n)`$ whose reductions lie in $`H`$. Then for every $`k\in K`$ and every $`h\in G_f(E,n)`$ it is required that
```math
F_g(hk)=\left(\prod_{i\in I_{\mathrm{tw}}}\psi_{w_i}^{-1}\bigl((\bar k_i)_{i_0i_0}\bigr)\right)F_g(h),
```
where $`I_{\mathrm{tw}}`$ is the index set of twist places, $`w_i`$ is the twist place at index $`i`$ and $`\bar k_i`$ is the reduction of $`k`$ there. The scalar is the [residue level character](grh_aux_level_char.md) $`\bar\chi_O`$ pulled back along reduction, with the empty product equal to one.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L137-L142)

```lean
/-- For fixed g in U(1), the function h ↦ `LValueData.kernelValue` of the datum Υ at (g, h), as an
algebraic form on V = I_n; Υ = `AuxPair.auxDatum`. -/
noncomputable def LValueData.kernelForm (g : Gf E Unit) : X.auxPair.FormV :=
  have t k := by ext1; simpa using! congr(X.kernelValue 1 $(X.auxPair.pairWeil_upsilon 1 ⟨k, _⟩ _
                   (by aesop)) g _);
  ⟨⟨X.kernelValue 1 X.auxPair.auxDatum g, mem_smoothFunctions_of_eigen _ isOpen_levelOf t,
    fun γ h ↦ by simpa using! X.liftKernel.3 1 γ (X.liftKernel.ω (g, h) X.auxPair.auxDatum) 1⟩,
    (Subtype.ext <| t ·)⟩
```
