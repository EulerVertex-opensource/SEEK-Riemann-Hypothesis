---
type: lemma
title: "Reconstruction of the adelic vector at a standard point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_vec_at_point, grh_adelic_sum, grh_real_image, grh_weil_data, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vecAtPoint_eq_adelicSum"
  module: "Lib.Weil.Construction.FockThetaFunctions"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FockThetaFunctions.lean"
  lines: "37-38"
  statement_hash: "9c8f8b61881d"
  proof_hash: "ede741b6aa8c"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, with chosen embeddings $`\Phi_w:E\to\mathbb C`$ indexed by the infinite places $`w\in V_E^\infty`$, and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ and let $`\iota:E\to\mathbb A_E`$ be the diagonal embedding, with finite component $`\iota_f`$. Let $`n`$ be an index set and let $`\gamma:n\to E`$. Assume $`n`$ is finite. For a sign function $`\varepsilon:n\to\mathbb Z^\times`$, let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`\varepsilon`$. Thus $`J`$ is a matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^*\iota(J)x`$ has archimedean component $`\mathrm{diag}(\varepsilon)`$ at each infinite place and finite component the identity. Assume $`V`$ is standard, meaning $`\varepsilon_i=1`$ for all $`i\in n`$ and $`x=I_n`$.

Let $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the parameters of the Weil data, and put $`q_w=\sqrt{2\pi\mathrm{Im}\Phi_w(j)}`$. The [archimedean image](../definitions/grh_real_image.md) $`c_\infty(\gamma):V_E^\infty\times n\to\mathbb C`$ and the finite adelic image $`c_f(\gamma):n\to\mathbb A_{E,f}`$ are given by $`c_\infty(\gamma)(w,i)=q_w\Phi_w(\gamma_i)`$ and $`c_f(\gamma)(i)=\alpha^{-1}\iota_f(\gamma_i)`$. Let $`\Sigma_\varepsilon`$ be the continuous additive equivalence underlying the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) of the adelic Heisenberg datum for the signs $`\varepsilon`$, from $`\mathbb C^{V_E^\infty\times n}\times\mathbb A_{E,f}^{n}`$ to $`\mathbb A_E^n`$. On input $`(u,v)`$, its $`i`$th coordinate has archimedean component $`w\mapsto q_w^{-1}u(w,i)`$ and finite component $`\alpha v(i)`$. Then

```math
x_V^{-1}\gamma=\Sigma_\varepsilon\bigl(c_\infty(\gamma),c_f(\gamma)\bigr),
```

where the [adelic coordinate vector](../definitions/grh_vec_at_point.md) $`x_V^{-1}\gamma=x^{-1}(\iota\circ\gamma)`$ is defined by matrix multiplication on the adelic column vector.

## Proof

Since $`x=I_n`$, the $`i`$th coordinate of $`x_V^{-1}\gamma`$ is $`\iota(\gamma_i)`$, with component $`\Phi_w(\gamma_i)`$ at each infinite place $`w`$ and finite component $`\iota_f(\gamma_i)`$. The $`i`$th coordinate of $`\Sigma_\varepsilon(c_\infty(\gamma),c_f(\gamma))`$ has the same components, namely $`q_w^{-1}q_w\Phi_w(\gamma_i)`$, where $`q_w>0`$ because $`\mathrm{Im}\Phi_w(j)>0`$ by the Weil data, and $`\alpha\alpha^{-1}\iota_f(\gamma_i)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FockThetaFunctions.lean#L37-L38)

```lean
lemma vecAtPoint_eq_adelicSum : V.vecAtPoint γ =
  (adelicSum E ε).equiv (realImage γ, finiteImage γ) := by simp [adelicSum, Prod.ext_iff]
```
