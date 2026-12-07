---
type: definition
title: "Finiteness conditions for a double-coset space"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasFiniteType"
  module: "Lib.Adelic.Hecke.ClassMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Hecke/ClassMean.lean"
  lines: "36-40"
  statement_hash: "739597382a59"
  proof_hash: "16d54902e00d"
---

## Statement

Let $`G`$ be a group equipped with a topology, and let $`\Gamma,K\le G`$ be subgroups. We say that $`(\Gamma,K)`$ is of finite type if the following four conditions hold:

- the double-coset space $`\Gamma\backslash G/K`$ is finite. Its elements are the double cosets $`\Gamma gK`$ with $`g\in G`$;
- for every $`g\in G`$, the subgroup

  $`\displaystyle \Gamma\cap gKg^{-1}=\{\gamma\in\Gamma:g^{-1}\gamma g\in K\}`$

  is finite. This is the stabilizer in $`\Gamma`$ of the coset $`gK`$ under left multiplication;
- $`K`$ is open as a subset of $`G`$;
- $`K`$ is compact as a subset of $`G`$.

The topology on $`G`$ is arbitrary.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Hecke/ClassMean.lean#L36-L40)

```lean
/-- Finiteness for Γ and K in G: K is open and compact, Γ\G/K is finite, and every stabiliser Γ
∩ gKg⁻¹ is finite. -/
class HasFiniteType where
  finite_classes : Finite (@Quotient G _ Γ K)
  finite_aut g : Finite (classAut Γ K g)
  isOpen : @IsOpen G _ K
  isCompact : @IsCompact G _ K
```
