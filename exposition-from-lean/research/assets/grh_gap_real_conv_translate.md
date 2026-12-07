---
type: lemma
title: "Convolution of a translated form against its cusp kernel"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g_inf_2, grh_is_cusp_kernel, grh_space_is_form]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsForm.realConv_translate"
  module: "Lib.Adelic.CuspForms.Petersson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Petersson.lean"
  lines: "168-170"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set with signs $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Write $`G_\infty`$ for the [archimedean unitary group](../definitions/grh_g_inf_2.md) with its product Haar measure, $`G_f`$ for the finite adelic unitary group, and $`G=G_\infty\times G_f`$. Let $`e\colon G_\infty\to\mathbb C`$ be a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of some order $`B`$, and let $`F\colon G\to\mathbb C`$ be a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`V`$. Then for every $`x\in G_\infty`$ and every $`g\in G`$,

```math
\int_{G_\infty}e(z)\,F\bigl(g\,(z,1)\,(x,1)\bigr)\,dz=\frac{\overline{e(x)}}{e(1)}\,F(g).
```

## Proof

Fix $`x\in G_\infty`$. The kernel $`e`$ is integrable, so condition 5 for forms of type $`e`$ gives $`R_\infty(e)F=F`$. Hence the left side is the value at $`g`$ of $`R_\infty(e)`$ applied to $`h\mapsto(R_\infty(e)F)(h(x,1))`$. The form $`F`$ is continuous and bounded, and $`e`$ is integrable, so Fubini's theorem and the left Haar change of variables $`t\mapsto(zx)t`$ in the inner integral identify this with $`(R_\infty(q_x)F)(g)`$, where
```math
q_x(y)=\int_{G_\infty}e(z)\,e\bigl((zx)^{-1}y\bigr)\,dz=\frac{e(x^{-1})}{e(1)}\,e(y)
```
by the idempotence identity in the definition of a [cusp kernel](../definitions/grh_is_cusp_kernel.md). A constant multiple of the integrable function $`e`$ can be pulled out of the convolution, so
```math
(R_\infty(q_x)F)(g)=\frac{e(x^{-1})}{e(1)}\,(R_\infty(e)F)(g)=\frac{e(x^{-1})}{e(1)}\,F(g).
```
Finally $`e(x^{-1})=\overline{e(x)}`$.

## Formalization

```lean
lemma IsForm.realConv_translate x g : ∫ z, e z * F (g * (z, 1) * (x, 1)) = conj (e x) / e 1 * F g :=
```
