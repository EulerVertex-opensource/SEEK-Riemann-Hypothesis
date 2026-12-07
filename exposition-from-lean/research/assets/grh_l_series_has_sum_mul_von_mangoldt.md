---
type: lemma
title: "Von Mangoldt series as a logarithmic derivative of the regularized Dirichlet L-function"
status: draft
source:
  kind: note
depends_on: [lib_dirichlet_l_log_derivative, grh_zero_density_quad_twist, grh_quad_twist_apply, grh_tendsto_sub_mul_log_deriv_entire_l]
uses_definitions: [grh_entire_l, grh_lambda_class]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "LSeriesHasSum_mul_vonMangoldt"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "58-62"
  statement_hash: "cb98596ce84e"
  proof_hash: "674e47d3bd61"
---

## Statement

Let $`N\in\mathbb N`$ satisfy $`N\ne0`$, and let $`\chi:\mathbb Z/N\mathbb Z\to\mathbb C`$ be a Dirichlet character. Write $`\chi(n)`$ for evaluation at the residue class of $`n`$, and let $`\chi_0=1`$ denote the principal character. Let $`\Lambda`$ be the real von Mangoldt function, viewed in $`\mathbb C`$ when multiplied by $`\chi(n)`$. Write $`L_\chi(z)`$ for the Dirichlet $`L`$-function of $`\chi`$ evaluated at $`z`$, and define

```math
E_\chi(z)=\begin{cases}
L_\chi(z),&\chi\ne\chi_0,\\
(z-1)L_{\chi_0}(z),&\chi=\chi_0\text{ and }z\ne1,\\
\displaystyle\prod_{p\mid N,\ p\text{ prime}}(1-p^{-1}),&\chi=\chi_0\text{ and }z=1.
\end{cases}
```

Thus $`E_\chi`$ is the entire $`L`$-function of $`\chi`$. For every $`s\in\mathbb C`$ with $`\mathrm{Re}s>1`$, the Dirichlet series is summable and has sum

```math
\sum_{n=1}^{\infty}\frac{\chi(n)\Lambda(n)}{n^s}
=\frac{\mathbf 1_{\{\chi=\chi_0\}}}{s-1}-\frac{E_\chi'(s)}{E_\chi(s)}.
```

Here $`n^s=\exp(s\log n)`$ for positive integers $`n`$, and the prime product is over the distinct prime divisors of $`N`$, with empty product equal to $`1`$.

## Proof

Fix $`N\in\mathbb N`$ with $`N\ne0`$, so $`N\ge1`$, a Dirichlet character $`\chi:\mathbb Z/N\mathbb Z\to\mathbb C`$, and $`s\in\mathbb C`$ with $`\sigma:=\mathrm{Re}s>1`$. In particular, $`s\ne1`$.

**Step 1 (Character values, complex powers, and $`\Lambda`$).** The class of $`n`$ in $`\mathbb Z/N\mathbb Z`$ is a unit exactly when $`un\equiv1\pmod N`$ for some integer $`u`$. This is equivalent to $`un+vN=1`$ for some integers $`u,v`$, and hence to $`\gcd(n,N)=1`$ by Bézout's identity. For $`N=1`$ the criterion holds for every $`n`$, and the unique residue class is the identity and is a unit. The character definition in [Lemma A.1](grh_quad_twist_apply.md) gives $`\chi(1)=1`$ and multiplicativity on units. If the class of $`mn`$ is a unit, each factor is a unit because the quotient ring is commutative. Thus if either factor is a nonunit, both $`\chi(mn)`$ and $`\chi(m)\chi(n)`$ vanish. This proves complete multiplicativity. If the class of $`n`$ is a unit, it has finite order $`k\ge1`$ in the finite unit group, so $`\chi(n)^k=\chi(1)=1`$. Together with vanishing on nonunits this gives $`|\chi(n)|\le1`$ for every $`n`$.

By the complex-power convention in the statement, for positive integers $`m,n`$ and $`z\in\mathbb C`$ we have

```math
\begin{aligned}
n^z&=\exp(z\log n),&
n^{-z}&=(n^z)^{-1}=\exp(-z\log n),\\
(mn)^z&=m^z n^z,&
(n^k)^z&=(n^z)^k\qquad(k\in\mathbb N).
\end{aligned}
```

Also $`|n^{-z}|=\exp(-(\mathrm{Re}z)\log n)=n^{-\mathrm{Re}z}`$. By the definition of $`\Lambda`$ recalled in [Definition A.697](../definitions/grh_lambda_class.md), we have $`\Lambda(1)=0`$, $`\Lambda(p^k)=\log p`$ when $`p`$ is prime and $`k\ge1`$, and $`\Lambda(n)=0`$ otherwise. Thus $`0\le\Lambda(n)\le\log n`$ for all $`n\ge1`$. For $`n\ge2`$, the ratio $`\Lambda(n)/\log n`$ is $`1/k\in(0,1]`$ if $`n=p^k`$ with $`p`$ prime and $`k\ge1`$, and is $`0`$ otherwise.

**Step 2 (Absolute convergence).** Set $`\sigma_0:=(1+\sigma)/2`$ and $`r:=(\sigma-1)/4`$. Then $`r>0`$ and $`\sigma-r=\sigma_0+r>\sigma_0>1`$. For any real $`\alpha>1`$, monotonicity of $`t\mapsto t^{-\alpha}`$ on $`[1,\infty)`$ gives $`n^{-\alpha}\le\int_{n-1}^n t^{-\alpha}\,dt`$ for $`n\ge2`$. Thus

```math
\sum_{n=1}^M n^{-\alpha}
\le1+\int_1^M t^{-\alpha}\,dt<1+(\alpha-1)^{-1},
```

so $`\sum_{n=1}^\infty n^{-\alpha}<\infty`$.

- If $`\mathrm{Re}z\ge\sigma_0`$, then $`|\chi(n)n^{-z}|\le n^{-\sigma_0}`$, so $`\sum_{n=1}^\infty\chi(n)n^{-z}`$ converges absolutely.
- Define

  $`\displaystyle G(z):=\sum_{n=2}^\infty\frac{\chi(n)\Lambda(n)}{(\log n)\,n^z}.`$

  If $`\mathrm{Re}z\ge\sigma_0`$, the bound $`0\le\Lambda(n)/\log n\le1`$ gives
  $`\bigl|\chi(n)\Lambda(n)/((\log n)n^z)\bigr|\le n^{-\sigma_0}`$, so $`G(z)`$ converges absolutely. For any $`z`$ with $`\mathrm{Re}z>1`$, the same comparison applies with a threshold in $`(1,\mathrm{Re}z)`$.
- If $`\mathrm{Re}z\ge\sigma_0+r`$, apply $`y\le e^y`$ at $`y=(r/2)\log n`$ to get $`\log n\le(2/r)n^{r/2}`$ for $`n\ge1`$. Hence

  $`\displaystyle \left|\frac{\chi(n)\Lambda(n)}{n^z}\right| \le\frac{\log n}{n^{\sigma_0+r}} \le\frac{2}{r\,n^{\sigma_0+r/2}} \le\frac{2}{r\,n^{\sigma_0}}.`$

In particular, $`\mathrm{Re}s=\sigma>\sigma_0+r`$, so $`\sum_{n=1}^\infty\chi(n)\Lambda(n)n^{-s}`$ converges absolutely and is summable by completeness of $`\mathbb C`$.

**Step 3 (Euler product and nonvanishing).** By the level-$`N`$ convention in the Introduction and in the notation for the Zero-density bound for quadratic twists by primes $`d \equiv 7 \pmod{8}`$ [↗](grh_zero_density_quad_twist.md), for every character $`\chi`$ modulo $`N\ge1`$, $`L_\chi`$ is the meromorphic continuation of the level-$`N`$ series $`\sum_{n\ge1}\chi(n)n^{-z}`$. On $`\mathrm{Re}z>1`$, where absolute convergence follows from the comparison in Step 2, we have

```math
L_\chi(z)=\sum_{n=1}^\infty\frac{\chi(n)}{n^z}.
```

For $`|w|<1`$, the power series $`f(w):=\sum_{k=1}^\infty w^k/k`$ converges absolutely and has termwise derivative $`f'(w)=\sum_{k=1}^\infty w^{k-1}=(1-w)^{-1}`$. The function $`h(w):=(1-w)\exp(f(w))`$ therefore satisfies

```math
h'(w)=\bigl(-1+(1-w)(1-w)^{-1}\bigr)\exp(f(w))=0.
```

Thus $`h(w)=h(0)=1`$ on the open unit disc, so

```math
\exp\!\left(\sum_{k=1}^\infty\frac{w^k}{k}\right)
=\frac{1}{1-w}\qquad(|w|<1).
```

Fix $`z\in\mathbb C`$ with $`\mathrm{Re}z>1`$. For every prime $`p\ge2`$ we have $`|\chi(p)p^{-z}|\le p^{-\mathrm{Re}z}\le2^{-\mathrm{Re}z}<\tfrac12<1`$. Thus $`1-\chi(p)p^{-z}\ne0`$, and the preceding identity and the geometric series give

```math
(1-\chi(p)p^{-z})^{-1}
=\exp\!\left(\sum_{k=1}^\infty\frac{\chi(p)^k}{k\,p^{kz}}\right)
=\sum_{k=0}^\infty\chi(p)^k p^{-kz}.
```

For real $`X\ge2`$, let $`\mathcal P_X`$ be the finite set of primes $`p\le X`$. Write $`a_n:=\chi(n)\Lambda(n)/((\log n)n^z)`$ for $`n\ge2`$. Using $`\chi(p)^k=\chi(p^k)`$, $`(p^k)^z=(p^z)^k`$, and $`\Lambda(p^k)/\log(p^k)=1/k`$, we obtain

```math
\prod_{p\in\mathcal P_X}(1-\chi(p)p^{-z})^{-1}
=\exp\!\left(\sum_{p\in\mathcal P_X}\sum_{k=1}^\infty a_{p^k}\right).
```

For integers $`M\ge X`$ and $`K\ge\log_2 M`$, let $`A_{X,K}:=\{p^k:p\in\mathcal P_X,\ 1\le k\le K\}`$ and $`S:=\{n\ge2:a_n\ne0\}`$. Unique prime factorization gives

```math
\sum_{p\in\mathcal P_X}\sum_{k=1}^K a_{p^k}
=\sum_{n\in A_{X,K}\cap S}a_n.
```

The sum over $`2\le n\le M`$ likewise equals the sum over $`\{2,\dots,M\}\cap S`$. For $`2\le n\le X`$ with $`n\in S`$, write $`n=p^k`$. Then $`p\le X`$ and $`2^k\le n\le M\le2^K`$, so $`n`$ belongs to both restricted sets. For $`n\notin S`$, neither restricted set contains $`n`$. Their symmetric difference is therefore contained in $`\{n>X\}`$, which gives

```math
\left|\sum_{n=2}^M a_n-\sum_{p\in\mathcal P_X}\sum_{k=1}^K a_{p^k}\right|
\le\sum_{n>X}|a_n|\le\sum_{n>X}n^{-\mathrm{Re}z}.
```

Letting $`K\to\infty`$ and then $`M\to\infty`$ yields

```math
\left|G(z)-\sum_{p\in\mathcal P_X}\sum_{k=1}^\infty a_{p^k}\right|
\le\sum_{n>X}n^{-\mathrm{Re}z}\longrightarrow0
\qquad(X\to\infty).
```

By continuity of the exponential, the finite Euler products converge to $`\exp(G(z))`$ as $`X\to\infty`$.

For each integer $`K\ge\log_2 X`$, so $`2^K\ge X`$, put

```math
\mathcal S_{X,K}:=\left\{\prod_{p\in\mathcal P_X}p^{k_p}:
0\le k_p\le K\text{ for all }p\in\mathcal P_X\right\}.
```

Expanding the finite product and using complete multiplicativity of $`\chi`$ and $`n\mapsto n^z`$, together with unique prime factorization, gives

```math
P_X(K):=\prod_{p\in\mathcal P_X}\left(\sum_{k=0}^K\chi(p)^k p^{-kz}\right)
=\sum_{n\in\mathcal S_{X,K}}\frac{\chi(n)}{n^z}.
```

Every $`n\in\{1,\dots,\lfloor2^K\rfloor\}\setminus\mathcal S_{X,K}`$ has a prime factor $`p>X`$, since $`p^k\le2^K`$ forces $`k\le K`$. Hence $`n>X`$. Every $`n\in\mathcal S_{X,K}\setminus\{1,\dots,\lfloor2^K\rfloor\}`$ satisfies $`n>\lfloor2^K\rfloor`$, hence $`n>2^K\ge X`$. It follows that

```math
\{1,\dots,\lfloor2^K\rfloor\}\mathbin{\triangle}\mathcal S_{X,K}
\subseteq\{n\in\mathbb N:n>X\},
```

and therefore

```math
\left|\sum_{n=1}^{\lfloor2^K\rfloor}\frac{\chi(n)}{n^z}-P_X(K)\right|
\le\sum_{n>X}n^{-\mathrm{Re}z}.
```

Letting $`K\to\infty`$ yields

```math
\left|L_\chi(z)-\prod_{p\in\mathcal P_X}(1-\chi(p)p^{-z})^{-1}\right|
\le\sum_{n>X}n^{-\mathrm{Re}z}\longrightarrow0
\qquad(X\to\infty).
```

Combining the two limits gives

```math
L_\chi(z)=\exp(G(z))\qquad(\mathrm{Re}z>1).
```

In particular, $`L_\chi(s)=\exp(G(s))\ne0`$ since the exponential has no zeros.

**Step 4 (Differentiation of $`G`$ and logarithmic derivative of $`L_\chi`$).** For $`n\ge2`$ and $`z\in\mathbb C`$, set

```math
\begin{aligned}
u_n(z)&:=\frac{\chi(n)\Lambda(n)}{\log n}\exp(-z\log n),\\
v_n(z)&:=-\chi(n)\Lambda(n)\exp(-z\log n),\\
w_n(z)&:=\chi(n)\Lambda(n)(\log n)\exp(-z\log n).
\end{aligned}
```

For $`h\in\mathbb C`$ with $`0<|h|\le r`$, apply the fundamental theorem of calculus on $`[0,1]`$ first to $`t\mapsto u_n(s+th)`$, with derivative $`h\,v_n(s+th)`$, and then to $`u\mapsto v_n(s+uth)`$, with derivative $`th\,w_n(s+uth)`$. This gives

```math
\begin{aligned}
\frac{u_n(s+h)-u_n(s)}{h}-v_n(s)
&=\int_0^1\bigl(v_n(s+th)-v_n(s)\bigr)\,dt\\
&=h\int_0^1 t\left(\int_0^1 w_n(s+uth)\,du\right)dt.
\end{aligned}
```

For $`t,u\in[0,1]`$ and $`|h|\le r`$, we have $`\mathrm{Re}(s+uth)\ge\sigma-r=\sigma_0+r`$. The bounds $`|\chi(n)|\le1`$, $`\Lambda(n)\le\log n`$, and $`\log n\le(2/r)n^{r/2}`$ give

```math
|w_n(s+uth)|\le\frac{(\log n)^2}{n^{\sigma_0+r}}
\le\frac{4}{r^2 n^{\sigma_0}}.
```

Consequently,

```math
\left|\frac{u_n(s+h)-u_n(s)}{h}-v_n(s)\right|
\le |h|\int_0^1 t\cdot\frac{4}{r^2 n^{\sigma_0}}\,dt
=\frac{2|h|}{r^2 n^{\sigma_0}}.
```

Because $`\mathrm{Re}(s+h)\ge\sigma_0+r`$ and $`\mathrm{Re}s>\sigma_0+r`$, the series $`\sum_{n=2}^\infty u_n(s+h)`$, $`\sum_{n=2}^\infty u_n(s)`$, and $`\sum_{n=2}^\infty v_n(s)`$ all converge absolutely. By linearity and the triangle inequality,

```math
\begin{aligned}
\left|\frac{G(s+h)-G(s)}{h}-\sum_{n=2}^\infty v_n(s)\right|
&\le\sum_{n=2}^\infty\left|\frac{u_n(s+h)-u_n(s)}{h}-v_n(s)\right|\\
&\le\frac{2|h|}{r^2}\sum_{n=2}^\infty\frac{1}{n^{\sigma_0}}
\longrightarrow0\qquad(h\to0).
\end{aligned}
```

Hence $`G`$ is complex-differentiable at $`s`$, with

```math
G'(s)=\sum_{n=2}^\infty v_n(s)
=-\sum_{n=2}^\infty\frac{\chi(n)\Lambda(n)}{n^s}
=-\sum_{n=1}^\infty\frac{\chi(n)\Lambda(n)}{n^s},
```

since $`\Lambda(1)=0`$. The identity $`L_\chi(z)=\exp(G(z))`$ holds on the open half-plane $`\mathrm{Re}z>1`$ containing $`s`$. Since the exponential is complex-differentiable everywhere with derivative $`\exp`$, the chain rule gives complex differentiability of $`L_\chi`$ at $`s`$ and

```math
L_\chi'(s)=G'(s)\exp(G(s))=G'(s)L_\chi(s).
```

Dividing by $`L_\chi(s)\ne0`$ yields

```math
\sum_{n=1}^\infty\frac{\chi(n)\Lambda(n)}{n^s}
=-G'(s)=-\frac{L_\chi'(s)}{L_\chi(s)}.
```

Here $`L_\chi'(s)/L_\chi(s)`$ is the logarithmic derivative of $`L_\chi`$ at $`s`$.

**Step 5 (Passage to $`E_\chi`$).** If $`\chi\ne\chi_0`$, the definition of $`E_\chi`$ in the statement (cf. [Definition A.76](../definitions/grh_entire_l.md)) gives $`E_\chi=L_\chi`$. Hence $`E_\chi(s)\ne0`$ and $`E_\chi'(s)=L_\chi'(s)`$. The indicator is zero, so Step 4 gives the claimed sum.

For $`\chi=\chi_0`$, the definition gives $`E_{\chi_0}(z)=(z-1)L_{\chi_0}(z)`$ throughout the open half-plane $`\mathrm{Re}z>1`$. By Step 4, $`L_{\chi_0}`$ is differentiable at $`s`$, so the product rule gives

```math
E_{\chi_0}'(s)=(s-1)L_{\chi_0}'(s)+L_{\chi_0}(s).
```

Both $`s-1`$ and $`L_{\chi_0}(s)`$ are nonzero, so $`E_{\chi_0}(s)\ne0`$. Dividing this derivative identity by $`E_{\chi_0}(s)=(s-1)L_{\chi_0}(s)`$ yields

```math
\frac{E_{\chi_0}'(s)}{E_{\chi_0}(s)}
=\frac{L_{\chi_0}'(s)}{L_{\chi_0}(s)}+\frac{1}{s-1}.
```

Consequently,

```math
\frac{1}{s-1}-\frac{E_{\chi_0}'(s)}{E_{\chi_0}(s)}
=-\frac{L_{\chi_0}'(s)}{L_{\chi_0}(s)}
=\sum_{n=1}^\infty\frac{\chi_0(n)\Lambda(n)}{n^s}.
```

In both cases $`E_\chi(s)\ne0`$. By the definition recalled in [Lemma A.7](grh_tendsto_sub_mul_log_deriv_entire_l.md), the quotient $`E_\chi'(s)/E_\chi(s)`$ is the logarithmic derivative of $`E_\chi`$ at $`s`$. Together with absolute convergence from Step 2, this proves the assertion.

*Literature reference.* For the logarithmic derivative of a Dirichlet $`L`$-function, see [Davenport, *Multiplicative Number Theory*, §14, p. 88].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L58-L62)

```lean
lemma LSeriesHasSum_mul_vonMangoldt (hs : 1 < s.re) :
  LSeriesHasSum (fun n ↦ χ n * Λ n) s (ite (χ = 1) 1 0 / (s - 1) - logDeriv (entireL χ) s) :=
  LSeriesHasSum_iff.2 ⟨χ.LSeriesSummable_twist_vonMangoldt hs, by erw [entireL,
  logDeriv_apply, LSeries_twist_vonMangoldt_eq] <;> grind [LFunction_ne_zero_of_one_le_re, one_re,
  deriv_LFunctionTrivChar₁_apply_of_ne_one, LFunction_eq_LSeries, deriv_LFunction_eq_deriv_LSeries]⟩
```
