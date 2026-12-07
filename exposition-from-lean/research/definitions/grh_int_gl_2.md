---
type: definition
title: "Integral general linear group of a subring: image of GL_n(O) in GL_n(R)"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "intGL"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "145-145"
  statement_hash: "a4732552285c"
  proof_hash: "b746f8dd6b80"
---

## Statement

The integral general linear group of $`O`$ in $`R`$ is the subgroup of $`\mathrm{GL}_n(R)`$ consisting of invertible matrices that come from invertible matrices over the subring $`O`$.

**Scope and conventions.** Let $`n`$ be a finite index set, let $`R`$ be a commutative ring, and let $`O \subseteq R`$ be a subring. Write $`\iota : O \to R`$ for the inclusion ring homomorphism. For any commutative ring $`A`$, write $`\mathrm{GL}_n(A) = (\mathrm{Mat}_{n\times n}(A))^\times`$, where the rows and columns are indexed by $`n`$.

Applying $`\iota`$ entrywise gives the ring homomorphism $`\mathrm{Mat}_{n\times n}(O) \to \mathrm{Mat}_{n\times n}(R)`$. Its restriction to units is the group homomorphism

```math
\mathrm{GL}_n(\iota)\colon \mathrm{GL}_n(O) \to \mathrm{GL}_n(R).
```

**Definition.** The integral general linear group of $`O`$ in $`R`$ is the image

```math
\mathrm{range}\big(\mathrm{GL}_n(\iota)\big) = \{\, g \in \mathrm{GL}_n(R) \mid \exists\, h \in \mathrm{GL}_n(O),\ \mathrm{GL}_n(\iota)(h)=g \,\}.
```

This image is a subgroup of $`\mathrm{GL}_n(R)`$ because it is the image of a group homomorphism. Equivalently, $`g \in \mathrm{GL}_n(R)`$ lies in this subgroup if and only if all entries of $`g`$ and of $`g^{-1}`$ lie in $`O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L145-L145)

```lean
def intGL n [Fintype n] (O : Subring R) := (GeneralLinearGroup.map (n := n) O.subtype).range
```
