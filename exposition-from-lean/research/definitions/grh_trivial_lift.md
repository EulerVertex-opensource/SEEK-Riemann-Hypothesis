---
type: definition
title: "Class-sum lift of the trivial character from the definite unitary line"
status: draft
depends_on: [grh_std_class_sum, grh_l_value_data_chosen_level, grh_kernel_form, grh_weil_data, grh_l_value_data, grh_is_conj_apart, grh_has_weight, grh_l_value_data_aux_pair, grh_chosen_index_emb, grh_aux_datum, grh_level_modulus, grh_res_det_datum, grh_level_residue_at, grh_kernel_value, grh_form_v]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.trivialLift"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "150-150"
  statement_hash: "a3ce948043f9"
  proof_hash: "91d7a5648951"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and let $`\mathcal X`$ be a [level, jet, and character datum for a definite unitary lift](grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`N=|n|`$. The datum $`\mathcal X`$ supplies finite index sets $`M`$ and $`Q`$ for the chosen and twist places, respectively, with a finite place $`w_i`$ for each index, and the combined family of places is [conjugate-apart](grh_is_conj_apart.md). It supplies a jet degree $`d_\tau\in\mathbb N`$ at each infinite place $`\tau`$, a continuous circle-valued character $`\mu`$ of the norm-one idèles that is trivial on rational points, and residue-field multiplicative characters $`\psi_w`$ at the finite places. The [weight condition](grh_has_weight.md) requires that only finitely many $`\psi_w`$ be nontrivial and that, on an idèle with integral finite part, $`\mu`$ be the product of the archimedean powers of exponents $`-(d_\tau+\lfloor N/2\rfloor)\in\mathbb Z`$ and the values of $`\psi_w`$ on the corresponding reductions. The datum also requires $`N>1`$ and $`\psi_w=1`$ outside the two families of places.

Write $`I_1`$ and $`I_n`$ for the standard definite Hermitian spaces with identity Gram matrices and standard adelic frames, and $`G_1`$ and $`G_n`$ for their finite adelic unitary groups. Let $`\Gamma\subseteq G_1`$ be the image of the rational points of $`U(I_1)`$ in $`G_1`$. Let $`K_{\mathrm{chosen}}\subseteq G_1`$ be the [principal congruence subgroup at the chosen places](grh_l_value_data_chosen_level.md), consisting of integral elements whose reduction is $`1`$ at every place indexed by $`M`$.

Let $`O=O_{\mathcal X}`$ be the [auxiliary pair](grh_l_value_data_aux_pair.md) of $`\mathcal X`$. Its distinguished basis index $`a\in n`$ is the image of the unique element of $`\{*\}`$ under the fixed [chosen embedding of the one-point set](grh_chosen_index_emb.md) into $`n`$. The condition $`N>1`$ ensures that $`n`$ is nonempty and hence that this embedding is defined. Let $`\Upsilon_O`$ be the [auxiliary finite datum](grh_aux_datum.md) of $`O`$, the finite Weil vector on $`\mathrm{Hom}(I_1,I_n)`$ constructed from the vacuum at the [level modulus](grh_level_modulus.md) $`\mathfrak m_S(2)`$ of the level places, using the [residue determinant function](grh_res_det_datum.md) $`\Psi_O`$ on the reductions $`\mathrm{red}_{\mathfrak m,i}`$ [from the level residue ring](grh_level_residue_at.md). For $`g\in G_1`$, let $`K_{\mathcal X,g}`$ be the [algebraic theta-kernel form](grh_kernel_form.md) whose value at $`h\in G_n`$ is the [one-row jet kernel value](grh_kernel_value.md) $`\mathsf K_{\mathcal X,1}(\Upsilon_O;g,h)`$. This applies the pair theta action to $`\Upsilon_O`$ with finite components $`(g,h)`$ and identity infinite components, takes the jet series at scale $`1`$, extracts the Schur jet of weight $`\kappa`$, and applies the resulting matrix to the all-ones vector.

For each double coset $`c\in\Gamma\backslash G_1/K_{\mathrm{chosen}}`$, let $`g_c`$ be the representative selected by the quotient construction. We write $`\Xi`$ for the class-sum lift of the trivial character, defined by

```math
\Xi=\sum_{c\in\Gamma\backslash G_1/K_{\mathrm{chosen}}}^{\mathrm f}
\left(\#(\Gamma\cap g_cK_{\mathrm{chosen}}g_c^{-1})\right)_{\mathbb Q}^{-1}\cdot K_{\mathcal X,g_c}.
```

Here $`\#`$ gives the ordinary cardinality of a finite set and gives zero on an infinite set. The cardinality is viewed in $`\mathbb Q`$ before inversion, with $`0^{-1}=0`$. The sum adds the nonzero summands if their support is finite and gives zero if their support is infinite. Thus $`\Xi`$ is the [class sum for the standard definite space](grh_std_class_sum.md) of $`g\mapsto K_{\mathcal X,g}`$ at level $`K_{\mathrm{chosen}}`$.

The result belongs to the space $`\mathcal F_V`$ of [algebraic forms on the definite target](grh_form_v.md) of $`O`$, the space of algebraic forms on $`I_n`$ of weight $`(\kappa,e)`$, where $`\kappa(\tau,1)=d_\tau`$, $`\kappa(\tau,i)=0`$ for every $`i\in\mathbb N`$ with $`i\ne 1`$, and $`e(\tau)=0`$. These forms are functions on $`G_n`$ valued in the Weyl coordinate space of weight $`\kappa`$, with open right stabilizer and left equivariance under the rational points through the weight representation of weight $`(\kappa,e)`$. Their right level consists of integral elements whose reductions fix the basis vector indexed by $`a`$ at the chosen places and preserve the span of the other basis vectors at the twist places. For an element $`k`$ of this level, right translation acts on a form by the scalar

```math
\prod_{i\in Q}\psi_{w_i}^{-1}\!\left(\det\bigl((\bar k_{w_i})_{a,a}\bigr)\right),
```

where $`(\bar k_{w_i})_{a,a}`$ denotes the $`1\times1`$ block of the reduction with row and column both indexed by $`a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L150-L150)

```lean
/-- The lift Ξ of the trivial character: the class sum of `LValueData.kernelForm` over U(1) at the
principal level at the chosen places indexed by M. -/
noncomputable def LValueData.trivialLift := stdClassSum X.chosenLevel X.kernelForm
```
