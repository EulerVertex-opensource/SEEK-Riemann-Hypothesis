---
type: lemma
title: "Coordinate factorization of the adelic vacuum function"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_vacuum_fn, lib_standard_additive_character_adeles, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacuumFn_eq_prod"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "55-57"
  statement_hash: "b1c56a67e0d3"
  proof_hash: "c8aa4208ef50"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$ and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for these choices. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. For every finite index set $`I`$ and every $`x\colon I\to\mathbb A_E`$, let $`\widetilde{x}_i\colon\{\ast\}\to\mathbb A_E`$ be the constant function with value $`x_i`$ on the one-element set $`\{\ast\}`$. Then, in $`\mathbb C`$,
```math
\varphi^\circ_{\mathbb A}(x)=\prod_{i\in I}\varphi^\circ_{\mathbb A}(\widetilde{x}_i),
```
where $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](../definitions/grh_vacuum_fn.md), on $`\mathbb A_E^I`$ on the left and on $`\mathbb A_E^{\{\ast\}}`$ on the right. The product ranges over all of $`I`$ and equals $`1`$ when $`I`$ is empty.

## Proof

By definition, $`\varphi^\circ_{\mathbb A}(x)`$ is the product of a Gaussian in the archimedean components, the value of the finite standard additive character at a sum over $`i\in I`$ of terms depending only on $`x_i`$, and the indicator that the finite component of every $`x_i`$, divided by the finite idele of the Weil data, is integral. Each factor is the product over $`i\in I`$ of the corresponding one-coordinate factor, since the exponential and the additive character turn sums into products and the indicator of a conjunction is the product of the indicators; the empty product is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L55-L57)

```lean
lemma vacuumFn_eq_prod : vacuumFn x = ∏ i, vacuumFn fun _ : Unit ↦ x i := by
  simp [vacuumFn, Finset.prod_ite_zero, ← exp_sum]
  congr; erw [← map_prod (coeHom.comp (ψf E).toMonoidHom)]; rfl'
```
