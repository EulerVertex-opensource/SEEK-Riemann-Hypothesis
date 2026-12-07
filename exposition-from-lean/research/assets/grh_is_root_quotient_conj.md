---
type: lemma
title: "Root quotients are preserved by unitary conjugation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_root_quotient]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.isRootQuotient_conj"
  module: "Lib.GaloisRep.BaseChange.UnitaryRoots"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/UnitaryRoots.lean"
  lines: "129-131"
  statement_hash: "162b8b62f757"
  proof_hash: "9360b93ce5de"
---

## Statement

Let $`R`$ be a commutative ring with involution, let $`n`$ be a finite index set, and write $`M_n(R)`$ for the ring of matrices indexed by $`n`$. Let $`X^*`$ denote conjugate transpose and set $`U(I)=\{g\in\mathrm{GL}_n(R)\mid g^*g=I\}`$. For $`g\in U(I)`$, $`z\in R[T]`$, and $`b\in M_n(R)`$, we say that $`b`$ is a [root quotient](../definitions/grh_is_root_quotient.md) of $`z`$ at $`g`$ if $`b\,z(g)^*=z(g)`$, where $`z(g)`$ is matrix polynomial evaluation with coefficients acting as scalar matrices. For all $`\gamma,\gamma',a,c\in U(I)`$ and $`z\in R[T]`$, if $`\gamma c=c\gamma'`$, then

```math
a\text{ is a root quotient of }z\text{ at }\gamma'
\;\Longrightarrow\;
cac^{-1}\text{ is a root quotient of }z\text{ at }\gamma.
```

## Proof

From $`\gamma=c\gamma'c^{-1}`$ we get $`z(\gamma)=cz(\gamma')c^{-1}`$, and since $`c^{-1}=c^*`$ also $`z(\gamma)^*=cz(\gamma')^*c^{-1}`$. Hence $`cac^{-1}z(\gamma)^*=caz(\gamma')^*c^{-1}=cz(\gamma')c^{-1}=z(\gamma)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/UnitaryRoots.lean#L129-L131)

```lean
lemma U.isRootQuotient_conj (h : γ * c = c * γ') : IsRootQuotient γ' z a → IsRootQuotient γ z
  ↑(c * a * c⁻¹) := by simp [← c.1.mul_inv_eq_iff_eq_mul.2 (aeval_semiconj congr($h.1.1).symm _),
  ← inv_val_eq_conjTranspose]; grind
```
