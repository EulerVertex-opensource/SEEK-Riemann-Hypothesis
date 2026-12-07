---
type: definition
title: "Level subgroups of the finite adelic unitary group"
status: draft
depends_on: [grh_kf, grh_int_gl_2]
uses_definitions: [grh_kf]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsLevel"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "200-202"
  statement_hash: "4690f1865a54"
  proof_hash: "9fc19c451f46"
---

## Statement

A level subgroup is an open subgroup of the finite adelic unitary group contained in its specified [integral subgroup](grh_kf.md).

Let $`E`$ be a CM number field and let $`n`$ be a finite index set, possibly empty. Write $`G_f(E,n)=U(1_n)(\mathbb A_{E,f})`$, with its given topology, where $`1_n`$ is the identity matrix indexed by $`n`$, and let $`\widehat{\mathcal O}_E`$ denote the ring of integral finite adeles. Define
```math
K_f(E,n)=G_f(E,n)\cap\mathrm{im}\bigl(\mathrm{GL}_n(\widehat{\mathcal O}_E)\longrightarrow\mathrm{GL}_n(\mathbb A_{E,f})\bigr),
```
where the homomorphism is induced by the inclusion of rings and the intersection is regarded as a subgroup of $`G_f(E,n)`$. For a subgroup $`K\le G_f(E,n)`$, the property $`\mathrm{is\,level}(K)`$ has exactly two conditions.

- **Containment.** $`K\subseteq K_f(E,n)`$.
- **Openness.** The underlying subset of $`K`$ is open in $`G_f(E,n)`$.

Thus
```math
\mathrm{is\,level}(K)\iff K\subseteq K_f(E,n)\ \text{and}\ K\text{ is open in }G_f(E,n).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L200-L202)

```lean
class IsLevel K where
  le : K ≤ Kf E n
  isOpen : K.IsOpen
```
