---
type: definition
title: "CM number field with embedding into Ω containing a primitive 5040-th root of unity"
status: draft
depends_on: [grh_stably_unram, grh_embedded_number_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "UnramCMField"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "23-23"
  statement_hash: "2612c450fdae"
  proof_hash: "2612c450fdae"
---

## Statement

We write $`E\hookrightarrow\Omega`$ for a CM number field $`E`$ equipped with an $`E`$-algebra structure on $`\Omega`$ (a ring homomorphism $`E\to\Omega`$) and containing a primitive $`5040`$-th root of unity.

**Definition.** Let $`E`$ be a field. A datum $`E\hookrightarrow\Omega`$ consists of the following.

1. A [number field structure with a chosen embedding](grh_embedded_number_field.md): $`E`$ is a number field (a finite extension of $`\mathbb{Q}`$) together with an $`E`$-algebra structure on $`\Omega`$, i.e. a ring homomorphism $`E\to\Omega`$. The field $`\Omega`$ is the project’s fixed algebraic closure of $`\mathbb{Q}`$.
2. It is required that $`E`$ is a CM field: $`E`$ is totally complex and, writing $`E^+`$ for its maximal real subfield, $`E/E^+`$ is a quadratic extension.
3. It is required that $`E`$ is [stably unramified](grh_stably_unram.md):

```math
\exists\,\zeta\in E,\ \zeta \text{ is a primitive } 5040\text{-th root of unity}.
```

Here $`5040=7!=2^4\cdot 3^2\cdot 5\cdot 7`$.

**Scope.** The datum consists of the algebra map, together with the required properties.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L23-L23)

```lean
class UnramCMField E [Field E] extends EmbeddedNumberField E, NumberField.IsCMField E, StablyUnram E
```
