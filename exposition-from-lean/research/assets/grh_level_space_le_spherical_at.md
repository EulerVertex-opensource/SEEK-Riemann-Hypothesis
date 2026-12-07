---
type: lemma
title: "Level-fixed vectors are spherical outside the level set and its conjugates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gf, grh_kf, grh_max_compact_at]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "levelSpace_le_sphericalAt"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "41-42"
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, $`A`$ a commutative ring, $`W`$ an $`A`$-module, and $`\pi`$ an $`A`$-linear representation of $`G_f(E,n)`$ [↗](../definitions/grh_gf.md) on $`W`$. Let $`w`$ be a finite place of $`E`$ and $`S`$ a finite set of finite places of $`E`$ such that $`w\notin S`$ and $`\bar w\notin S`$. Then every vector in $`W`$ fixed by the subgroup $`K_f(E,n)\cap G_f(E,n)^{\mathrm{triv}}_S`$ (elements of the [integral subgroup](../definitions/grh_kf.md) whose components at all places in $`S`$ are $`1`$) is fixed by the [integral subgroup supported](../definitions/grh_max_compact_at.md) at $`w`$ and $`\bar w`$, i.e., is spherical at $`w`$.

## Proof

Since $`w\notin S`$ and $`\bar w\notin S`$, every element $`g\in K_f(E,n)`$ supported on $`\{w,\bar w\}`$ has trivial component at every place of $`S`$, hence belongs to $`K_f(E,n)\cap G_f(E,n)^{\mathrm{triv}}_S`$. Therefore any vector fixed by $`K_f(E,n)\cap G_f(E,n)^{\mathrm{triv}}_S`$ is fixed by the integral subgroup supported at $`w`$ and $`\bar w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L41-L42)

```lean
lemma levelSpace_le_sphericalAt {S : Finset _} : w ∉ S → star w ∉ S →
  levelSpace π (Kf .. ⊓ trivialOn n S) ≤ sphericalAt π w := by aesop_cat
```
