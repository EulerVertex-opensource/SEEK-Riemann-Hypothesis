---
type: lemma
title: "The inner product on forms of type e is the Petersson product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_form, grh_space_petersson, grh_space_2, grh_std_form_2, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.inner_eq_petersson"
  module: "Lib.Adelic.CuspForms.Petersson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Petersson.lean"
  lines: "146-146"
  statement_hash: "20b9ad8f1a11"
  proof_hash: "1d8a385300ac"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type, $`n`$ a finite index type (possibly empty), and $`s\colon n\to\{\pm1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$: a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ with $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, the [standard adelic sign form](../definitions/grh_std_form_2.md). Let $`e\colon G_\infty\to\mathbb C`$ be arbitrary. Let $`\mathcal A(V,e)`$ be the complex vector space of [forms of type](../definitions/grh_space_form.md) $`e`$: functions $`F`$ on $`G=G_\infty\times G_f`$ that are automorphic (continuous, left $`\Gamma_V`$-invariant, of some open level in $`G_f`$) and bounded, and that satisfy $`R_\infty(e)F=F`$ whenever $`e`$ is integrable. Here $`R_\infty(e)`$ is the right convolution, $`(R_\infty(e)F)(g)=\int_{G_\infty}e(h)F(g(h,1))\,dh`$. For all $`y,y'\in\mathcal A(V,e)`$, the inner product $`\langle y,y'\rangle_{\mathbb C}`$ of $`\mathcal A(V,e)`$ equals the [Petersson product](../definitions/grh_space_petersson.md) of the underlying functions,
```math
\langle y,y'\rangle_{\mathbb C}=\langle y,y'\rangle=\int_G\overline{y(g)}\,y'(g)\,d\mu_V(g),
```
where $`\mu_V`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) computing integrals over $`\Gamma_V\backslash G`$.

## Proof

This holds by definition: the inner product on $`\mathcal A(V,e)`$ is defined to be the Petersson product of the underlying functions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/Petersson.lean#L146-L146)

```lean
lemma inner_eq_petersson (y y' : V.Form e) : ⟪y, y'⟫_ℂ = V.petersson y y' := rfl
```
