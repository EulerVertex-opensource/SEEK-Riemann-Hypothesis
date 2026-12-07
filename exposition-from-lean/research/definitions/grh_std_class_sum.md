---
type: definition
title: "Class sum for the standard definite unitary space"
status: draft
depends_on: [grh_class_sum, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdClassSum"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "48-48"
  statement_hash: "d868c5baa80f"
  proof_hash: "9dee3b540d57"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place $`w`$ of $`E`$, of a complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`n`$ be a finite index set, and let $`X`$ be an additive commutative monoid equipped with a $`\mathbb Q`$-module structure. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$ and $`g^*`$ for conjugate transpose with respect to the involution induced by CM conjugation. Set

```math
G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I_n\}.
```

The [standard definite space](grh_std_space_2.md) $`I_n`$ has Gram matrix $`I_n`$ over $`E`$ and adelic point $`I_n`$. Let $`\Gamma_{I_n,f}\le G_f`$ be the image of $`\{\gamma\in\mathrm{GL}_n(E):\gamma^*\gamma=I_n\}`$ under the entrywise map to the finite adeles.

For each subgroup $`K\le G_f`$ and each function $`f:G_f\to X`$, let $`g_c\in G_f`$ be a fixed representative of the double coset $`c\in\Gamma_{I_n,f}\backslash G_f/K`$, and put $`\Gamma_c=\Gamma_{I_n,f}\cap g_cKg_c^{-1}`$. We write $`\sum_{c\in\Gamma_{I_n,f}\backslash G_f/K}\frac{f(g_c)}{\#\Gamma_c}`$ for the class sum of $`f`$ at level $`K`$ for the standard definite space, defined by

```math
\sum_{c\in\Gamma_{I_n,f}\backslash G_f/K}\frac{f(g_c)}{\#\Gamma_c}=
\sum_{c\in\Gamma_{I_n,f}\backslash G_f/K}^{\mathrm f}
\left(\bigl(\#\Gamma_c\bigr)_{\mathbb Q}\right)^{-1}\cdot f(g_c).
```

This is the [class sum](grh_class_sum.md) $`\Sigma_{\Gamma_{I_n,f}\backslash G_f/K}f`$ for the subgroup $`\Gamma_{I_n,f}`$. Here $`\#\Gamma_c`$ is the ordinary cardinality for a finite subgroup and is $`0`$ for an infinite subgroup. The subscript $`\mathbb Q`$ indicates that this number is viewed in $`\mathbb Q`$, where $`0^{-1}=0`$, and the dot denotes rational scalar multiplication on $`X`$. The finite-support sum $`\sum^{\mathrm f}`$ sums the nonzero weighted terms when there are finitely many and returns $`0_X`$ when there are infinitely many.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L48-L48)

```lean
/-- The class sum `classSum` for the rational points of the standard definite space I_n, as
a function of the level K and the summand. -/
abbrev stdClassSum {X} [AddCommMonoid X] [Module ℚ X] := classSum (W := X) (stdSpace E n).Γf
```
