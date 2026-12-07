---
type: lemma
title: "Pointwise evaluation of a chain of theta lifts factors through a pure tensor"
status: draft
source:
  kind: note
depends_on: [grh_lift_pure]
uses_definitions: [grh_chain_2, grh_tensor_chain_pure, grh_tensor_chain_lift, grh_weyl_index, grh_alg_form, grh_weight_rep, grh_kernel_2, grh_kernel_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_linear_chain_eq_pure"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "295-296"
  statement_hash: "6cf3ee472740"
  proof_hash: "f442d7f26c94"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and write $`V_E^\infty`$ for its set of infinite places. For each $`i\in\mathbb N`$, let $`n_i`$ be a finite indexing set and $`S_i`$ a complex vector space. Fix weights $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e_i:V_E^\infty\to\mathbb Z`$ for each $`i`$.

Write $`G_i=G_f(E,n_i)`$ for the group of invertible $`n_i\times n_i`$ matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose. Let $`W_i=\mathbb C^{I_{n_i,\kappa}}`$ be the space of complex-valued functions on the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n_i,\kappa}`$. Let $`A_i=\mathcal A^{\mathrm{sm}}_{\kappa,e_i}(n_i)`$ be the space of [algebraic forms](../definitions/grh_alg_form.md), the space of functions $`G_i\to W_i`$ with open right stabilizer and left equivariance under the rational unitary group for the [weight representation](../definitions/grh_weight_rep.md) $`\rho^{I_{n_i}}_{\kappa,e_i}`$ of the standard definite space.

For every $`i`$, let $`K_i\le G_i`$ be an open subgroup contained in the stabilizer of the standard integral adelic lattice, and fix an [abstract theta kernel](../definitions/grh_kernel_2.md) $`k_i`$ with parameters $`(n_i,n_{i+1},\kappa,e_i,e_{i+1},K_i,S_i)`$. For a family $`\Phi=(\Phi_i)_{i\in\mathbb N}\in\prod_{i\in\mathbb N}S_i`$, let $`C_j(\Phi):A_0\to A_j`$ be the composite of the [theta lift](../definitions/grh_kernel_lift.md) operators $`\Theta_{k_i}(\Phi_i)`$ for $`i=0,\ldots,j-1`$, applied in increasing order of $`i`$. Set $`C_0(\Phi)=\mathrm{id}_{A_0}`$. Define $`T_0=\mathbb C`$ and $`T_{i+1}=S_i\otimes_{\mathbb C}T_i`$. Write $`p_0(\Phi)=1`$ and $`p_{i+1}(\Phi)=\Phi_i\otimes p_i(\Phi)`$.

For every $`j\in\mathbb N`$, $`\phi\in A_0`$, and $`g\in G_j`$, there exists a complex-linear map $`\beta:T_j\to W_j`$ such that for every $`\Phi\in\prod_{i\in\mathbb N}S_i`$,

```math
(C_j(\Phi)\phi)(g)=\beta(p_j(\Phi)).
```

## Proof

Fix $`j`$, $`\phi`$, and $`g`$. For each $`i`$, the theta lift gives a complex-linear map $`b_i:S_i\to\mathrm{Hom}_{\mathbb C}(A_i,A_{i+1})`$, with $`b_i(s)=\Theta_{k_i}(s)`$. Define $`L_0:T_0\to A_0`$ by $`L_0(c)=c\phi`$. Given a complex-linear map $`L_i:T_i\to A_i`$, the rule $`(s,t)\mapsto b_i(s)(L_i(t))`$ is linear in $`s`$ because $`b_i`$ and evaluation at $`L_i(t)`$ are linear. It is linear in $`t`$ because $`L_i`$ and $`b_i(s)`$ are linear. Thus the tensor product universal property gives a complex-linear map $`L_{i+1}:T_{i+1}\to A_{i+1}`$ satisfying

```math
L_{i+1}(s\otimes t)=b_i(s)(L_i(t)).
```

These are the maps $`L_i=\ell^\phi_i`$ of the [tensor-chain lift](../definitions/grh_tensor_chain_lift.md) of $`\phi`$ along the maps $`b_i`$. Evaluation at $`g`$ is complex-linear on $`A_j`$ because addition and scalar multiplication of the underlying functions are pointwise. Set $`\beta(t)=(L_j(t))(g)`$. This construction depends only on the fixed data, $`j`$, $`\phi`$, and $`g`$.

For an arbitrary family $`\Phi`$, the base case is $`L_0(p_0(\Phi))=1\phi=\phi=C_0(\Phi)\phi`$. If $`L_i(p_i(\Phi))=C_i(\Phi)\phi`$, the defining property of $`L_{i+1}`$ and the definition of the composite give

```math
L_{i+1}(p_{i+1}(\Phi))
=b_i(\Phi_i)(L_i(p_i(\Phi)))
=b_i(\Phi_i)(C_i(\Phi)\phi)
=C_{i+1}(\Phi)\phi.
```

This is the [evaluation of the tensor-chain lift on a pure tensor](grh_lift_pure.md), with the composite given by the [chain of theta lifts](../definitions/grh_chain_2.md), that is, by the initial composites of the maps $`\Theta_{k_i}(\Phi_i)`$. Evaluating the identity at stage $`j`$ at $`g`$ gives the required equality for every $`\Phi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L295-L296)

```lean
lemma exists_linear_chain_eq_pure j φ g : ∃ β : _ →ₗ[ℂ] _, ∀ Φ, (chain k Φ j φ).1 g =
  β (TensorChain.pure Φ j) := by use! (TensorChain.lift (k · |>.lift) φ j · |>.1 g) <;> simp
```
