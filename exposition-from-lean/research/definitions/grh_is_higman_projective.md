---
type: definition
title: "Higman projectivity relative to a finite-index subgroup"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.IsHigmanProjective"
  module: "Lib.Adelic.Cartan.ProjectiveModules"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Cartan/ProjectiveModules.lean"
  lines: "24-24"
  statement_hash: "23ef886d3fdd"
  proof_hash: "e61e6e44c479"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`Q\le G`$ be a subgroup for which the set $`G/Q`$ of left cosets is finite. Let $`A`$ be a discrete $`G`$-module over $`R`$. Its data consist of an underlying abelian group $`V`$ with an $`R`$-module structure, a topology on $`V`$ that is discrete, and an $`R`$-linear representation $`\rho`$ of $`G`$ on $`V`$. The action map $`(g,v)\mapsto\rho(g)v`$ from $`G\times V`$ to $`V`$ is continuous. For each coset $`c\in G/Q`$, write $`r_c\in G`$ for a fixed representative of $`c`$.

We say that $`A`$ is Higman-projective relative to $`Q`$ if and only if there exists an additive group endomorphism $`\tau\colon V\to V`$ such that, for every $`a\in V`$,

```math
\sum_{c\in G/Q}\rho(r_c)\bigl(\tau(\rho(r_c^{-1})a)\bigr)=a.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Cartan/ProjectiveModules.lean#L24-L24)

```lean
/-- Higman's criterion relative to Q of finite index: some additive τ : A → A has ∑ gτg⁻¹ = 1,
summed over chosen representatives g of G/Q. -/
def IsHigmanProjective := ∃ τ : A →+ A, ∀ a, ∑ g : G ⧸ Q, A.ρ g.out (τ (A.ρ g.out⁻¹ a)) = a
```
