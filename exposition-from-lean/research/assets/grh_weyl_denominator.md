---
type: lemma
title: "Weyl denominator formula for the compact subgroup"
status: draft
source:
  kind: note
depends_on: [grh_weyl_character_k_type_char]
uses_definitions: [grh_lower_count, grh_k_type_norm_sq, grh_haar_k, grh_weight_minors, grh_k_type_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Orbital.weyl_denominator"
  module: "Lib.DiscreteSeries.Character.KTypeMultiplicity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/KTypeMultiplicity.lean"
  lines: "90-92"
  statement_hash: "f1ca759afc16"
  proof_hash: "ee576171e238"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{1,-1\}`$, and let $`l\colon I\to\mathbb Z`$ be injective. For each $`i\in I`$, define the integer $`\delta_i=\#\{j\in I\mid \varepsilon_j=\varepsilon_i,\ l_j< l_i\}`$, the [lower count](../definitions/grh_lower_count.md) $`\#^{<}_{l,=}(i)`$ for the relation $`=`$ of equal signs. Then the following identity holds in the complex Laurent polynomial algebra $`\mathbb C[\mathbb Z^I]`$:

```math
\prod_{\substack{(i,j)\in I\times I\\ \varepsilon_i=\varepsilon_j,\ l_j< l_i}}(X_i-X_j)
=
\sum_{\substack{w\in\mathrm{Sym}(I)\\ \varepsilon\circ w=\varepsilon}}
\mathrm{sgn}(w)\prod_{i\in I}X_i^{\delta_{w(i)}}.
```

## Proof

A permutation $`w`$ with $`\varepsilon\circ w=\varepsilon`$ is a product of permutations of the two sign blocks, and $`\mathrm{sgn}`$ is multiplicative, so both sides factor as products over the blocks. Within a block, $`\delta_i`$ is the rank of $`l_i`$ among the values of $`l`$ on that block, so by the Leibniz formula the block factor of the right-hand side is the Vandermonde determinant $`\det\bigl(X_i^{\delta_j}\bigr)`$, rows and columns ordered by $`l`$, which equals the product of $`X_i-X_j`$ over the pairs of the block with $`l_j< l_i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/KTypeMultiplicity.lean#L90-L92)

```lean
/-- Weyl's denominator formula for K: for l injective, the product of x_a − x_b over ε_a = ε_b,
l_b < l_a, is the sum of sgn(w) x^{δ∘w} over permutations w preserving ε, where δ_a counts
such b. -/
lemma Orbital.weyl_denominator (h : l.Injective) : l.rootProd Eq = alternant ε (l.lowerCount Eq) :=
  eq_of_torusEval_eq (by simpa [kTypeNormSq, Pi.zero_def, ↓zero_add] using
  (weyl_character_kTypeChar h (ν := 0) (by tauto)).2)
```
