---
type: definition
title: "Theta lift associated with a theta kernel"
status: draft
depends_on: [grh_space_quot_measure, grh_space_2, grh_theta_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.lift"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "22-22"
  statement_hash: "dfbe1e124379"
  proof_hash: "cab6adc10c58"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n`$ and $`n'`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign vectors. Take [Hermitian spaces with a chosen adelic point](grh_space_2.md) $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$. For $`(m,u)=(n,s)`$ or $`(n',t)`$, such a space $`V`$ for $`(E,m,u)`$ consists of an $`m\times m`$ matrix $`J_V`$ over $`E`$ and a matrix $`x_V\in\mathrm{GL}_m(\mathbb A_E)`$ such that $`x_V^*J_{V,\mathbb A}x_V`$ is $`\mathrm{diag}(u)`$ at each infinite place and the identity at the finite places. Here $`J_{V,\mathbb A}`$ is the entrywise adelic image of $`J_V`$, using the chosen embeddings at the infinite places, and $`*`$ denotes conjugate transpose.

Write $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$. In each case $`G(E,u)`$ is the product of one copy of the complex unitary group of $`\mathrm{diag}(u)`$ for each infinite place and the unitary group of the identity matrix over the finite adeles of $`E`$. Write $`\Gamma_V=x_V^{-1}U(J_V)(E)x_V\subseteq G(E,u)`$ for the image of the rational unitary group.

Let $`X`$ be a complex normed vector space and take a [theta kernel](grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$. Its data are a monoid homomorphism $`\omega_K:G_S\times G_T\to\mathcal L_{\mathbb C}(X,X)`$, with composition as multiplication, and a continuous complex-linear functional $`\theta:X\to\mathbb C`$. The evaluation map $`((g,h),v)\mapsto\omega_K(g,h)v`$ is jointly continuous. The kernel also satisfies

```math
\theta\bigl(\omega_K(\gamma g,\delta h)v\bigr)=\theta\bigl(\omega_K(g,h)v\bigr)
```

for every $`\gamma\in\Gamma_S`$, $`\delta\in\Gamma_T`$, $`g\in G_S`$, $`h\in G_T`$, and $`v\in X`$.

For $`\varphi\in X`$ and any function $`y:G_S\to\mathbb C`$, we write $`\Theta_K(\varphi,y):G_T\to\mathbb C`$ for the theta lift, defined at each $`h\in G_T`$ by

```math
\Theta_K(\varphi,y)(h)=\int_{G_S}\theta\bigl(\omega_K(g,h)\varphi\bigr)\,y(g)\,d\mu_S(g).
```

Here $`\mu_S`$ is the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_S`$ obtained by weighting its Haar measure by the chosen cutoff for counting measure on $`\Gamma_S`$. This measure computes integrals over the left quotient $`\Gamma_S\backslash G_S`$. The integral is the Bochner integral, with the convention that its value is zero when the integrand is not integrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L22-L22)

```lean
/-- The theta lift from S with datum φ: the function h ↦ ∫_{[S]} θ(ω(g, h)φ) y(g) dg on the
group of the second space. -/
def Space.lift φ (y : _ → ℂ) h := ∫ g, K.θ (K.ω (g, h) φ) * y g ∂S.quotMeasure
```
