---
type: lemma
title: "The archimedean restriction of the adelic orthogonal-sum isomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_adelic_sum, grh_real_vec_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adelicSum_real_eq_realVec"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "48-49"
  statement_hash: "d540693fe4d1"
  proof_hash: "ef437ff78b87"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places, $`\mathbb A_{E,f}`$ for its ring of finite adeles, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Let $`n`$ be a finite index set. For every sign function $`s\colon n\to\mathbb Z^\times`$ and every $`y\colon V_E^\infty\times n\to\mathbb C`$, the continuous additive equivalence $`\Sigma_s\colon\mathbb C^{V_E^\infty\times n}\times\mathbb A_{E,f}^{n}\to\mathbb A_E^{n}`$ underlying the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) of the adelic Heisenberg datum satisfies
```math
\Sigma_s(y,0)=\lambda_\infty(y).
```
Here $`0`$ is the zero finite adelic vector, and the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty(y)`$ has archimedean component $`(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}y(w,i)`$ at place $`w`$ and index $`i`$, and zero finite component at every index. The element $`j\in E`$ comes from the Weil data.

## Proof

The $`i`$th coordinate of $`\Sigma_s(y,0)`$ is the scaling idele times $`\bigl((w\mapsto y(w,i)),0\bigr)`$. Since multiplication in $`\mathbb A_E`$ is componentwise, its component at $`w`$ is $`(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}y(w,i)`$ and its finite component is $`0`$, which is $`\lambda_\infty(y)(i)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L48-L49)

```lean
@[simp] lemma adelicSum_real_eq_realVec s y : (adelicSum E (n := n) s).equiv (y, 0) =
  realVec y := by bound
```
