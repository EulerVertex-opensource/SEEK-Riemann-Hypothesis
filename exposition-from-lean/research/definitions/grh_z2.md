---
type: definition
title: "The submodule of continuous 2-cocycles"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Z2"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "29-31"
  statement_hash: "eb3504a53b0f"
  proof_hash: "f8df7560351b"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, let $`M`$ be an $`R`$-module equipped with the discrete topology, and let $`\rho`$ be an $`R`$-linear representation of $`G`$ on $`M`$. We write $`Z^2(\rho)`$ for the $`R`$-submodule of continuous $`2`$-cocycles, the submodule of the space of all functions $`G\times G\to M`$, with pointwise addition and scalar multiplication, whose members are exactly the functions $`f`$ that are continuous for the product topology on $`G\times G`$ and satisfy, for every $`g,h,k\in G`$,

```math
f(gh,k)=f(g,hk)-f(g,h)+\rho(g)\bigl(f(h,k)\bigr).
```

The submodule contains the zero function and is closed under pointwise $`R`$-linear combinations. The topology on $`G`$ may be arbitrary, and the representation is assumed only to be $`R`$-linear.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L29-L31)

```lean
/-- The continuous 2-cocycles of ρ: continuous f: G × G → M with ρ(g)f(h,k) − f(gh,k) + f(g,hk)
− f(g,h) = 0. -/
def Z2 := ofLinearComb (R := R) {f | Continuous f ∧ ∀ g h k, f (g * h, k) = f (g, h * k) - f (g, h)
  + ρ g (f (h, k))} ⟨0, by continuity⟩ fun _ ⟨_, _⟩ _ ⟨_, _⟩ _ _ ↦
  ⟨by fun_prop, by intros; simp [*]; module⟩
```
