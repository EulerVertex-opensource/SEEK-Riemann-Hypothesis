---
type: definition
title: "Rational-to-infinite-places homomorphism for a filling"
status: draft
depends_on: [grh_adelic_to_inf, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_to_adele_2, grh_basis_scale_gl]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.ratToInf"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "215-215"
  statement_hash: "af7f35bb2531"
  proof_hash: "4d96a3f3059d"
uses_definitions: [grh_filling_g_2, grh_a]
---

## Statement

We write $`\gamma\mapsto\gamma_\infty`$ for the group homomorphism that sends a rational point of $`G_S`$ to its tuple of infinite-place components, obtained by first embedding into the adelic points and then applying the infinite-place projection.

**Scope and conventions.** $`E`$ is a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), $`\mathfrak{s}`$ is a [shape](grh_shape_2.md), and $`S`$ is a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. For a commutative ring $`R`$ with a specified involution, $`G_S(R)`$ denotes the [unitary group of the filling form](grh_filling_g_2.md) over $`R`$ with respect to that involution. Here we use $`E`$ with CM conjugation and the [adele ring](grh_a.md) $`\mathbb{A}_E`$ with its product involution, given by coordinatewise complex conjugation at infinity and the involution induced by CM conjugation on the finite adeles. The codomain of the [normalized archimedean projection](grh_adelic_to_inf.md) is the product, over the infinite places of $`E`$, of copies of the complex unitary group $`G_1`$. So it is the product group

```math
G_\infty := \prod_{v\in V_E^\infty} G_1 .
```

**Ingredients (both monoid homomorphisms).**

```math
G_S(E)\to G_S(\mathbb{A}_E),\qquad \gamma\mapsto\iota(\gamma),
```

induced via the entrywise map between unitary groups from the [diagonal embedding](grh_to_adele_2.md) $`\iota:E\to\mathbb{A}_E`$, and

```math
G_S(\mathbb{A}_E)\to G_\infty,\qquad g\mapsto g_\infty,
```

the product homomorphism over infinite places $`v`$ of the composite of the entrywise map induced by the evaluation $`a\mapsto a_v`$ at $`v`$ with the inverse of the conjugation isomorphism by the [basis scaling matrix](grh_basis_scale_gl.md) at $`v`$.

**Definition.**

```math
\gamma_\infty := \bigl(\iota(\gamma)\bigr)_\infty,\qquad G_S(E)\to G_\infty .
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L215-L215)

```lean
def ratToInf := S.adelicToInf.comp S.ratToAdelic
```
