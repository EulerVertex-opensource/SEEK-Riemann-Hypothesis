---
type: lemma
title: "The integrated archimedean action commutes with finite Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_rho_integrated]
uses_definitions: [grh_integrated, grh_fin_heis_op, grh_fin_vec_2, grh_weil_data, grh_space_2, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.integrated_finHeisOp"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "106-107"
  statement_hash: "f48cb511660e"
  proof_hash: "35df2d8fb4a7"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*\iota(J)x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places, where $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) applied entrywise. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\mathcal S(V)`$ for the adelic vacuum model.

For every $`y\in(\mathbb A_{E,f})^n`$, every $`v`$ in the archimedean vacuum model on $`\mathbb C^{V_E^\infty\times n}`$ with signs $`(w,i)\mapsto s(i)`$, Gaussian vacuum $`u\mapsto e^{-\|u\|^2/2}`$, and measure $`\pi^{-|V_E^\infty\times n|}`$ times Lebesgue measure, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and every $`f\in\mathcal S(V)`$, one has
```math
I_V(v)(\varrho_f(y)f)=\varrho_f(y)(I_V(v)f).
```
Here $`I_V(v)`$ is the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), and $`\varrho_f(y)`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md).

## Proof

By definition $`\varrho_f(y)=\mathrm{sc}(y)\,\varrho_V(\lambda_f(y))`$ with a complex scalar $`\mathrm{sc}(y)`$, and $`\lambda_f(y)`$ has zero archimedean component. The claim follows from the commutation of $`I_V(v)`$ with Heisenberg operators at vectors with zero archimedean component and the linearity of $`I_V(v)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L106-L107)

```lean
lemma integrated_finHeisOp : V.integrated v (V.finHeisOp y f) =
  V.finHeisOp y (V.integrated v f) := by simp [rho_integrated, finVec.eq_unfold]
```
