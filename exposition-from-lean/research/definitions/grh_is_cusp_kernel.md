---
type: definition
title: "Cusp kernels of order $B$ on the archimedean unitary group"
status: draft
depends_on: [grh_g_inf_2, grh_haar_u, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCuspKernel"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "74-77"
  statement_hash: "fe5255ab1d5e"
  proof_hash: "ddae29ff9ff9"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$ of $`E`$, with a chosen complex embedding inducing $`w`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{\pm1\}`$, and set

```math
G_\infty=\prod_{w\in V_E^\infty}U(\mathrm{diag}(s)).
```

Here $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`U(\mathrm{diag}(s))`$ is the complex matrix group preserving the Hermitian form with matrix $`\mathrm{diag}(s)`$. For $`x\in G_\infty`$, write $`M_w(x)`$ for the matrix underlying its $`w`$-component and set

```math
N(x)=\prod_{w\in V_E^\infty}\|M_w(x)\|_{\mathrm{op}},
```

where the operator norm is taken with respect to the Euclidean norm on $`\mathbb C^n`$. All integrals and integrability conditions on $`G_\infty`$ use the product measure $`\mu_\infty=\bigotimes_{w\in V_E^\infty}\mu_J`$, where $`J=\mathrm{diag}(s)`$ and each factor carries the [Cayley-chart Haar measure](grh_haar_u.md) $`\mu_J`$. The diagonal entries of $`J`$ are real signs, so $`J^*=J`$ and $`J^2=I`$. The Bochner integrals use item 16 of the [total-function conventions](grh_formalization_conventions.md). Empty products and zeroth powers equal $`1`$.

For $`B\in\mathbb N`$ and $`e:G_\infty\to\mathbb C`$, we say that $`e`$ is a cusp kernel of order $`B`$ if the following conditions hold. The first five say that $`e`$ is an idempotent kernel on $`G_\infty`$.

- $`e`$ is continuous.
- $`e`$ is integrable.
- For every $`g\in G_\infty`$, $`e(g^{-1})=\overline{e(g)}`$.
- $`e(1)\ne0`$, where $`1`$ is the group identity.
- For every $`x,y\in G_\infty`$,

  $`\displaystyle \int_{G_\infty} e(z)e\bigl((zx)^{-1}y\bigr)\,dz =\frac{e(x^{-1})}{e(1)}\,e(y).`$

- The real-valued function $`x\mapsto |e(x)|N(x)^{B+1}`$ is integrable.
- There exists a continuous, compactly supported function $`\alpha:G_\infty\to\mathbb C`$ such that for every $`y\in G_\infty`$,

  $`\displaystyle \int_{G_\infty}\alpha(x)e(x^{-1}y)\,dx=e(y).`$

- There exists $`C\in\mathbb R`$ such that for every $`x\in G_\infty`$, $`|e(x)|N(x)^B\le C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L74-L77)

```lean
/-- A cusp kernel of order B on G_∞: a kernel e with ‖x‖^j e(x) integrable for j ≤ B+1, ‖x‖^B
e(x) bounded (‖x‖ = ∏‖x_w‖), and α ∗ e = e for some continuous compactly supported α. -/
structure IsCuspKernel B (e : GInf E s → ℂ) extends IsIdempotentKernel e where
  integrable_moment : Integrable fun x ↦ ‖e x‖ * (∏ w, ‖(x w).1.1‖) ^ (B + 1)
  exists_bump : ∃ α : C_c(_, ℂ), ∀ y, ∫ x, α x * e (x⁻¹ * y) = e y
  decay : ∃ C, ∀ x, ‖e x‖ * (∏ w, ‖(x w).1.1‖) ^ B ≤ C
```
