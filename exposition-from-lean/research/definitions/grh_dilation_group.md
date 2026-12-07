---
type: definition
title: "Dilation subgroup associated with two matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dilationGroup"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "58-63"
  statement_hash: "547f2c9a6610"
  proof_hash: "c91f96210fe4"
---

## Statement

Let $`n`$ be a finite index set, let $`R`$ be a commutative ring with involution, and let $`m`$ be an arbitrary index set. Given $`A\in R^{n\times m}`$ and $`J\in R^{n\times n}`$, write $`X^{\mathrm H}`$ for the transpose of $`X`$ with the involution applied to each entry. Let $`U(J)=\{g\in\mathrm{GL}_n(R):g^{\mathrm H}Jg=J\}`$, where $`\mathrm{GL}_n(R)`$ is the group of invertible $`n\times n`$ matrices, and let $`R^\times`$ be the group of units of $`R`$.

We write $`\mathrm{Dil}_J(A)`$ for the dilation subgroup associated with $`A`$ and $`J`$: the subgroup of $`U(J)\times R^\times`$ whose elements are precisely the pairs $`(g,c)`$ such that

```math
gA=cA
\quad\text{and}\quad
\forall v,w\in R^{n\times n},\quad
A^{\mathrm H}Jv=0\ \Longrightarrow\ A^{\mathrm H}Jw=0\ \Longrightarrow\ w^{\mathrm H}Jgv=w^{\mathrm H}Jv.
```

Here $`cA`$ denotes entrywise scalar multiplication by the image of $`c`$ in $`R`$. The two zero matrices in the hypotheses have size $`m\times n`$. The subgroup inherits componentwise multiplication and inversion, and its identity is $`(I_n,1)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L58-L63)

```lean
/-- The group of pairs (g, c) in U(J) × Rˣ with gA = cA and wᴴJgv = wᴴJv for all square matrices
v, w with AᴴJv = AᴴJw = 0. -/
noncomputable def dilationGroup {R : Type*} [CommRing R] [StarRing R] {m : Type*} (A : Matrix n m R)
  {J} := Subgroup.ofDiv {g : U J × Rˣ | g.1.1.1 * A = g.2 • A ∧ ∀ v w : Matrix n n R, Aᴴ * (J *
  v) = 0 → Aᴴ * (J * w) = 0 → wᴴ * (J * (g.1.1.1 * v)) = wᴴ * (J * v)} ⟨1, by simp⟩ fun _ g k h ↦ by
    constructor <;> intros <;> [rw [← smul_left_cancel_iff k.2, ← Matrix.mul_smul, ← h.1];
      erw [mul_assoc, g.2, ← h.2]] <;> simp_all [↓← Matrix.mul_assoc, smul_smul,
      ← U.gram_invariant k.1 _ _⁻¹]
```
