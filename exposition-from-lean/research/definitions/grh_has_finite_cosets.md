---
type: definition
title: "Finiteness of the cosets with nonzero values at their chosen representatives"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasFiniteCosets"
  module: "Lib.Adelic.Hecke.HeckeBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Hecke/HeckeBasic.lean"
  lines: "16-16"
  statement_hash: "f164bf3cc438"
  proof_hash: "11525b71cf5e"
---

## Statement

Let $`G`$ be a group, $`A`$ a commutative semiring, $`K`$ a subgroup of $`G`$, and $`f\colon G\to A`$ a function. For each left coset $`C=gK`$ in the coset set $`G/K`$, let $`\tilde C\in G`$ be a fixed representative of $`C`$. We say that $`f`$ has finitely many cosets (with respect to $`K`$) if the set

```math
\{C\in G/K : f(\tilde C)\ne 0_A\}
```

is finite, that is, $`f`$ is nonzero at the chosen representatives of only finitely many cosets $`gK`$. The condition uses the value of $`f`$ at the chosen representative of each coset, and $`K`$ may be any subgroup.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Hecke/HeckeBasic.lean#L16-L16)

```lean
/-- The function f on G is nonzero at the chosen representatives of only finitely many cosets
gK. -/
abbrev HasFiniteCosets := (@support (G ⧸ K) A _ (f ·.out)).Finite
```
