---
type: lemma
title: "Cocompactness of the finite adelic image for a definite unitary space"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_compact_of_definite]
uses_definitions: [grh_space_2, grh_space_gamma_f, grh_rat_embed, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_isCompact_finitePart"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "159-161"
  statement_hash: "c443ba17bd00"
  proof_hash: "ad17b40d252a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index type. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for the adeles and finite adeles of $`E`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md), consisting of an $`n\times n`$ matrix $`J`$ over $`E`$ and an invertible $`n\times n`$ matrix $`x`$ over $`\mathbb A_E`$ satisfying $`x^*J_{\mathbb A_E}x=I_n`$, where $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding entrywise, using the chosen embeddings at the infinite places. Here $`^*`$ denotes conjugate transpose for the relevant involution. Define $`G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}`$ and let $`\Gamma_{V,f}`$ be the [finite adelic image](../definitions/grh_space_gamma_f.md) in $`G_f(E,n)`$ of $`U(J)(E)=\{\gamma\in\mathrm{GL}_n(E):\gamma^*J\gamma=J\}`$ under $`\gamma\mapsto(x^{-1}\gamma_{\mathbb A_E}x)_f`$. Then there exists a compact set $`C_f\subseteq G_f(E,n)`$ such that for every $`g_f\in G_f(E,n)`$ there is an $`h_f\in\Gamma_{V,f}`$ with $`h_fg_f\in C_f`$.

## Proof

By [cocompactness of the rational unitary subgroup when all signs agree](./grh_exists_is_compact_of_definite.md), there is a compact $`C\subseteq \bigl(\prod_{w\mid\infty} U(I_n)(\mathbb C)\bigr)\times G_f(E,n)`$ such that every $`g`$ has some $`h`$ in the image of $`U(J)(E)`$ with $`hg\in C`$. Take $`C_f`$ to be the projection of $`C`$ to $`G_f(E,n)`$, which is compact. For $`g_f\in G_f(E,n)`$, apply this to $`(1,g_f)`$ and project, using that the finite component of the rational unitary image is $`\Gamma_{V,f}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L159-L161)

```lean
lemma Space.exists_isCompact_finitePart (V : Space E n 1) : V.Γf.Cocpt :=
  V.exists_isCompact_of_definite.imp' _ fun _ ↦
  .imp (·.image_auto (·.2)) (· ⟨1, ·⟩ |> fun ⟨_, ⟨_, rfl⟩, a⟩ ↦ ⟨_, ⟨_, rfl⟩, _, a, rfl⟩)
```
