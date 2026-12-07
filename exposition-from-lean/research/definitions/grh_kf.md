---
type: definition
title: "Integral subgroup of the finite adelic unitary group"
status: draft
depends_on: [grh_int_gl_2]
uses_definitions: [grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Kf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "109-109"
  statement_hash: "6888f8d36b85"
  proof_hash: "a8ed7fb6e5db"
---

## Statement

Let $`E`$ be a CM number field and let $`n`$ be a finite index set, possibly empty. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`G_f(E,n)`$ be the subgroup of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ consisting of matrices $`g`$ with $`g^\dagger g=I_n`$, where $`g^\dagger`$ is the conjugate transpose for the involution on finite adeles induced by CM conjugation on $`E`$.

Let $`\iota\colon G_f(E,n)\hookrightarrow\mathrm{GL}_n(\mathbb A_{E,f})`$ be the inclusion. Define the subgroup

```math
K_f(E,n)=\iota^{-1}\!\left(\mathrm{im}\!\left(\mathrm{GL}_n(\widehat{\mathcal O}_E)\longrightarrow\mathrm{GL}_n(\mathbb A_{E,f})\right)\right),
```

where the map inside the image applies the subring inclusion to each matrix entry. Thus $`g\in G_f(E,n)`$ belongs to $`K_f(E,n)`$ exactly when every entry of both $`g`$ and its inverse lies in $`\widehat{\mathcal O}_E`$. The identity, multiplication, and inversion are inherited from $`G_f(E,n)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L109-L109)

```lean
/-- The subgroup K_0 = G_f ∩ GL_n(Ô) of the finite adelic unitary group, the stabiliser of the
standard lattice Ô^n. -/
def Kf : Subgroup (Gf E n) := (intGL n (Ô E)).subgroupOf _
```
