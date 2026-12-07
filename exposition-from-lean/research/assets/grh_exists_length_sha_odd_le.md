---
type: lemma
title: "A uniform integer bound for lengths of odd Tate-twisted Selmer submodules"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_stickelberger_bound, grh_exists_detecting_points_hom, grh_mem_selmer_module_iff, grh_exists_detecting_points_cocycles, grh_cyc_char_mod_surjective, grh_nsmul_component_eq_zero, grh_exists_detecting_points_component, lib_length_additive_submodule_quotient, grh_conj_mem_decomp_group_smul, grh_fin_place_is_place_over_place_over, grh_is_closed_embedding_galois_restrict, grh_is_complex_conj_cm_conj, grh_is_place_over_valuation_nat_cast_lt_one_iff, grh_length_le_of_detecting_points, grh_nsmul_quot_eq_zero]
uses_definitions: [grh_the_prime, grh_sha_odd, grh_sha_local_set, grh_conj_gal_2, grh_component_2, grh_is_stickelberger_bound, grh_cm_conj, grh_cyc_char, grh_inertia_above, grh_inertia_group, grh_is_place_over_2, grh_place_over, grh_places_dividing, grh_selmer_module, grh_dvr, grh_padic_integer_ring, grh_cyclo_field, grh_cyc_char_mod, grh_cyc_pow_dirichlet, grh_cyclo_gal_group]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "exists_length_shaOdd_le"
  module: "Lib.Cyclotomic.OddSha.OddShaBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Cyclotomic/OddSha/OddShaBound.lean"
  lines: "69-134"
  statement_hash: "e37c9aebbfcd"
  proof_hash: "f87ce7077f27"
---

## Statement

Let $`N,t\in\mathbb N`$, with $`N\ne0`$. Let $`\Omega=\overline{\mathbb Q}`$, and let $`E`$ be a CM number field equipped with an embedding $`\iota_E:E\to\Omega`$. Suppose that

```math
\iota_E(E)\subseteq\mathbb Q(\zeta_N),
```

where $`\zeta_N`$ is a primitive $`N`$th root of unity and $`\mathbb Q(\zeta_N)`$ is the fixed field of the kernel of the modular cyclotomic character $`G_{\mathbb Q}\to(\mathbb Z/N\mathbb Z)^\times`$. Write $`h_E=\#\mathrm{Cl}(\mathcal O_E)`$.

There exists $`X\in\mathbb N`$ such that

```math
X\ne0,\qquad X\le 2^{\,4(N+t+3)^{27}}h_E,
```

and the following holds simultaneously for every prime $`\ell`$ and every commutative ring $`O`$ with an $`\ell`$-adic integer ring structure: $`O`$ is a characteristic-zero discrete valuation ring equipped with a $`\mathbb Z_\ell`$-algebra structure, is finite and free as a $`\mathbb Z_\ell`$-module, and has finite quotients by nonzero ideals.

If $`O`$ contains a primitive $`m`$th root of unity and its group of $`m`$th roots of unity is cyclic, where

```math
m=\exp\bigl((\mathbb Z/N\mathbb Z)^\times\bigr),
```

then, for every $`e\in\mathbb N`$ with $`e<t`$ and every $`n\in\mathbb N`$,

```math
\mathrm{length}_O\bigl(Z^{1,-}(\ell,E,O,e,n)\bigr)\le v_O(X\cdot1_O).
```

Here length takes values in $`\mathbb N\cup\{\infty\}`$, and $`v_O`$ is the normalized additive discrete valuation, with $`v_O(0)=\infty`$. The notation $`Z^{1,-}`$ denotes exactly the cocycle submodule in [Definition A.215](../definitions/grh_sha_odd.md): intersect the indicated Tate-twisted Selmer module, with coefficients $`O/(\ell^n)`$ and ramification allowed only at places dividing $`\ell`$, with the submodule vanishing on the local subset $`\mathsf L_{\ell,e}`$, and, when $`e\ne0`$, with the kernel of $`x\mapsto x+x\circ\bigl(h\mapsto h^{\mathsf c}\bigr)`$, where $`h^{\mathsf c}`$ is the conjugate of $`h`$ by the chosen complex conjugation. For $`e=0`$ this last condition is absent. At a closure place above $`\ell`$, the set $`\mathsf L_{\ell,e}`$ imposes vanishing on inertia when $`e=0`$, and on decomposition-group elements with cyclotomic character $`1`$ when $`e\ne0`$. This statement concerns that submodule itself. It includes $`\ell=2`$, $`e=0`$, and $`n=0`$. When $`t=0`$, the length assertions are vacuous.

## Proof

Put $`y=N+t+3`$, so $`y\ge4`$. We first choose a Stickelberger bound $`a_e`$ for each positive integer $`e`$.

Fix $`e>0`$. Since $`N>0`$ and $`e>0`$, the hypotheses of the result [Existence of an explicit Stickelberger bound](grh_exists_is_stickelberger_bound.md) hold. It asserts the existence of a positive integer $`W\le 2^{(N+e+3)^6}`$ satisfying the predicate below. Its first clause uses truncated natural subtraction. Its second clause casts scalars into the coefficient ring and uses $`\lfloor ca/(Nm)\rfloor`$ for $`Nm>0`$.

By the [Stickelberger bound predicate](../definitions/grh_is_stickelberger_bound.md), $`\mathrm{is\,Stickelberger\,bound}(N,e,W)`$ means that both of the following hold.
- (1) For every prime $`\ell`$ there exists $`c\in\mathbb N`$ with $`c\equiv 1\pmod N`$ and $`\gcd(\ell,c)=1`$ such that $`(c^e\mathbin{\dot{-}}1)(c^{e+1}\mathbin{\dot{-}}1)\mid W`$ in $`\mathbb N`$, where $`\dot{-}`$ denotes truncated subtraction.
- (2) For every $`c\in\mathbb N`$ with $`c\equiv 1\pmod N`$, every characteristic-zero integral domain $`O`$ in the base universe of sets, and every $`O`$-valued Dirichlet character $`\psi`$ modulo $`N`$ with $`\psi([-1]_N)=-((-1_O)^e)`$, there exists $`w\in O`$ such that for every $`m\in\mathbb N`$ with $`m\ne0`$ and $`\gcd(m,c)=1`$, the following divisibility holds in $`O`$.

  $`\displaystyle \bar m\mid\left((\bar c^{\,e+1}-1_O)\bar W -2w\sum_{0\le a<Nm}\overline{q(ca,Nm)}\,\bar a^{\,e}\psi([a]_N)\right).`$

Here $`\bar n`$ is the natural-number cast into $`O`$, $`[a]_N`$ is the residue class modulo $`N`$, and $`q`$ is natural division, given by the floor quotient for a positive denominator and by $`0`$ for a zero denominator. The character is multiplicative, sends $`1`$ to $`1_O`$, and vanishes on nonunits.

We now construct the witness $`a_e`$.

**1. Bernoulli polynomials and integral shifts.**
Define the Bernoulli polynomials $`B_n(x)\in\mathbb Q[x]`$ ($`n\ge 0`$) by the formal power series

```math
\frac{t e^{xt}}{e^t-1}=\sum_{n=0}^{\infty}B_n(x)\frac{t^n}{n!}.
```

Expanding near $`t=0`$ gives $`B_0(x)=1`$ and $`B_1(x)=x-\tfrac{1}{2}`$. Differentiating with respect to $`x`$ gives $`B_n'(x)=nB_{n-1}(x)`$ for $`n\ge 1`$. Comparing coefficients in $`\frac{t(e^{(x+1)t}-e^{xt})}{e^t-1}=te^{xt}`$ gives $`B_n(x+1)-B_n(x)=nx^{n-1}`$ for $`n\ge 1`$. In particular, $`B_n(1)=B_n(0)`$ for $`n\ge 2`$.

Replace $`t`$ by $`-t`$ with $`x`$ fixed. Multiplying the numerator and denominator of the resulting expression by $`-e^t`$ gives

```math
\begin{aligned}
\sum_{n=0}^{\infty}(-1)^n B_n(x)\frac{t^n}{n!}&=\frac{(-t)e^{-xt}}{e^{-t}-1}\\
&=\frac{te^{(1-x)t}}{e^t-1}
=\sum_{n=0}^{\infty}B_n(1-x)\frac{t^n}{n!}.
\end{aligned}
```

Comparing coefficients gives $`B_n(1-x)=(-1)^nB_n(x)`$ for all $`n\ge 0`$. If $`n\ge 3`$ is odd, then $`B_n(1)=-B_n(0)`$ and $`B_n(1)=B_n(0)`$, so both values are zero.

Multiplying the defining series by $`\frac{e^t-1}{t}=\sum_{m=0}^{\infty}\frac{t^m}{(m+1)!}`$ gives $`e^{xt}=\bigl(\sum_{m\ge 0}\frac{t^m}{(m+1)!}\bigr)\bigl(\sum_{k\ge 0}B_k(x)\frac{t^k}{k!}\bigr)`$. Comparing coefficients of $`t^n`$ and multiplying by $`(n+1)!`$ gives $`\sum_{k=0}^n\binom{n+1}{k}B_k(x)=(n+1)x^n`$, so

```math
B_n(x)=x^n-\frac{1}{n+1}\sum_{k=0}^{n-1}\binom{n+1}{k}B_k(x) \qquad (n\ge 1).
```

We verify by induction on $`n\ge 0`$ that $`P_n(x):=(n+1)!N^n B_n(x/N)\in\mathbb Z[x]`$. For $`n=0`$, $`P_0(x)=1\in\mathbb Z[x]`$. For $`n\ge 1`$, replacing $`x`$ by $`x/N`$ and multiplying by $`(n+1)!N^n`$ gives

```math
P_n(x)=(n+1)!x^n-\sum_{k=0}^{n-1}\frac{n!}{(k+1)!}\binom{n+1}{k}N^{n-k}P_k(x).
```

For each $`0\le k\le n-1`$ we have $`k+1\le n`$, so $`\frac{n!}{(k+1)!}\in\mathbb Z`$, and by induction $`P_n\in\mathbb Z[x]`$.

Set $`r:=e+1\ge 2`$, $`D:=(e+3)!(e+2)N`$, $`P:=P_{e+2}\in\mathbb Z[x]`$, and $`b:=P'\in\mathbb Z[x]`$. In $`\mathbb Q[x]`$ (and hence over $`\mathbb R`$ and $`\mathbb C`$),

```math
b(x)=D N^e B_r(x/N), \qquad P(x+N)-P(x)=D x^r.
```

Because $`\mathbb Z[x]\hookrightarrow\mathbb Q[x]`$ is injective, $`P(x+N)-P(x)=D x^r`$ holds as an identity in $`\mathbb Z[x]`$.

**2. Fourier expansion of $`B_r(x)`$ ($`r\ge 2`$).**
Let $`\overline B_r(x):=B_r(x-\lfloor x\rfloor)`$ on $`\mathbb R`$. Since $`B_r(1)=B_r(0)`$ for $`r\ge 2`$, $`\overline B_r`$ is continuous and $`1`$-periodic on $`\mathbb R`$, and agrees with $`B_r`$ on $`[0,1]`$. Its $`0`$th Fourier coefficient is $`\int_0^1 B_r(x)\,dx=\frac{1}{r+1}(B_{r+1}(1)-B_{r+1}(0))=0`$. For $`k\in\mathbb Z\setminus\{0\}`$, integration by parts gives $`\int_0^1 B_1(x)e^{-2\pi i kx}\,dx=-\frac{1}{2\pi i k}`$, and for $`n\ge 2`$ (using $`B_n(1)=B_n(0)`$),

```math
\int_0^1 B_n(x)e^{-2\pi i kx}\,dx=\frac{n}{2\pi i k}\int_0^1 B_{n-1}(x)e^{-2\pi i kx}\,dx.
```

By induction on $`r\ge 2`$, the $`k`$th Fourier coefficient of $`\overline B_r`$ is $`c_k=-\frac{r!}{(2\pi i k)^r}`$ for $`k\ne 0`$. Since $`r\ge 2`$, $`\sum_{k\ne 0}|c_k|<\infty`$, so the Fourier series converges uniformly on $`\mathbb R`$ to a continuous $`1`$-periodic function having the same Fourier coefficients as $`\overline B_r`$. By uniqueness of Fourier series for continuous $`1`$-periodic functions,

```math
B_r(x)=-\frac{r!}{(2\pi i)^r}\sum_{k\in\mathbb Z\setminus\{0\}}\frac{e^{2\pi i kx}}{k^r} \qquad (x\in[0,1]).
```

**3. Nonvanishing of $`\det T`$.**
Let $`G:=(\mathbb Z/N\mathbb Z)^\times`$, $`h:=|G|=\varphi(N)\ge 1`$, and for $`t\in G`$ let $`\bar t\in\{0,\ldots,N-1\}`$ be its least nonnegative residue representative. Define $`g:G\to\mathbb Z`$ and $`T\in M_{G\times G}(\mathbb Z)`$ by

```math
g(t):=2b(\bar t)+(-1)^e\mathbf 1_{t=1}+\mathbf 1_{t=-1}, \qquad T_{s,t}:=g(ts^{-1}) \quad (s,t\in G).
```

For any commutative ring $`R`$ and any $`R`$-valued Dirichlet character $`\chi`$ modulo $`N`$, let $`T_R\in M_{G\times G}(R)`$ be the image of $`T`$ and define $`v_\chi\in R^G`$ by $`v_\chi(s):=\chi(s)`$. For each $`s\in G`$, substituting $`t=su`$ ($`u\in G`$) yields $`(T_R v_\chi)(s)=\sum_{u\in G}g(u)\chi(su)=\lambda_\chi v_\chi(s)`$, so $`T_R v_\chi=\lambda_\chi v_\chi`$ with

```math
\lambda_\chi:=\sum_{u\in G}\chi(u)g(u)=2\sum_{a=0}^{N-1}\chi([a]_N)b(a)+(-1_R)^e+\chi([-1]_N),
```

where the sum extends over $`0\le a<N`$ because $`\chi`$ vanishes on nonunits.

Specialize to $`R=\mathbb C`$ and let $`\chi`$ be any complex character of $`G`$, extended by $`0`$ on nonunits and writing $`\chi(a):=\chi([a]_N)`$. Since $`\chi(-1)^2=1`$, either $`\chi(-1)=(-1)^e`$ or $`\chi(-1)=-(-1)^e`$.

**Case $`\chi(-1)=(-1)^e`$.** Here $`(-1)^e+\chi(-1)=2(-1)^e\ne 0`$. Moreover $`\sum_{u\in G}\chi(u)B_r(\bar u/N)=0`$.

If $`N=1`$, then $`G=\{1\}`$, $`\bar 1=0`$, $`(-1)^e=\chi(-1)=1`$ makes $`r=e+1\ge 3`$ odd, so $`B_r(0)=0`$. If $`N>1`$, then $`1\le\bar u\le N-1`$ and $`\overline{-u}=N-\bar u`$ for all $`u\in G`$, so reindexing $`u\mapsto -u`$ and using $`B_r(1-x)=(-1)^r B_r(x)=-(-1)^e B_r(x)`$ negates the sum. Hence $`\lambda_\chi=2(-1)^e\ne 0`$.

**Case $`\chi(-1)=-(-1)^e=(-1)^r`$.** Here $`(-1)^e+\chi(-1)=0`$, so $`\lambda_\chi=2DN^e\sum_{a=0}^{N-1}\chi(a)B_r(a/N)`$.

Let $`f\mid N`$ ($`f\ge 1`$) be the least positive divisor of $`N`$ such that $`\chi`$ is trivial on $`\ker\bigl((\mathbb Z/N\mathbb Z)^\times\to(\mathbb Z/f\mathbb Z)^\times\bigr)`$. By the Chinese Remainder Theorem, $`(\mathbb Z/N\mathbb Z)^\times\to(\mathbb Z/d\mathbb Z)^\times`$ is surjective for every $`d\mid N`$, so $`\chi`$ is induced by a primitive Dirichlet character $`\chi^*`$ modulo $`f`$ (not factoring through any proper divisor $`d\mid f`$), satisfying $`\chi^*(-1)=\chi(-1)=(-1)^r`$. Let $`Q:=\prod_{p\mid N,\,p\nmid f}p`$.

For all $`a\in\mathbb Z`$, the lift convention gives $`\chi(a)=\chi^*(a)\prod_{p\mid Q}(1-\mathbf 1_{p\mid a})=\chi^*(a)\sum_{d\mid Q,\,d\mid a}\mu(d)`$, by expanding the finite product, where $`\mu(d)=(-1)^{\#\{p:p\mid d\}}`$ for the squarefree divisors of $`Q`$. Writing $`a=db`$ ($`0\le b<N/d`$) and $`q_d:=N/(fd)`$, and substituting the Fourier expansion of $`B_r(b/(fq_d))`$ (valid as $`0\le b/(fq_d)<1`$ and $`\sum_{k\ne 0}|k|^{-r}<\infty`$), we obtain

```math
\begin{aligned}
&\sum_{a=0}^{N-1}\chi(a)B_r\!\left(\frac{a}{N}\right)\\
&\quad=\sum_{d\mid Q}\mu(d)\chi^*(d)\left(-\frac{r!}{(2\pi i)^r}\sum_{k\in\mathbb Z\setminus\{0\}}\frac{1}{k^r}\sum_{b=0}^{fq_d-1}\chi^*(b)e^{2\pi i kb/(fq_d)}\right).
\end{aligned}
```

Writing $`b=u+fj`$ ($`0\le u<f`$, $`0\le j<q_d`$), the geometric sum $`\sum_{j=0}^{q_d-1}e^{2\pi i kj/q_d}`$ equals $`q_d`$ when $`q_d\mid k`$ and $`0`$ otherwise. Setting $`k=q_d m`$ ($`m\in\mathbb Z\setminus\{0\}`$) reduces the inner sum to $`q_d\sum_{u=0}^{f-1}\chi^*(u)e^{2\pi i mu/f}`$.

Let $`\tau(\chi^*):=\sum_{u=0}^{f-1}\chi^*(u)e^{2\pi i u/f}`$. For every $`m\in\mathbb Z`$, we have $`\sum_{u=0}^{f-1}\chi^*(u)e^{2\pi i mu/f}=\overline{\chi^*(m)}\tau(\chi^*)`$. This holds for $`f=1`$ or $`\gcd(m,f)=1`$ (via $`u\mapsto m^{-1}u\bmod f`$).

If $`g_m=\gcd(m,f)>1`$, primitivity of $`\chi^*`$ gives $`c\in(\mathbb Z/f\mathbb Z)^\times`$ with $`c\equiv 1\pmod{f/g_m}`$ and $`\chi^*(c)\ne 1`$, and reindexing $`u\mapsto cu\bmod f`$ multiplies the sum by $`\chi^*(c)`$ without changing it, forcing it to vanish.

Summing $`|\sum_{u=0}^{f-1}\chi^*(u)e^{2\pi i mu/f}|^2`$ over $`0\le m<f`$ and using $`\sum_{m=0}^{f-1}e^{2\pi i m(u-v)/f}=f\mathbf 1_{u=v}`$ yields $`\varphi(f)|\tau(\chi^*)|^2=f\varphi(f)`$, so $`|\tau(\chi^*)|=\sqrt{f}\ne 0`$. Hence

```math
\begin{aligned}
\sum_{a=0}^{N-1}\chi(a)B_r\!\left(\frac{a}{N}\right)&=\left(\frac{N}{f}\right)^{1-r}\left(\prod_{\substack{p\mid N \\ p\nmid f}}\bigl(1-\chi^*(p)p^{r-1}\bigr)\right)\\
&\qquad{}\times\left(-\frac{r!\,\tau(\chi^*)}{(2\pi i)^r}\sum_{m\in\mathbb Z\setminus\{0\}}\frac{\overline{\chi^*(m)}}{m^r}\right).
\end{aligned}
```

Each Euler factor $`1-\chi^*(p)p^{r-1}`$ is nonzero since $`|\chi^*(p)p^{r-1}|=p^{r-1}\ge 2>1`$. Using $`\overline{\chi^*(-1)}=(-1)^r`$ to pair $`m`$ and $`-m`$ ($`m\ge 1`$) gives $`\sum_{m\ne 0}\overline{\chi^*(m)}m^{-r}=2\sum_{m=1}^\infty\overline{\chi^*(m)}m^{-r}`$, and

```math
\begin{aligned}
&\left|\sum_{m=1}^{\infty}\frac{\overline{\chi^*(m)}}{m^r}\right|\ge 1-\sum_{m=2}^{\infty}\frac{1}{m^r}\ge 1-\frac{1}{4}-\sum_{m=3}^{\infty}\frac{1}{m(m-1)}\\
&\quad=\frac{3}{4}-\frac{1}{2}=\frac{1}{4}>0.
\end{aligned}
```

Thus $`\lambda_\chi\ne 0`$.

Therefore $`\lambda_\chi\ne 0`$ for every character $`\chi`$ of $`G`$.

A decomposition of $`G`$ into cyclic factors gives $`|G|`$ complex characters by choosing roots of unity on their generators. For any $`u\ne 1`$ a faithful character on a cyclic factor on which $`u`$ is nontrivial gives a character $`\eta`$ with $`\eta(u)\ne 1`$. Multiplication by $`\eta`$ permutes all characters, so their value sum at $`u`$ is zero. At $`1`$ it is $`|G|`$. Consequently $`\sum_{\chi}\chi(a^{-1})v_\chi=|G|\mathbf 1_{\{a\}}`$ for each $`a\in G`$, so $`\mathbb C^G`$ is spanned by eigenvectors of $`T_{\mathbb C}`$ with nonzero eigenvalues. Hence $`T_{\mathbb C}`$ is invertible and $`\delta:=\det T\in\mathbb Z\setminus\{0\}`$.

**4. Construction of $`a_e`$ and verification of $`\mathrm{is\,Stickelberger\,bound}(N,e,a_e)`$.**
Set $`c_1:=1+N`$, $`c_2:=1+2N`$, $`A_i:=(c_i^e-1)(c_i^{e+1}-1)`$ ($`i=1,2`$), and

```math
a_e:=A_1 A_2 |\delta|.
```

Since $`N,e\ge 1`$, we have $`c_2>c_1\ge 2`$, $`A_1,A_2\ge 1`$, and $`|\delta|\ge 1`$, so $`a_e`$ is a positive integer.

**First condition.** Given a prime $`\ell\in\mathbb N`$, choose $`c:=c_1`$ if $`\ell\nmid c_1`$, and $`c:=c_2=2c_1-1`$ if $`\ell\mid c_1`$. In the latter case any common divisor of $`\ell`$ and $`c_2`$ divides both $`c_1`$ and $`2c_1-1`$, hence divides $`1`$. Thus in both cases $`c\equiv 1\pmod N`$, $`\gcd(\ell,c)=1`$, $`c\ge 2`$ (so truncated subtraction equals ordinary subtraction), and $`(c^e\mathbin{\dot{-}}1)(c^{e+1}\mathbin{\dot{-}}1)=A_i\mid a_e`$. This proves clause (1) with $`W=a_e`$.

**Second condition.** Fix $`c\in\mathbb N`$ with $`c\equiv 1\pmod N`$, a characteristic-zero integral domain $`O`$ (in the base universe of sets), and an $`O`$-valued Dirichlet character $`\psi`$ modulo $`N`$ with $`\psi([-1]_N)=-((-1_O)^e)`$. Let $`\iota:\mathbb Z\to O`$ be the canonical ring homomorphism (so $`\iota(n)=\bar n`$ for $`n\in\mathbb N`$).

Because $`(-1_O)^e+\psi([-1]_N)=0`$, we have $`\lambda_\psi=2\sum_{t=0}^{N-1}\psi([t]_N)\iota(b(t))`$ in $`O`$.

Applying the adjugate identity $`\mathrm{adj}(T_O)T_O=(\det T_O)I=\iota(\delta)I`$ to $`T_O v_\psi=\lambda_\psi v_\psi`$ and evaluating at $`1\in G`$ (where $`v_\psi(1)=1_O`$) yields $`\iota(\delta)=\lambda_\psi\bigl(\mathrm{adj}(T_O)v_\psi\bigr)(1)`$. Put

```math
\begin{aligned}
&u:=\iota\bigl(A_1 A_2\mathrm{sgn}(\delta)\bigr)\bigl(\mathrm{adj}(T_O)v_\psi\bigr)(1)\in O,\\
&\quad w:=u\,\iota(Drc^e)\in O.
\end{aligned}
```

Then $`w`$ does not depend on $`m`$, and $`u\lambda_\psi=\iota(A_1 A_2|\delta|)=\bar a_e`$ in $`O`$.

Now fix $`m\in\mathbb N`$ with $`m\ne 0`$ and $`\gcd(m,c)=1`$, and set $`f:=Nm\ge 1`$ (so $`q(ca,Nm)=\lfloor ca/f\rfloor`$). Define the following sums in $`O`$.

```math
\begin{aligned}
&S:=\sum_{a=0}^{f-1}\psi([a]_N)\bar a^{\,r},\\
&\quad F:=\sum_{a=0}^{f-1}\overline{\left\lfloor\frac{ca}{f}\right\rfloor}\,\bar a^{\,e}\psi([a]_N).
\end{aligned}
```

Expanding $`P(t+f)=P(t)+fb(t)+f^2 Q_t`$ with $`Q_t\in\mathbb Z`$ (from the binomial expansion of each monomial) and setting $`\mathcal E:=\sum_{t=0}^{N-1}\psi([t]_N)\iota(Q_t)`$, we split $`\sum_{a=0}^{N+f-1}\psi([a]_N)\iota(P(a))`$ after its first $`N`$ terms or its first $`f`$ terms. Since $`N`$ and $`f=Nm`$ are periods of $`a\mapsto\psi([a]_N)`$,

```math
\begin{aligned}
&\sum_{t=0}^{N-1}\psi([t]_N)\iota(P(t))+\sum_{a=0}^{f-1}\psi([a]_N)\iota(P(a+N))\\
&\quad=\sum_{a=0}^{f-1}\psi([a]_N)\iota(P(a))+\sum_{t=0}^{N-1}\psi([t]_N)\iota(P(t+f)).
\end{aligned}
```

Using $`P(a+N)-P(a)=Da^r`$ and $`P(t+f)-P(t)=fb(t)+f^2 Q_t`$, then multiplying by $`2u`$ and using $`2u\sum_{t=0}^{N-1}\psi([t]_N)\iota(b(t))=u\lambda_\psi=\bar a_e`$, gives

```math
\begin{aligned}
&\bar D S=\bar f\sum_{t=0}^{N-1}\psi([t]_N)\iota(b(t))+\bar f^{\,2}\mathcal E,\\
&\quad 2u\bar D S=\bar f\bar a_e+2u\bar f^{\,2}\mathcal E.
\end{aligned}
```

For the twisted Voronoi congruence, $`c\equiv 1\pmod N`$ implies $`\gcd(c,N)=1`$, which together with $`\gcd(m,c)=1`$ gives $`\gcd(c,f)=1`$. Writing $`ca=fq_a+r_a`$ with $`q_a=\lfloor ca/f\rfloor`$ and $`0\le r_a<f`$, multiplication by $`c`$ permutes $`\mathbb Z/f\mathbb Z`$, so $`a\mapsto r_a`$ permutes $`\{0,\ldots,f-1\}`$.

Since $`N\mid f`$ and $`c\equiv 1\pmod N`$, we have $`r_a\equiv ca\equiv a\pmod N`$, hence $`\psi([r_a]_N)=\psi([a]_N)`$. Reindexing $`S`$ along $`a\mapsto r_a`$ and expanding $`\bar r_a^{\,r}=(\bar c\bar a-\bar f\bar q_a)^r=\bar c^{\,r}\bar a^{\,r}-\bar r\bar c^{\,e}\bar f\bar q_a\bar a^{\,e}+\bar f^{\,2}A_a`$ in $`O`$ (with $`A_a\in O`$, as $`r=e+1\ge 2`$) yields

```math
(\bar c^{\,r}-1_O)S-\bar r\bar c^{\,e}\bar f F=\bar f^{\,2}v, \qquad v:=-\sum_{a=0}^{f-1}\psi([a]_N)A_a\in O.
```

Multiplying by $`2u\bar D`$ and substituting $`2u\bar D S=\bar f\bar a_e+2u\bar f^{\,2}\mathcal E`$ and $`w=u\,\iota(Drc^e)`$ produces

```math
\begin{aligned}
&\bar f\bigl((\bar c^{\,e+1}-1_O)\bar a_e-2wF\bigr)\\
&\quad=2u\bar f^{\,2}\bigl(\bar D v-(\bar c^{\,e+1}-1_O)\mathcal E\bigr).
\end{aligned}
```

Because $`O`$ has characteristic zero and $`f\ge 1`$, $`\bar f\ne 0_O`$. Cancelling $`\bar f`$ in the integral domain $`O`$ yields

```math
(\bar c^{\,e+1}-1_O)\bar a_e-2wF
=\bar m\,\bigl[2u\bar N\bigl(\bar Dv-(\bar c^{\,e+1}-1_O)\mathcal E\bigr)\bigr].
```

Here $`F`$ is the sum in clause (2) because $`f=Nm>0`$ and $`q(ca,Nm)=\lfloor ca/f\rfloor`$ before casting to $`O`$. The witness $`w`$ was fixed for $`c,O,\psi`$ before taking an arbitrary admissible $`m`$. This proves clause (2) with $`W=a_e`$ and hence $`\mathrm{is\,Stickelberger\,bound}(N,e,a_e)`$.

**5. Explicit upper bound $`a_e\le 2^{(N+e+3)^6}`$.**
Put $`M:=DN^e r!=(e+3)!(e+2)N^{e+1}(e+1)!\ge 1`$. For $`0\le x\le 1`$ and $`r\ge 2`$, the Fourier expansion of $`B_r`$, together with $`\sum_{k=1}^\infty k^{-r}\le 1+\sum_{k=2}^\infty\frac{1}{k(k-1)}=2`$ and $`\pi>2`$, gives

```math
|B_r(x)|\le\frac{2r!}{(2\pi)^r}\sum_{k=1}^{\infty}k^{-r}\le\frac{4r!}{(2\pi)^r}<17r!.
```

Hence $`|b(t)|<17M`$ for $`0\le t<N`$, so every entry of $`T`$ satisfies $`|T_{s,t}|\le 34M+2\le 64M`$. The Leibniz determinant formula gives $`|\delta|=|\det T|\le h!(64M)^h`$.

Set $`H:=N+e+3\ge 5`$. Then $`h=\varphi(N)\le N<H`$, $`c_1,c_2\le 2H`$, $`A_1 A_2\le(2H)^{4e+2}`$, $`h!\le H^h`$, and $`M\le H^{(e+3)+1+(e+1)+(e+1)}=H^{3e+6}`$. Combining these estimates and using $`H\le 2^H`$, $`4e+2\le 4H`$, $`3e+7\le 3H`$, and $`h\le H`$, we get

```math
a_e=A_1 A_2|\delta|\le 2^{4e+2+6h}H^{4e+2+(3e+7)h}\le 2^{10H+4H^2+3H^3}.
```

Since $`H\ge 5`$, we have $`10H\le 2H^2`$ and $`6H^2\le 2H^3`$, so $`10H+4H^2+3H^3\le 5H^3\le H^4\le H^6`$. Thus $`a_e\le 2^{H^6}=2^{(N+e+3)^6}`$.

This gives the required positive integer $`a_e`$ for each positive integer $`e`$.

With these choices, define

```math
Y_e=4\varphi(N)(4a_e^2),\qquad P=\prod_{0<e<t}Y_e,\qquad X=P^{y^{20}}h_E.
```

The product is $`1`$ if its indexing set is empty. Since $`N>0`$, its totient is positive. All the $`a_e`$ and $`h_E`$ are positive. Hence $`X\ne0`$.

For $`0<e<t`$, we have $`N+e+3\le y`$ and therefore $`a_e\le2^{y^6}`$. Moreover, $`\varphi(N)\le N\le y`$. The elementary inequalities $`y\le2^y`$ and $`y+4\le2y^6`$ give $`16y\le2^{2y^6}`$. Consequently

```math
Y_e=16\varphi(N)a_e^2\le2^{4y^6}.
```

There are at most $`y`$ integers in the product. Thus

```math
P\le2^{4y^7},\qquad X\le2^{4y^{27}}h_E.
```

This also proves the estimate when the product is empty.

Fix a prime $`\ell`$ and a ring $`O`$ satisfying the stated coefficient-ring and roots-of-unity hypotheses. Fix $`e<t`$ and $`n\in\mathbb N`$. Write $`S=Z^{1,-}(\ell,E,O,e,n)`$ and $`v=v_O`$. Identify the single-coordinate coefficient module with $`B=O/(\ell^n)`$ by evaluation at its unique coordinate. Suppose that finitely many points $`(q_i)_{i\in I}`$ detect $`S`$ and that for each $`i\in I`$ there is a natural number $`d_i`$ such that $`d_i x(q_i)=0`$ for all $`x\in S`$. The evaluation map $`x\mapsto(x(q_i))_{i\in I}`$ is then an injective $`O`$-linear map into the kernel of $`D=\mathrm{diag}(d_i)`$ on $`B^I`$. This kernel is $`\bigoplus_{i\in I}B[d_i]`$, where $`B[d_i]=\{u\in B:d_i u=0\}`$.

Choose a uniformizer $`\pi`$ of $`O`$ and put $`\alpha=v(\ell^n)`$ and $`\beta_i=\min\{\alpha,v(d_i)\}`$. Since $`\ell^n`$ is nonzero in $`O`$, we have $`B=O/\pi^\alpha O`$. A lift $`u\in O`$ represents an element of $`B[d_i]`$ exactly when $`d_i u\in\pi^\alpha O`$, equivalently when $`u\in\pi^{\alpha-\beta_i}O`$. Thus $`B[d_i]=\pi^{\alpha-\beta_i}O/\pi^\alpha O`$ has length $`\beta_i`$, since its filtration by powers of $`\pi`$ has $`\beta_i`$ successive quotients isomorphic to $`O/\pi O`$. By additivity of length for the evaluation image in the kernel and for the finite direct sum [Eisenbud, *Commutative Algebra: with a View Toward Algebraic Geometry*, cf. §2.4, Theorem 2.13(a), p. 72], we obtain

```math
\mathrm{length}_O S\le\sum_{i\in I}\beta_i\le\sum_{i\in I}v(d_i)=v(\det D)=v\!\left(\prod_{i\in I}d_i\right).
```

First suppose $`e=0`$. By the result “Selmer module membership via the cocycle identity, ramification, local relations, and local constancy”, elements of $`S`$ are locally constant additive homomorphisms on $`G_E=\mathrm{Gal}(\Omega/E)`$. For every finite place $`v`$ of $`E`$, the chosen valuation subring $`A_v`$ lies over $`v`$, and $`v_{A_v}(\ell)<1`$ exactly when the prime ideal of $`v`$ contains $`\ell`$ (see “The chosen valuation subring of the algebraic closure lies over the given finite place” and “Valuation below one for natural numbers in the algebraic closure and membership in the prime ideal of the underlying finite place”). At places away from $`\ell`$, the Selmer condition gives vanishing on the inertia of $`A_v`$. At places above $`\ell`$, vanishing on the same inertia follows from the condition on $`\mathsf L_{\ell,0}`$ in [Definition A.215](../definitions/grh_sha_odd.md). Since $`E`$ is CM, it is totally complex. The group $`G_E`$ with its Krull topology is the profinite Galois group of $`\Omega/E`$. Apply the lemma “Finite detecting points for locally constant Galois homomorphisms” to $`G_E`$ with the empty set of places and exponent parameter $`0`$. The idelic subgroup is the full finite idele group, so its index is $`1`$, and the scalar condition $`0x=0`$ holds. The lemma supplies detecting points $`q_i`$ and integers $`d_i\ge2`$ such that

```math
\prod_i d_i\mid h_E,\qquad d_i x(q_i)=0\quad(x\in S).
```

By construction $`h_E\mid X`$. Divisibility is preserved by the map into $`O`$, and $`v`$ is monotone under divisibility in $`O`$ because it is nonnegative on $`O`$. The evaluation bound therefore gives

```math
\mathrm{length}_O S
\le v\!\left(\prod_i d_i\right)
\le v(h_E)
\le v(X).
```

This proves the case $`e=0`$.

Now suppose $`e>0`$. Set $`a=a_e`$, $`A=4a^2`$, $`Y=4\varphi(N)A`$, and $`H=G_E`$. Let $`G=G_{\mathbb Q}`$, let $`c`$ be the chosen complex conjugation, and let $`K=\mathrm{Gal}_{\mathrm{cyc}}(N)=\mathrm{Gal}(\Omega/\mathbb Q(\zeta_N))=\ker\chi_N`$, where $`\chi_N`$ is the modular cyclotomic character. By the result “Closed embedding and index of the subgroup fixing the intermediate field”, view $`H`$ as the closed subgroup of $`G`$ fixing $`\iota_E(E)`$. The embedding hypothesis gives $`K\subseteq H`$. Since $`G/K`$ is abelian, the subgroup $`H`$ containing $`K`$ is normal in $`G`$. Thus conjugation by $`c`$ preserves $`H`$ and induces $`h\mapsto chc`$ on $`H`$.

Let $`\chi_\ell:G\to\mathbb Z_\ell^\times`$ be the $`\ell`$-adic cyclotomic character and let $`\rho:G\to O^\times`$ be its $`e`$th power composed with the coefficient map. Suppressing the unique coefficient coordinate, the Tate-twisted cocycle identity is

```math
x(hk)=x(h)+\rho(h)^{-1}x(k)\qquad(h,k\in H).
```

Fix $`x\in S`$. The oddness condition is $`x(chc)=-x(h)`$. Also every coefficient, and hence every such function, is annihilated by $`\ell^n`$ (see “Annihilation of a principal ideal quotient by a natural power”).

Write $`U=(\mathbb Z/N\mathbb Z)^\times`$. Surjectivity of the modular cyclotomic character (“Surjectivity of the cyclotomic character modulo $`N`$ over the rationals”) gives representatives $`s_u\in G`$ with modular cyclotomic character $`u`$. Normalize them so that $`s_1=1`$, by dividing all representatives by the representative of $`1`$. For $`\sigma,g\in G`$, put

```math
b(\sigma,g)=\sigma(cgcg^{-1})\sigma^{-1}\in K\subseteq H.
```

This element belongs to $`K`$ because the modular cyclotomic character has abelian image and $`c^2=1`$. Its $`\ell`$-adic cyclotomic character is also $`1`$. Accordingly, whenever $`b(\sigma,g)k=w`$ in $`H`$, the cocycle identity gives

```math
x(b(\sigma,g))=x(w)-x(k). \qquad\textup{(1)}
```

This is the identity for the difference of the two cocycle values.

For each $`O`$-valued Dirichlet character $`\psi`$ modulo $`N`$, define

```math
\theta_\psi=\rho\,(\psi\circ\chi_N),\qquad
z_\psi(g)=\sum_{u\in U}\theta_\psi(s_u)x(b(s_u,g)),
```

where $`\chi_N`$ denotes the modular cyclotomic character. Thus $`\theta_\psi`$ is the product of the cyclotomic character power and the Dirichlet character (see the definition “Product of a cyclotomic character power and a Dirichlet character”).

We verify that $`z_\psi`$ belongs to the component $`Z^1_{\psi,e,n}`$ in the definition “Locally constant cyclotomic–Dirichlet cocycles with prescribed vanishing”. If $`w=k\sigma`$ with $`k\in K`$, then $`b(w,g)=k b(\sigma,g)k^{-1}`$. Applying the cocycle identity and using $`\rho(b(\sigma,g))=1`$ gives

```math
x(b(w,g))=\rho(k)^{-1}x(b(\sigma,g)).
```

Since $`\theta_\psi(k)=\rho(k)`$, the expression $`\theta_\psi(\sigma)x(b(\sigma,g))`$ depends only on the modular cyclotomic image of $`\sigma`$. Furthermore,

```math
b(\sigma,gk)=b(\sigma,g)b(\sigma g,k).
```

Applying the cocycle identity to this product, then reindexing $`U`$ by multiplication by $`\chi_N(g)`$, proves

```math
z_\psi(gk)=z_\psi(g)+\theta_\psi(g)^{-1}z_\psi(k).
```

For each fixed $`s_u`$, the map $`g\mapsto b(s_u,g)`$ is continuous into $`H`$ by continuity of group operations and the closed embedding. Composing with the locally constant function $`x`$ and multiplying by the fixed scalar $`\theta_\psi(s_u)`$ gives a locally constant summand, so $`z_\psi`$ is locally constant.

The cocycle identity gives $`x(1)=0`$. Since $`b(\sigma,c)=1`$ for every $`\sigma`$, we have $`z_\psi(c)=0`$. For $`g\in K`$ and each of $`\tau=\sigma,\sigma c`$, normality of $`K`$ puts $`g_\tau=\tau g\tau^{-1}`$ in $`K\subseteq H`$. If $`g`$ stabilizes a valuation subring $`V`$ of $`\Omega`$, then $`g_\tau`$ stabilizes $`V_\tau=\tau V`$, since $`g_\tau(\tau V)=\tau g(V)`$. The isomorphism $`\tau:V\to V_\tau`$ sends $`\mathfrak m_V`$ onto $`\mathfrak m_{V_\tau}`$.

Suppose first that $`g`$ is in the inertia group in $`G`$ of $`V`$ over a rational prime $`p\ne\ell`$. The isomorphism on residue fields given by $`\bar\tau([v])=[\tau v]`$ transports the action of $`g`$ to that of $`g_\tau`$. Indeed, $`g_\tau(\tau v)=\tau g(v)`$, so the action of $`g_\tau`$ on $`V_\tau/\mathfrak m_{V_\tau}`$ is $`\bar\tau\circ\bar g\circ\bar\tau^{-1}=\mathrm{id}`$. The inertia criterion of [Definition A.206](../definitions/grh_inertia_group.md) therefore puts $`g_\tau`$ in the inertia group of $`V_\tau`$ in $`H`$. Since $`\tau`$ fixes $`\mathbb Q`$ and transports maximal ideals, we have $`\mathfrak m_{V_\tau}\cap\mathbb Z=\mathfrak m_V\cap\mathbb Z=p\mathbb Z`$. The valuation ring $`V_\tau`$ contains the embedded $`\mathcal O_E`$, since it contains $`\mathbb Z`$ and is integrally closed in $`\Omega`$. Hence $`\mathfrak p_\tau=\mathfrak m_{V_\tau}\cap\iota_E(\mathcal O_E)`$ corresponds to a prime ideal of $`\mathcal O_E`$ containing $`p`$ and omitting $`\ell`$. It is a nonzero prime because it contains $`p`$, so it defines a finite place of $`E`$ away from $`\ell`$. For each $`u\in\mathcal O_E`$, the multiplicative valuation of $`\iota_E(u)`$ is below $`1`$ exactly when $`\iota_E(u)\in\mathfrak m_{V_\tau}`$, which by contraction means $`\iota_E(u)\in\mathfrak p_\tau`$. Thus $`V_\tau`$ lies over that place by [Definition A.204](../definitions/grh_is_place_over_2.md). The Selmer condition in [Definition A.215](../definitions/grh_sha_odd.md) then gives $`x(g_\tau)=0`$ for both choices of $`\tau`$.

Suppose instead that $`g`$ lies in the local set at $`\ell`$ in the definition “Locally constant cyclotomic–Dirichlet cocycles with prescribed vanishing”. Then $`g`$ stabilizes a valuation subring $`V`$ with $`\ell\in\mathfrak m_V`$ and satisfies $`\chi_\ell(g)=1`$. Each $`g_\tau\in H`$ stabilizes $`V_\tau`$, with $`\ell\in\mathfrak m_{V_\tau}`$ since $`\tau(\ell)=\ell`$. Also $`\chi_\ell(g_\tau)=\chi_\ell(g)=1`$ by commutativity of $`\mathbb Z_\ell^\times`$. Hence each $`g_\tau`$ belongs to $`\mathsf L_{\ell,e}`$ for $`H`$, and $`x(g_\tau)=0`$ by the local condition in [Definition A.215](../definitions/grh_sha_odd.md).

In either case, since

```math
b(\sigma,g)(\sigma g\sigma^{-1})=(\sigma c)g(\sigma c)^{-1},
```

identity (1) gives $`x(b(\sigma,g))=0`$. Together with the cocycle identity, local constancy and vanishing at $`c`$, this gives $`z_\psi\in Z^1_{\psi,e,n}`$.

The transformation also has the following detection property:

```math
\bigl[z_\psi=0\text{ whenever }\theta_\psi(c)=-1\bigr]
\quad\Longrightarrow\quad4\varphi(N)x=0. \qquad\textup{(2)}
```

Indeed, $`c^2=1`$ implies $`\theta_\psi(c)^2=1`$, so the domain $`O`$ has $`\theta_\psi(c)=1`$ or $`-1`$. The cocycle identity and $`z_\psi(c)=0`$ imply

```math
z_\psi(cgc)=\theta_\psi(c)^{-1}z_\psi(g).
```

Under the premise of (2), the two sides $`z_\psi(cgc)`$ and $`z_\psi(g)`$ are therefore equal for every $`\psi`$. To sum these equalities over $`\psi`$, we establish orthogonality for the $`O`$-valued Dirichlet characters modulo $`N`$.

Recall that $`N>0`$ and $`U=(\mathbb Z/N\mathbb Z)^\times`$. Since $`\mathbb Z/N\mathbb Z`$ is finite, $`U`$ is a finite abelian group with $`|U|=\varphi(N)\ge1`$. Its exponent $`m=\exp(U)`$ is the least positive integer such that $`u^m=1`$ for every $`u\in U`$. By [Definition A.31](../definitions/grh_padic_integer_ring.md), $`O`$ is a commutative integral domain, so $`1_O\ne0_O`$ and $`O`$ has no zero divisors. It has characteristic zero, meaning that $`a\cdot1_O=b\cdot1_O`$ implies $`a=b`$ for $`a,b\in\mathbb N`$.

**Roots of unity in $`O`$.** Put

```math
\mu_m(O)=\{\xi\in O:\xi^m=1_O\}.
```

Since $`m\ge1`$, every $`\xi\in\mu_m(O)`$ satisfies $`\xi\xi^{m-1}=1_O`$, so $`\mu_m(O)`$ is a subgroup of $`O^\times`$. By hypothesis it is cyclic and contains a primitive $`m`$th root of unity $`\zeta_m`$. Thus $`\zeta_m^m=1_O`$ and $`\zeta_m^j\ne1_O`$ for $`1\le j<m`$, so $`\mathrm{ord}(\zeta_m)=m`$ in $`O^\times`$, with $`\zeta_1=1_O`$ when $`m=1`$. Choose a generator $`\gamma`$ of $`\mu_m(O)`$. Then $`\gamma^m=1_O`$ gives $`\mathrm{ord}(\gamma)\mid m`$, and $`\zeta_m\in\langle\gamma\rangle`$ gives $`m=\mathrm{ord}(\zeta_m)\mid\mathrm{ord}(\gamma)`$. Hence $`|\mu_m(O)|=\mathrm{ord}(\gamma)=m`$, and $`\zeta_m`$ generates $`\mu_m(O)`$:

```math
\mu_m(O)=\langle\zeta_m\rangle=\{1_O,\zeta_m,\ldots,\zeta_m^{m-1}\}.
```

For each positive divisor $`k\mid m`$, an element $`\omega=\zeta_m^j`$ with $`0\le j<m`$ satisfies $`\omega^k=1_O`$ exactly when $`m\mid kj`$, equivalently $`m/k\mid j`$. It follows that $`\{\omega\in\mu_m(O):\omega^k=1_O\}=\langle\zeta_m^{m/k}\rangle`$ has cardinality $`k`$.

**Dirichlet characters and homomorphisms on $`U`$.**
An $`O`$-valued Dirichlet character modulo $`N`$ is a homomorphism of multiplicative monoids $`\psi\colon\mathbb Z/N\mathbb Z\to O`$ that vanishes on non-units. In particular, $`\psi(1)=1_O`$.
Write $`\mathcal X(N,O)`$ for the set of these characters and $`\widehat U_O=\mathrm{Hom}(U,O^\times)`$ for the group of homomorphisms $`U\to O^\times`$ under pointwise multiplication. For each $`\eta\in\widehat U_O`$ and $`u\in U`$, the identity $`u^m=1`$ gives $`\eta(u)^m=\eta(u^m)=1_O`$, so $`\eta(u)\in\mu_m(O)`$. Thus $`\widehat U_O=\mathrm{Hom}(U,\mu_m(O))`$.

If $`\psi\in\mathcal X(N,O)`$, then $`\psi(u)\psi(u^{-1})=\psi(1)=1_O`$ for each $`u\in U`$. Hence $`\psi(u)\in O^\times`$ and restriction gives $`\psi|_U\in\widehat U_O`$. Conversely, for $`\eta\in\widehat U_O`$, define $`\widetilde\eta\colon\mathbb Z/N\mathbb Z\to O`$ by

```math
\widetilde\eta(w)=
\begin{cases}
\eta(w),&w\in U,\\
0_O,&w\notin U.
\end{cases}
```

When $`N=1`$, the only residue class in $`\mathbb Z/1\mathbb Z`$ is $`0=1\in U`$, so the second case is vacuous. We have $`\widetilde\eta(1)=\eta(1)=1_O`$, and $`\widetilde\eta`$ vanishes on non-units. For $`w_1,w_2\in U`$, their product is in $`U`$ and multiplicativity of $`\eta`$ gives $`\widetilde\eta(w_1w_2)=\widetilde\eta(w_1)\widetilde\eta(w_2)`$. If either factor is a non-unit, so is the product, since an inverse $`z`$ to $`w_1w_2`$ in the commutative ring $`\mathbb Z/N\mathbb Z`$ would give inverses $`w_2z`$ to $`w_1`$ and $`w_1z`$ to $`w_2`$. In this case both sides are $`0_O`$. Since every $`\psi\in\mathcal X(N,O)`$ vanishes outside $`U`$, the maps $`\psi\mapsto\psi|_U`$ and $`\eta\mapsto\widetilde\eta`$ are mutually inverse bijections. For a pair of characters, the zero extension of the product of their restrictions agrees with their pointwise product on every residue class. Thus the group structure on $`\mathrm{Hom}(U,\mu_m(O))`$ gives $`\mathcal X(N,O)`$ a group structure under pointwise multiplication.

**Extension and counting of characters.** Let $`J\le U`$ and $`u\in U\setminus J`$. The set $`I=\{j\in\mathbb Z:u^j\in J\}`$ is a subgroup of $`(\mathbb Z,+)`$ containing $`m\ge1`$. Hence $`I=k\mathbb Z`$, where $`k=\min\{j\in\mathbb Z_{\ge1}:u^j\in J\}`$. As $`u\notin J`$, we have $`k\ge2`$. Since $`m\in I`$, we have $`k\mid m`$, so $`m=kq`$ for some integer $`q\ge1`$. Because $`U`$ is abelian,

```math
J'=\langle J,u\rangle=\{h u^j:h\in J,\ 0\le j<k\}
```

is a subgroup of $`U`$. If $`h_1u^{j_1}=h_2u^{j_2}`$ with $`h_1,h_2\in J`$ and $`0\le j_1,j_2<k`$, then $`u^{j_1-j_2}=h_1^{-1}h_2\in J`$. Thus $`k\mid(j_1-j_2)`$, forcing $`j_1=j_2`$ and $`h_1=h_2`$. Hence $`|J'|=k|J|`$.

Fix $`\eta\in\mathrm{Hom}(J,\mu_m(O))`$. Any extension $`\eta'\in\mathrm{Hom}(J',\mu_m(O))`$ is uniquely determined by $`\xi=\eta'(u)\in\mu_m(O)`$, and $`\xi^k=\eta'(u^k)=\eta(u^k)`$. Write $`\eta(u^k)=\zeta_m^s`$ with $`s\in\mathbb Z`$. Since $`(u^k)^q=u^m=1`$, we have $`\zeta_m^{sq}=\eta(u^k)^q=\eta(1)=1_O`$. Thus $`kq\mid sq`$, so $`k\mid s`$. Then $`\xi_0=\zeta_m^{s/k}\in\mu_m(O)`$ satisfies $`\xi_0^k=\eta(u^k)`$. An element $`\xi\in\mu_m(O)`$ satisfies $`\xi^k=\eta(u^k)`$ exactly when $`(\xi\xi_0^{-1})^k=1_O`$. The cardinality formula for the $`k`$th roots in $`\mu_m(O)`$ therefore gives exactly $`k`$ such elements $`\xi`$.

For each such $`\xi`$, define $`\eta'(hu^j)=\eta(h)\xi^j`$ for $`h\in J`$ and $`j\in\mathbb Z`$. To see that this is well-defined, suppose $`h_1u^{j_1}=h_2u^{j_2}`$. Then $`j_1-j_2=kb`$ for some $`b\in\mathbb Z`$ and $`h_1^{-1}h_2=(u^k)^b`$, so

```math
\eta(h_1)^{-1}\eta(h_2)=\eta(h_1^{-1}h_2)
=\eta(u^k)^b=(\xi^k)^b=\xi^{j_1-j_2}.
```

It follows that $`\eta(h_1)\xi^{j_1}=\eta(h_2)\xi^{j_2}`$. Since $`U`$ is abelian,

```math
\eta'((h_1u^{j_1})(h_2u^{j_2}))
=\eta(h_1h_2)\xi^{j_1+j_2}
=\eta'(h_1u^{j_1})\eta'(h_2u^{j_2}).
```

Thus $`\eta'\in\mathrm{Hom}(J',\mu_m(O))`$ extends $`\eta`$ and satisfies $`\eta'(u)=\xi`$. The restriction map $`\mathrm{Hom}(J',\mu_m(O))\to\mathrm{Hom}(J,\mu_m(O))`$ is therefore surjective and each fiber has size $`k=|J'|/|J|`$. Consequently

```math
|\mathrm{Hom}(J',\mu_m(O))|
=\frac{|J'|}{|J|}\,|\mathrm{Hom}(J,\mu_m(O))|.
```

Choose a chain $`\{1\}=J_0\subsetneq J_1\subsetneq\cdots\subsetneq J_r=U`$ with $`J_{i+1}=\langle J_i,u_i\rangle`$ for $`u_i\in U\setminus J_i`$. This process terminates because $`U`$ is finite. Starting from $`|\mathrm{Hom}(\{1\},\mu_m(O))|=1=|\{1\}|`$ yields

```math
|\mathcal X(N,O)|=|\mathrm{Hom}(U,\mu_m(O))|=|U|=\varphi(N).
```

**Separation of points and orthogonality.** Let $`u\in U`$. If $`u=1`$, then $`\psi(1)=1_O`$ for every $`\psi\in\mathcal X(N,O)`$ and hence

```math
\sum_{\psi\in\mathcal X(N,O)}\psi(1)
=\sum_{\psi\in\mathcal X(N,O)}1_O
=|\mathcal X(N,O)|\cdot1_O
=\varphi(N)\cdot1_O.
```

Conversely, since all $`\psi(1)=1_O`$, the identity at $`u=1`$ gives $`|\mathcal X(N,O)|\cdot1_O=\varphi(N)\cdot1_O`$. Characteristic zero then gives $`|\mathcal X(N,O)|=\varphi(N)`$.

Suppose $`u\ne1`$ and let $`d=\mathrm{ord}(u)\ge2`$. Since $`u^m=1`$, we have $`d\mid m`$. Define $`\eta_0\colon\langle u\rangle\to\mu_m(O)`$ by $`\eta_0(u^j)=(\zeta_m^{m/d})^j`$ for $`j\in\mathbb Z`$. If $`u^{j_1}=u^{j_2}`$, then $`d\mid(j_1-j_2)`$, so $`m\mid(m/d)(j_1-j_2)`$ and $`(\zeta_m^{m/d})^{j_1}=(\zeta_m^{m/d})^{j_2}`$. Thus $`\eta_0`$ is a well-defined homomorphism, with $`\eta_0(u)=\zeta_m^{m/d}\ne1_O`$ because $`1\le m/d<m=\mathrm{ord}(\zeta_m)`$. Extend $`\eta_0`$ by the preceding construction along a finite chain $`\langle u\rangle=L_0\subsetneq L_1\subsetneq\cdots\subsetneq L_s=U`$ with $`L_{i+1}=\langle L_i,v_i\rangle`$ and $`v_i\in U\setminus L_i`$. The resulting $`\eta\in\mathrm{Hom}(U,\mu_m(O))`$ has $`\eta(u)=\eta_0(u)\ne1_O`$, so $`\psi_0=\widetilde\eta\in\mathcal X(N,O)`$ satisfies $`\psi_0(u)\ne1_O`$.

Since $`\mathcal X(N,O)`$ is a finite group under pointwise multiplication, the map $`\psi\mapsto\psi_0\psi`$ is a bijection of $`\mathcal X(N,O)`$ onto itself. Put $`T_u=\sum_{\psi\in\mathcal X(N,O)}\psi(u)`$. Then

```math
\begin{aligned}
\psi_0(u)T_u
&=\sum_{\psi\in\mathcal X(N,O)}\psi_0(u)\psi(u)
=\sum_{\psi\in\mathcal X(N,O)}(\psi_0\psi)(u)\\
&=\sum_{\psi\in\mathcal X(N,O)}\psi(u)=T_u.
\end{aligned}
```

Hence $`(\psi_0(u)-1_O)T_u=0_O`$. Since $`O`$ is an integral domain and $`\psi_0(u)-1_O\ne0_O`$, we obtain $`T_u=0_O`$.

Applying these character sums to the defining expression for $`z_\psi(g)`$ and using $`s_1=1`$ gives

```math
\sum_\psi z_\psi(g)=\varphi(N)x(b(1,g)).
```

For $`h\in H`$, identity (1) gives

```math
x(b(1,h))=x(chc)-x(h),\qquad
x(b(1,chc))=x(h)-x(chc).
```

Summing the equality $`z_\psi(chc)=z_\psi(h)`$ over $`\psi`$ consequently gives $`2\varphi(N)(x(h)-x(chc))=0`$. Oddness yields $`4\varphi(N)x(h)=0`$, proving (2).

For each character with $`\theta_\psi(c)=-1`$, apply the lemma “Stickelberger annihilation of an odd twisted cocycle component” to the Stickelberger bound for $`a`$, the parity condition, $`e\ne0`$, and the component membership just proved. Its conclusion is $`A z_\psi=0`$. The transformation $`x\mapsto z_\psi`$ is $`O`$-linear. Apply (2) to $`Ax\in S`$ to obtain

```math
Yx=4\varphi(N)Ax=0\qquad(x\in S). \qquad\textup{(3)}
```

It remains to find at most $`y^{20}`$ detecting points for $`S`$.

If $`\ell\le y^2`$, the lemma “A uniform finite detecting set for Tate-twisted cocycles unramified outside a prime” supplies a finite set of $`r`$ points ($`r\le y^{20}`$) detecting the ambient Selmer module, hence also $`S`$, because $`N\le y`$. Combining these points with the common annihilator $`Y`$ from (3), the module length bound from detecting evaluations yields

```math
\mathrm{length}_O S\le v(Y^r)\le v(Y^{y^{20}}),\qquad r\le y^{20}.
```

The second inequality follows from divisibility.

Suppose instead $`\ell>y^2`$. In particular $`N+e+3<\ell`$. For each character satisfying $`\theta_\psi(c)=-1`$, apply the lemma “Kolyvagin–Rubin detecting points for an odd twisted component” with the Stickelberger bound, $`e\ne0`$, $`a\ne0`$, and this strict inequality. It supplies points $`\gamma_{\psi,i}\in G`$, indexed by

```math
0\le i<v_\ell(a)+1,
```

which detect the corresponding component. Here $`v_\ell(a)`$ is the exponent of $`\ell`$ in the positive integer $`a`$. For characters of the other parity choose arbitrary points with the same index set. Consider the family of points in $`H`$

```math
b(s_u,\gamma_{\psi,i}).
```

If $`x\in S`$ vanishes at every point in this family, then every summand of $`z_\psi(\gamma_{\psi,i})`$ vanishes for each $`\psi,i`$. For characters with $`\theta_\psi(c)=-1`$, these points detect the corresponding component, so $`z_\psi=0`$ for each such character. By (2), $`4\varphi(N)x=0`$. Also $`\ell^n x=0`$. Since

```math
0<4\varphi(N)\le4N<y^2<\ell,
```

the integers $`4\varphi(N)`$ and $`\ell^n`$ are coprime. Bézout's identity therefore gives $`x=0`$. Thus this family detects $`S`$.

There are $`\varphi(N)`$ elements of $`U`$ and $`\varphi(N)`$ Dirichlet characters: the latter count follows by evaluating the character-orthogonality identity at $`1`$ and using characteristic zero. Moreover,

```math
a\le2^{y^6}\le\ell^{y^6}.
```

Hence the prime-power bound gives $`v_\ell(a)\le y^6`$. The number of points in the family, counting repetitions, is at most

```math
\varphi(N)^2(v_\ell(a)+1)\le y^2(y^6+1)\le y^{20}.
```

Using (3) and the detecting-point length bound again proves $`\mathrm{length}_O S\le v(Y^{y^{20}})`$.

Finally, $`0<e<t`$ implies $`Y=Y_e\mid P`$, so

```math
Y^{y^{20}}\mid P^{y^{20}}h_E=X.
```

Natural-number divisibility remains divisibility after casting into $`O`$. By monotonicity of the valuation under divisibility, both prime ranges therefore give $`\mathrm{length}_O S\le v(X)`$. The integer $`X`$ was chosen before $`\ell,O,e,n`$, so the asserted uniform quantifier order is preserved.

*Results from the literature on which this result depends:* Additivity of length along a submodule and its quotient [Eisenbud, *Commutative Algebra: with a View Toward Algebraic Geometry*, cf. §2.4, Theorem 2.13(a), p. 72].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Cyclotomic/OddSha/OddShaBound.lean#L69-L134)

```lean
lemma exists_length_shaOdd_le N t [NeZero N] E [Field E] [NumberField E] [IsCMField E] [Algebra E Ω]
  (h : ∀ x, algebraMap E Ω x ∈ cycloField N) : ∃ X ≠ 0, X ≤ 2 ^ (4 * (N + t + 3) ^ 27) * classNumber
  E ∧ ∀ l [_L : ThePrime l] O [CommRing O] [PadicIntegerRing O l], HasEnoughRootsOfUnity O
  (Monoid.exponent (ZMod N)ˣ) → ∀ e < t, ∀ n, Module.length O (shaOdd l E O e n) ≤ addVal O X := by
  choose! X hX hk hS using exists_isStickelbergerBound N
  generalize hy : _ + 3 = y
  let Y e := 4 * φ N * (4 * X e * X e)
  use (Ioo 0 t).prod Y ^ y ^ 20 * classNumber E, by simp [Y, ne, prod_eq_zero_iff]; grind, by
    simp_rw [Y, ← mul_assoc]
    grw [hk, show _ + _ ≤ y by grind, (?_ : _ * 4 ≤ 2 ^ (2 * y ^ 6)), prod_const, card_Ioo,
      (?_ : _ - 1 ≤ y)] <;> ring_nf <;> grind [Nat.lt_two_pow_self, totient_le]
  introv _ _; obtain rfl | he := eq_or_ne e 0
  · choose _ _ _ _ _ d R using exists_detecting_points_hom Gal(Ω/E) ∅ 0 (by simp [iInf_of_isEmpty])
    refine .trans (And.elim (length_le_of_detecting_points (.funUnique ..)) (forall₂_and.1 fun z h ↦
      R ?_ ?_ ?_ ?_)) (addVal_le_iff_dvd.2 (d.trans (by simp)).natCast) <;> simp [shaOdd,
      mem_selmerModule_iff, shaLocalSet, inertiaAbove, placesDividing] at h <;> grind
      [FinPlace.isPlaceOver_placeOver, IsPlaceOver.valuation_natCast_lt_one_iff]
  let ι := MulSemiringAction.toAlgAut Gal(Ω/E) ℚ Ω
  obtain ⟨hS, ⟨j, -⟩, hN, hE, p, hp, H⟩ := hS e he, isClosedEmbedding_galois_restrict ι, (fun g k ↦
      ⟨⟨_, g.2, g.3, (h · ⟨g, k⟩)⟩, rfl⟩ : _ ≤ ι.range), (by tauto : cycChar Ω l = (cycChar Ω
    l).comp ι ∧ ∀ g, ι (conjGal g) = cmConj * ι g * cmConj), exists_detecting_points_cocycles h l
  choose S hs using cycCharMod_surjective N
  let s := (S · / S 1)
  choose b hb using fun u g ↦ hN («conj» u («conj» cmConj g * g⁻¹)) (by simp [mul_left_comm])
  choose hZ hΦ using fun {x} (m : x ∈ shaOdd l E O e n) ↦ have a := mem_selmerModule_iff.1 m.2
    have hA u g k w (e : ι (b u g * k) = ι w := by simp [*]) : x (b u g) = x w - x k := by
      simp [*, ← j.1.2 e]
    let T ψ u g := (cycPowDirichlet (N := N) l e ψ u).1 • x (b u g) ()
    let z ψ := ∑ t, T ψ (s t)
    have hZ ψ : z ψ ∈ component l e ψ _ := ⟨_root_.sum_mem fun _ _ ↦ .comp (m.2.2.comp_continuous
      (by simp [j.continuous_iff, Function.comp_def, *]; fun_prop)) (_ • · _), fun g k ↦ by
      have hT {v} w (h : w / v ∈ cycloGalGroup N) : T ψ w k = T ψ v k := by
        obtain ⟨u, rfl⟩ := by simpa [eq_div_iff_mul_eq'] using hN _ h
        simp_all [T, cycPowDirichlet, hA v k u⁻¹ (u⁻¹ * b (ι u * v) k)]; ring_nf
      simp [z, T, mul_left_comm,
        ← Fintype.sum_equiv (.mulRight (cycCharMod Ω N g)) _ (fun t ↦ T ψ (s t)
        k) fun t ↦ hT (s t * g) (by simp [s, *]), fun u ↦ hA u g (b (u * g) k) (b u (g * k))], by
      rintro g (_|⟨h, d⟩); simp [z, T, *, hA _ cmConj 1 1]
      choose w e using fun u ↦ hN («conj» u g) (by simpa)
      have k u : x (w u) = 0 := d.rec (fun ⟨_, p, _, n, i⟩ ↦ a.2.1 _ ((n.smul u).exists_above.imp
        fun _ ⟨b, o⟩ ↦ ⟨by simpa [← o, placesDividing] using p, _, b, (e u).symm.subst (i.conj u)⟩))
        fun ⟨A, p, i, a⟩ ↦ m.1.1 _ ⟨u • A, by simpa using (val_smul_lt_one u).2 p, ite_eq_right he ▸
        ⟨(e u).symm.subst (conj_mem_decompGroup_smul i), by simp [*]⟩⟩
      simp [z, T, *, fun t ↦ hA t g (w t) (w (t * cmConj))]⟩; And.intro hZ
    fun (h : ∀ ψ, cycPowDirichlet l e ψ cmConj = -1 → z ψ = 0) g () ↦ show (4 * φ N) • x g () = 0 by
      have := mul_eq_one_iff_inv_eq.1 isComplexConj_cmConj.mul_self
      linear_combination (norm :=
        (simp [sum_characters_eq, cast_smul_eq_nsmul, z, T, s, *, cycPowDirichlet,
       ← sum_smul, ← mul_sum, sum_comm, -hE, fun g ↦ hA 1 (ι g) g (conjGal g)]; ring))
       Fintype.sum_congr (z · (ι (conjGal g))) (z · (ι g)) (fun ψ ↦ by
       cases (cycPowDirichlet l e ψ cmConj).inv_eq_self_iff.1 (by grind) <;> simp [(hZ
         ψ).2.symm, *]) + 2 * φ N * congrFun₂ ((Submodule.mem_iInf _).1 m.1.2 he) g ()
  by_contra C; have K {ι} [Fintype ι] (p : ι → _) c H :=
    C (.trans (length_le_of_detecting_points (.funUnique ..)
    (fun z h i ↦ (mul_smul ..).trans (funext (hΦ (nsmul_mem h _) (fun ψ k ↦ by simpa [funext_iff]
    using (nsmul_component_eq_zero hS k he (hZ h _))) (p i)))) H) (addVal_le_iff_dvd.2 (prod_const
    (Y e) ▸ (pow_dvd_pow_of_dvd_of_le (dvd_prod_of_mem Y (by grind)) c).mul_right _).natCast))
  have := mt (Fintype.card_coe p ▸ hp y (by omega)) (K (↑) · (H · ·.2 ∘ Subtype.forall.1))
  choose! γ hγ using (exists_detecting_points_component (O :=
    O) (ψ := ·) hS · he (hX e he) (by nlinarith))
  refine K (fun (t, ψ, i) ↦ b (s t) (γ ψ i)) ?_ fun z h k ↦ (nsmul_eq_zero_iff_of_coprime (.pow_left
    n (coprime_of_lt_prime out ?_ _L.out))).1 ⟨funext₂ ?_, funext₂ (hΦ h (hγ · · _ (hZ h _) ?_))⟩
  simp [by simpa using sum_characters_eq O (n := N) 1]; grw [(?_ : φ _ ≤ y),
    factorization_le_of_le_pow ((hk _ he).trans ?_), add_one_le_of_lt (?_ : y ^ 6 < y ^ 18)]
  all_goals (try gcongr) <;> first | nlinarith [N.totient_le] | simp [↓nsmul_quot_eq_zero, k (_, _,
    _)]
```
