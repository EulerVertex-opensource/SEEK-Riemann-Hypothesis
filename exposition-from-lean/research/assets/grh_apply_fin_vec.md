---
type: lemma
title: "A standard adelic coordinate change on finite adelic vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_vec_2, grh_adelic_sum, grh_weil_data, grh_std]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.apply_finVec"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "57-58"
  statement_hash: "1fc9a5513550"
  proof_hash: "e1b3f9950c5b"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and write $`\alpha\in\mathbb A_{E,f}^\times`$ for the finite idele in those data. Let $`n`$ and $`n_1`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$ and $`s_1:n_1\to\mathbb Z^\times`$. Let $`\sigma:\mathbb C\to\mathbb C`$ be a unital ring homomorphism, and let $`D\in\mathrm{Std}_\sigma(s_1,s)`$ be an [adelic coordinate change](../definitions/grh_std.md). Write $`\phi`$ for its continuous additive equivalence from $`\mathbb A_E^n`$ to $`\mathbb A_E^{n_1}`$ and $`\phi_f`$ for its continuous additive equivalence from $`\mathbb A_{E,f}^n`$ to $`\mathbb A_{E,f}^{n_1}`$. For either index set $`m`$, let $`\lambda_f(z)\in\mathbb A_E^m`$ be the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), the adelic vector with coordinate $`(0,\alpha z_i)`$ at each $`i\in m`$, where the first component is the zero function on the infinite places of $`E`$. Then for every $`x\in\mathbb A_{E,f}^n`$,

```math
\phi\bigl(\lambda_f(x)\bigr)=\lambda_f\bigl(\phi_f(x)\bigr).
```

## Proof

The scaling idele has finite component $`\alpha`$, so $`\lambda_f(z)=\Sigma_t(0,z)`$ in the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md) $`\Sigma_t`$ for $`t=s,s_1`$. The coordinate identity required of $`D`$ at $`(0,x)`$ gives $`\phi(\lambda_f(x))=\Sigma_{s_1}(\phi_\infty(0),\phi_f(x))=\lambda_f(\phi_f(x))`$, since the archimedean part $`\phi_\infty`$ of $`D`$ is additive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L57-L58)

```lean
lemma Std.apply_finVec x : D.φ (finVec x) =
  finVec (D.finEquiv x) := by convert D.apply_adelicSum (0, x) <;> aesop (add simp adelicSum)
```
