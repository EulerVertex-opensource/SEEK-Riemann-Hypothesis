---
type: lemma
title: "Forms of a cusp-kernel type are rapidly decreasing"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_mul_height_pow_le]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g_inf_2, grh_is_cusp_kernel, grh_space_is_form, grh_rapid_functions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsForm.mem_rapidFunctions"
  module: "Lib.Adelic.CuspForms.ReproducingKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ReproducingKernel.lean"
  lines: "48-50"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, with adelic unitary group $`G=G_\infty\times G_f`$, where $`G_\infty`$ is the [archimedean unitary group](../definitions/grh_g_inf_2.md). Let $`B\in\mathbb N`$ and let $`e\colon G_\infty\to\mathbb C`$ be a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$. If $`F\colon G\to\mathbb C`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`V`$, that is $`F\in\mathcal A(V,e)`$, then $`F`$ lies in the space $`\mathcal A^{\mathrm{rd}}(V)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md).

## Proof

Conditions 1 to 3 in the definition of a bounded automorphic form of type $`e`$ give continuity, left $`\Gamma_V`$-invariance and right invariance under an open subgroup $`K\le G_f`$; these are the first two conditions for $`\mathcal A^{\mathrm{rd}}(V)`$, together with continuity. Condition 4 gives $`c\in\mathbb R`$ with $`|F(g)|\le c`$ for all $`g`$. For the decay condition, let $`A\in\mathbb N`$. By [the height bound for forms of type](grh_exists_norm_mul_height_pow_le.md) $`e`$, applied to $`K`$ and $`A`$, there is $`R\in\mathbb R`$ with $`|F(g)|\mathrm{ht}_V(g)^A\le cR`$ for every $`g\in G`$, so $`C=cR`$ works.

## Formalization

```lean
lemma Space.IsForm.mem_rapidFunctions (h : V.IsForm e F) : F ∈ V.rapidFunctions :=
```
