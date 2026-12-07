---
type: definition
title: "Complex-bilinear period pairing"
status: draft
depends_on: [grh_is_conj_kernel_pair, grh_moderate_weight, grh_g_inf_2, grh_space_form, grh_space_quot_measure, grh_is_cusp_kernel, grh_space_height]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.periodPairing"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "136-140"
  statement_hash: "54b04b3eaac8"
  proof_hash: "ae657d3de503"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,m`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be pointed Hermitian spaces with these respective indices and signs. For either space $`V`$, with index set $`I`$ and sign vector $`\sigma`$, its data are a matrix $`J_V`$ over $`E`$ and an invertible adelic matrix $`x_V`$. The Gram matrix $`x_V^*J_V^{\mathrm{ad}}x_V`$, where $`J_V^{\mathrm{ad}}`$ is the entrywise adelic image of $`J_V`$, equals $`\mathrm{diag}(\sigma)`$ at each infinite place and the identity at the finite adeles.

Write $`G_V=G_{V,\infty}\times G_{V,f}`$. Here $`G_{V,\infty}`$ is the [archimedean unitary group](grh_g_inf_2.md), the product of one copy of the complex unitary group of $`\mathrm{diag}(\sigma)`$ for each infinite place of $`E`$, and $`G_{V,f}`$ is the unitary group of the identity matrix over the finite adeles of $`E`$. The subgroup $`\Gamma_V\subseteq G_V`$ is the image of the rational unitary group of $`J_V`$ under the adelic embedding followed by conjugation $`g\mapsto x_V^{-1}gx_V`$. Let $`\mu_S`$ be the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_S`$, obtained by weighting Haar measure by the chosen cutoff for counting measure on $`\Gamma_S`$.

Fix $`k\colon\{\mathrm{false},\mathrm{true}\}\to(G_{S,\infty}\to\mathbb C)`$, $`d\in\{\mathrm{false},\mathrm{true}\}`$, and $`e\colon G_{T,\infty}\to\mathbb C`$. Assume that $`k`$ is a [conjugate kernel pair](grh_is_conj_kernel_pair.md): for each Boolean $`b`$, $`k(b)`$ is a [cusp kernel of order](grh_is_cusp_kernel.md) $`0`$ and $`k(\neg b)=\overline{k(b)}`$ pointwise. For a function $`a`$ on $`G_{S,\infty}`$, being a cusp kernel of order $`0`$ requires that $`a`$ is an idempotent kernel, that $`x\mapsto |a(x)|\prod_v\|x_v\|_{\mathrm{op}}`$ is integrable over the archimedean group, that $`|a|`$ is bounded, and that there is a continuous compactly supported function $`\alpha`$ on that group such that $`\int\alpha(x)a(x^{-1}u)\,dx=a(u)`$ for every $`u`$. The product is over the infinite places of $`E`$.

Take a [moderate weight](grh_moderate_weight.md) $`w`$ from $`S`$ to $`T`$. Its data are continuous maps $`M\colon G_S\to\mathbb C`$ and $`j\colon G_S\to G_T`$. It is required that there exist $`C\in\mathbb R`$ and $`B\in\mathbb N`$ with $`|M(z)|\le C\,\mathrm{ht}_S(z)^B`$ for every $`z\in G_S`$, and that there exists $`D\in\mathbb R`$ with $`\mathrm{ht}_T(j(z))\le\mathrm{ht}_S(z)D`$ for every $`z\in G_S`$. Here $`\mathrm{ht}_V`$ is the [height](grh_space_height.md). Finally take $`r\in G_{T,\infty}`$.

For a kernel $`a\colon G_{V,\infty}\to\mathbb C`$, the space $`\mathcal A(V,a)`$ of [adelic automorphic forms of type](grh_space_form.md) $`a`$ is the complex vector space of bounded continuous functions $`F\colon G_V\to\mathbb C`$ that are left invariant under $`\Gamma_V`$ and right invariant under some open subgroup of $`G_{V,f}`$. They also satisfy $`R(a)F=F`$ whenever $`a`$ is integrable, where

```math
(R(a)F)(g)=\int_{G_{V,\infty}}a(x)F\bigl(g(x,1)\bigr)\,dx.
```

The archimedean integrals use the specified Haar measure, with the convention that the integral of a nonintegrable integrand is zero. We write $`\mathscr P_{w,r}`$ for the period pairing: it is the curried complex-linear map from $`\mathcal A(S,k(d))`$ to $`\mathrm{Hom}_{\mathbb C}(\mathcal A(T,e),\mathbb C)`$ given by

```math
\mathscr P_{w,r}(f,y)
=\int_{G_S} M(z)\,f(z)\,y\bigl(j(z)(r,1)\bigr)\,d\mu_S(z).
```

The product $`j(z)(r,1)`$ is right multiplication by the adelic element with archimedean component $`r`$ and finite component the identity. The integrand is $`\mu_S`$-integrable for every such $`f,y`$ by [integrability of a moderately weighted product of adelic forms](../assets/grh_integrable_moderate_mul_forms.md). The pairing is complex-linear in each argument.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L136-L140)

```lean
/-- The bilinear form (f, y) ↦ ∫ M(z) f(z) y(j(z)r) dz over [U(S)], for forms f on S, y on T,
continuous moderate M, continuous j and a real point r. -/
noncomputable def Space.periodPairing {k d e} (h : IsConjKernelPair k) (w : S.ModerateWeight T) (r :
  GInf E t) : S.Form (k d) →ₗ[ℂ] T.Form
  e →ₗ[ℂ] ℂ := by apply LinearMap.mk₂ ℂ (∫ z, w.weightFn z * · z * · (w.groupMap z *
  (r, 1)) ∂S.quotMeasure) <;> simp_intro .. [integrable_moderate_mul_forms h w, ← integral_add,
  ← integral_const_mul, ← mul_add, ← add_mul] <;> congr! 2 <;> erw [coe_smul] <;> simp [field]
```
