---
type: lemma
title: "Threshold coordinate projections recover weighted commutator norms and traces"
status: draft
source:
  kind: note
  location: "Appendix A, item A.598 of the paper"
depends_on: [grh_neg_sum_abs_le_and_le_sum_abs, grh_frobenius_norm_sq_eq_sum]
uses_definitions: [grh_coord_proj, grh_gap_weighted_norm_sq]
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "sum_norm_lie_coordProj_sq"
  module: "New.DiscreteSeries.GaussianShape"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/GaussianShape.lean"
  lines: "18-25"
---

## Statement

Let $`n`$ be any finite index type. For every $`w:n\to\mathbb Z`$ and every complex matrix $`X\in\mathbb C^{n\times n}`$, set

```math
a=\sum_{j\in n}|w(j)|\in\mathbb Z.
```

For each integer $`t`$, let $`P_t`$ be the diagonal matrix whose $`i`$th diagonal entry is $`1`$ if $`t\le w(i)`$ and $`0`$ otherwise. Write $`[P_t,X]=P_tX-XP_t`$, and use the Frobenius matrix norm. Then both identities hold:

```math
\sum_{\substack{t\in\mathbb Z\\-a<t\le a}}\|[P_t,X]\|_F^2
=\sum_{i\in n}\sum_{j\in n}|w(i)-w(j)|\,|X_{ij}|^2,
```

```math
\sum_{\substack{t\in\mathbb Z\\-a<t\le a}}\mathrm{tr}(P_tX)
=\sum_{i\in n}(w(i)+a)X_{ii}.
```

Integer coefficients on the right are viewed as real numbers in the first identity and as complex numbers in the second. No nonemptiness assumption on $`n`$ is required.

## Proof

For each $`i\in n`$, the nonnegativity of the summands defining $`a`$ gives $`|w(i)|\le a`$, and hence $`-a\le w(i)\le a`$. This is precisely [the bound placing each integer weight between the negative and positive total absolute weight](grh_neg_sum_abs_le_and_le_sum_abs.md).

Put $`e_i(t)=\mathbf 1_{\{t\le w(i)\}}`$. By the definition of $`P_t`$ and diagonal matrix multiplication,

```math
(P_tX)_{ij}=e_i(t)X_{ij},\qquad
(XP_t)_{ij}=X_{ij}e_j(t).
```

Thus the definition of the commutator gives

```math
[P_t,X]_{ij}=(e_i(t)-e_j(t))X_{ij}.
```

The scalar $`e_i(t)-e_j(t)`$ is $`0`$, $`1`$, or $`-1`$. Consequently its squared absolute value is $`1`$ exactly when the two indicators differ, and is $`0`$ otherwise. [The formula for the squared Frobenius norm as a sum of squared entry norms](grh_frobenius_norm_sq_eq_sum.md) therefore yields

```math
\|[P_t,X]\|_F^2
=\sum_{i\in n}\sum_{j\in n}
\mathbf 1_{\{\min(w(i),w(j))<t\le\max(w(i),w(j))\}}\,|X_{ij}|^2.
```

For fixed $`i,j`$, the indicated integer interval lies in $`(-a,a]`$. Its number of integers is

```math
\max(w(i),w(j))-\min(w(i),w(j))=|w(i)-w(j)|.
```

Indeed, for integers $`u\le v`$, the integers in $`(u,v]`$ are $`u+1,\ldots,v`$, numbering $`v-u`$. When $`u=v`$ the interval is empty. Interchanging the finite sums over $`t,i,j`$ now proves the first identity.

For the second identity, the definition of the matrix trace and the formula for $`P_tX`$ give

```math
\mathrm{tr}(P_tX)=\sum_{i\in n}e_i(t)X_{ii}.
```

For each fixed $`i`$, the integers satisfying both $`-a<t\le a`$ and $`t\le w(i)`$ are exactly those in $`(-a,w(i)]`$, since $`w(i)\le a`$. As $`w(i)\ge-a`$, their number is $`w(i)+a`$, including zero when $`w(i)=-a`$. Interchanging the finite sums over $`t`$ and $`i`$ proves the second identity. If $`n`$ is empty, then $`a=0`$ and all sums in both identities are empty, so the identities remain valid.

The proof in the formalization also uses the following results.

- [Coordinate projection matrix for a decidable predicate](../definitions/grh_coord_proj.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/GaussianShape.lean#L18-L25)

```lean
lemma sum_norm_lie_coordProj_sq : letI a := ∑ j, |w j|; ∑ t ∈ Ioc (-a) a, ‖⁅coordProj (t ≤ w ·),
    X⁆‖ ^ 2 = gapWeightedNormSq w X ∧
    ∑ t ∈ Ioc (-a) a, (coordProj (t ≤ w ·) * X).trace = ∑ i, (w i + a) * X i i := by
  have := neg_sum_abs_le_and_le_sum_abs w; simp [frobenius_norm_sq_eq_sum, coordProj, lie_def,
    trace, (Ioc ..).sum_comm, ite_sub, sub_ite,
    apply_ite norm, ← Order.lt_add_one_iff]; simp [sum_ite, ← add_mul,
    ← Ico_add_one_add_one_eq_Ioc, -Order.lt_add_one_iff, -Order.add_one_le_iff]
  constructor <;> congr! <;> norm_cast <;> grind
```
