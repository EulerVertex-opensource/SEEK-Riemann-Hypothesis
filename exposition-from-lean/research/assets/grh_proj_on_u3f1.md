---
type: lemma
title: "The finite-place projection commutes with Heisenberg operators vanishing at the selected places and their conjugates"
status: draft
source:
  kind: note
depends_on: [grh_map_proj_on]
uses_definitions: [grh_proj_on, grh_space_u3f1, grh_adelic_heis, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_ϱ"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "79-81"
  statement_hash: "c9494f118dff"
  proof_hash: "fe12041d9a52"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md) on the Banach model $`\mathcal S(V)`$ and $`\varrho_V(y)`$ for the [Heisenberg operator](../definitions/grh_space_u3f1.md) on that model associated with an adelic vector $`y`$. Let $`S`$ be any subset of the finite places of $`E`$ and let $`y\colon n\to\mathbb A_E`$. Suppose that the finite component $`y_{i,f}(w)`$ is zero for every $`i\in n`$ and every finite place $`w`$ in the conjugation closure $`S\cup\overline S`$. Then for every $`f\in\mathcal S(V)`$,
```math
P^S_V\bigl(\varrho_V(y)f\bigr)=\varrho_V(y)\bigl(P^S_V f\bigr).
```

## Proof

Put $`e=e_{S\cup\overline S}`$. For $`u`$ in the standard lattice, the commutator of $`\varrho_V(y)`$ and $`\varrho_f(eu)`$ is a value of the additive character at a sum of products of the finite parts $`y_{i,f}`$ and $`\overline{y_{i,f}}`$ with $`e\alpha u_i`$ and its conjugate, which all vanish because $`e\,y_{i,f}=0`$ by hypothesis and $`\overline e=e`$. Hence $`\varrho_V(y)`$ commutes with every operator averaged in $`P^S_V`$, and, being continuous and linear, with their strong average.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L79-L81)

```lean
@[simp] lemma projOn_ϱ {y} (h : ∀ i, ∀ w ∈ S.conjClosure, (y i).2 w = 0) f : V.projOn S (V.ϱ y f) =
  V.ϱ y (V.projOn S f) := (V.map_projOn 1).trans (V.map_projOn _ (by simp [adelicHeis,
  ϱ_swap _ y, dotProduct, ← mul_rotate, show ∀ i, (y i).2 * idem S.conjClosure = 0 by aesop])).symm
```
