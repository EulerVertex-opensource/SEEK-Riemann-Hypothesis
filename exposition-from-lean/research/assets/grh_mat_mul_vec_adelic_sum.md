---
type: lemma
title: "Compatibility of adelic matrix multiplication with the archimedean–finite decomposition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_mat, grh_adelic_sum, grh_weil_data, grh_scale_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mat_mulVec_adelicSum"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "267-269"
  statement_hash: "2cf7c3045e74"
  proof_hash: "33b96164c1f1"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite set and let $`s\colon I\to\mathbb Z^\times`$ be a sign function. Write $`V_E^\infty`$ for the set of infinite places of $`E`$, $`\mathbb A_{E,f}`$ for its finite adele ring, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for its adele ring.

Let $`G(E,s)=U(\mathrm{diag}(s))^{V_E^\infty}\times U(1_I)`$, with the first unitary group taken over $`\mathbb C`$ and the second over $`\mathbb A_{E,f}`$. Here $`U(J)`$ consists of the invertible matrices $`M`$ satisfying $`M^*JM=J`$, where $`M^*`$ is conjugate transpose for the respective involution. For $`g=(g_\infty,g_f)\in G(E,s)`$, write $`g`$ also for its [underlying adelic matrix](../definitions/grh_g_mat.md), let $`B_g=\bigoplus_{w\in V_E^\infty}g_\infty(w)`$ be the complex block diagonal matrix on $`V_E^\infty\times I`$ with block $`g_\infty(w)`$ at $`w`$, and let $`F_g`$ be the underlying matrix of $`g_f`$.

Let $`\xi_{\mathcal W}\in\mathbb A_E^\times`$ be the [scaling idele](../definitions/grh_scale_idele.md) of the Weil data. Its component at $`w`$ is $`\xi_w=1/\sqrt{2\pi\mathrm{Im}(\Phi_w(j))}`$ and its finite component is $`\alpha`$, where $`j`$ and $`\alpha`$ come from the Weil data. The underlying equivalence of the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) $`\Sigma_s`$, from $`\mathbb C^{V_E^\infty\times I}\times\mathbb A_{E,f}^I`$ to $`\mathbb A_E^I`$, is given by
```math
\Sigma_s(u,v)_i=\xi_{\mathcal W}\bigl((u(w,i))_{w\in V_E^\infty},v_i\bigr).
```
Then for every $`g\in G(E,s)`$ and every $`(u,v)\in\mathbb C^{V_E^\infty\times I}\times\mathbb A_{E,f}^I`$, ordinary matrix–vector multiplication satisfies
```math
g\,\Sigma_s(u,v)=\Sigma_s(B_gu,F_gv).
```

## Proof

Compare components. At an infinite place $`w`$ the entries of $`g`$ are those of $`g_\infty(w)`$, which is the $`w`$-block of $`B_g`$, and at the finite part they are those of $`F_g`$; since $`\Sigma_s`$ multiplies the components by the scalars $`\xi_w`$ and $`\alpha`$, which commute with the matrix entries, both sides agree in every component.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L267-L269)

```lean
lemma mat_mulVec_adelicSum (g : G E s) y : g.mat *ᵥ (adelicSum E s).equiv y =
  (adelicSum E s).equiv ((blockU g.1).1.1 *ᵥ
  y.1, g.2.1.1 *ᵥ y.2) := by ext <;> simp [adelicSum, mulVec, mul_left_comm, blockDiagonal]
```
