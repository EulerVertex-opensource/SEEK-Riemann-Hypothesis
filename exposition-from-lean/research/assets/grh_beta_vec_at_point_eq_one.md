---
type: lemma
title: "Triviality of the adelic Heisenberg bicharacter on rational vectors at a point"
status: draft
source:
  kind: note
depends_on: [grh_std_form_vec_at_point]
uses_definitions: [grh_adelic_heis, grh_vec_at_point, grh_weil_data, grh_to_adele_2, grh_std_form_2, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.beta_vecAtPoint_eq_one"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "189-190"
  statement_hash: "049057aeb9b6"
  proof_hash: "f3dfb2406743"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index type and let $`s:n\to\mathbb Z^\times`$. Write $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) and $`J_{s,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md), the adelic matrix with component $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$, so $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`x^*`$ is the conjugate transpose and $`\iota`$ is applied entrywise to $`J`$. For $`\gamma:n\to E`$ let $`x_V^{-1}\gamma=x^{-1}\iota(\gamma)`$ be its [adelic coordinates at the point](../definitions/grh_vec_at_point.md), with $`\iota`$ applied coordinatewise. Then for every $`\gamma,\delta:n\to E`$, the complex-valued bicharacter $`\beta`$ of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ satisfies

```math
\beta\bigl(x_V^{-1}\gamma,x_V^{-1}\delta\bigr)=1.
```

## Proof

Since $`x^*\iota(J)x=J_{s,\mathbb A}`$, the argument of the standard additive character in $`\beta(x_V^{-1}\gamma,x_V^{-1}\delta)`$ is the diagonal image $`\iota\bigl((j/2)\,\delta^*J\gamma\bigr)`$ of an element of $`E`$. The standard additive character of $`\mathbb A_E`$ is trivial on $`\iota(E)`$, so the value is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L189-L190)

```lean
lemma beta_vecAtPoint_eq_one x y : (adelicHeis E s).β (V.vecAtPoint x)
  (V.vecAtPoint y) = 1 := by simp [adelicHeis, stdForm_vecAtPoint, ← map_mul]
```
