---
type: lemma
title: "Entrywise rationality criterion for membership in the conjugated rational unitary subgroup"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_j]
uses_definitions: [grh_space_gamma, grh_to_adele_2, grh_to_rat_coords, grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mem_Γ_iff_range"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "51-54"
  statement_hash: "96a49392983f"
  proof_hash: "5327486176e6"
---

## Statement

Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and $`\iota\colon E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) defined using these choices. For a matrix $`A`$ over a ring $`R`$ with involution, write $`U_R(A)=\{u\in\mathrm{GL}_n(R)\mid u^*Au=A\}`$, where $`*`$ denotes conjugate transpose.

Let $`G`$ be the product of one copy of $`U_{\mathbb C}(\mathrm{diag}(s))`$ for each infinite place and the finite adelic group $`U_{\mathbb A_{E,f}}(I)`$. Let $`V=(J,x)`$ consist of a matrix $`J`$ over $`E`$ and an $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*\iota(J)x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Here $`\iota`$ acts entrywise on matrices. Let $`\Gamma_V`$ be the [image of the rational unitary group](../definitions/grh_space_gamma.md), the image in $`G`$ of $`U_E(J)`$ under $`u\mapsto x^{-1}\iota(u)x`$. For every $`g\in G`$, writing $`g`$ also for its assembled [adelic matrix](../definitions/grh_g_mat.md), one has

```math
g\in\Gamma_V\quad\Longleftrightarrow\quad
\forall i,j\in n,\quad (xgx^{-1})_{ij}\in\iota(E).
```

## Proof

Conjugation by $`x`$ identifies $`G`$ with $`U_{\mathbb A_E}(\iota(J))`$ and carries $`\Gamma_V`$ onto the image of $`U_E(J)`$ under $`\iota`$, so the forward implication is clear. Conversely, if every entry of $`xgx^{-1}`$ lies in $`\iota(E)`$, then $`xgx^{-1}=\iota(u)`$ for a matrix $`u`$ over $`E`$. Since $`xgx^{-1}\in U_{\mathbb A_E}(\iota(J))`$ and $`\iota`$ is injective and compatible with the involutions, we obtain $`u^*Ju=J`$. Because $`V=(J,x)`$ satisfies $`x^*\iota(J)x=\mathrm{diag}(s)`$ at each infinite place and $`I`$ at the finite places (with $`J`$ over $`E`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$), the matrix $`J`$ is invertible over $`E`$ by [invertibility of the Gram matrix](grh_is_unit_j.md). Taking determinants in $`u^*Ju=J`$ yields $`\det(u^*)\det(J)\det(u)=\det(J)`$, and since $`\det(J)\neq 0`$ in $`E`$ we get $`\det(u^*)\det(u)=1`$, so $`\det(u)\neq 0`$ and $`u`$ is invertible over $`E`$. Hence $`u\in U_E(J)`$ and $`g=x^{-1}\iota(u)x\in\Gamma_V`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L51-L54)

```lean
@[local simp] lemma mem_Γ_iff_range {g} : g ∈ V.Γ ↔ ∀ i j, (V.x * g.mat * V.x⁻¹) i j ∈
  toAdele.range := ⟨.rec (by aesop), fun h ↦
  .imp (fun _ ↦ V.toRatCoords.symm_apply_eq.2 ∘ And.right)
  (U.mem_range_map _ (RingHom.injective _) (by simp) rfl (mem_ratMatrices.2 h).choose_spec)⟩
```
