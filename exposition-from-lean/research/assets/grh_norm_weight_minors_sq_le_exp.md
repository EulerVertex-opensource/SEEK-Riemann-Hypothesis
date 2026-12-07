---
type: lemma
title: "Exponential bound for the squared modulus of weighted principal minors"
status: draft
source:
  kind: note
  location: "Appendix A, item A.599 of the paper"
depends_on: [grh_max_compact_u_coe_inv, grh_neg_sum_abs_le_and_le_sum_abs, grh_weight_minors_eq_det_zpow_mul_prod, grh_trace_star_mul_self_eq_norm_sq, grh_sum_norm_lie_coord_proj_sq, grh_is_star_projection_coord_proj, grh_principal_minor_eq_det]
uses_definitions: [grh_coord_proj, grh_gap_weighted_norm_sq]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "norm_weightMinors_sq_le_exp"
  module: "New.DiscreteSeries.GaussianShape"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/GaussianShape.lean"
  lines: "27-41"
---

## Statement

Let $`n`$ be a finite index type, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`w:n\to\mathbb Z`$. For every element $`k`$ of the maximal compact subgroup $`U(1)\cap U(\mathrm{diag}\varepsilon)`$, regarded as a complex matrix, the weighted minor $`M(w,k)`$ satisfies

```math
|M(w,k)|^2\le \exp\left(-\frac12\sum_{i\in n}\sum_{j\in n}|w(i)-w(j)|\,|k_{ij}|^2\right).
```

Here $`\mathrm{diag}\varepsilon`$ is the diagonal matrix with entries $`\varepsilon(i)`$ viewed in $`\mathbb C`$. For $`t\in\mathbb Z`$, put $`S_t=\{i\in n:t\le w(i)\}`$. The weighted minor is

```math
M(w,k)=\prod_{t\in\mathbb Z}^{\mathrm{fin}}\frac{\det k[S_t,S_t]}{\begin{cases}\det k,&t\le0,\\1,&t>0\end{cases}}.
```

The product is over the finitely many factors different from $`1`$, and the determinant of an empty principal submatrix is $`1`$. The integer absolute differences in the bound are viewed as real numbers.

## Proof

Write $`K`$ for the underlying matrix of $`k`$. It is unitary because [the inverse formula for elements of the maximal compact subgroup](grh_max_compact_u_coe_inv.md) identifies its inverse with its conjugate transpose. Thus $`K^*K=KK^*=I`$, $`\det K\ne0`$, and $`|\det K|=1`$.

Set $`a=\sum_{i\in n}|w(i)|\in\mathbb Z`$. Every weight belongs to $`[-a,a]`$, by [the bounds on each integer weight by the total absolute weight](grh_neg_sum_abs_le_and_le_sum_abs.md). Applying [the finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md), with its required nonzero-determinant hypothesis, gives

```math
M(w,K)=(\det K)^{-a}\prod_{-a<t\le a}\det K[S_t,S_t].
```

Consequently,

```math
|M(w,K)|^2=\prod_{-a<t\le a}|\det K[S_t,S_t]|^2.
```

Fix one such integer $`t`$, and let $`P=\mathrm{pr}_{\mathrm{coord}}(S_t)`$, the diagonal projection with diagonal entries $`1`$ on $`S_t`$ and $`0`$ elsewhere. By the result “the coordinate projection matrix is a star projection”, $`P^*=P`$ and $`P^2=P`$. Set

```math
B=I-P+PKP.
```

The determinant formula for a principal minor and the identity $`\det(I-XY)=\det(I-YX)`$ for square matrices $`X,Y`$ of the same size show that

```math
\det K[S_t,S_t]=\det(I-P(I-K))=\det(I-P(I-K)P)=\det B.
```

Indeed, write $`P(I-K)=P\,[P(I-K)]`$ and interchange the two factors inside $`\det(I-\cdot)`$.

Let $`\lambda_i`$ be the eigenvalues of the Hermitian matrix $`B^*B`$, indexed by $`n`$. They are nonnegative because $`B^*B`$ is positive semidefinite. The formulas for the determinant and trace of a Hermitian matrix as the product and sum of its eigenvalues, respectively, together with the conjugate-transpose rule for determinants and determinant multiplicativity, give

```math
|\det B|^2=\det(B^*B)=\prod_{i\in n}\lambda_i.
```

For each $`i`$, the inequality $`1+x\le e^x`$ for real $`x`$ applied to $`\lambda_i-1`$ yields $`\lambda_i\le e^{\lambda_i-1}`$. Multiplying these inequalities between nonnegative numbers gives

```math
|\det B|^2\le\exp\left(\sum_{i\in n}(\lambda_i-1)\right)=\exp\bigl(\mathrm{tr}(B^*B)-|n|\bigr),
```

where this trace is real.

We compute the exponent explicitly. Put $`r=|S_t|`$ and

```math
c=\sum_{i\in S_t}\sum_{j\in S_t}|K_{ij}|^2.
```

Relative to $`S_t`$ and its complement, $`B`$ has diagonal blocks $`K[S_t,S_t]`$ and the identity, and zero off-diagonal blocks. Hence [the trace identity for the squared Frobenius norm](grh_trace_star_mul_self_eq_norm_sq.md) gives

```math
\mathrm{tr}(B^*B)-|n|=c-r.
```

Each row and each column of the unitary matrix $`K`$ has squared norm $`1`$. Summing rows in $`S_t`$ and columns in $`S_t`$, respectively, therefore gives

```math
\sum_{i\in S_t,\ j\notin S_t}|K_{ij}|^2=r-c,
\qquad
\sum_{i\notin S_t,\ j\in S_t}|K_{ij}|^2=r-c.
```

The entries of $`PK-KP`$ are $`(\mathbf1_{S_t}(i)-\mathbf1_{S_t}(j))K_{ij}`$. Thus, with the Frobenius norm,

```math
\|PK-KP\|_F^2=2(r-c).
```

Combining the preceding equations proves the individual estimate

```math
|\det K[S_t,S_t]|^2\le\exp\left(-\frac12\|PK-KP\|_F^2\right).
```

Finally multiply over all integers $`-a<t\le a`$. By the product rule for exponentials of sums and the first identity in [the formulas for threshold coordinate projection commutators](grh_sum_norm_lie_coord_proj_sq.md),

```math
\begin{aligned}
|M(w,K)|^2
&\le\exp\left(-\frac12\sum_{-a<t\le a}\|P_tK-KP_t\|_F^2\right)\\
&=\exp\left(-\frac12\sum_{i\in n}\sum_{j\in n}|w(i)-w(j)|\,|K_{ij}|^2\right).
\end{aligned}
```

The last identity also follows entrywise: the indicators $`\mathbf1_{t\le w(i)}`$ and $`\mathbf1_{t\le w(j)}`$ differ for exactly $`|w(i)-w(j)|`$ integers in this interval. Empty sums and products have values $`0`$ and $`1`$, respectively, so the argument also covers an empty index type and $`a=0`$.

The proof in the formalization also uses the following results.

- [The coordinate projection matrix is a star projection](grh_is_star_projection_coord_proj.md)
- [A determinant formula for a principal minor](grh_principal_minor_eq_det.md)
- [Coordinate projection matrix for a decidable predicate](../definitions/grh_coord_proj.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/GaussianShape.lean#L27-L41)

```lean
lemma norm_weightMinors_sq_le_exp (k : maxCompactU ε) : ‖weightMinors w k‖ ^ 2 ≤
  (-(gapWeightedNormSq w k / 2)).exp := by
  simp [weightMinors_eq_det_zpow_mul_prod _ _ _ (neg_sum_abs_le_and_le_sum_abs w),
    ← sum_norm_lie_coordProj_sq, sum_div, ← sum_neg_distrib, Real.exp_sum,
    ← prod_pow]; gcongr with t; have ⟨a, b⟩ := isStarProjection_coordProj (t ≤ w ·)
  nth_rw 1 [principalMinor_eq_det, ← coordProj, ← a, mul_assoc, det_one_sub_mul_comm, sq,
    ← norm_star, ← norm_mul,
    ← det_conjTranspose, ← det_mul, (isHermitian_conjTranspose_mul_self _).det_eq_prod_eigenvalues]
  grw [norm_prod, (Real.add_one_le_exp _).trans_eq' (sub_add_cancel ‖_‖ 1)]
  simp [← Real.exp_sum, abs_of_nonneg (eigenvalues_conjTranspose_mul_self_nonneg ..),
    ← real_le_real, ↓← trace_star_mul_self_eq_norm_sq, -conjTranspose_sub]
  erw [← (isHermitian_conjTranspose_mul_self _).trace_eq_sum_eigenvalues]
  simp [lie_def, b.isHermitian.eq, mul_sub, sub_mul, mul_assoc, ← maxCompactU.coe_inv, a.eq,
    (coordProj _).trace_mul_comm, trace_mul_comm _⁻¹ (_ * _)]
  grind
```
