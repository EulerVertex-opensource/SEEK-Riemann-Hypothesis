---
type: lemma
title: "Determinant of a finite adelic unitary element supported on conjugate pairs"
status: draft
source:
  kind: note
depends_on: [grh_det_on_star]
uses_definitions: [grh_supported_on, grh_det_on_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.det_of_supportedOn"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "51-54"
  statement_hash: "5cb3fe429568"
  proof_hash: "a519b83bdfaa"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$ be a sign vector. Write $`\bar w`$ for the conjugate of a finite place $`w`$. Let $`A`$ be a set of finite places with $`A\cap\bar A=\varnothing`$, where $`\bar A=\{w:\bar w\in A\}`$. For any $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`g^*g=I`$ and $`g_w=I`$ whenever $`w\notin A\cup\bar A`$, let $`\det_A(g)\in\mathbb A_E^\times`$ be the [determinant idele supported](../definitions/grh_det_on_2.md) on $`A`$, whose component at $`w\in A`$ is $`\det(g_w)`$ and whose other components, including all archimedean components, are $`1`$. Here $`g_w`$ is the matrix obtained by evaluating $`g`$ at $`w`$, and $`g^*`$ is the conjugate transpose for the finite adelic involution. In the group of adeles $`u`$ satisfying $`u\bar u=1`$, one has

```math
\det(1,g)=\det_A(g)\,\overline{\det_A(g)}^{-1}.
```

The determinant on the left is taken in the adelic unitary group whose defining form is $`\mathrm{diag}(s)`$ at every infinite place and $`I`$ at the finite places. The element $`(1,g)`$ has identity archimedean component.

## Proof

Both sides have archimedean components $`1`$, so compare finite components. Unitarity relates conjugate places: the conjugate place formula for the determinant idele gives $`\det_{\bar A}(g)=\overline{\det_A(g)}^{-1}`$, so the right-hand side is $`\det_A(g)\det_{\bar A}(g)`$. Since $`A\cap\bar A=\varnothing`$, its component at a finite place $`w`$ is $`\det(g_w)`$ if $`w\in A\cup\bar A`$ and $`1`$ otherwise, and the latter equals $`\det(g_w)`$ because $`g_w=I`$ there, which is the component of $`\det(1,g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L51-L54)

```lean
lemma G.det_of_supportedOn (hA : A.IsConjDisjoint) {g} (hg : g ∈ supportedOn n A) : detFin s g =
  divStar (detOn A g.1) := by
  ext1; convert! congr(_ * $(detOn_star _).1); ext <;> simp_all
  split_ifs <;> simp_all; grind
```
