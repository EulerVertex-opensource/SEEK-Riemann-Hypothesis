---
type: lemma
title: "The principal ideal of the untwisted modulus"
status: draft
source:
  kind: note
depends_on: [grh_span_pi_g_bar]
uses_definitions: [grh_parameters_2, grh_data_2, grh_untwisted_modulus, grh_pi_g_bar, grh_level_modulus, grh_data_level_places, grh_data_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ideal_untwistedModulus_eq_span"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "26-27"
  statement_hash: "a1b19c7f6834"
  proof_hash: "450f8cf8405d"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and let $`c\in\mathbb N`$. Write $`K=K_P`$ and $`E=\bigl(E(P,\cdot)\bigr)(s_D)`$, and let $`\overline{\pi}_G\in\mathcal O_E`$ be the complex conjugate of the image of $`\pi_G\in\mathcal O_K`$ under the natural map $`\mathcal O_K\to\mathcal O_E`$. The ideal underlying the untwisted modulus $`\mathfrak m_{\mathrm{unt}}(c)`$ is the principal ideal

```math
\bigl(\overline{\pi}_G^{\,c}\bigr)\subseteq\mathcal O_E.
```

## Proof

For $`i\in\{0,1\}`$, let $`W_i`$ be the finite family of nonzero prime ideals $`\mathfrak p`$ of $`\mathcal O_E`$ containing both $`\overline{\pi}_G`$ and the image of $`\mathbf g_D(i)`$. By the result “level places attached to admissible data and a tame character” and the result “projection from indexed chosen places to finite places”, the chosen-place map sends each pair $`(i,\mathfrak p)`$ with $`\mathfrak p\in W_i`$ to the finite place represented by $`\mathfrak p`$. Set

```math
M=\prod_{i\in\{0,1\}}\prod_{\mathfrak p\in W_i}\mathfrak p.
```

By [Definition A.427](../definitions/grh_untwisted_modulus.md), the untwisted modulus is the level modulus for the trivial tame character with the twist disabled. By [Definition A.229](../definitions/grh_level_modulus.md), the twist factor is then the unit ideal. The underlying ideal of the untwisted modulus is therefore $`M^c`$.

The lemma “prime ideal factorization of the conjugate generator” identifies the product $`M`$ with the principal ideal $`(\overline{\pi}_G)`$. The power identity for principal ideals gives

```math
M^c=(\overline{\pi}_G)^c=\bigl(\overline{\pi}_G^{\,c}\bigr).
```

The identity follows by induction from $`(a)(b)=(ab)`$ for principal ideals in a commutative ring. At $`c=0`$, both ideals are the unit ideal $`(1)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L26-L27)

```lean
lemma ideal_untwistedModulus_eq_span {P : Parameters} (D : Data P) {c} : (D.untwistedModulus
  c).ideal = span {D.piGBar ^ c} := by simp [levelModulus, ← span_singleton_pow, span_piGBar]; rfl
```
