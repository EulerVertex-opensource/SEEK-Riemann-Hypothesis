---
type: definition
title: "Cutoff endomorphism of the unitary group at a self-adjoint idempotent"
status: draft
depends_on: [grh_cut_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.cutAt"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "397-398"
  statement_hash: "4b9d3b03eb13"
  proof_hash: "76d5ea13482b"
---

## Statement

Let $`A`$ be a commutative ring, let $`n`$ be a finite index set, and let $`e\in A`$ satisfy $`e^2=e`$. Equip $`A`$ with a ring involution $`a\mapsto a^*`$ and assume $`e^*=e`$. Write $`I_n`$ for the identity matrix and $`g^{\mathrm H}`$ for the conjugate transpose, with $`(g^{\mathrm H})_{ij}=(g_{ji})^*`$. Set

```math
U(I_n)=\{g\in\mathrm{GL}_n(A):g^{\mathrm H}g=I_n\}.
```

We write $`C_e`$ for the monoid endomorphism $`C_e\colon U(I_n)\to U(I_n)`$ whose underlying matrix at $`g`$ is

```math
C_e(g)=eg+(1-e)I_n,
```

where scalars act entrywise. The inverse matrix of this value is $`eg^{-1}+(1-e)I_n`$. Indeed, $`e`$ and $`1-e`$ are orthogonal idempotents, so the map $`X\mapsto eX+(1-e)I_n`$ preserves the identity and multiplication and hence induces the [endomorphism](grh_cut_gl.md) $`g\mapsto eg+(1-e)`$ of invertible matrices. For $`g\in U(I_n)`$ the output satisfies the membership condition

```math
C_e(g)^{\mathrm H}C_e(g)=e g^{\mathrm H}g+(1-e)I_n=I_n,
```

using self-adjointness and orthogonality of the two idempotents. The identities $`C_e(I_n)=I_n`$ and $`C_e(gh)=C_e(g)C_e(h)`$ are inherited from $`g\mapsto eg+(1-e)`$ on $`\mathrm{GL}_n(A)`$ by restricting its domain and codomain to $`U(I_n)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L397-L398)

```lean
/-- For a self-adjoint idempotent e of A, the endomorphism g ↦ e·g + (1−e)·1 of the unitary group of
the identity form, the g in GL_n(A) with gᴴg = 1. -/
def U.cutAt [StarRing A] (hs : star e = e) := ((cutGL (n := n) he).comp (U 1).subtype).codRestrict
  (U 1) (by simp_all [mem_U, cutGL, he.eq])
```
