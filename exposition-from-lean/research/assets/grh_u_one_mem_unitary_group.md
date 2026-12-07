---
type: lemma
title: "Membership in the complex unitary group for the identity form"
status: draft
source:
  kind: note
depends_on: [grh_u_inv_val_eq_conj_transpose]
uses_definitions: [lib_unitary_group_hermitian_adelic]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U_one_mem_unitaryGroup"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "273-274"
---

## Statement

Let $`n`$ be a finite index type and $`I_n`$ its identity matrix. The [unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`U(I_n)`$ is the subgroup of $`\mathrm{GL}_n(\mathbb{C})`$ consisting of matrices $`A`$ with $`A^*A = I_n`$, where $`A^*`$ is the conjugate transpose. Let $`h \in U(I_n)`$. Then the underlying matrix of $`h`$ belongs to the complex unitary group $`\{A \in M_n(\mathbb{C}) \mid A^* A = A A^* = I_n\}`$.

## Proof

By [the inverse-conjugate-transpose identity](../assets/grh_u_inv_val_eq_conj_transpose.md) for $`U(I_n)`$, $`h^* = h^{-1}`$ as matrices, so $`h^* h = I_n`$ and $`h h^* = I_n`$, which is membership in the complex unitary group.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L273-L274)

```lean
lemma U_one_mem_unitaryGroup (h : U 1) :
  h.1.1 ∈ unitaryGroup n ℂ := by simp [unitary, star, ← U.inv_val_eq_conjTranspose]
```
