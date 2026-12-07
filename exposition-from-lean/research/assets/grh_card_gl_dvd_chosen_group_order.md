---
type: lemma
title: "Order of the product of GL_n over residue fields at chosen places divides the chosen group order"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_t, grh_data_chosen, grh_chosen_group_order, grh_parameters_2, grh_data_2, grh_chosen_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_GL_dvd_chosenGroupOrder"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "51-54"
  statement_hash: "5b5a2ed7b164"
  proof_hash: "13c15f9b4a4d"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with field $`E`$. Put $`r`$ for the rank of $`D`$ and $`t=5r`$, the [natural number](../definitions/grh_data_t.md) $`t`$ of $`D`$. Let $`X=\coprod_{i\in\{0,1\}}\mathcal P_i`$ be the disjoint union of the sets $`\mathcal P_i`$ of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$. For $`x=(i,w)\in X`$, let $`w`$ be its [underlying finite place](../definitions/grh_data_chosen.md) of $`E`$, and let $`k_w`$ be the residue field at $`w`$. Let $`n`$ be a finite set with $`|n|\le rt`$. Then
```math
\#\Bigl(\prod_{x=(i,w)\in X}\mathrm{GL}_n(k_w)\Bigr)\ \Big|\ \#\mathcal G_{rt}.
```
By definition, the [order of the product of general linear groups at the chosen places](../definitions/grh_chosen_group_order.md) is $`\#\mathcal G_{rt}=\#\bigl(\prod_{x=(i,w)\in X}\mathrm{GL}_{rt}(k_w)\bigr)`$, with matrix indices $`\{0,\ldots,rt-1\}`$. Here $`\#`$ denotes cardinality for a finite set and is zero for an infinite set.

## Proof

Since $`|n|\le rt=|\{0,\ldots,rt-1\}|`$, there is an injection $`u\colon n\hookrightarrow\{0,\ldots,rt-1\}`$. Fix one such $`u`$, the same for all $`x`$.

Step 1. For each $`x=(i,w)`$, $`k_w`$ is a field, so a commutative ring. Hence the extension along $`u`$, $`\mathrm{GL}_n(k_w)\to\mathrm{GL}_{rt}(k_w)`$, $`g\mapsto\mathrm{diag}(g,1)`$, is a group homomorphism.

Step 2 (injectivity on each factor). By the first clause of the restriction formula for this extension, the submatrix of $`\mathrm{diag}(g,1)`$ on the rows and columns in $`u(n)`$ equals the matrix of $`g`$. If $`\mathrm{diag}(g,1)=\mathrm{diag}(g',1)`$, the submatrices agree, so $`g`$ and $`g'`$ have the same underlying matrix. Since an invertible element is determined by its underlying matrix, $`g=g'`$.

Step 3 (product homomorphism). Let $`\Phi`$ be the coordinatewise homomorphism
```math
\Phi\colon A=\prod_{x=(i,w)\in X}\mathrm{GL}_n(k_w)\longrightarrow B=\prod_{x=(i,w)\in X}\mathrm{GL}_{rt}(k_w),\qquad \Phi(g)_x=\mathrm{diag}(g_x,1).
```
If $`\Phi(g)=\Phi(g')`$, comparing coordinates gives $`\mathrm{diag}(g_x,1)=\mathrm{diag}(g'_x,1)`$ for every $`x`$. Step 2 gives $`g_x=g'_x`$ for every $`x`$, hence $`g=g'`$. So $`\Phi`$ is injective.

Step 4 (Lagrange). An injective homomorphism $`A\to B`$ gives $`\#A\mid\#B`$. This is Lagrange's theorem for the image subgroup, which is isomorphic to $`A`$. It holds for $`\#`$ with no finiteness hypothesis. If $`B`$ were infinite, $`\#B=0`$ and everything divides it. Otherwise $`A`$ injects into the finite set $`B`$, so $`A`$ is finite and the usual Lagrange theorem applies. Applying it to $`\Phi`$ gives $`\#A\mid\#B=\#\mathcal G_{rt}`$. The case of empty $`n`$ is covered, since the embedding exists and the general linear group over the empty index set is trivial.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L51-L54)

```lean
/-- For a finite index set n with at most rt elements, the order of ∏_w GL_n(𝔽_w), over the
chosen places w above g₀ and g₁, divides `Data.chosenGroupOrder`. -/
lemma card_GL_dvd_chosenGroupOrder (h : Fintype.card n ≤ D.r * D.t) :
  .card (∀ x, GL n (ResField (D.chosen x))) ∣ D.chosenGroupOrder :=
  Subgroup.card_dvd_of_injective (.piMap fun _ ↦ extendGL (Function.Embedding.nonempty_of_card_le
  (by simpa)).some) (by simp [Function.Injective, funext_iff]; grind [extendGL_spec, Units.ext])
```
