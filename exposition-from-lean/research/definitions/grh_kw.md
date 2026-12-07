---
type: definition
title: "Integral general linear subgroup at a finite place"
status: draft
depends_on: [grh_int_gl_2, grh_loc_int_2, grh_fin_place]
uses_definitions: [grh_int_gl_2, grh_loc_int_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Kw"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "73-73"
  statement_hash: "c8bca588ad42"
  proof_hash: "0ea27df94ef4"
---

## Statement

$`K_w`$ is the subgroup of $`\mathrm{GL}_n(E_w)`$ consisting of the invertible matrices that come from $`\mathrm{GL}_n`$ over the ring of integers of the completion $`E_w`$.

$`E`$ is a number field, $`n`$ is a finite index type, and $`w`$ is a [finite place](./grh_fin_place.md) of $`E`$. $`E_w`$ is the $`w`$-adic [completion](grh_loc_field.md) of $`E`$. $`\mathcal{O}_w\subseteq E_w`$ is the [subring of integers of the completion](./grh_loc_int_2.md). Here $`\mathrm{GL}_n`$ means $`\mathrm{GL}(n,\cdot)`$ on the index type $`n`$.

Define

```math
K_w := \mathrm{range}\Big(\mathrm{GL}_n(\mathcal{O}_w)\xrightarrow{\ \mathrm{GL}_n(\iota)\ }\mathrm{GL}_n(E_w)\Big)\le \mathrm{GL}_n(E_w),
```

where $`\iota:\mathcal{O}_w\hookrightarrow E_w`$ is the inclusion. This is the [integral general linear subgroup](./grh_int_gl_2.md) associated with the subring of integers. For a subring, this subgroup is the range of the map on general linear groups induced by the inclusion of that subring.

**Consequences.** The map is injective, so $`K_w\cong \mathrm{GL}_n(\mathcal{O}_w)`$. Since $`\mathcal{O}_w`$ is commutative, $`K_w=\{g\in \mathrm{GL}_n(E_w): g \text{ and } g^{-1}\text{ have all entries in }\mathcal{O}_w\}`$. Equivalently, $`K_w`$ is the set of matrices with entries in $`\mathcal{O}_w`$ and determinant in $`\mathcal{O}_w^\times`$. It is a subgroup because it is the range of a group homomorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L73-L73)

```lean
abbrev Kw : Subgroup (GL n (LocField w)) := intGL n (LocInt w).1
```
