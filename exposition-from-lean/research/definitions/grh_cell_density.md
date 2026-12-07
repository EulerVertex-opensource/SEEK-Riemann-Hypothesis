---
type: definition
title: "Cell density at a complex point"
status: draft
depends_on: [grh_shape_k, grh_sphere_density, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cellDensity"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "90-91"
  statement_hash: "a3b4cd3d0e5a"
  proof_hash: "65c2817e7413"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), consisting of a natural number $`\varrho`$, a finite set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Set $`k=|\kappa|`$. For every $`l\in\mathbb N`$ and $`c\in\mathbb C`$, we write $`D^{\mathrm{cell}}_l(c)\in[0,\infty]`$ for the cell density

```math
D^{\mathrm{cell}}_l(c)=
\begin{cases}
|c|^{2(k-1)+4(\varrho-l)}, & l<\varrho,\\[4pt]
\dfrac{2\pi^k}{(k-1)!}\,\bigl(\max\{|c|^2-1,0\}\bigr)^{k-1}, & l\ge\varrho.
\end{cases}
```

Here $`|c|`$ is the complex modulus, and both branches are nonnegative real numbers viewed in $`[0,\infty]`$. The subtractions $`k-1`$ and $`\varrho-l`$ are natural-number subtractions, truncated at zero. Since $`k_0\in\kappa`$, one has $`k\ge 1`$, and the first branch uses $`\varrho-l`$ only when $`l<\varrho`$. All powers have natural-number exponents, with $`0^0=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L90-L91)

```lean
/-- The density of floor l at c: |c|^{2(k−1)+4(ϱ−l)} for l < ϱ, and 2π^k max(|c|²−1,
0)^{k−1}/(k−1)! otherwise, where k = |κ|. -/
def cellDensity := ite (l < 𝔰.ϱ) (‖c‖ₑ ^ (2 * (𝔰.k - 1) + 4 * (𝔰.ϱ - l)))
  (.ofReal (sphereDensity 𝔰.k (‖c‖ ^ 2 - 1)⁺))
```
