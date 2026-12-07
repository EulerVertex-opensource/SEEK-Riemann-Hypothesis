---
type: definition
title: "The submodule of continuous 2-coboundaries"
status: draft
depends_on: [lib_continuous_cochain_cohomology]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "B2"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "35-37"
  statement_hash: "05e6c7503f19"
  proof_hash: "67947434b19c"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`M`$ be an $`R`$-module with the discrete topology. Let $`\rho`$ be an $`R`$-linear representation of $`G`$ on $`M`$, with $`\rho(g)`$ denoting the action of $`g`$ on $`M`$.

We write $`B^2(\rho)`$ for the $`R`$-submodule of the space of all functions $`G\times G\to M`$, with pointwise module operations, whose elements are the functions $`f`$ for which there exists a continuous map $`c\colon G\to M`$ satisfying, for every $`g,h\in G`$,

```math
f(g,h)=\rho(g)\bigl(c(h)\bigr)-c(gh)+c(g).
```

The zero function has the witness $`c=0`$. If $`f_1,f_2`$ have witnesses $`c_1,c_2`$, respectively, then for any $`a,b\in R`$ the pointwise linear combination $`af_1+bf_2`$ has witness $`ac_1+bc_2`$. This witness is continuous because the module operations on the discrete space $`M`$ are continuous, and it satisfies the defining formula by the $`R`$-linearity of each $`\rho(g)`$.


## Relation to the standard definition

Suppose now that $`G`$ is a topological group and the action map $`G\times M\to M`$ is continuous. For a continuous $`c`$, continuity of multiplication makes $`(g,h)\mapsto c(gh)`$ continuous, and continuity of the action makes $`(g,h)\mapsto\rho(g)c(h)`$ continuous. Thus the displayed formula defines a continuous $`2`$-cochain, and $`B^2(\rho)`$ is the group $`B^2(G,M)`$ of continuous $`2`$-coboundaries of [Continuous cochain cohomology of a profinite group](../library/neukirch_cohomology_number_fields/definitions/lib_continuous_cochain_cohomology.md), the image of the coboundary $`\partial^1`$ on continuous $`1`$-cochains. For an arbitrary topology on $`G`$, the definition requires continuity only of the witness $`c`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L35-L37)

```lean
/-- The 2-coboundaries of ρ: functions (g,h) ↦ ρ(g)c(h) − c(gh) + c(g) on G × G with c: G → M
continuous. -/
def B2 := ofLinearComb (R := R) {f : G × G → M | ∃ c, Continuous c ∧ ∀ g h, f (g, h) = ρ g (c h) -
  c (g * h) + c g} ⟨0, 0, by continuity⟩ fun _ ⟨c, _, _⟩ _ ⟨d, _, _⟩ a b ↦
  ⟨a • c + b • d, by fun_prop, by intros; simp [*]; module⟩
```
