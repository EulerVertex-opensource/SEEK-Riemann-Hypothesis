---
type: lemma
title: "Existence and uniqueness of the unitary root quotient"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_root_quotient, grh_u_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.existsUnique_isRootQuotient"
  module: "Lib.GaloisRep.BaseChange.UnitaryRoots"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/UnitaryRoots.lean"
  lines: "136-139"
  statement_hash: "b85805d3da61"
  proof_hash: "bfe4d5071d60"
---

## Statement

Let $`R`$ be a commutative ring with involution, let $`n`$ be a finite index set, and write $`I`$ for the identity in $`M_n(R)`$ and $`X^*`$ for the conjugate transpose of $`X`$. Define $`U(I)=\{g\in\mathrm{GL}_n(R):g^*Ig=I\}`$. Let $`\gamma\in U(I)`$ and $`z\in R[T]`$. If the matrix $`z(\gamma)`$ is invertible, then there is exactly one $`a\in U(I)`$ such that

```math
a\,z(\gamma)^*=z(\gamma).
```

Here $`z(\gamma)`$ is evaluated at the underlying matrix of $`\gamma`$, with each coefficient $`r`$ acting as the scalar matrix $`rI`$.

## Proof

Put $`B=z(\gamma)`$, which is invertible, so $`B^*`$ is invertible too. Since $`\gamma^*=\gamma^{-1}`$, the matrix $`\gamma`$ commutes with $`\gamma^*`$, and hence $`B`$ commutes with $`B^*`$, which is a polynomial in $`\gamma^*`$. The equation $`aB^*=B`$ forces $`a=B(B^*)^{-1}`$, and this $`a`$ satisfies $`a^*a=B^{-1}B^*B(B^*)^{-1}=I`$, so it lies in $`U(I)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/UnitaryRoots.lean#L136-L139)

```lean
lemma U.existsUnique_isRootQuotient (h : IsUnit (aeval γ.1.1 z)) : ∃! a : U 1,
  IsRootQuotient γ z a.1.1 :=
  have := h.invertible; ⟨of isUnit_one _ (by simp [commute_conjTranspose_aeval, Commute.left_comm]),
    invOf_mul_cancel_right .., by aesop (add simp mul_right_eq_iff_eq_mul_invOf)⟩
```
