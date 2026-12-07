---
type: lemma
title: "An integral polynomial multiple with value 1 at 1"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_int_qp_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_integral_multiple_eval_one"
  module: "New.Selmer.HeckeString"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/HeckeString.lean"
  lines: "15-26"
  statement_hash: "712b122450e7"
  proof_hash: "f35afdab4aa3"
---

## Statement

Let $`\ell`$ be a prime natural number, let $`K=\overline{\mathbb Q}_\ell`$ be the algebraic closure of $`\mathbb Q_\ell`$ with its $`\ell`$-adic norm, and let $`\mathcal O_{\overline{\mathbb Q}_\ell}=\{x\in K:\|x\|\le 1\}`$ be its valuation ring. Write $`\iota:\mathcal O_{\overline{\mathbb Q}_\ell}\hookrightarrow K`$ for the inclusion. Let $`A,A',B,C\in K[X]`$, with $`B`$ monic, and write $`[X^i]F`$ for the coefficient of $`X^i`$ in $`F`$. Suppose that for every $`i\in\mathbb N`$,
```math
\|[X^i]C\|\le 1,\qquad
\|[X^i](AB-C)\|<1,\qquad
\|[X^i]C-[X^i](A'B)\|<1.
```
Suppose also that $`1\le\|A'(1)\|`$. Then there exists $`e\in\mathcal O_{\overline{\mathbb Q}_\ell}[X]`$ such that $`A`$ divides $`\iota_*e`$ in $`K[X]`$ and $`e(1)=1`$ in $`\mathcal O_{\overline{\mathbb Q}_\ell}`$, where $`\iota_*e`$ is obtained by applying $`\iota`$ to the coefficients of $`e`$.

## Proof

Set $`D=A'-A`$. Since $`DB=(A'B-C)+(C-AB)`$, the two strict coefficient bounds and the ultrametric inequality give $`\|[X^i](DB)\|<1`$ for every $`i`$. Only finitely many coefficients of $`DB`$ are nonzero, so their norms together with $`0`$ have a maximum $`\eta<1`$. Thus $`\|[X^i](DB)\|\le\eta`$ for all $`i`$, including when $`DB=0`$. We first show that for any $`F\in K[X]`$, the Gauss norm $`G(F)=\max_{k\in\mathbb N}\|[X^k]F\|`$ (with $`G(0)=0`$) satisfies $`G(F)\le G(FB)`$, even without assuming $`B`$ has integral coefficients. This is immediate if $`F=0`$. For $`F\ne 0`$, since $`B`$ is monic we have $`B\ne 0`$ and $`G(B)\ge\|1\|=1`$. Choose the largest indices $`i`$ and $`j`$ with $`\|[X^i]F\|=G(F)>0`$ and $`\|[X^j]B\|=G(B)\ge 1`$. In
```math
[X^{i+j}](FB)=([X^i]F)([X^j]B)+\sum_{\substack{p+q=i+j\\(p,q)\ne(i,j)}}([X^p]F)([X^q]B),
```
every term in the sum has either $`p>i`$ (hence $`\|[X^p]F\|< G(F)`$ and $`\|[X^q]B\|\le G(B)`$) or $`q>j`$ (hence $`\|[X^q]B\|< G(B)`$ and $`\|[X^p]F\|\le G(F)`$), so each summand has norm strictly less than $`G(F)G(B)`$. By the ultrametric inequality for finite sums, the sum has norm strictly less than $`G(F)G(B)`$, while $`\|([X^i]F)([X^j]B)\|=G(F)G(B)`$. Since the ultrametric inequality gives $`\|x+y\|=\|x\|`$ whenever $`\|y\|<\|x\|`$, it follows that $`\|[X^{i+j}](FB)\|=G(F)G(B)`$, and therefore $`G(FB)\ge G(F)G(B)\ge G(F)`$. Applying this inequality to $`F=D`$ gives $`\|[X^i]D\|\le G(D)\le G(DB)=\eta`$ for all $`i`$. Evaluation at $`1`$ sums the finitely many nonzero coefficients, so the ultrametric inequality for finite sums gives $`\|D(1)\|\le\eta<1`$. Therefore
```math
1\le\|A'(1)\|=\|A(1)+D(1)\|\le\max\{\|A(1)\|,\|D(1)\|\},
```
which forces $`\|A(1)\|\ge 1`$. In particular, $`A(1)\ne 0`$.

For each $`i`$, the identity $`AB=(AB-C)+C`$ and the coefficient bounds give $`\|[X^i](AB)\|\le 1`$ by the ultrametric inequality. Applying the Gauss-norm inequality $`G(F)\le G(FB)`$ to $`F=A`$ gives $`\|[X^i]A\|\le G(A)\le G(AB)\le 1`$ for all $`i`$. Set $`E=A\cdot(A(1)^{-1})`$, viewing the scalar as a constant polynomial. By multiplicativity of the norm, every coefficient of $`E`$ has norm at most $`1/\|A(1)\|\le 1`$. Each coefficient therefore lies in $`\mathcal O_{\overline{\mathbb Q}_\ell}`$, and taking those coefficients in $`\mathcal O_{\overline{\mathbb Q}_\ell}`$ gives a polynomial $`e\in\mathcal O_{\overline{\mathbb Q}_\ell}[X]`$ with $`\iota_*e=E`$. The displayed factorization of $`E`$ gives the required divisibility. Evaluation commutes with the coefficient inclusion, so $`\iota(e(1))=E(1)=A(1)A(1)^{-1}=1`$. Injectivity of $`\iota`$ yields $`e(1)=1`$ in $`\mathcal O_{\overline{\mathbb Q}_\ell}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/HeckeString.lean#L15-L26)

```lean
/-- Let B be monic, C integral, AB ≡ C ≡ A'B coefficientwise modulo the maximal ideal of the
integers of ℚ̄_ℓ, and ‖A'(1)‖ ≥ 1. Then A divides an integral polynomial e with e(1) = 1. -/
lemma exists_integral_multiple_eval_one {A A' B C : (PadicAlgCl ℓ)[X]} (m : B.Monic) (z :
  ∀ i, ‖C.coeff i‖ ≤ 1) (a : ∀ i, ‖(A * B - C).coeff i‖ < 1) (h : ∀ i, ‖C.coeff i - (A' * B).coeff
  i‖ < 1) (u : 1 ≤ ‖eval 1 A'‖) : ∃ e, A ∣ .map (intQpBar ℓ).subtype e ∧ e.eval 1 = 1 :=
  have v : 1 ≤ ‖A.eval 1‖ := by
    grw [← sub_add_cancel A' A, eval_add, norm_add_le_max, eval_eq_sum_range,
      (exists_norm_finsetSum_le ..).choose_spec.2, norm_mul, norm_coeff_le_of_mul_monic m
      (le_supNorm _), (exists_eq_supNorm _).choose_spec, sub_mul, ← sub_add_sub_cancel _ C,
      coeff_add, norm_add_le_max] at u; simp_all [norm_sub_rev (C.coeff _), not_le_of_gt]
  ((A * .C (A.eval 1)⁻¹).lifts_iff_coeff_lifts.2 (by simp [← NNReal.coe_le_coe,
    field, norm_coeff_le_of_mul_monic
    m (by grw [← sub_add_cancel (A * B), coeff_add _ _ ·, norm_add_le_max, a, z, max_self,
    v])])).imp fun e he ↦ ⟨⟨_, he⟩, by simpa [norm_pos_iff.1 (by bound)] using congr(eval 1 $he)⟩
```
