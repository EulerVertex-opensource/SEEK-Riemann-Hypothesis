---
type: definition
title: "Subgroup of invertible matrices agreeing with the identity on a relation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "agreeWithOneOn"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "116-119"
  statement_hash: "1948137fa16c"
  proof_hash: "127e5a42429f"
---

## Statement

Let $`n`$ be a finite index set, let $`R`$ be a commutative ring with identity, and let $`r`$ be a relation on $`n`$. Assume that for every $`i,k,j\in n`$, $`r(i,j)`$ implies $`r(i,k)\lor r(k,j)`$. Under this hypothesis, we write $`\mathrm{GL}_n(R)_r`$ for the subgroup of $`\mathrm{GL}_n(R)`$ with underlying set
```math
\mathrm{GL}_n(R)_r=\{u\in\mathrm{GL}_n(R)\mid \forall i,j\in n,\ r(i,j)\Rightarrow u_{ij}=\delta_{ij}\}.
```
Here $`\mathrm{GL}_n(R)`$ is the group of invertible $`n\times n`$ matrices over $`R`$, and $`\delta_{ij}`$ is $`1_R`$ if $`i=j`$ and $`0_R`$ otherwise. The identity matrix belongs to this set and the set is closed under matrix multiplication and inversion; this is checked via identity membership and closure under $`(x,y)\mapsto xy^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L116-L119)

```lean
/-- For a relation r on indices with r i j implying r i k or r k j, the group of u in GL_n(R)
with u_ij = δ_ij whenever r i j. -/
def agreeWithOneOn (r : n → n → Prop) R [CommRing R] (h : ∀ i k j, r i j → r i k ∨ r k j := by
  grind) := Subgroup.ofDiv {u : GL n R | ∀ i j, r i j → u i j = (1 : Matrix ..) i j} ⟨1, by simp⟩
  fun x a y b i j e ↦ have := (parabolic (if r i · then 0 else 1)).2 (x := y) fun _ ↦ (by grind
    [one_apply_ne]); (sum_congr rfl fun k _ ↦ by grind [@this k j]).trans congr($y.mul_inv i j)
```
