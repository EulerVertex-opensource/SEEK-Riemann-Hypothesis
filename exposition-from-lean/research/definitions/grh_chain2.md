---
type: definition
title: "Chain of paired theta lifts"
status: draft
depends_on: [grh_lift_in_pairs, grh_weyl_index, grh_alg_form, grh_kernel_lift, grh_class_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chain₂"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "281-281"
  statement_hash: "e99cf74bda81"
  proof_hash: "bfee9b55b7de"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`I_E`$ be its set of infinite places. For each $`r\in\mathbb N`$, let $`n_r`$ be a finite index set and $`S_r`$ a complex vector space. Fix $`\kappa:I_E\to(\mathbb N\to\mathbb N)`$ and a family $`e_r:I_E\to\mathbb Z`$. Write $`G_r=G_f(E,n_r)`$ for the group of invertible matrices over the finite adeles of $`E`$, indexed by $`n_r`$, satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose. Let $`K_r\le G_r`$ be a subgroup.

Let $`W_r=\mathbb C^{I_{n_r,\kappa}}`$, where $`I_{n_r,\kappa}`$ is the set of [families of chosen standard fillings](grh_weyl_index.md), be the coefficient space of the standard weight representation $`\rho_r`$ of weight $`(\kappa,e_r)`$ on the rational unitary group $`\Gamma_r=\{\gamma\in\mathrm{GL}_{n_r}(E):\gamma^*\gamma=1\}`$. Write $`\iota_r:\Gamma_r\to G_r`$ for the finite adelic embedding. The space $`A_r=\mathcal A^{\mathrm{sm}}_{\kappa,e_r}(n_r)`$ of [algebraic forms of weight](grh_alg_form.md) $`(\kappa,e_r)`$ consists of functions $`u:G_r\to W_r`$ with open right stabilizer and $`u(\iota_r(\gamma)g)=\rho_r(\gamma)u(g)`$ for all $`\gamma\in\Gamma_r`$ and $`g\in G_r`$.

For every $`r`$, take a kernel $`k_r`$ from stage $`r`$ to stage $`r+1`$, with level parameter $`K_r`$ and data space $`S_r`$. It consists of a complex-linear representation $`\omega_r`$ of $`G_r\times G_{r+1}`$ on $`S_r`$ and a complex-linear map $`J_r:S_r\to\mathrm{Hom}_{\mathbb C}(W_r,W_{r+1})`$, and two conditions are required. For all $`\gamma\in\Gamma_r`$, $`\delta\in\Gamma_{r+1}`$, $`s\in S_r`$, and $`v\in W_r`$,

```math
J_r\bigl(\omega_r(\iota_r(\gamma),\iota_{r+1}(\delta))s\bigr)\bigl(\rho_r(\gamma)v\bigr)
=\rho_{r+1}(\delta)\bigl(J_r(s)v\bigr).
```

For each $`s\in S_r`$, the right stabilizer of the orbit map $`x\mapsto\omega_r(x)s`$ is open in $`G_r\times G_{r+1}`$. Assume that every $`K_r`$ is a level, meaning it is open and contained in $`G_r\cap\mathrm{GL}_{n_r}(\widehat{\mathcal O}_E)`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles.

Choose a family of tensors $`\Phi_i\in S_{2i}\otimes_{\mathbb C}S_{2i+1}`$ for all $`i\in\mathbb N`$. The one-step map $`L_r(s)=\Theta_{k_r}(s):A_r\to A_{r+1}`$ is the [theta lift](grh_kernel_lift.md) attached to $`k_r`$, evaluated at $`s\in S_r`$. For $`u\in A_r`$ and $`h\in G_{r+1}`$ it is given by

```math
(L_r(s)u)(h)=\int_{\iota_r(\Gamma_r)\backslash G_r}J_r(\omega_r(g,h)s)(u(g))\,dg_{K_r}.
```

Here the [class integral](grh_class_integral.md) $`\int_{\iota_r(\Gamma_r)\backslash G_r}f(g)\,dg_{K_r}`$ of a function $`f`$ uses the class sum at level $`H=K_r\cap\mathrm{Stab}_R(f)`$, scaled by the rational inverse of $`[K_r:H]`$, with $`0^{-1}=0`$. The right stabilizer $`\mathrm{Stab}_R(f)`$ consists of the elements $`t`$ such that $`f(gt)=f(g)`$ for every $`g`$.

For each $`i`$, let $`b^{(2)}_i:S_{2i}\otimes_{\mathbb C}S_{2i+1}\to\mathrm{Hom}_{\mathbb C}(A_{2i},A_{2i+2})`$ be the [two-step transition map](grh_lift_in_pairs.md) for the maps $`L_r`$, determined on pure tensors by

```math
b^{(2)}_i(s\otimes t)=L_{2i+1}(t)\circ L_{2i}(s).
```

For each $`p\in\mathbb N`$, we write $`C_p:A_0\to A_{2p}`$ for the chain of paired theta lifts, the complex-linear map given by the initial composites of the maps $`b^{(2)}_i(\Phi_i)`$:

```math
C_0=\mathrm{id}_{A_0},\qquad C_{i+1}=b^{(2)}_i(\Phi_i)\circ C_i\quad(i\in\mathbb N).
```

Thus for $`p>0`$ the pairs act in order $`0,1,\ldots,p-1`$, with $`b^{(2)}_0(\Phi_0)`$ applied first.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L281-L281)

```lean
/-- The chain of p pairs of theta lifts, the i-th pair with datum Φ_i in S_{2i} ⊗ S_{2i+1}: a
linear map from forms of stage 0 to forms of stage 2p. -/
def chain₂ := compUpTo fun i ↦ TensorChain.liftInPairs (k · |>.lift) i (Φ i)
```
