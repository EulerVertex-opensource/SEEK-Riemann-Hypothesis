---
type: lemma
title: "Existence of a prime twist in a residue class with a zero-free region for all twisted L-functions"
status: draft
source:
  kind: note
depends_on: [grh_zero_density_quad_twist, grh_entire_l_ne_zero, grh_l_series_has_sum_mul_von_mangoldt, grh_quad_twist_apply, grh_tendsto_sub_mul_log_deriv_entire_l]
uses_definitions: [grh_entire_l, grh_lambda_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_entireL_quadTwist_ne_zero"
  module: "Lib.Analytic.QuadraticTwist.ZeroFreeTwist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean"
  lines: "193-206"
  statement_hash: "4c956c33f526"
  proof_hash: "ca1d58e0ff5e"
---

## Statement

Let $`N \ge 1`$ be a natural number, let $`\beta, y \in \mathbb{R}`$ with $`\beta > 1/2`$, and let $`a \in \mathbb{Z}/N\mathbb{Z}`$ be a unit. Assume that every prime $`d`$ with $`d \equiv a \pmod N`$ satisfies $`d \equiv 7 \pmod 8`$ and $`\gcd(N,d)=1`$.

Then there exists a prime $`d`$ with $`d \equiv a \pmod N`$ such that for every Dirichlet character $`\xi : (\mathbb{Z}/N\mathbb{Z})^\times \to \mathbb{C}^\times`$ and every $`s \in \mathbb{C}`$ with $`\mathrm{Re} s \ge \beta`$ and $`|\mathrm{Im} s| \le y`$,

```math
\widetilde L\big(s, \mathrm{quad\,twist}(\xi,d)\big) \neq 0 .
```

Here $`\mathrm{quad\,twist}(\xi,d)`$ is the Dirichlet character of modulus $`Nd`$ given by $`\xi`$ (lifted to level $`Nd`$) times the quadratic character $`\chi_K`$ of modulus $`d`$, composed with the natural map to $`\mathbb{C}`$ and lifted to level $`Nd`$. The function $`\widetilde L`$ is the entire Dirichlet $`L`$-function. It equals the pole-removed function $`L_1^{(Nd)}`$ if the character is trivial, and the analytically continued Dirichlet $`L`$-function otherwise.

## Proof

**Setup.** Put $`\mu = \min(1,\beta-1/2) > 0`$. Choose $`\eta>0`$ with $`9\eta<\mu`$. Hence $`\eta<1/9<1`$ and $`1/2+9\eta<\beta`$.

Suppose the conclusion fails. Then for every prime $`d\equiv a \pmod N`$ there are a character $`\xi`$ and $`s`$ with $`\mathrm{Re}s\ge\beta`$, $`|\mathrm{Im}s|\le y`$ and $`\widetilde L(s,\mathrm{quad\,twist}(\xi,d))=0`$.

**Step 1: counting.** Let $`P=\{p \text{ prime}: p\equiv a \bmod N\}`$. By the hypothesis, every $`d\in P`$ has $`d\equiv 7\pmod 8`$ and $`\gcd(N,d)=1`$. Since $`\mathrm{Re}s\ge\beta>1/2+9\eta`$, every $`d\in P`$ lies, for the character $`\xi=\xi_d`$ furnished by the failure, in the set

```math
E_\xi(x)=\{d\in(0,x]:\ d\text{ prime},\ d\equiv 7\pmod 8,\ \gcd(N,d)=1,\ \exists s,\ 1/2+9\eta\le\mathrm{Re}s,\ |\mathrm{Im}s|\le y,\ \widetilde L(s,\mathrm{quad\,twist}(\xi,d))=0\}
```

whenever $`d\le x`$.

The group of Dirichlet characters mod $`N`$ is finite. By the result “zero-density bound for quadratic twists by primes $`d \equiv 7 \pmod{8}`$” (with $`\eta>0`$ and $`y`$), $`|E_\xi(x)|=O(x^{1-\eta/2})`$ as $`x\to\infty`$ for each $`\xi`$. Therefore

```math
\#\{p\in P: p\le x\}\ \le\ \sum_{\xi}|E_\xi(x)|=O(x^{1-\eta/2}).
```

This uses the bound on the cardinality of a finite union by the sum of the individual cardinalities and monotonicity of cardinality under inclusion.

Let $`f(n)=1`$ if $`n`$ is prime and $`n\equiv a`$, and $`f(n)=0`$ otherwise. Then $`\sum_{k\le n}\|f(k)\|=\#\{p\in P:p\le n\}=O(n^{r})`$ with $`r=1-\eta/2`$. Here $`0\le r`$ because $`\eta<1`$.

**Step 2: summability.** Let $`s_0=1-\eta/4`$. Since $`\eta<1/9`$, we have $`0<r<s_0<1`$, with $`s_0-r=\eta/4>0`$ and $`1-s_0=\eta/4>0`$.

We first verify that the $`L`$-series of $`f`$ converges absolutely at $`s_0`$, that is, $`\sum_{n=1}^{\infty}|f(n)|n^{-s_0}<\infty`$, so in particular the abscissa of absolute convergence $`\sigma_{\mathrm{abs}}(f)`$ of the $`L`$-series of $`f`$ satisfies $`\sigma_{\mathrm{abs}}(f)\le s_0<1`$. Write $`A(n)=\sum_{k=1}^{n}|f(k)|`$. By Step 1, $`A(n)=O(n^r)`$ as $`n\to\infty`$, so there exist $`M_0\ge0`$ and $`n_0\in\mathbb N`$ such that $`A(n)\le M_0n^r`$ for all $`n\ge n_0`$. Setting $`M=\max(M_0,A(n_0))`$, we have $`A(n)\le Mn^r`$ for every integer $`n\ge1`$, since $`A(n)\le A(n_0)\le Mn^r`$ for $`1\le n<n_0`$ as $`n^r\ge1`$. Partitioning $`\mathbb Z_{\ge1}`$ into dyadic blocks $`2^k\le n<2^{k+1}`$ ($`k\ge0`$) and using $`s_0>0`$ and $`r>0`$, we obtain

```math
\sum_{2^k\le n<2^{k+1}}\frac{|f(n)|}{n^{s_0}}
\le 2^{-ks_0}\sum_{n=1}^{2^{k+1}-1}|f(n)|
=2^{-ks_0}A(2^{k+1}-1)
\le M\,2^{-ks_0}(2^{k+1})^{r}
=M\,2^{r}\cdot2^{-k(s_0-r)}.
```

Since $`s_0-r=\eta/4>0`$, we have $`0<2^{-(s_0-r)}<1`$, so summing over $`k\ge0`$ gives

```math
\sum_{n=1}^{\infty}\frac{|f(n)|}{n^{s_0}}
=\sum_{k=0}^{\infty}\sum_{2^k\le n<2^{k+1}}\frac{|f(n)|}{n^{s_0}}
\le M\,2^{r}\sum_{k=0}^{\infty}2^{-k\eta/4}
<\infty.
```

Next we justify inserting the logarithmic factor $`\log n`$ at $`s=1`$. Since $`1-s_0=\eta/4>0`$, for every real $`x\ge1`$ we have $`x^{1-s_0}=e^{(1-s_0)\log x}\ge1+(1-s_0)\log x\ge(1-s_0)\log x`$, hence

```math
0\le\log x\le\frac{1}{1-s_0}\,x^{1-s_0}=\frac{4}{\eta}\,x^{1-s_0}.
```

Applying this bound at each integer $`n\ge1`$ and using $`n^{1-s_0}/n=n^{-s_0}`$, we obtain

```math
\left|\frac{\log n\cdot f(n)}{n}\right|
=\frac{\log n\cdot|f(n)|}{n}
\le\frac{4}{\eta}\,\frac{|f(n)|}{n^{s_0}}.
```

Since $`\sum_{n=1}^{\infty}|f(n)|n^{-s_0}<\infty`$, the comparison test implies that the series $`\sum_{n=1}^{\infty}\log n\cdot f(n)/n`$ converges absolutely. This means that the $`L`$-series with coefficients $`\log n\,f(n)`$ converges absolutely at $`1`$.

For each integer $`n\ge1`$, the term $`\Lambda(n)\,\mathbf 1_{n\in P}/n`$, where $`\Lambda`$ is the von Mangoldt function, is bounded in absolute value by $`|\log n\cdot f(n)/n|`$: both sides are $`0`$ if $`n\notin P`$, while if $`n\in P`$ then $`n`$ is prime, $`f(n)=1`$, and $`\Lambda(n)=\log n>0`$, so both sides equal $`\log n/n`$. By comparison, $`\sum_{p\in P}\Lambda(p)/p=\sum_{n=1}^{\infty}\Lambda(n)\,\mathbf 1_{n\in P}/n`$ is summable.

**Step 3: contradiction.** We show that $`\sum_{p\in P}\Lambda(p)/p`$ is not summable. Since $`N\ge1`$, we have $`N\ne0`$. For $`N=1`$, the ring $`\mathbb Z/1\mathbb Z=\{0\}`$ has $`0=1`$ as a unit and $`\varphi(1)=1`$. For each prime $`p`$, the definition of the von Mangoldt function in [Definition A.697](../definitions/grh_lambda_class.md) gives $`\Lambda(p)=\log p>0`$. Thus the summability of $`(\Lambda(p)/p)_{p\in P}`$ is equivalent to boundedness of its finite partial sums, or equivalently to convergence of $`\sum_{n=1}^{\infty}\mathbf 1_{n\in P}\Lambda(n)/n`$.

*Character orthogonality.* Let $`U=(\mathbb Z/N\mathbb Z)^\times`$, a finite abelian group of order $`|U|=\varphi(N)\ge1`$. A complex Dirichlet character modulo $`N`$ is a multiplicative character of $`\mathbb Z/N\mathbb Z`$ into $`\mathbb C`$ that vanishes on non-units, as in [Lemma A.1](grh_quad_twist_apply.md). Restriction to $`U`$ identifies the Dirichlet characters modulo $`N`$ with the dual group $`\widehat U=\mathrm{Hom}(U,\mathbb C^\times)`$. The principal character $`\chi_0=1`$ corresponds to the trivial homomorphism.

By the structure theorem for finite abelian groups, $`U\cong\prod_{j=1}^r\mathbb Z/m_j\mathbb Z`$ for positive integers $`m_1,\ldots,m_r`$, with the empty product when $`|U|=1`$. For each $`j`$, the equation $`z^{m_j}=1`$ has exactly $`m_j`$ roots in $`\mathbb C^\times`$, namely $`e^{2\pi i k/m_j}`$ for $`0\le k<m_j`$. Choosing one such root for the image of each generator determines a unique homomorphism. Thus $`|\widehat U|=\prod_{j=1}^r m_j=|U|=\varphi(N)`$, in agreement with the dual group order formula [Serre, *A Course in Arithmetic*, Ch. VI, §1, no. 1.1, Def. 1 and Prop. 2, pp. 61–62]. If $`u\in U`$ and $`u\ne1`$, some cyclic coordinate $`c_j\bmod m_j`$ is nonzero. Sending the corresponding generator to $`e^{2\pi i/m_j}`$ and all other generators to $`1`$ gives $`\psi\in\widehat U`$ with $`\psi(u)=e^{2\pi i c_j/m_j}\ne1`$.

If $`u=1`$, then $`\sum_{\chi\bmod N}\chi(1)=|\widehat U|=\varphi(N)`$. If $`u\ne1`$, choose $`\psi`$ as above and reindex by the bijection $`\chi\mapsto\psi\chi`$ of $`\widehat U`$ to obtain

```math
\psi(u)\sum_{\chi\bmod N}\chi(u)
=\sum_{\chi\bmod N}(\psi\chi)(u)
=\sum_{\chi\bmod N}\chi(u).
```

Hence $`(1-\psi(u))\sum_{\chi\bmod N}\chi(u)=0`$, so $`\sum_{\chi\bmod N}\chi(u)=0`$.

For $`n\ge1`$, write $`\bar n=n\bmod N`$ and $`\chi(n)=\chi(\bar n)`$. Since $`a\in U`$, each $`\chi(a)\in\mathbb C^\times`$ is invertible. If $`\bar n\in U`$, then $`a^{-1}\bar n\in U`$ and $`a^{-1}\bar n=1`$ precisely when $`\bar n=a`$, or equivalently $`n\equiv a\pmod N`$. Applying orthogonality at $`u=a^{-1}\bar n`$ gives

```math
\frac{1}{\varphi(N)}
\sum_{\chi\bmod N}\chi(a)^{-1}\chi(n)
=\mathbf 1_{n\equiv a\bmod N}.
```

If $`\bar n`$ is a non-unit, then $`\bar n\ne a`$ and $`\chi(n)=0`$ for every $`\chi`$, so both sides are zero. The identity therefore holds for every integer $`n\ge1`$.

*Pole of the residue-class series.* For each $`\chi`$ modulo $`N`$, let $`E_\chi:\mathbb C\to\mathbb C`$ be the entire Dirichlet $`L`$-function from [Lemma A.6](grh_l_series_has_sum_mul_von_mangoldt.md). This is $`L^{\mathrm{ent}}(\chi,\cdot)`$ in [Definition A.76](../definitions/grh_entire_l.md) and [Lemmas A.5](grh_entire_l_ne_zero.md) and [A.7](grh_tendsto_sub_mul_log_deriv_entire_l.md), and is denoted by $`\widetilde L(\cdot,\chi)`$ in the notation of the statement above. Fix real $`\sigma\in(1,2]`$ and view it in $`\mathbb C`$, so $`\mathrm{Re}\sigma=\sigma>1`$. The convention $`n^\sigma=\exp(\sigma\log n)`$ in [Lemma A.6](grh_l_series_has_sum_mul_von_mangoldt.md) agrees with the positive real power for $`n\ge1`$. By that lemma and its proof, the series for each character converges absolutely and has sum

```math
\sum_{n=1}^{\infty}\frac{\chi(n)\Lambda(n)}{n^\sigma}
=\frac{\mathbf 1_{\{\chi=\chi_0\}}}{\sigma-1}
-\frac{E_\chi'(\sigma)}{E_\chi(\sigma)}.
```

Taking the linear combination over all $`\varphi(N)`$ characters, with coefficients $`\varphi(N)^{-1}\chi(a)^{-1}`$, preserves summability and gives the same linear combination of the sums. By orthogonality, and since the principal character is unique and $`\chi_0(a)=1`$, the resulting series is summable with sum

```math
\begin{aligned}
\sum_{n=1}^{\infty}\frac{\mathbf 1_{n\equiv a\bmod N}\Lambda(n)}{n^\sigma}
&=\frac{1}{\varphi(N)(\sigma-1)}+F(\sigma),\\
F(\sigma)&=-\frac{1}{\varphi(N)}
\sum_{\chi\bmod N}\chi(a)^{-1}\frac{E_\chi'(\sigma)}{E_\chi(\sigma)}.
\end{aligned}
```

By Step 0 of the proof of [Lemma A.7](grh_tendsto_sub_mul_log_deriv_entire_l.md), $`E_\chi`$ is complex-analytic at every $`s\in\mathbb C`$. Thus $`E_\chi`$ and its complex derivative $`E_\chi'`$ are continuous on $`\mathbb C`$. [Lemma A.5](grh_entire_l_ne_zero.md) gives $`E_\chi(s)\ne0`$ whenever $`\mathrm{Re}s\ge1`$. In particular, $`E_\chi'/E_\chi`$ is continuous on the compact interval $`[1,2]\subset\{s\in\mathbb C:\mathrm{Re}s\ge1\}`$, so it is bounded there by the extreme value theorem. Since the sum defining $`F(\sigma)`$ is finite, there is an $`M\ge0`$, independent of $`\sigma`$, with $`|F(\sigma)|\le M`$ for $`\sigma\in(1,2]`$. For such real $`\sigma`$, both the residue-class sum and its pole term are real, so $`F(\sigma)`$ is real and $`F(\sigma)\ge-M`$. It follows that

```math
\sum_{n=1}^{\infty}\frac{\mathbf 1_{n\equiv a\bmod N}\Lambda(n)}{n^\sigma}
\ge \frac{1}{\varphi(N)(\sigma-1)}-M
\qquad(\sigma\in(1,2]).
```

*Uniform bound for the non-prime contribution.* For each $`\sigma\in(1,2]`$, the residue-class series is summable and its terms are nonnegative by the definition of $`\Lambda`$. Splitting the positive integers into primes and non-primes gives

```math
\sum_{n=1}^{\infty}\frac{\mathbf 1_{n\equiv a\bmod N}\Lambda(n)}{n^\sigma}
=\sum_{p\in P}\frac{\Lambda(p)}{p^\sigma}
+\sum_{\substack{n\ge1,\ n\text{ not prime}\\ n\equiv a\bmod N}}
 \frac{\Lambda(n)}{n^\sigma}.
```

Let $`F`$ be any finite subset of $`\{n\in\mathbb N:n\ge1,\ n\text{ not prime},\ n\equiv a\bmod N,\ \Lambda(n)\ne0\}`$. By the definition of $`\Lambda`$ in [Definition A.697](../definitions/grh_lambda_class.md) and unique prime factorization, each $`n\in F`$ is uniquely of the form $`n=p^k`$ with $`p`$ prime and $`k\ge2`$, and $`\Lambda(n)=\log p>0`$. As $`n\ge4>1`$ and $`\sigma>1`$, we have $`n^\sigma>n=p^k`$. If $`F=\varnothing`$, the partial sum is zero. Otherwise let $`P_F`$ be the finite nonempty set of primes appearing in these factorizations and put $`K_F=\max\{k:\exists p\in P_F,\ p^k\in F\}\ge2`$. Then

```math
\sum_{n\in F}\frac{\Lambda(n)}{n^\sigma}
\le \sum_{n\in F}\frac{\Lambda(n)}{n}
\le \sum_{p\in P_F}\sum_{k=2}^{K_F}\frac{\log p}{p^k}.
```

For each prime $`p\ge2`$, the finite geometric sum satisfies $`\sum_{k=2}^{K_F}p^{-k}<1/[p(p-1)]\le2/p^2`$, since $`p-1\ge p/2`$. Applying $`e^t\ge1+t`$ at $`t=\tfrac12\log p>0`$ gives $`p^{1/2}\ge1+\tfrac12\log p>\tfrac12\log p`$. Thus $`\log p<2p^{1/2}`$ and

```math
\sum_{k=2}^{K_F}\frac{\log p}{p^k}\le\frac{4}{p^{3/2}}.
```

Choose $`M_F\in\mathbb N`$ with $`\max P_F<2^{M_F+1}`$. Grouping the integers $`1\le n<2^{M_F+1}`$ into the blocks $`2^m\le n<2^{m+1}`$ for $`0\le m\le M_F`$ gives

```math
\begin{aligned}
\sum_{n\in F}\frac{\Lambda(n)}{n^\sigma}
&\le \sum_{p\in P_F}\frac{4}{p^{3/2}}
\le 4\sum_{n=1}^{2^{M_F+1}-1} n^{-3/2}\\
&=4\sum_{m=0}^{M_F}\sum_{2^m\le n<2^{m+1}} n^{-3/2}\\
&\le 4\sum_{m=0}^{M_F} 2^m(2^m)^{-3/2}
=4\sum_{m=0}^{M_F}2^{-m/2}
<\frac{4}{1-2^{-1/2}}.
\end{aligned}
```

Put $`B=4/(1-2^{-1/2})`$. All finite partial sums of the nonnegative non-prime series are at most $`B`$, since terms with $`\Lambda(n)=0`$ add nothing. Hence

```math
\sum_{\substack{n\ge1,\ n\text{ not prime}\\ n\equiv a\bmod N}}
 \frac{\Lambda(n)}{n^\sigma}\le B
\qquad(\sigma\in(1,2]).
```

*Divergence of the prime sum.* Suppose that $`\sum_{p\in P}\Lambda(p)/p`$ is summable with sum $`S\in[0,\infty)`$. For every $`\sigma\in(1,2]`$ and every prime $`p\ge2`$, we have $`p^\sigma>p>0`$ and $`\Lambda(p)>0`$, so $`0\le\Lambda(p)/p^\sigma\le\Lambda(p)/p`$. By comparison of the nonnegative terms, $`\sum_{p\in P}\Lambda(p)/p^\sigma\le S`$. Combining this with the lower bound on the residue-class series and the uniform bound on its non-prime contribution yields

```math
\frac{1}{\varphi(N)(\sigma-1)}-M
\le \sum_{n=1}^{\infty}\frac{\mathbf 1_{n\equiv a\bmod N}\Lambda(n)}{n^\sigma}
\le S+B
\qquad(\sigma\in(1,2]).
```

Thus $`1/\varphi(N)\le(S+B+M)(\sigma-1)`$ for all $`\sigma\in(1,2]`$. Since $`\varphi(N)\ge1`$ and $`S,B,M\ge0`$, we may take

```math
\sigma=1+\min\left(1,\frac{1}{2\varphi(N)(S+B+M+1)}\right)\in(1,2].
```

This choice gives

```math
\frac{1}{\varphi(N)}
\le \frac{S+B+M}{2\varphi(N)(S+B+M+1)}
<\frac{1}{2\varphi(N)}
<\frac{1}{\varphi(N)},
```

a contradiction. Therefore $`\sum_{p\in P}\Lambda(p)/p`$ is not summable, contradicting Step 2. $`\square`$

The hypothesis that all primes in the class are $`\equiv 7 \bmod 8`$ and coprime to $`N`$ is needed only to apply the zero-density estimate. It is not used for the existence of primes.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/QuadraticTwist/ZeroFreeTwist.lean#L193-L206)

```lean
lemma exists_entireL_quadTwist_ne_zero {β} y {a : ZMod N} (hβ : 1 / 2 < β) (ha : IsUnit a) (H :
  ∀ d : Primes, d = a → d.1 % 8 = 7 ∧ N.Coprime d) : ∃ d : Primes, d = a ∧ ∀ ξ s,
  β ≤ re s → |im s| ≤ y → entireL (@quadTwist
  N ξ d _) s ≠ 0 := (exists_pos_mul_lt (lt_min one_pos (sub_pos.2 hβ)) 9).elim fun η ⟨hη, h⟩ ↦ by
  by_contra!
  refine not_summable_residueClass_prime_div ha ((LSeriesSummable_logMul_of_lt_re (s := 1)
    ((LSeriesSummable_of_sum_norm_bigO (s := 1 - η / 2 / 2) (f := fun n ↦ ite (n.Prime ∧ n = a) 1 0)
    (.trans (.of_norm_le fun x ↦ ?_) (.fun_sum (s := ⊤) fun ξ _ ↦ @zero_density_quadTwist N _ ξ _ hη
    y)) (by grind) (by simpa)).abscissaOfAbsConv_le.trans_lt (mod_cast by simpa))
    ).norm.of_norm_bounded (by simp +contextual [Set.indicator, term, apply_ite, ite_and,
    ← natCast_log, vonMangoldt_apply_prime]))
  simp [apply_ite norm, ← cast_sum]
  grw [← card_biUnion_le, card_le_card]
  simp_all [Primes, subset_iff]; grind
```
