---
type: lemma
title: "Kronecker’s theorem for the algebraic closure of the rationals"
status: draft
source:
  kind: note
depends_on: [lib_kronecker_roots_of_unity]
uses_definitions: [grh_closure_place]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "isOfFinOrder_of_norm_eq_one"
  module: "Lib.Cyclotomic.Stickelberger.GaussSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/Stickelberger/GaussSums.lean"
  lines: "41-45"
  statement_hash: "cb96dd7ccf91"
  proof_hash: "52595488bc01"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, and let $`x\in\Omega`$. Suppose that $`x`$ belongs to every valuation subring of $`\Omega`$, including $`\Omega`$ itself, and that $`|\tau(x)|=1`$ for every unital ring homomorphism $`\tau\colon\Omega\to\mathbb C`$. Then $`x`$ has finite multiplicative order, equivalently $`x^n=1`$ for some positive integer $`n`$.

## Proof

The integral closure of $`\mathbb Z`$ in $`\Omega`$ is the intersection of all valuation subrings of $`\Omega`$, since every valuation subring contains $`\mathbb Z`$; so $`x`$ is an algebraic integer. Let $`x'\in\mathbb C`$ be a root of the minimal polynomial of $`x`$ over $`\mathbb Q`$. The $`\mathbb Q`$-embedding $`\mathbb Q(x)\to\mathbb C`$ sending $`x`$ to $`x'`$ extends to a ring homomorphism $`\tau\colon\Omega\to\mathbb C`$, because $`\Omega`$ is algebraic over $`\mathbb Q(x)`$ and $`\mathbb C`$ is algebraically closed. Hence $`|x'|=|\tau(x)|=1`$. By [Kronecker's theorem](../library/washington_cyclotomic_fields/assets/lib_kronecker_roots_of_unity.md), $`x`$ is a root of unity, so $`x^n=1`$ for some $`n\ge1`$.

The two differences from the cited statement are only in the formulation: integrality is expressed as membership in every valuation subring, and the conjugates of $`x`$ are the values $`\tau(x)`$ at all embeddings $`\tau\colon\Omega\to\mathbb C`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/Stickelberger/GaussSums.lean#L41-L45)

```lean
/-- Kronecker's theorem in an algebraic extension of `ℚ`: an element that lies in every
valuation ring and has absolute value one in every complex embedding is a root of unity. -/
lemma isOfFinOrder_of_norm_eq_one {x} (h : ∀ A : ClosurePlace, x ∈ A) (N : ∀ τ : Ω →+* ℂ, ‖τ
  x‖ = 1) : IsOfFinOrder x := by simpa [isOfFinOrder_iff_pow_eq_one, Subtype.ext_iff] using (
  pow_eq_one_of_norm_eq_one (fixedFieldOf (id (OpenSubgroup.mk _ (stabilizer_isOpen_of_isIntegral
  (K := ℚ) x))).1) ℂ (x := ⟨x, (·.2)⟩) (IntermediateField.coe_isIntegral_iff.1 ((integralClosure ..
  ).toSubring.eq_iInf_of_isIntegrallyClosedIn.ge (by aesop))) (lift_algebraMap_apply Ω · _ ▸ N _))
```
