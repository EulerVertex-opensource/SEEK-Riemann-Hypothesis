---
type: lemma
title: "Monotonicity of relative module length"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "relLength_mono"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "104-105"
---

## Statement

Let $`A`$ be a ring and $`M`$ a left $`A`$-module. For submodules $`U, V \subseteq M`$, define the relative length by
```math
\mathrm{relLength}(U, V) = \mathrm{length}_A\bigl(U / (U \cap V)\bigr),
```
where $`\mathrm{length}_A`$ is the $`A`$-module length and may be infinite.

Let $`S, T, S', T' \subseteq M`$ be submodules with $`S \subseteq S'`$ and $`T' \subseteq T`$. Then the relative lengths satisfy
```math
\mathrm{relLength}(S, T) \le \mathrm{relLength}(S', T').
```

## Proof

Since $`T' \subseteq T`$, we have $`S \cap T' \subseteq S \cap T`$. Sending the class of $`s`$ to the class of the same $`s`$ therefore defines a surjection from $`S/(S \cap T')`$ onto $`S/(S \cap T)`$. The inclusion $`S \hookrightarrow S'`$ followed by the projection onto $`S'/(S' \cap T')`$ kills exactly the elements of $`S \cap T'`$, so it induces an injection from $`S/(S \cap T')`$ into $`S'/(S' \cap T')`$. Comparing lengths along the surjection and then the injection gives
```math
\mathrm{relLength}(S,T) \le \mathrm{length}_A\bigl(S/(S \cap T')\bigr) \le \mathrm{relLength}(S',T'),
```
also when a length is infinite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L104-L105)

```lean
lemma relLength_mono {S' T'} : S ≤ S' → T' ≤ T → relLength S T ≤ relLength S' T' :=
  (relLength_le_of_inj id · ∘ by tauto)
```
