---
type: definition
title: "Level subgroup integral at all places above p"
status: draft
source:
  kind: note
  location: "Appendix A, item A.139 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "integralAbove"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "88-89"
---

## Statement

This defines the subgroup of $`G_f(E,n)`$ consisting of elements whose local component is in the standard local subgroup $`K_w`$ at every finite place $`w`$ of $`E`$ lying over $`p`$.

**Scope and conventions.** $`E`$ is a number field that is a CM field. $`n`$ is a finite type, the index type of the matrices. $`p\in\mathbb N`$ is a natural number. It is not assumed prime in this declaration. $`\Sigma_f(E)=\mathrm{Spec}^{(1)}(\mathcal O_E)`$, the nonzero prime ideals of $`\mathcal O_E`$, and $`\mathfrak p_w`$ denotes the underlying ideal of $`w`$. $`K_S`$ is the subgroup of $`G_f(E,n)`$ of those $`g`$ with $`g_w\in K_w`$ for all $`w\in S`$, where $`K_w`$ is by default the standard local subgroup at $`w`$ for matrices indexed by $`n`$.

**Definition.**

```math
S_p=\{\,w\in \Sigma_f(E)\;:\;p\in \mathfrak p_w\,\}
```

```math
K_{S_p}=\{\,g\in G_f(E,n)\;:\;\forall\, w\in S_p,\ g_w\in K_w\,\}.
```

This is a subgroup of $`G_f(E,n)`$. Equivalently, $`S_p`$ is the set of finite places $`w`$ with $`w\mid p`$. The subgroup is $`K_{S_p}`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L88-L89)

```lean
abbrev integralAbove {E : Type} (n : Type) [Field E] [NumberField E] [IsCMField E] [Fintype n]
    (p : ℕ) := localLevel n {w : FinPlace E | ↑p ∈ w.1}
```
