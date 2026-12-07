---
type: lemma
title: "Frobenius norm bound for the integral matrix logarithm near the identity"
status: draft
source:
  kind: note
depends_on: [grh_inv_one_add_bounds, grh_norm_smul_le_of_le_one]
uses_definitions: [grh_log_one_add]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "norm_logOneAdd_le"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "65-67"
  statement_hash: "9b597c6894f1"
  proof_hash: "fc75c34f3a58"
---

## Statement

Let $`n`$ be any finite index type and let $`X\in\mathbb C^{n\times n}`$. Equip matrices with the Frobenius norm

```math
\|X\|_F=\left(\sum_{i\in n}\sum_{j\in n}|X_{ij}|^2\right)^{1/2}.
```

Write $`I`$ for the identity matrix and define

```math
\mathrm{log\,increment}(X)=\int_0^1 (I+sX)^{-1}X\,ds,
```

where $`s`$ is real and the integral is the interval Bochner integral, with the convention that a nonintegrable integrand has integral zero. Matrix inversion is the usual inverse extended by zero to singular matrices. If $`\|X\|_F\le \tfrac12`$, then

```math
\|\mathrm{log\,increment}(X)\|_F\le 2\|X\|_F.
```

## Proof

Fix $`X`$ satisfying $`\|X\|_F\le\tfrac12`$. For every real $`s\in[0,1]`$, homogeneity gives

```math
\|sX\|_F=s\|X\|_F\le\tfrac12.
```

This also follows from the bound on the norm of a real scalar multiple when the scalar lies in the unit interval. Apply the invertibility and inverse bounds for a small perturbation of the identity to $`sX`$ with $`\sigma=\tfrac12`$. It shows that $`I+sX`$ has nonzero determinant, that its nonsingular inverse is a two-sided inverse, and that

```math
\|(I+sX)^{-1}-I\|_F\le 2\cdot\tfrac12=1.
```

First we establish submultiplicativity of the Frobenius norm. Let $`n`$ be any finite index type and let $`U,V\in\mathbb C^{n\times n}`$. The Frobenius norm of any $`X\in\mathbb C^{n\times n}`$ is given in the statement by

```math
\|X\|_F=\left(\sum_{i\in n}\sum_{j\in n}|X_{ij}|^2\right)^{1/2}.
```

It is nonnegative because it is the square root of a sum of squares. If $`n`$ is empty, the empty-sum convention gives $`\|UV\|_F=\|U\|_F=\|V\|_F=0`$, so the estimate holds.

For nonempty $`n`$ and each $`i,k\in n`$, matrix multiplication, the complex triangle inequality, and multiplicativity of the complex modulus give

```math
|(UV)_{ik}|
=\left|\sum_{j\in n}U_{ij}V_{jk}\right|
\le\sum_{j\in n}|U_{ij}|\,|V_{jk}|.
```

For real families $`(a_j)_{j\in n}`$ and $`(b_j)_{j\in n}`$, expansion gives

```math
\begin{aligned}
&\left(\sum_{j\in n}a_j^2\right)\left(\sum_{\ell\in n}b_\ell^2\right)
-\left(\sum_{j\in n}a_jb_j\right)^2\\
&\qquad=\frac12\sum_{j\in n}\sum_{\ell\in n}(a_jb_\ell-a_\ell b_j)^2
\ge 0.
\end{aligned}
```

Squaring the entrywise bound and applying this identity with $`a_j=|U_{ij}|`$ and $`b_j=|V_{jk}|`$ yields

```math
|(UV)_{ik}|^2
\le\left(\sum_{j\in n}|U_{ij}|^2\right)
 \left(\sum_{\ell\in n}|V_{\ell k}|^2\right).
```

Sum over $`i`$ and $`k`$. The first factor depends only on $`i`$ and the second only on $`k`$. Factoring the finite sums and using the squared Frobenius norm formula for $`UV`$, $`U`$, and $`V`$ gives

```math
\begin{aligned}
\|UV\|_F^2
&=\sum_{i\in n}\sum_{k\in n}|(UV)_{ik}|^2\\
&\le\left(\sum_{i\in n}\sum_{j\in n}|U_{ij}|^2\right)
 \left(\sum_{k\in n}\sum_{\ell\in n}|V_{\ell k}|^2\right)\\
&=\|U\|_F^2\|V\|_F^2,
\end{aligned}
```

where the sums over $`k`$ and $`\ell`$ can be interchanged because both are finite. Taking square roots gives $`\|UV\|_F\le\|U\|_F\|V\|_F`$.

Set $`A_s=(I+sX)^{-1}`$. By distributivity, $`A_sX=(A_s-I)X+X`$. The triangle inequality and Frobenius submultiplicativity therefore yield

```math
\begin{aligned}
\|A_sX\|_F
&\le \|(A_s-I)X\|_F+\|X\|_F\\
&\le \|A_s-I\|_F\,\|X\|_F+\|X\|_F\\
&\le 2\|X\|_F.
\end{aligned}
```

We prove the interval-integral estimate used in the last step. Let $`n`$ be a finite index type, let $`f\colon\mathbb R\to\mathbb C^{n\times n}`$, and let $`C\ge0`$. Suppose $`\|f(s)\|_F\le C`$ for every $`s\in[0,1]`$. As in the statement, the Frobenius norm of a matrix $`Y`$ is

```math
\|Y\|_F=\left(\sum_{i\in n}\sum_{j\in n}|Y_{ij}|^2\right)^{1/2}.
```

Under the convention in [Definition A.62](../definitions/grh_log_one_add.md), the integral is the interval Bochner integral for an interval-integrable $`f`$ and the zero matrix otherwise.

**Case 1.** If $`f`$ is not interval-integrable on $`[0,1]`$, the zero convention gives

```math
\left\|\int_0^1 f(s)\,ds\right\|_F=\|0\|_F=0\le C\,|1-0|.
```

**Case 2.** Suppose $`f`$ is interval-integrable on $`[0,1]`$. The Frobenius norm is the Euclidean norm under the identification with $`\mathbb C^{|n|^2}`$, including the zero space when $`n`$ is empty. Thus $`B=(\mathbb C^{n\times n},\|\cdot\|_F)`$ is a complex Banach space. Put $`I_0=[0,1]`$ and let $`\mu`$ be Lebesgue measure restricted to $`I_0`$. The endpoint $`0`$ has measure zero, so using $`(0,1]`$ gives the same integrability and integral. Hence $`F=f|_{I_0}`$ is Bochner integrable and

```math
\int_0^1 f(s)\,ds=\int_{I_0} F\,d\mu.
```

For a Bochner-integrable function $`G`$ from a measure space $`(S,\mathcal A,\nu)`$ to a Banach space, the scalar function $`\|G\|`$ is integrable and

```math
\left\|\int_S G\,d\nu\right\|\le\int_S\|G\|\,d\nu.
```

Indeed, the Bochner construction gives integrable simple functions $`g_k`$ such that $`\int_S\|G-g_k\|\,d\nu\to0`$ and $`\int_S g_k\,d\nu\to\int_S G\,d\nu`$ in norm. Write each $`g_k`$ as a sum of constant vectors on disjoint measurable sets. The triangle inequality for the resulting finite sum gives $`\|\int_S g_k\,d\nu\|\le\int_S\|g_k\|\,d\nu`$. The reverse triangle inequality gives $`|\|G\|-\|g_k\||\le\|G-g_k\|`$, so the scalar integrals on the right converge to $`\int_S\|G\|\,d\nu`$. Taking limits proves the inequality.

Apply this inequality to $`F`$. Since $`\|F(s)\|_F\le C`$ on $`I_0`$ and $`\mu(I_0)=1=|1-0|`$, scalar integral monotonicity gives

```math
\begin{aligned}
\left\|\int_0^1 f(s)\,ds\right\|_F
&\le \int_{I_0}\|F(s)\|_F\,d\mu(s)\\
&\le \int_{I_0} C\,d\mu(s)\\
&= C\,|1-0|.
\end{aligned}
```

Apply the estimate with $`f(s)=(I+sX)^{-1}X`$ and $`C=2\|X\|_F`$, using the pointwise bound above. Then

```math
\left\|\int_0^1 (I+sX)^{-1}X\,ds\right\|_F
\le 2\|X\|_F\,|1-0|
=2\|X\|_F.
```

Substituting the definition of the integral matrix logarithm proves the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L65-L67)

```lean
lemma norm_logOneAdd_le (h : ‖X‖ ≤ 2⁻¹) : ‖logOneAdd X‖ ≤ 2 * ‖X‖ :=
  (norm_integral_le_of_norm_le_const fun _ _ ↦ by grw [norm_le_insert', ← sub_one_mul, norm_mul_le,
  (inv_one_add_bounds (norm_smul_le_of_le_one _ h)).2]).trans_eq (by ring)
```
