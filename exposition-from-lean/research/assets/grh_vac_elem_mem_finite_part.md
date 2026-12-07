---
type: lemma
title: "The vacuum element lies in the finite part"
status: draft
source:
  kind: note
depends_on: [grh_fin_heis_op_vac_elem]
uses_definitions: [grh_vac_elem, grh_space_finite_part, grh_place_embedding, grh_weil_data, grh_space_2, grh_std_form_2, grh_fin_heis_op, grh_fin_vec_2, grh_std_lattice_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.vacElem_mem_finitePart"
  module: "Lib.Weil.Construction.FinitePart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FinitePart.lean"
  lines: "20-20"
  statement_hash: "b1b61162212c"
  proof_hash: "299511555a9d"
---

## Statement

Let $`E`$ be a CM number field with a [CM type](../definitions/grh_place_embedding.md), given by a choice of complex embedding for each infinite place, and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\{\pm1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,s)`$. This means $`V`$ is a matrix $`J`$ over $`E`$ together with a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`g^*J_{\mathbb A}g=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$ and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Let $`\mathcal S(V)`$ be the Banach space of the Heisenberg model, and let $`\varphi^\circ_V\in\mathcal S(V)`$ be the vacuum element. Let $`\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V(\lambda_f(x))`$ be the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) for $`x\colon n\to\mathbb A_{E,f}`$, where $`\mathrm{sc}`$ is the semicharacter and $`\lambda_f`$ the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), and let the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$ be the $`\mathbb C`$-linear span in $`\mathcal S(V)`$ of the set $`\{\varrho_f(x)\varphi^\circ_V : x\colon n\to\mathbb A_{E,f}\}`$. Then $`\varphi^\circ_V\in\mathcal W_f(V)`$.

## Proof

Take $`x=0`$. Since the [standard lattice](../definitions/grh_std_lattice_2.md) $`\widehat{\mathcal O}_E^{\,n}`$ is an additive subgroup of $`(\mathbb A_{E,f})^n`$, we have $`0\in\widehat{\mathcal O}_E^{\,n}`$. Because $`E`$ is a CM number field with the chosen complex embeddings and Weil data $`\mathcal W_E`$, $`n`$ is finite, $`s`$ takes values in $`\{\pm1\}`$, and $`V`$ is a Hermitian space with a chosen adelic point for $`(E,n,s)`$, [the standard finite adelic lattice fixes the vacuum under the finite Heisenberg operators](grh_fin_heis_op_vac_elem.md) at $`x=0`$, giving $`\varrho_f(0)\varphi^\circ_V=\varphi^\circ_V`$. Thus $`\varphi^\circ_V`$ is one of the spanning vectors of $`\mathcal W_f(V)`$ and hence lies in $`\mathcal W_f(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FinitePart.lean#L20-L20)

```lean
@[simp] lemma vacElem_mem_finitePart : V.vacElem ∈ V.finitePart := subset_span ⟨0, by simp⟩
```
