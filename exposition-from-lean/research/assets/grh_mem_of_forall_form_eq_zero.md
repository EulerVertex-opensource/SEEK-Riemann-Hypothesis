---
type: lemma
title: "Linear forms modulo a principal ideal detect membership in a preimage"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_of_forall_form_eq_zero"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "256-260"
  statement_hash: "a285a2931b8c"
  proof_hash: "d7deb428efa0"
---

## Statement

Let $`O`$ be a discrete valuation ring, let $`R`$ be a commutative $`O`$-algebra, let $`n`$ be a finite index set, and let $`\iota`$ be an arbitrary index set. Let $`\Phi:O^n\to R^\iota`$ be $`O`$-linear and let $`N`$ be an $`R`$-submodule of $`R^\iota`$, with both function modules carrying the pointwise operations. Let $`p\in O`$ satisfy $`p\ne 0`$ and assume that $`\Phi(pu)\in N`$ for every $`u\in O^n`$. Fix $`v\in O^n`$. Suppose that for every $`O`$-linear map $`\Psi:O^n\to (O/pO)^{\{\ast\}}`$, if $`\Psi(u)=0`$ for every $`u\in O^n`$ such that $`\Phi(u)\in N`$, then $`\Psi(v)=0`$. Here $`\{\ast\}`$ is a one-element index set. Then $`\Phi(v)\in N`$.

## Proof

Put $`L=\{u\in O^n:\Phi(u)\in N\}`$, an $`O`$-submodule containing $`pO^n`$. By the annihilator representation over a discrete valuation ring there is a submodule $`S\subseteq(O/pO)^n`$ such that $`u\in L`$ exactly when $`\sum_ju_jw_j=0`$ for all $`w\in S`$. Each linear form $`u\mapsto\sum_ju_jw_j`$ with $`w\in S`$ vanishes on $`L`$, hence on $`v`$ by hypothesis, so $`v\in L`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L256-L260)

```lean
/-- Let p ≠ 0 with pΦ(O^n) ⊆ N. If every O-linear map O^n → O/p vanishing on Φ⁻¹(N) vanishes at
v, then Φ(v) ∈ N. -/
lemma mem_of_forall_form_eq_zero {v} (H : ∀ Ψ : _ →ₗ[O] Unit → QuotSpan p, (∀ ⦃v⦄, Φ v ∈ N →
  Ψ v = 0) → Ψ v = 0) : Φ v ∈ N := have ⟨_, _, _, k, _⟩ :=
    exists_matrix_addVal_det_le_length ((N.restrictScalars O).comap Φ) hp hN
  (k v).2 fun w _ ↦ by
    simpa using congr($(H (.pi fun _ ↦ (Pi.basisFun O _).constr O w) (by simp_all [funext_iff])) ())
```
