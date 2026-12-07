---
type: lemma
title: "Absolute field norm as a product of squared complex moduli"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_embedding]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "abs_norm_eq_prod_norm_sq"
  module: "Lib.Adelic.Adeles.AdditiveCharBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharBasic.lean"
  lines: "48-49"
---

## Statement

Let $`E`$ be a totally complex number field equipped with a [place embedding](../definitions/grh_place_embedding.md) $`\Phi`$, which assigns to each infinite place $`v`$ of $`E`$ a complex embedding $`\Phi_v \colon E \hookrightarrow \mathbb{C}`$ inducing $`v`$. Then for every $`x \in E`$,

```math
\left|\mathrm{N}_{E/\mathbb{Q}}(x)\right| = \prod_{v} \|\Phi_v(x)\|^2,
```

where the product runs over all infinite places $`v`$ of $`E`$ and $`\mathrm{N}_{E/\mathbb{Q}}(x) \in \mathbb{Q}`$ is cast to $`\mathbb{R}`$.

## Proof

By the standard product formula for the absolute norm of an element of a number field, $`|\mathrm{N}_{E/\mathbb{Q}}(x)| = \prod_v v(x)^{m_v}`$, where $`m_v = 2`$ for complex places. Since $`E`$ is totally complex, every infinite place $`v`$ is complex, and by the defining property of $`\Phi_v`$ we have $`v(x) = \|\Phi_v(x)\|`$. Substituting these identities yields the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharBasic.lean#L48-L49)

```lean
lemma abs_norm_eq_prod_norm_sq (x : E) : |↑(norm ℚ x)| = ∏ v, ‖Φ v x‖ ^ 2 :=
  mod_cast prod_eq_abs_norm x ▸ by simp [← apply]
```
