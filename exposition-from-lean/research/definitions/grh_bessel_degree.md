---
type: definition
title: "Bessel degree: product of the degrees of the local Bessel systems"
status: draft
depends_on: [grh_cm_type_2, grh_shape_2, grh_filling_2, grh_bessel_system]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselDegree"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "271-271"
  statement_hash: "e8fde4df7807"
  proof_hash: "397a394fd1b3"
uses_definitions: []
---

## Statement

**Description.** For a filling $`S`$ of shape $`\mathfrak{s}`$ over a CM field $`E`$, the Bessel degree of $`S`$ is the product, over all infinite places of $`E`$, of the degree constants of the local Bessel systems of $`S`$.

**Definition.** Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md) (so in particular $`E`$ is a number field), let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$. Let $`b\in\mathbb{R}`$ be the real scale of $`S`$, and let $`f=\#\mathrm{Inf}(E)\in\mathbb{N}`$ be the number of infinite places of $`E`$. For each infinite place $`v`$ of $`E`$, $`S`$ supplies a local Bessel system $`S_v`$, a [Bessel system](grh_bessel_system.md) for $`\mathfrak{s}`$, $`b`$ and $`f`$, and each such system has a real-valued degree $`\deg`$. We write

```math
\deg S \;:=\; \prod_{v \in V_E^\infty} \deg\big(S_v\big) \;\in\; \mathbb{R},
```

where the product is the finite product over the whole finite set $`V_E^\infty`$ of infinite places of $`E`$. The product is taken in $`\mathbb{R}`$. If there is only one infinite place, or none, the product is that single factor or the empty product $`1`$, respectively.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L271-L271)

```lean
def besselDegree := ∏ v, (S.besselSys v).deg
```
