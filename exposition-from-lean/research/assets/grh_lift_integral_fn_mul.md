---
type: lemma
title: "Equivariance of the integral matrix lift under left and right multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lift_integral_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "liftIntegralFn_mul"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "176-183"
  statement_hash: "d6e333f3071b"
  proof_hash: "f67ad39a3c1c"
---

## Statement

Let $`A`$ be a commutative ring, $`R\subseteq A`$ a subring, and $`m,n`$ finite index sets. Fix $`M\in\mathrm{Mat}_{m\times n}(A)`$. Let $`B`$ be a commutative ring, let $`\pi:R\to B`$ be a unital ring homomorphism, and let $`f:\mathrm{Mat}_{m\times n}(B)\to\mathbb C`$ be any function. For $`a\in\mathrm{GL}_n(R)`$ and $`b\in\mathrm{GL}_m(R)`$, write $`a_A,b_A`$ for their images under the inclusion $`\iota:R\hookrightarrow A`$ and $`a_B,b_B`$ for their images under $`\pi`$. Write $`\mathrm{infl}_\pi f`$ for the [lift](../definitions/grh_lift_integral_fn.md) of $`f`$, the function on $`\mathrm{Mat}_{m\times n}(A)`$ that evaluates $`f`$ on the entrywise $`\pi`$-image of a matrix if all its entries belong to $`R`$, and takes the value $`0`$ otherwise. Then
```math
(\mathrm{infl}_\pi f)(b_A M a_A)=\bigl(\mathrm{infl}_\pi(X\mapsto f(b_B X a_B))\bigr)(M).
```

## Proof

Since $`a`$ and $`b`$ are invertible over $`R`$, the matrix $`b_AMa_A`$ has all entries in $`R`$ if and only if $`M`$ does: one direction because $`R`$ is a subring, the other by multiplying by the inverses $`b_A^{-1}`$ and $`a_A^{-1}`$, which also have entries in $`R`$. If $`M`$ has entries in $`R`$, the entrywise $`\pi`$-image of $`b_AMa_A`$ is $`b_B\,\pi(M)\,a_B`$ because $`\pi`$ is a ring homomorphism, so both sides equal $`f(b_B\pi(M)a_B)`$; otherwise both sides are $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L176-L183)

```lean
/-- For π : R → B, a ∈ GL_n(R), b ∈ GL_m(R) and an m × n matrix M over A, the value of
`liftIntegralFn` π f at bMa equals the value at M of the lift of X ↦ f(π(b)Xπ(a)). -/
lemma liftIntegralFn_mul {B} [CommRing B] (π : R →+* B) [Fintype m] f (a : GL n R)
    (b : GL m R) : liftIntegralFn π f ((b.map R.subtype).1 * M * (a.map R.subtype).1) =
    liftIntegralFn π (f <| (b.map π).1 * · * (a.map π).1) M := by
  wlog h : IsIntMatrix R M
  exact (dite_eq_right fun H ↦ h (by simpa [liftIntegralFn, ← Matrix.mul_assoc, H,
    -GeneralLinearGroup.val_map_apply] using! this π 1 a⁻¹ b⁻¹ H)).trans (.symm (dite_eq_right h))
  rw [show M = (of (⟨_, h · ·⟩)).map R.subtype by rfl]
  simp [liftIntegralFn, ← Matrix.map_mul, -Subring.coe_subtype, ← Matrix.map.eq_1, -of_apply]
```
