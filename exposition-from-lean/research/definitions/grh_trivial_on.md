---
type: definition
title: "Subgroup of $G_f$ trivial at all places of $S$"
status: draft
source:
  kind: note
  location: "Appendix A, item A.118 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Gf.trivialOn"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "179-179"
---

## Statement

The group $`G_f^{\mathrm{triv}}(S)`$ is the subgroup of $`G_f`$ consisting of elements whose component at every place in $`S`$ is the identity.

**Scope and conventions.** $`E`$ is a number field that is also a CM field. $`n`$ is a finite index type. $`S \subseteq \Sigma_f(E)`$ is a set of finite places. $`G_f = G_f(E,n)`$ is the finite adelic unitary group preserving the standard Hermitian form with matrix $`I_n`$. For a finite place $`w`$, $`E_w`$ is the completion of $`E`$ at $`w`$, and

```math
{r^{G_f}}_w : G_f \to \mathrm{GL}_n(E_w)
```

is the group homomorphism obtained by composing the inclusion into the general linear group over the finite adeles of $`E`$ with entrywise evaluation at $`w`$.

**Definition.**

```math
G_f^{\mathrm{triv}}(S) \;=\; \bigcap_{w\in S} \ker({r^{G_f}}_w) \;=\; \{\, g \in G_f : {r^{G_f}}_w(g) = 1 \text{ in } \mathrm{GL}_n(E_w) \text{ for all } w \in S \,\}.
```

This is a bounded infimum in the lattice of subgroups of $`G_f`$. For $`S=\emptyset`$ it equals $`\top = G_f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L179-L179)

```lean
def Gf.trivialOn := ⨅ w ∈ S, (atPlace (n := n) w).ker
```
