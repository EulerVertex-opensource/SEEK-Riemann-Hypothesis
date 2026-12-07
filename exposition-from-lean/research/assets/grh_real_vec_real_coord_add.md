---
type: lemma
title: "Reconstruction of an adelic vector from its Fock coordinates and finite part"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_real_vec_2, grh_real_coord, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realVec_realCoord_add"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "45-46"
  statement_hash: "c1d6543d0640"
  proof_hash: "29216d1db5fd"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be any index set and let $`V_E^\infty`$ be the set of infinite places of $`E`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. For $`y:I\to\mathbb A_E`$, write $`y(i)=(y_\infty(i),y_f(i))`$. Let $`\kappa_w=(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}`$ be the archimedean component of the scaling idele at $`w`$, where $`j`$ is the element supplied by the Weil data. The [archimedean Fock coordinates](../definitions/grh_real_coord.md) are $`c_\infty(y)(w,i)=y_\infty(i)(w)/\kappa_w`$, and the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty`$ is the additive map sending $`z:V_E^\infty\times I\to\mathbb C`$ to the vector with value $`\bigl(w\mapsto \kappa_w z(w,i),0\bigr)`$ at $`i`$. Then, with pointwise addition,
```math
\lambda_\infty(c_\infty(y)) + \bigl(i\mapsto (0,y_f(i))\bigr)=y.
```

## Proof

Compare components at each $`i\in I`$: the finite component of the left side is $`0+y_f(i)`$, and its component at $`w\in V_E^\infty`$ is $`\kappa_w\bigl(y_\infty(i)(w)/\kappa_w\bigr)+0=y_\infty(i)(w)`$. The cancellation is valid because $`\kappa_w\neq0`$, as $`\mathrm{Im}\Phi_w(j)>0`$ by the Weil data.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L45-L46)

```lean
lemma realVec_realCoord_add : realVec (realCoord y) + (0, y · |>.2) =
  y := by ext <;> simp; grind [conj_scaleIdele_mul]
```
