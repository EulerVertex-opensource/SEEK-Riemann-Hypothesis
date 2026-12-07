---
type: lemma
title: "Archimedean convolution with a cusp kernel gives a bounded automorphic form"
status: draft
source:
  kind: note
depends_on: [grh_finite_level_space, grh_exists_form_eq_real_conv]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g_inf_2, grh_is_cusp_kernel, grh_space_is_form, grh_g]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.isForm_realConv"
  module: "Lib.Adelic.CuspForms.ReproducingKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ReproducingKernel.lean"
  lines: "68-76"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, and let $`e\colon G_\infty\to\mathbb C`$ be a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of some order $`B\in\mathbb N`$ on the [archimedean unitary group](../definitions/grh_g_inf_2.md) $`G_\infty`$. Let $`F\colon G\to\mathbb C`$ be automorphic for $`V`$, where $`G=G(E,s)`$ is the [adelic unitary group](../definitions/grh_g.md), and assume that for every $`g\in G`$ the function $`x\mapsto e(x)F(g(x,1))`$ is integrable on $`G_\infty`$. Then the right convolution $`R_\infty(e)F`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`V`$.

## Proof

Since $`F`$ is automorphic, it is continuous, left $`\Gamma_V`$-invariant, and right invariant under $`(1,k)`$ for $`k`$ in some open subgroup $`K\le G_f`$. Let $`W`$ be the space of bounded automorphic forms of type $`e`$ on $`V`$ that are right invariant under $`K`$. By [finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md), $`W`$ is a finite-dimensional subspace of the space $`\mathbb C^G`$ of all functions $`G\to\mathbb C`$. Give $`\mathbb C^G`$ the product topology (pointwise convergence). It is a Hausdorff topological vector space, so its finite-dimensional subspace $`W`$ is closed.

For $`t\in\mathbb N`$ let $`F_t=F\cdot\mathbf 1_{\{|F|\le t\}}`$. Each $`F_t`$ is measurable, bounded by $`t`$, left $`\Gamma_V`$-invariant and right invariant under $`(1,K)`$, because the set $`\{|F|\le t\}`$ has these invariance properties. A cusp kernel is in particular an idempotent kernel, so [archimedean convolution by an idempotent kernel](grh_exists_form_eq_real_conv.md) shows that $`R_\infty(e)F_t`$ is a bounded automorphic form of type $`e`$ fixed by $`K`$, that is, $`R_\infty(e)F_t\in W`$.

Fix $`g\in G`$. For every $`x\in G_\infty`$ we have $`e(x)F_t(g(x,1))\to e(x)F(g(x,1))`$ as $`t\to\infty`$, and $`|e(x)F_t(g(x,1))|\le|e(x)F(g(x,1))|`$, which is integrable in $`x`$ by hypothesis. By dominated convergence,
```math
(R_\infty(e)F_t)(g)\longrightarrow(R_\infty(e)F)(g)\qquad(t\to\infty).
```
Thus $`R_\infty(e)F`$ is the pointwise limit of a sequence in the closed subspace $`W`$, so $`R_\infty(e)F\in W`$. In particular $`R_\infty(e)F`$ is a bounded automorphic form of type $`e`$ on $`V`$.

## Formalization

```lean
lemma Space.isForm_realConv : V.IsAutomorphic F → (∀ g, Integrable fun x ↦ e x * F (g * (x, 1))) →
    V.IsForm e (realConv e F)
```
