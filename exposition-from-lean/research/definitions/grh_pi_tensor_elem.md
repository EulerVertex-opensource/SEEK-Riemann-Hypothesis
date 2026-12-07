---
type: definition
title: "Tensor product of group algebra elements as a monoid homomorphism into the group algebra of the product group"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "piTensorElem"
  module: "Lib.General.Groups.CentralProjections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/CentralProjections.lean"
  lines: "26-27"
  statement_hash: "e15f6788034a"
  proof_hash: "2491e7c3fedd"
---

## Statement

The map $`\bigotimes_i^{\mathrm{grp}}`$ sends a family of group algebra elements to the group algebra element of the product group whose coefficient at each tuple is the product of the coefficients of the factors.

**Scope and conventions.** Let $`\iota`$ be a finite index set. For each $`i\in\iota`$ let $`G_i`$ be a finite group. Write $`\mathbb C[G_i]`$ for the group algebra of $`G_i`$ over $`\mathbb C`$. Write $`\mathbb C[\prod_i G_i]`$ for the group algebra of the product group $`\prod_{i\in\iota}G_i`$, which has componentwise multiplication. For $`a\in\mathbb C[G]`$ and $`g\in G`$, write $`a(g)`$ for the coefficient of $`a`$ at $`g`$.

**Definition.** The tensor product map is the monoid homomorphism

```math
\bigotimes_i^{\mathrm{grp}}:\ \prod_{i\in\iota}\mathbb C[G_i]\ \longrightarrow\ \mathbb C\Big[\prod_{i\in\iota}G_i\Big].
```

The domain carries componentwise multiplication. For $`x=(x_i)_{i\in\iota}`$, the value $`\bigotimes_i^{\mathrm{grp}}(x)`$ is the [group-algebra element associated with the function](grh_group_alg_elem.md) $`s\mapsto\prod_{i\in\iota}x_i(s_i)`$ on $`\prod_i G_i`$. Since the product group is finite, this function is finitely supported and serves as the coefficient function. Explicitly, for every $`s\in\prod_i G_i`$,

```math
\bigl(\bigotimes_i^{\mathrm{grp}}(x)\bigr)(s)=\prod_{i\in\iota}x_i(s_i).
```

Equivalently, $`\bigotimes_i^{\mathrm{grp}}(x)=\sum_{s\in\prod_i G_i}\big(\prod_i x_i(s_i)\big)\,[s]`$, where $`[s]`$ is the basis element indexed by $`s`$. Under the identification $`\mathbb C[\prod_i G_i]\cong\bigotimes_i\mathbb C[G_i]`$, this element is the elementary tensor $`\bigotimes_i x_i`$.

**Structure.** The map sends the tuple of identities to the identity and preserves multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/CentralProjections.lean#L26-L27)

```lean
@[simps!] noncomputable def piTensorElem : (∀ i, ℂ[G i]) →* ℂ[∀ i, G i] :=
    ⟨⟨fun x ↦ groupAlgElem fun s ↦ ∏ i, (x i).coeff (s i), by aesop⟩, by aesop⟩
```
