---
type: definition
title: "General linear group endomorphism associated with an idempotent"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cutGL"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "393-393"
  statement_hash: "e6358124fc51"
  proof_hash: "4a0e887eabdf"
---

## Statement

Let $`A`$ be a commutative ring with identity, let $`n`$ be a finite index set, and let $`e\in A`$ satisfy $`e^2=e`$. We write $`g\mapsto eg+(1-e)`$ for the monoid endomorphism of $`\mathrm{GL}_n(A)`$ induced by the multiplicative map on $`n\times n`$ matrices over $`A`$ given by
```math
F_e(X)=eX+(1-e)I_n,
```
where the coefficients act by scalar multiplication and $`I_n`$ is the identity matrix. The endomorphism sends a unit with matrix $`g`$ and inverse $`g^{-1}`$ to the unit $`eg+(1-e)`$ with matrix $`F_e(g)`$ and inverse $`F_e(g^{-1})`$. It preserves the identity because $`F_e(I_n)=I_n`$, since $`e+(1-e)=1`$. It preserves multiplication because $`F_e(XY)=F_e(X)F_e(Y)`$ for all matrices $`X,Y`$, since $`e^2=e`$, $`(1-e)^2=1-e`$, and $`e(1-e)=(1-e)e=0`$. These identities also give both inverse equations for the image unit.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L393-L393)

```lean
/-- For an idempotent e of the commutative ring A, the endomorphism g ↦ e·g + (1−e)·1 of GL_n(A). -/
def cutGL : GL n A →* GL n A := Units.map ⟨⟨(e • · + (1 - e) • 1), by simp⟩, by simp [he.eq]⟩
```
