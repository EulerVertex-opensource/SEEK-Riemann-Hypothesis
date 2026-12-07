---
type: lemma
title: "Openness of the principal congruence subgroup of the finite adelic unitary group"
status: draft
source:
  kind: note
depends_on: [lib_integral_finite_adeles_compact_open, grh_is_open_int_gl]
uses_definitions: [grh_gf, grh_principal_level, grh_congruence_gl]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isOpen_principalLevel"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "76-77"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`a \in \mathcal{O}_E`$ be nonzero. Then the [principal congruence subgroup](../definitions/grh_principal_level.md) $`K(a)`$ is open in $`G_f(E, n)`$ [↗](../definitions/grh_gf.md).

## Proof

For the number field $`E`$, the [ring of integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md) $`\widehat{\mathcal O}_E=\prod_w\mathcal O_w`$ is a basic open set in the restricted product topology. Since $`a\ne 0`$, multiplication by its diagonal image in $`\mathbb A_{E,f}`$ is a homeomorphism with inverse multiplication by the image of $`a^{-1}\in E`$. Thus $`a\widehat{\mathcal O}_E`$ is open.

Since $`n`$ is finite and $`\widehat{\mathcal O}_E`$ is open, the [integral general linear subgroup](grh_is_open_int_gl.md) is open in $`\mathrm{GL}_n(\mathbb A_{E,f})`$. Its defining conditions require the entries of both $`g`$ and $`g^{-1}`$ to lie in $`\widehat{\mathcal O}_E`$. The [congruence subgroup](../definitions/grh_congruence_gl.md) $`\Gamma(a\widehat{\mathcal O}_E)`$ is the intersection of this subgroup with the finitely many open sets defined by $`(g-I_n)_{ij}\in a\widehat{\mathcal O}_E`$, since each map $`g\mapsto(g-I_n)_{ij}`$ is continuous. The principal level subgroup is its preimage under the continuous inclusion $`G_f(E, n) \hookrightarrow \mathrm{GL}_n(\mathbb{A}_{E,f})`$, hence is open in $`G_f(E, n)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L76-L77)

```lean
lemma isOpen_principalLevel (h : a ≠ 0) : (principalLevel n a).IsOpen :=
  (copy_eq ..).symm.subst (isOpen_congruenceGL_span h).preimage_val
```
