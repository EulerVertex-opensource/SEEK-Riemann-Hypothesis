---
type: lemma
title: "Monotonicity of module length under submodule inclusion"
status: draft
source:
  kind: note
depends_on: [grh_rel_length_mono]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "length_mono"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "109-109"
---

## Statement

Let $`A`$ be a ring, $`M`$ an $`A`$-module, and $`S \subseteq T \subseteq M`$ submodules. Then
```math
\mathrm{length}_A(S) \le \mathrm{length}_A(T).
```

## Proof

For submodules $`U`$ and $`V`$ of $`M`$, $`\mathrm{relLength}(U,V)`$ is the $`A`$-module length of $`U/(U\cap V)`$. Applying [monotonicity of relative length](../assets/grh_rel_length_mono.md) to $`S \subseteq T`$ and $`0 \subseteq 0`$ gives $`\mathrm{relLength}(S,0) \le \mathrm{relLength}(T,0)`$. Since $`U\cap 0=0`$, $`\mathrm{relLength}(U,0)=\mathrm{length}_A(U)`$. This gives the desired inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L109-L109)

```lean
lemma length_mono : S ≤ T → length A S ≤ length A T := (by simpa using relLength_mono · (le_refl ⊥))
```
