---
type: lemma
title: "Projections away from the conjugation closure fix named vacuum vectors"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_vac_elem, grh_proj_on_u3f1]
uses_definitions: [grh_proj_on, grh_name, grh_vac_elem, grh_weil_data, grh_schrodinger_comb, grh_fin_vec_2, grh_heisenberg_comb, grh_space_u3f1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_name_vacElem"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "41-42"
  statement_hash: "1f4f2cbb1bd1"
  proof_hash: "55af1414de10"
---

## Statement

Let $`E`$ be a CM number field with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a choice of signs. For a set $`U`$ of finite places, write $`U\cup\overline U=U\cup\{\bar w:w\in U\}`$ for its conjugation closure, where $`w\mapsto\bar w`$ is complex conjugation on the finite places of $`E`$.

Let $`S`$ be any set of finite places, let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,n,s)`$, and let $`\Psi\colon\mathbb A_{E,f}^{n}\to\mathbb C`$ be any function. Write $`P_V^U`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) at $`U`$, $`\varphi^\circ_V\in\mathcal S(V)`$ for the [vacuum vector](../definitions/grh_vac_elem.md), and $`\mathcal N_S(\Psi)`$ for the operator assigned to $`\Psi`$ by the [naming map](../definitions/grh_name.md). For every set $`T`$ of finite places with $`(S\cup\overline S)\cap T=\varnothing`$,

```math
P_V^T\bigl(\mathcal N_S(\Psi)\varphi^\circ_V\bigr)=\mathcal N_S(\Psi)\varphi^\circ_V.
```

## Proof

Conjugation is an involution, so $`S\cup\overline S`$ is stable under conjugation. If $`w\in (S\cup\overline S)\cap (T\cup\overline T)`$, then either $`w\in T`$ or $`\bar w\in T`$. In the first case $`w\in (S\cup\overline S)\cap T`$. In the second case $`\bar w\in (S\cup\overline S)\cap T`$. Both contradict the hypothesis, so $`(S\cup\overline S)\cap (T\cup\overline T)=\varnothing`$.

Let $`C^{\mathrm{Sch}}_S`$ be the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) and $`G_S`$ the generalized inverse chosen in the definition of $`\mathcal N_S`$, so $`C^{\mathrm{Sch}}_SG_SC^{\mathrm{Sch}}_S=C^{\mathrm{Sch}}_S`$. The domain of $`G_S`$ is the entire function space on $`\mathbb A_{E,f}^{n}`$, and $`c=G_S\Psi`$ is a finitely supported complex coefficient family on that set. For each finite adelic vector $`y`$, let $`a_y=\lambda_f(e_{S\cup\overline S}\, y)`$, with $`\lambda_f`$ the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) and $`e_{S\cup\overline S}`$ the idempotent finite adele of $`S\cup\overline S`$. Its infinite components are zero, and its finite components are those of $`\alpha e_{S\cup\overline S}\, y`$, with $`\alpha`$ the finite idele in the Weil datum. By the definitions of $`\mathcal N_S`$ and of the [Heisenberg combination map](../definitions/grh_heisenberg_comb.md), writing $`\varrho_V`$ for the [Heisenberg operators](../definitions/grh_space_u3f1.md), we obtain

```math
\mathcal N_S(\Psi)\varphi^\circ_V=\sum_{y\in\mathrm{supp}(c)}c(y)\,\varrho_V(a_y)P_V^S \varphi^\circ_V
=\sum_{y\in\mathrm{supp}(c)}c(y)\,\varrho_V(a_y)\varphi^\circ_V,
```

where the last equality uses that $`P_V^S`$ [fixes the vacuum vector](grh_proj_on_vac_elem.md).

For every $`i\in n`$ and $`w\in T\cup\overline T`$, the $`w`$-component of $`e_{S\cup\overline S}`$ is zero by disjointness. The finite $`w`$-component of $`(a_y)_i`$ is therefore $`\alpha_w\cdot 0\cdot y_{i,w}=0`$. This is the hypothesis of [the commutation](grh_proj_on_u3f1.md) of $`P_V^T`$ with Heisenberg operators vanishing at $`T\cup\overline T`$, which lets us commute $`P_V^T`$ with $`\varrho_V(a_y)`$. Together with the fact that $`P_V^T`$ [fixes the vacuum vector](grh_proj_on_vac_elem.md), it gives

```math
P_V^T\bigl(\varrho_V(a_y)\varphi^\circ_V\bigr)=\varrho_V(a_y)P_V^T \varphi^\circ_V=\varrho_V(a_y)\varphi^\circ_V.
```

By complex linearity, $`P_V^T`$ fixes the finite sum and hence fixes $`\mathcal N_S(\Psi)\varphi^\circ_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L41-L42)

```lean
/-- If T is a set of finite places disjoint from S ∪ S̄, the projection P^T fixes Ψ⊗vac, for
every function Ψ named at the places of S. -/
lemma projOn_name_vacElem {T} (hT : Disjoint S.conjClosure T) : V.projOn T (V.name S Ψ V.vacElem) =
  V.name S Ψ V.vacElem := by simp (disch := simp; grind [star_star]) [name]
```
