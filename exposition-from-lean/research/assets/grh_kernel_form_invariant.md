---
type: lemma
title: "Rational and principal congruence invariance of the kernel form"
status: draft
source:
  kind: note
depends_on: [grh_kernel_omega_omega, grh_mem_level_of, grh_pair_weil_upsilon]
uses_definitions: [grh_kernel_form, grh_l_value_data_chosen_level, grh_weight_rep, grh_lift_kernel, grh_l_value_data_aux_pair, grh_kernel_value, grh_weil_data, grh_l_value_data, grh_is_conj_apart, grh_has_weight, grh_aux_datum, grh_form_v, grh_theta_kernel_2, grh_pair_theta_kernel, grh_space_gamma_f, grh_conj_weyl_rep, grh_kernel_2, grh_aux_level, grh_first_block_hom, grh_aux_level_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.kernelForm_invariant"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "155-159"
  statement_hash: "0eea562169e9"
  proof_hash: "e4e85982b76a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and let $`\mathcal X`$ be a [level, jet and character datum](../definitions/grh_l_value_data.md) for $`(E,n)`$. Thus $`\mathcal X`$ includes two finite families of places, the chosen places $`M`$ and the twist places $`Q`$, which are [conjugate-apart](../definitions/grh_is_conj_apart.md) on their disjoint union, jet degrees $`d_\tau\in\mathbb N`$ at the infinite places, and an automorphic character $`\mu`$ of the norm-one adelic group with tame residue characters $`\psi_w`$. The datum requires $`|n|>1`$, the [weight condition](../definitions/grh_has_weight.md) for $`\mu`$ with weight $`-(d_\tau+\lfloor |n|/2\rfloor)`$ and tame part $`\psi`$, and $`\psi_w=1`$ at every finite place outside the two families.

Write $`G_1=U(I_1)(\mathbb A_f)`$ and $`G_n=U(I_n)(\mathbb A_f)`$ for the finite adelic unitary groups of the standard definite spaces. Let $`\Gamma_{I_1,f}`$ be the image of $`U(I_1)(E)`$ in $`G_1`$. Let $`K_{\mathrm{chosen}}`$ [↗](../definitions/grh_l_value_data_chosen_level.md) be the subgroup of $`K_0=G_1\cap\mathrm{GL}_1(\widehat{\mathcal O}_E)`$ whose reduction is $`1`$ at every chosen place in $`M`$. Write $`K_{\mathcal X,g}`$ [↗](../definitions/grh_kernel_form.md) for the scale-$`1`$ kernel form at $`g`$ of the [auxiliary datum](../definitions/grh_aux_datum.md) $`\Upsilon_{O_{\mathcal X}}`$ of the [auxiliary pair](../definitions/grh_l_value_data_aux_pair.md) $`O_{\mathcal X}`$, valued in the space $`\mathcal F_V`$ [↗](../definitions/grh_form_v.md) of algebraic forms on $`I_n`$ of the auxiliary weight and level character. Then the following two assertions hold:

```math
\bigl(\forall\gamma_f\in\Gamma_{I_1,f}\;\forall g\in G_1,\ K_{\mathcal X,\gamma_f g}=K_{\mathcal X,g}\bigr)
\quad\text{and}\quad
\bigl(\forall k\in K_{\mathrm{chosen}}\;\forall g\in G_1,\ K_{\mathcal X,gk}=K_{\mathcal X,g}\bigr).
```

## Proof

Put $`O=O_{\mathcal X}`$ and $`\Upsilon=\Upsilon_O`$. Denote by $`W_1`$ and $`W_n`$ the complex coordinate spaces indexed by the rank-one and rank-$`|n|`$ Weyl indices of weight $`\kappa_O`$, and by $`\mathbf 1\in W_1`$ the vector with every coordinate equal to $`1`$. Let $`\omega`$ and $`J`$ be the finite representation and jet map of the [full-level theta kernel](../definitions/grh_lift_kernel.md) $`\mathcal K_{\mathcal X}`$. Here $`J`$ assigns to a finite datum a linear map $`W_1\to W_n`$. By the definitions of $`\mathcal K_{\mathcal X}`$ and of the [theta kernel of the definite pair](../definitions/grh_theta_kernel_2.md), the action $`\omega(g,h)`$ is the restriction to the finite data space of the action $`\Omega((1,g),(1,h))`$, where $`\Omega`$ is the action of the [theta kernel](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$. Both use the splitting characters $`a`$ and $`b`$ of $`O`$ for the same standard definite pair. The map $`J`$ takes the scale-$`1`$ jet series, applies the Schur jet map, and views the resulting matrix as a linear map. Thus, by the definitions of $`K_{\mathcal X,g}`$ and of the [one-row kernel value](../definitions/grh_kernel_value.md) $`\mathsf K_{\mathcal X,c}`$, the underlying function is given by

```math
K_{\mathcal X,g}(h)=J\bigl(\omega(g,h)\Upsilon\bigr)\mathbf 1
\qquad(h\in G_n).
```

An element of $`\mathcal F_V`$ is determined by its underlying function, so pointwise equality in $`h`$ gives equality in $`\mathcal F_V`$.

Fix $`\gamma_f\in\Gamma_{I_1,f}`$ and $`g\in G_1`$. By the definition of $`\Gamma_{I_1,f}`$ as the [finite adelic image of the rational unitary group](../definitions/grh_space_gamma_f.md), choose $`\gamma\in U(I_1)(E)`$ whose finite image is $`\gamma_f`$. For any $`h\in G_n`$, put $`\Phi=\omega(g,h)\Upsilon`$. The source rational weight representation $`\rho_1`$ of $`\mathcal K_{\mathcal X}`$ is the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{I_1}_{\kappa_O,0}`$, with column weight $`\kappa_O`$ and determinant exponent $`0`$. It acts through the archimedean component of the rational embedding. The [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) of this rank-one weight acts trivially at that component, so $`\rho_1(\gamma)\mathbf 1=\mathbf 1`$. The target rational weight representation $`\rho_n`$ sends the identity to the identity. Applying the [equivariance condition of a theta kernel](../definitions/grh_kernel_2.md) with rational elements $`\gamma`$ and $`1`$, datum $`\Phi`$, and vector $`\mathbf 1`$ gives

```math
J\bigl(\omega(\gamma_f,1)\Phi\bigr)\mathbf 1
=\rho_n(1)\bigl(J(\Phi)\mathbf 1\bigr)
=J(\Phi)\mathbf 1.
```

By the [composition law for the action of a theta kernel](grh_kernel_omega_omega.md), $`\omega(\gamma_f,1)\Phi=\omega(\gamma_f g,h)\Upsilon`$. This is the pointwise equality $`K_{\mathcal X,\gamma_f g}(h)=K_{\mathcal X,g}(h)`$.

Now fix $`k\in K_{\mathrm{chosen}}`$ and $`g\in G_1`$. By [membership in the level subgroup](grh_mem_level_of.md) for the bottom subgroup, $`k\in K_0`$ and its family of reductions at the chosen places is the identity. Apply the [Weil transformation law for the auxiliary datum](grh_pair_weil_upsilon.md) to $`k`$ on the rank-one side, the identity in the rank-$`|n|`$ integral subgroup on the other side, and the identity $`j`$ of the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) $`\bar K_O`$. Its reduction hypothesis holds because the rank-$`|n|`$ reduction of the identity is the identity, the [first-block homomorphism](../definitions/grh_first_block_hom.md) $`g\mapsto\mathrm{diag}_u(g,1)`$ sends the chosen-place identity family to the identity, and multiplication by $`j`$ leaves it unchanged. In the scalar supplied by the lemma, each chosen-place determinant is $`1`$, so each residue character takes the value $`1`$. The other factor $`\bar\chi_O(j)`$, the [auxiliary level character](../definitions/grh_aux_level_char.md) at $`j`$, is also $`1`$ since $`\bar\chi_O`$ is a homomorphism. Consequently $`\Omega((1,k),(1,1))\Upsilon=\Upsilon`$. Since the finite action is the restriction of this action, $`\omega(k,1)\Upsilon=\Upsilon`$ in the finite data space as well. For every $`h\in G_n`$, the composition law now gives

```math
\omega(gk,h)\Upsilon
=\omega(g,h)\bigl(\omega(k,1)\Upsilon\bigr)
=\omega(g,h)\Upsilon.
```

Applying $`J`$ and evaluating at $`\mathbf 1`$ gives $`K_{\mathcal X,gk}(h)=K_{\mathcal X,g}(h)`$. Pointwise equality yields both asserted equalities of forms.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L155-L159)

```lean
/-- The kernel `LValueData.kernelForm` of X, as a function of the finite point g of U(I₁), is
invariant under rational points on the left and, on the right, under elements of K₀ that reduce to 1
at the places of M. -/
lemma LValueData.kernelForm_invariant : stdRatPoints.FixesLeft X.kernelForm ∧ X.chosenLevel ≤
  rightStab X.kernelForm := by
  constructor <;> rintro _ ⟨k, e⟩ g <;> simp only [kernelForm] <;> congr 2 with h : 1
  simpa [e, weightRep] using! X.liftKernel.3 k 1 (X.liftKernel.ω (g, h) X.auxPair.auxDatum) 1
  have := congr(X.kernelValue 1 $(X.auxPair.pairWeil_upsilon k 1 1 (by simp_all)) g h); aesop
```
