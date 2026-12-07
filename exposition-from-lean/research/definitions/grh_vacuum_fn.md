---
type: definition
title: "The vacuum function on adelic vectors"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_a, lib_standard_additive_character_adeles, grh_trace_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacuumFn"
  module: "Lib.Weil.Construction.AdelicHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/AdelicHeisenberg.lean"
  lines: "14-16"
  statement_hash: "168fccff0901"
  proof_hash: "102c8c07333a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, and write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for its specified element and finite idele. Set $`c_0=(1-j^{-1})/2\in E`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place, and $`\iota_f\colon E\to\mathbb A_{E,f}`$ for the diagonal embedding. For a finite index type $`I`$, we write $`\varphi^\circ_{\mathbb A}`$ for the vacuum function: it takes $`x=(x_i)_{i\in I}`$, with $`x_i=((x_{i,w})_{w\mid\infty},x_{i,f})`$ in $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, to the complex number

```math
\varphi^\circ_{\mathbb A}(x)=
\exp\!\left(-\sum_{i\in I}\sum_{w\mid\infty}\pi\,\mathrm{Im}(\Phi_w(j))\,|x_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\iota_f(c_0j/2)\sum_{i\in I}\overline{x_{i,f}}\,x_{i,f}\right),
& \text{if }\alpha^{-1}x_{i,f}\in\widehat{\mathcal O}_E\text{ for every }i\in I,\\
0,&\text{otherwise.}
\end{cases}
```

Here the bar on finite adeles denotes the involution induced by CM conjugation on $`E`$. The [standard additive character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_f`$ takes values in the complex unit circle. For $`y\in\mathbb A_{E,f}`$, its value is $`\exp(2\pi\mathrm{i}\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ with $`y-\iota_f(a)\in\widehat{\mathcal O}_E`$. The formula uses this value as a complex number and embeds the real Gaussian factor in $`\mathbb C`$. For empty $`I`$, the condition holds vacuously and the value is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/AdelicHeisenberg.lean#L14-L16)

```lean
/-- The vacuum on adelic vectors: exp(−π ∑_{i,τ} Im(τȷ)|x_{i,τ}|²) times ψ_f(½c₀ȷ x_f*x_f) if
the finite part x_f lies in αÔ^n, and 0 otherwise. -/
noncomputable def vacuumFn {E} [Field E] [CMType E]
  [WeilData E] {n} [Fintype n] (x : n → 𝔸 E) := (-∑ i, ∑ w, π * (Φ w j).im * ‖(x i).1 w‖ ^ 2).exp *
  ite (∀ i, α⁻¹.1 * (x i).2 ∈ Ô E) (ψf E ((traceOne * j / 2 : E) * ∑ i, star (x i).2 * (x i).2)).1 0
```
