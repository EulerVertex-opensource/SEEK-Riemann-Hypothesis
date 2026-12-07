---
type: lemma
title: "Openness of the general linear subgroup over an open subring"
status: draft
source:
  kind: note
depends_on: [grh_mem_int_gl]
uses_definitions: [grh_int_gl_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isOpen_intGL"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "45-46"
---

## Statement

Let $`R`$ be a commutative ring equipped with a topology, let $`O \subseteq R`$ be an open subring, and let $`n`$ be a finite index set. Give $`M_n(R)`$ the entrywise product topology and $`\mathrm{GL}_n(R)`$ the topology induced by $`g\mapsto (g,g^{-1})`$ into $`M_n(R)\times M_n(R)`$. Then the subgroup $`\mathrm{intGL}_n(O)`$ [↗](../definitions/grh_int_gl_2.md) of $`\mathrm{GL}_n(R)`$ is open.

## Proof

Since $`O`$ is open in $`R`$ and $`n`$ is finite, the subring $`M_n(O)`$ of matrices with entries in $`O`$ is open in $`M_n(R)`$. By the [entrywise membership criterion](../assets/grh_mem_int_gl.md), $`\mathrm{intGL}_n(O)`$ is the preimage of $`M_n(O)\times M_n(O)`$ under $`g\mapsto (g,g^{-1})`$. This product is open, and the map is continuous by the definition of the topology on $`\mathrm{GL}_n(R)`$, so the subgroup is open.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L45-L46)

```lean
lemma isOpen_intGL (h : @IsOpen R _ O) : (intGL n O).IsOpen :=
  Eq.subst (by ext; exact mem_intGL.symm) (O.matrix.isOpen_units h.matrix)
```
