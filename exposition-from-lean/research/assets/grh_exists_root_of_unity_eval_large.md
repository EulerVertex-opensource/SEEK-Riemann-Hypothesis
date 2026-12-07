---
type: lemma
title: "One l-power root of unity keeps finitely many polynomials large near 1"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_the_prime, grh_coeff_ring]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_root_of_unity_eval_large"
  module: "New.Selmer.RootsOfUnityPoints"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RootsOfUnityPoints.lean"
  lines: "21-64"
---

## Statement

Let $`\ell`$ be [the fixed prime](../definitions/grh_the_prime.md), write $`\|\cdot\|`$ for the given norm on the algebraic closure $`\overline{\mathbb Q}_\ell`$ of $`\mathbb Q_\ell`$, and order the [coefficient rings](../definitions/grh_coeff_ring.md) for $`\ell`$ by inclusion; elements of a coefficient ring are viewed in $`\overline{\mathbb Q}_\ell`$. Let $`\kappa`$ be a finite set, let $`y\colon\kappa\to\mathbb R`$ with $`y_k>0`$ for all $`k\in\kappa`$, and let $`r`$ be a real number with
```math
0< r<1,\qquad \|\ell\|< r^{\ell-1},
```
where $`\ell`$ in $`\|\ell\|`$ is viewed as an element of $`\overline{\mathbb Q}_\ell`$.

Then there is $`N_0\in\mathbb N`$ such that for every $`N\ge N_0`$ there is a coefficient ring $`O_0`$ such that for every coefficient ring $`O\supseteq O_0`$ the following holds. Let $`(F_k)_{k\in\kappa}`$ be polynomials in $`O[X]`$ such that for every $`k\in\kappa`$ there is $`i\in\mathbb N`$ with
```math
y_k\le\|c_i(F_k)\|\,r^{\,i},
```
where $`c_i(F_k)`$ is the coefficient of $`X^i`$ in $`F_k`$. Then there is $`\zeta\in O`$ with $`\zeta^{\ell^N}=1`$ and
```math
r\,y_k\le\|F_k(\zeta-1)\|\quad\text{for all }k\in\kappa .
```

## Proof

Put $`p=\ell`$, $`K=\overline{\mathbb Q}_\ell`$, and $`c=\|p\|`$. The norm is multiplicative and nonarchimedean. Since $`p\ge2`$ and $`c< r^{p-1}<1`$, we have $`0< c<1`$. By the [definition of a coefficient ring](../definitions/grh_coeff_ring.md), every element of any coefficient ring has norm at most $`1`$.

If $`\kappa=\varnothing`$, take $`N_0=0`$, $`O_0=\mathbb Z_\ell`$ and $`\zeta=1`$; all evaluation inequalities are vacuous. Henceforth assume that $`\kappa`$ is nonempty, and put

```math
Y=\prod_{k\in\kappa}y_k>0.
```

We first establish the elementary norm facts used in the argument.

**Weighted Gauss norms.** For a real number $`s>0`$ and a polynomial $`B\in K[X]`$, define

```math
\mathcal G_s(B)=\max_i\bigl(\|c_i(B)\|s^i\bigr),\qquad \mathcal G_s(0)=0,
```

where the maximum for a nonzero polynomial is over its finite coefficient support. These norms are nonarchimedean, are monotone in $`s`$, and satisfy

```math
\mathcal G_s(B C)=\mathcal G_s(B)\mathcal G_s(C),\qquad
\mathcal G_s(X-b)=\max(s,\|b\|),\qquad
\mathcal G_s(b)=\|b\|.\qquad\text{(1)}
```

Here and below a scalar is also viewed as a constant polynomial. The triangle inequality and monotonicity follow coefficient by coefficient. To check multiplicativity when both factors are nonzero, choose the largest indices $`u,v`$ attaining their respective weighted maxima. In the coefficient of degree $`u+v`$ of $`BC`$, the term $`c_u(B)c_v(C)`$ has weighted norm $`\mathcal G_s(B)\mathcal G_s(C)`$. Every other term $`c_i(B)c_j(C)`$ with $`i+j=u+v`$ has strictly smaller weighted norm: if $`i>u`$, its first factor does, and if $`i< u`$, then $`j>v`$ and its second factor does. The ultrametric inequality therefore gives equality for this coefficient; all coefficients have weighted norm at most the product. This proves multiplicativity, including the zero cases. The two remaining formulas in (1) are immediate. We will also use the strict domination rule: if $`\mathcal G_s(B)>\mathcal G_s(C)`$ then $`\mathcal G_s(B+C)=\mathcal G_s(B)`$. It follows by applying the triangle inequality to both $`B+C`$ and $`B=(B+C)-C`$.

In particular, for an integral polynomial $`B\in O[X]`$ and $`0< s\le1`$,

```math
\mathcal G_s(B)\le1.\qquad\text{(2)}
```

**Distances of roots of unity.** If $`\eta\in K`$ has exact order $`p^{j+1}`$, then

```math
\|\eta-1\|^{p^j(p-1)}=c.\qquad\text{(3)}
```

Indeed, every root of unity has norm $`1`$. For every root of unity $`z`$ and positive integer $`u`$, the factorization $`z^u-1=(z-1)(1+z+\cdots+z^{u-1})`$ gives $`\|z^u-1\|\le\|z-1\|`$. If $`u`$ is prime to $`p`$, an inverse of $`u`$ modulo $`p^{j+1}`$ gives the reverse inequality for $`z=\eta`$. Thus all primitive $`p^{j+1}`$th roots have the same distance from $`1`$ as $`\eta`$. The polynomial

```math
\frac{T^{p^{j+1}}-1}{T^{p^j}-1}=\sum_{h=0}^{p-1}T^{h p^j}
```

is monic with exactly those primitive roots as its roots, each once: the numerator and denominator are separable in characteristic zero, and their root sets differ precisely by the roots of exact order $`p^{j+1}`$. Evaluating its factorization at $`T=1`$ gives $`p`$ as the product of $`p^j(p-1)`$ factors $`1-\eta^u`$ with $`u`$ prime to $`p`$. Taking norms proves (3). The existence of a primitive root requires no further hypothesis: $`T^{p^{j+1}}-1`$ has $`p^{j+1}`$ distinct roots in $`K`$, and only $`p^j`$ of them satisfy $`T^{p^j}-1=0`$, so any root outside the latter set has exact order $`p^{j+1}`$. Its powers give all the roots of the former polynomial.

Define the increasing sequence of radii

```math
s_j=r^{1/p^j}\quad(j\ge0).
```

It satisfies $`s_0=r`$ and $`0< s_j<1`$. By (3) and $`c< r^{p-1}`$, for a primitive root $`\eta`$ of order $`p^{j+1}`$ and each $`0\le i< p^{j+1}`$,

```math
\|\eta^i-1\|\le\|\eta-1\|< s_j.\qquad\text{(4)}
```

The case $`i=0`$ has left side zero. For $`i>0`$, the first inequality is the geometric-sum inequality just proved. The strict inequality follows by raising both sides to $`p^j(p-1)`$ and using (3).

**Constants and coefficient rings.** Choose an integer $`a\ge1`$ with $`r^a< c`$; for example, any integer strictly larger than $`\max(0,\log c/\log r)`$ works. For $`N\ge1`$ write

```math
H_N=\sum_{j=0}^{N-1}\frac1{j+1}.
```

These harmonic sums tend to infinity: every block from $`2^h+1`$ through $`2^{h+1}`$ contributes at least $`1/2`$. Since $`\log r<0`$, choose $`N_0\ge1`$ such that for every $`N\ge N_0`$,

```math
(\log r)H_N< a\log Y.\qquad\text{(5)}
```

Both $`a`$ and $`N_0`$ depend only on the data in the statement.

Fix $`N\ge N_0`$. The splitting field of $`T^{p^N}-1`$ over $`\mathbb Q_\ell`$ inside $`K`$ is finite and Galois, since the polynomial is separable. Its integer ring is a coefficient ring $`O_0`$ and contains all $`p^N`$th roots of unity, since their norms equal $`1`$. Fix any coefficient ring $`O\supseteq O_0`$ and any family $`(F_k)`$ satisfying the coefficient hypotheses. Every $`F_k`$ is nonzero, because $`y_k>0`$. Put

```math
F=\prod_kF_k,\qquad G_t=\mathcal G_{s_t}(F)\quad(t\ge0).
```

The coefficient bounds, monotonicity of the radii, (1), and (2) give

```math
y_k\le\mathcal G_{s_t}(F_k),\qquad 0< Y\le G_t=\prod_k\mathcal G_{s_t}(F_k)\le1\quad(t\ge0).\qquad\text{(6)}
```

Suppose, for a contradiction, that no $`p^N`$th root in $`O`$ gives all the asserted lower bounds. Thus, for every such root $`\zeta`$, there is $`k\in\kappa`$ with

```math
\|F_k(\zeta-1)\|< r y_k.\qquad\text{(7)}
```

We derive a quantitative increase of $`G_t`$ at each successive radius.

**Interpolation at one level.** Fix $`0\le j< N`$, put $`d=p^{j+1}`$ and $`b=a(j+1)`$, and choose a primitive $`d`$th root $`\eta\in O`$. For $`0\le i< d`$ put $`\alpha_i=\eta^i-1`$. Each $`\eta^i`$ is a $`p^N`$th root. By (7) choose $`k_i\in\kappa`$ such that $`\|F_{k_i}(\alpha_i)\|< r y_{k_i}`$, and set

```math
Q_i=\prod_{k\ne k_i}F_k,\qquad
D=(X+1)^d-1=\prod_{i=0}^{d-1}(X-\alpha_i),\qquad
D_i=\prod_{\substack{0\le h< d\\h\ne i}}(X-\alpha_h).
```

All these are polynomials over $`O`$. The factor theorem shows that $`F_{k_i}(X)-F_{k_i}(\alpha_i)`$ is divisible by $`X-\alpha_i`$ in $`O[X]`$. Consequently $`F-F_{k_i}(\alpha_i)Q_i`$ is divisible by $`X-\alpha_i`$, as is the difference of their positive integer powers $`F^b-F_{k_i}(\alpha_i)^bQ_i^b`$. Multiplication by $`D_i`$ makes this difference divisible by $`D`$. Summing these divisibilities and using the product rule $`\sum_iD_i=D'=d(X+1)^{d-1}`$ yields a polynomial $`S_j\in O[X]`$ with

```math
D S_j=d(X+1)^{d-1}F^b-E_j,
\qquad
E_j=\sum_{i=0}^{d-1}D_i F_{k_i}(\alpha_i)^b Q_i^b.\qquad\text{(8)}
```

For every $`t\ge j`$, (4) gives $`\|\alpha_i\|< s_j\le s_t`$, so (1) gives

```math
\mathcal G_{s_t}(D)=s_t^d,\qquad
\mathcal G_{s_t}(D_i)=s_t^{d-1},\qquad
\mathcal G_{s_t}(X+1)=1.\qquad\text{(9)}
```

The main term on the right side of (8) therefore has norm

```math
\mathcal G_{s_t}\bigl(d(X+1)^{d-1}F^b\bigr)=c^{j+1}G_t^b.\qquad\text{(10)}
```

For each summand of $`E_j`$, the choice of $`k_i`$, (6), and $`F=F_{k_i}Q_i`$ imply

```math
\begin{aligned}
\mathcal G_{s_t}\bigl(D_i F_{k_i}(\alpha_i)^b Q_i^b\bigr)
&\le s_t^{d-1}r^b y_{k_i}^b\mathcal G_{s_t}(Q_i)^b\\
&\le s_t^{d-1}r^bG_t^b
\le r^bG_t^b
< c^{j+1}G_t^b.
\end{aligned}
```

The last inequality uses $`b=a(j+1)`$ and $`r^a< c`$; all factors being compared are positive. The sum has finitely many terms, so the nonarchimedean triangle inequality gives the same strict bound for $`E_j`$. Strict domination in (8), followed by multiplicativity and (9), gives the exact formula

```math
\mathcal G_{s_t}(S_j)=c^{j+1}s_t^{-d}G_t^b>0\quad(t\ge j).\qquad\text{(11)}
```

**The telescoping contradiction.** Apply monotonicity to $`S_j`$ at $`s_j\le s_{j+1}`$, and substitute (11). Cancelling the positive factor $`c^{j+1}`$ gives

```math
s_j^{-d}G_j^b\le s_{j+1}^{-d}G_{j+1}^b.
```

All quantities are positive by (6). Taking real logarithms and rearranging therefore gives

```math
a(j+1)(\log G_j-\log G_{j+1})
\le d(\log s_j-\log s_{j+1})
=(p-1)\log r.
```

Divide by $`j+1`$. Since $`p\ge2`$ and $`\log r<0`$, this implies

```math
a(\log G_j-\log G_{j+1})\le\frac{\log r}{j+1}.
```

Summing for $`0\le j< N`$ telescopes to

```math
a(\log G_0-\log G_N)\le(\log r)H_N.
```

But (6) gives $`\log G_0\ge\log Y`$ and $`\log G_N\le0`$. Hence

```math
a\log Y\le a(\log G_0-\log G_N)\le(\log r)H_N< a\log Y,
```

where the final strict inequality is (5). This is impossible. Thus a $`p^N`$th root $`\zeta\in O`$ satisfies $`r y_k\le\|F_k(\zeta-1)\|`$ for every $`k`$.

The choices of $`a,N_0`$ preceded $`N`$, the coefficient ring $`O_0`$ depends only on $`N`$, and the argument works for every larger coefficient ring and every polynomial family of arbitrary degree satisfying the hypotheses. This is the required quantifier order. $`\blacksquare`$

## Formalization

```lean
lemma exists_root_of_unity_eval_large [Fintype κ] (y : κ → ℝ) {r} (hy :
  ∀ k, 0 < y k) (h0 : 0 < r) (h1 : r < 1)
  (e : ‖(ℓ : PadicAlgCl ℓ)‖ < r ^ (ℓ - 1)) : ∀ᶠ N in atTop, ∀ᶠ O : CoeffRing ℓ in atTop, ∀ F : κ →
  O.1[X], (∀ k, ∃ i, y k ≤ ‖((F k).coeff i).1‖ * r ^ i) → ∃ ζ : ↑O, ζ ^ ℓ ^ N = 1 ∧ ∀ k, r * y k ≤
  ‖((F k).eval (ζ - 1)).1‖
```

The file's variables supply `{ℓ} [p : ThePrime ℓ] {κ : Type}`.
