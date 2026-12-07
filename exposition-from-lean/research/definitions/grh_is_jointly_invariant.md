---
type: definition
title: "Joint invariance of a finite family of tensor data"
status: draft
depends_on: [grh_weyl_index, grh_tensor_chain_pure, grh_kernel_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsJointlyInvariant"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "300-302"
  statement_hash: "dc6ab345b167"
  proof_hash: "f18cce964993"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`M`$ be a complex vector space. For every $`j\in\mathbb N`$, let $`n_j`$ be a finite set, let $`S_j`$ be a complex vector space, and let $`K_j\le G_f(E,n_j)`$, where $`G_f(E,n_j)`$ is the finite adelic unitary group for the identity form on $`n_j`$. Write $`I_E`$ for the set of infinite places of $`E`$. Fix $`\kappa\colon I_E\to(\mathbb N\to\mathbb N)`$ and $`e_j\colon I_E\to\mathbb Z`$ for each $`j`$. For each $`j`$, fix a [kernel](grh_kernel_2.md) $`k_j`$ from $`n_j`$ to $`n_{j+1}`$ with weights $`(\kappa,e_j)`$ and $`(\kappa,e_{j+1})`$, level $`K_j`$ and data space $`S_j`$, and write $`\omega_j`$ for its representation of $`G_f(E,n_j)\times G_f(E,n_{j+1})`$ on $`S_j`$.

Let $`X`$ be a set, $`m\in\mathbb N`$, and $`s\subseteq X`$ a finite subset. Put $`V_m=\mathbb C^{I_{n_m,\kappa}}`$, the space of all complex-valued functions on the set $`I_{n_m,\kappa}`$ of [families of chosen standard fillings](grh_weyl_index.md). For each $`x\in X`$, let $`L_x\colon V_m\to M`$ be complex-linear and let $`\Phi_x=(\Phi_{x,j})_{j\in\mathbb N}`$ with $`\Phi_{x,j}\in S_j`$.

Define $`S^{\otimes}_{<0}=\mathbb C`$ and $`S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb C}S^{\otimes}_{< j}`$. For a family $`v=(v_j)_{j\in\mathbb N}`$ with $`v_j\in S_j`$, the [pure tensor](grh_tensor_chain_pure.md) $`v^{\otimes}_{< j}`$ is defined by $`v^{\otimes}_{<0}=1\in\mathbb C`$ and $`v^{\otimes}_{< j+1}=v_j\otimes v^{\otimes}_{< j}`$. In particular, the factor at index $`m-1`$ is the leftmost factor when $`m>0`$.

We say that the data $`(L_x,\Phi_x)_{x\in s}`$ are jointly invariant if for every tuple $`a=(a_j)_{j\in\mathbb N}\in\prod_j K_j`$ satisfying $`a_j=1`$ for every $`j\ge m`$, and for every complex-linear map $`\beta\colon S^{\otimes}_{< m}\to V_m`$, one has

```math
\sum_{x\in s} L_x\!\left(\beta\!\left(\bigl((\omega_j(a_j,a_{j+1})\Phi_{x,j})_{j\in\mathbb N}\bigr)^{\otimes}_{< m}\right)\right)
=
\sum_{x\in s} L_x\!\left(\beta\!\left((\Phi_x)^{\otimes}_{< m}\right)\right).
```

In the representation action, each $`a_j`$ is viewed in its ambient group $`G_f(E,n_j)`$. Thus the last factor acted on uses $`a_m=1`$ when $`m>0`$. For $`m=0`$, both pure tensors are $`1\in\mathbb C`$, and for $`s=\varnothing`$, both sums are zero in $`M`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L300-L302)

```lean
/-- Joint invariance: the tensor ∑_{x∈s} L_x ⊗ Φ_{x,m−1} ⊗ ⋯ ⊗ Φ_{x,0} is unchanged by the joint
action of every tuple a with a_j ∈ K_j and a_j = 1 for j ≥ m. -/
def IsJointlyInvariant {X} m s (L : X → (WeylIndex (n m) κ → ℂ) →ₗ[ℂ] M) (Φ : X → ∀ j, _) := ∀ a :
    ∀ j, K j, (∀ j ≥ m, a j = 1) → ∀ β : _ →ₗ[ℂ] _, ∑ x ∈ s, L x (β (TensorChain.pure (fun j ↦
  (k j).ω (a j, a (j + 1)) (Φ x j)) m)) = ∑ x ∈ s, L x (β (TensorChain.pure (Φ x) m))
```
