---
type: lemma
title: "Coordinate factorization of the adelic Heisenberg bicharacter"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_form_2, grh_std_add_char, grh_weil_data, grh_adelic_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adelicHeis_beta_eq_prod"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "51-53"
  statement_hash: "7a94b558c998"
  proof_hash: "f123c65d9195"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adele ring, where $`V_E^\infty`$ is the set of infinite places. For a finite index set $`I`$ and a sign function $`s:I\to\mathbb Z^\times=\{1,-1\}`$, let $`\beta_s`$ be the complex-valued bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ on $`\mathbb A_E^I`$. Let $`U=\{\ast\}`$ and, for each $`i\in I`$, let $`s^{(i)}:U\to\mathbb Z^\times`$ take the value $`s(i)`$. For every pair of functions $`x,y:I\to\mathbb A_E`$, write $`x^{(i)},y^{(i)}:U\to\mathbb A_E`$ for the functions with values $`x(i)`$ and $`y(i)`$, respectively. Then

```math
\beta_s(x,y)=\prod_{i\in I}\beta_{s^{(i)}}\bigl(x^{(i)},y^{(i)}\bigr).
```

The empty index set is allowed, with the empty product equal to $`1`$.

## Proof

Since the standard form is diagonal, $`\beta_s(x,y)`$ is the value of the standard additive character at a sum over $`i\in I`$ of terms each depending only on $`x(i)`$, $`y(i)`$ and $`s(i)`$, and the $`i`$th term is exactly the argument giving $`\beta_{s^{(i)}}(x^{(i)},y^{(i)})`$. An additive character turns this finite sum into the product of its values, with the empty sum giving $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L51-L53)

```lean
lemma adelicHeis_beta_eq_prod : (adelicHeis E s).β x y = ∏ i, (adelicHeis E fun _ : Unit ↦
  s i).β (fun _ ↦ x i) fun _ ↦ y i := by simp [adelicHeis, stdForm]; erw
  [← map_prod (coeHom.comp (stdAddChar E).toMonoidHom)]; rfl'
```
