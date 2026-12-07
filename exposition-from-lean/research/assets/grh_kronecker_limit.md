---
type: lemma
title: "Kronecker's first limit formula as a right derivative at s = 1"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "kronecker_limit"
  module: "Lib.CM.KroneckerLimit.LogTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/KroneckerLimit/LogTheta.lean"
  lines: "25-88"
---

## Statement

Let $`L=(\omega_1,\omega_2)`$ be a period pair (two $`\mathbb R`$-linearly independent complex numbers) with period lattice $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2`$, area $`A=|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$ and Weierstrass invariants $`g_2=60\sum_{l\in\Lambda\setminus\{0\}}l^{-4}`$ and $`g_3=140\sum_{l\in\Lambda\setminus\{0\}}l^{-6}`$. Let $`k\in\mathbb R`$ with $`k>0`$, and let $`\gamma`$ be the Euler–Mascheroni constant. Then there is a function $`F\colon\mathbb R\to\mathbb R`$ such that

1. $`F(1)=\pi k`$;
2. $`F`$ has a derivative at $`1`$ within the interval $`(1,\infty)`$ (a right derivative), equal to

   $`\displaystyle F(1)\Bigl(2\gamma-\log\frac{A}{k\pi^2}-\frac16\log\bigl|g_2^3-27g_3^2\bigr|\Bigr);`$

3. for every $`s\in(1,2)`$ the family

   $`\displaystyle \Bigl((s-1)\Bigl(\frac{|l|^2}{kA}\Bigr)^{-s}\Bigr)_{l\in\Lambda}`$

   is summable with sum $`F(s)`$.

Here $`\log`$ is the real logarithm (with $`\log 0=0`$), the power is the real power $`x^{-s}`$ for $`x\ge0`$, with $`0^{-s}=0`$, so the term $`l=0`$ is zero, and summability is unconditional summability over the countable set $`\Lambda`$.

## Proof

The route follows the Lean proof. Write the lattice as $`a(\mathbb Z\tau+\mathbb Z)`$. Split the Epstein sum into rows $`m`$. Compare each row $`m\ne0`$ with the integral of the same function over the whole real line, which is an Euler beta integral. The row errors $`D_{m,n}(s)`$ are bounded uniformly in $`s\in[1,2]`$ by the mean value theorem, so their sum is continuous up to $`s=1`$. At $`s=1`$ the row error is computed from the cotangent series, and summing over the rows gives $`\log\prod_r|1-q^r|`$. Jacobi's product formula for the discriminant then gives the result. Throughout, $`\psi=\Gamma'/\Gamma`$ is the digamma function and $`\zeta`$ the Riemann zeta function.

**Step 1 (normal form of the lattice).** *Claim 1.* There are $`a\in\mathbb C^\times`$ and $`\tau=x+iy`$ with $`y>0`$ such that $`(m,n)\mapsto a(m\tau+n)`$ is a bijection $`\mathbb Z^2\to\Lambda`$, and $`A=|a|^2y`$.

*Proof.* The periods $`\omega_1,\omega_2`$ are $`\mathbb R`$-linearly independent, so $`\tau'=\omega_1/\omega_2\notin\mathbb R`$. Put $`a=\omega_2`$ and $`\varepsilon=\pm1`$ with $`\varepsilon\mathrm{Im}\tau'>0`$, and let $`\tau=\varepsilon\tau'`$. Then $`\varepsilon\omega_1=a\tau`$ and $`\omega_2=a`$, and $`(m,n)\mapsto m\varepsilon\omega_1+n\omega_2=a(m\tau+n)`$ is a bijection $`\mathbb Z^2\to\Lambda`$: it is surjective by the definition of $`\Lambda`$, and injective by the $`\mathbb R`$-independence. Finally $`\mathrm{Im}(\overline{\omega_1}\omega_2)=\mathrm{Im}(\overline{a\tau'}a)=|a|^2\mathrm{Im}\overline{\tau'}=-|a|^2\mathrm{Im}\tau'`$. So $`A=|a|^2|\mathrm{Im}\tau'|=|a|^2y`$. $`\square`$

Fix $`a,\tau,x,y`$ as in Claim 1 and put $`q=e^{2\pi i\tau}`$, so $`|q|=e^{-2\pi y}<1`$. For $`l=a(m\tau+n)\neq0`$,

```math
\frac{|l|^2}{kA}=\frac{|a|^2|m\tau+n|^2}{k|a|^2y}=\frac{|m\tau+n|^2}{ky},\qquad\Bigl(\frac{|l|^2}{kA}\Bigr)^{-s}=(ky)^s\,|m\tau+n|^{-2s}.
```

The term $`l=0`$ is $`0`$, because $`0^{-s}=0`$ for $`s>0`$.

**Step 2 (definition of $`F`$).** For real $`\sigma>2`$ the series $`\sum'_{(m,n)}|m\tau+n|^{-\sigma}`$ over $`(m,n)\in\mathbb Z^2\setminus\{0\}`$ converges (Serre, *A Course in Arithmetic*, Ch. VII, §2.3, Lemma 1, applied to the lattice $`\mathbb Z\tau+\mathbb Z`$). Hence for $`s>1`$ the family in item 3 is summable, and

```math
Z(s):=\sum_{(m,n)\neq(0,0)}|m\tau+n|^{-2s}<\infty .
```

Define $`F(s)=(s-1)(ky)^sZ(s)`$ for $`s>1`$, $`F(1)=\pi k`$, and $`F(s)=0`$ for $`s<1`$. By Step 1 and the bijection of Claim 1, for every $`s>1`$ (in particular every $`s\in(1,2)`$) the family $`\bigl((s-1)(|l|^2/(kA))^{-s}\bigr)_{l\in\Lambda}`$ is summable with sum $`F(s)`$. This is item 3. Item 1 holds by definition. It remains to prove item 2, which concerns only $`F(1)`$ and the values of $`F`$ on $`(1,2)`$.

**Step 3 (the beta integral).** *Claim 2.* For $`w\in\mathbb C`$ with $`v=\mathrm{Im}w>0`$ and real $`s>\tfrac12`$,

```math
\int_{\mathbb R}|w+u|^{-2s}\,du=G_0(s)\,v^{1-2s},\qquad G_0(s)=\frac{\sqrt\pi\,\Gamma(s-\frac12)}{\Gamma(s)} .
```

*Proof.* We have $`|w+u|^2=(u+\mathrm{Re}w)^2+v^2`$. The substitution $`u=vt-\mathrm{Re}w`$ gives $`v^{1-2s}\int_{\mathbb R}(1+t^2)^{-s}\,dt`$. The integrand is even, and the substitution $`t=\sqrt r`$ on $`(0,\infty)`$ gives

```math
\int_{\mathbb R}(1+t^2)^{-s}\,dt=\int_0^\infty r^{-1/2}(1+r)^{-s}\,dr=B\bigl(\tfrac12,s-\tfrac12\bigr)=\frac{\Gamma(\frac12)\Gamma(s-\frac12)}{\Gamma(s)} .
```

Here we use $`B(p,q)=\int_0^\infty r^{p-1}(1+r)^{-p-q}\,dr=\Gamma(p)\Gamma(q)/\Gamma(p+q)`$ for $`p,q>0`$ (Whittaker and Watson, *A Course of Modern Analysis*, §12.41) and $`\Gamma(\frac12)=\sqrt\pi`$. $`\square`$

Put $`G(s)=G_0(s)\,y^{1-2s}`$ for $`s>\frac12`$. The function $`G`$ is smooth and positive there, because $`\Gamma`$ is smooth and positive on $`(0,\infty)`$, and $`G(1)=\sqrt\pi\cdot\sqrt\pi\cdot y^{-1}=\pi/y`$. For $`m\ge1`$ we have $`\mathrm{Im}(m\tau)=my`$, so Claim 2 gives

```math
I_m(s):=\int_{\mathbb R}|m\tau+u|^{-2s}\,du=G(s)\,m^{1-2s}\qquad(s>\tfrac12).
```

**Step 4 (row errors and their uniform bound).** For $`p=(m,n)`$ with $`m\ge1`$, $`n\in\mathbb Z`$, put $`w_p=|m\tau+n|`$, so that $`w_p\ge my\ge y>0`$. For $`s\in[1,2]`$ put

```math
D_p(s)=\int_0^1\Bigl(|m\tau+n|^{-2s}-|m\tau+n+u|^{-2s}\Bigr)\,du .
```

*Claim 3.* (a) Each $`D_p`$ is continuous on $`[1,2]`$. (b) If $`w_p\ge2`$, then $`|D_p(s)|\le32\,w_p^{-3}`$ for all $`s\in[1,2]`$. (c) The series $`D(s):=\sum_{p}D_p(s)`$, over $`p\in\mathbb Z_{\ge1}\times\mathbb Z`$, converges absolutely and uniformly on $`[1,2]`$, and $`D`$ is continuous on $`[1,2]`$.

*Proof.* (a) $`|m\tau+n+u|\ge my>0`$, so the integrand is jointly continuous on the compact set $`[1,2]\times[0,1]`$, hence uniformly continuous there, and its integral over $`u\in[0,1]`$ is continuous in $`s`$.

(b) Let $`u\in[0,1]`$. By the triangle inequality $`\bigl||m\tau+n+u|-w_p\bigr|\le u\le1`$, so $`|m\tau+n+u|\ge w_p-1\ge w_p/2\ge1`$. On $`[w_p/2,\infty)`$ the function $`\phi(t)=t^{-2s}`$ has $`|\phi'(t)|=2s\,t^{-2s-1}\le2s\,(w_p/2)^{-2s-1}\le4\,(w_p/2)^{-3}`$, because $`w_p/2\ge1`$, $`2s+1\ge3`$ and $`s\le2`$. By the mean value theorem on the interval between $`w_p`$ and $`|m\tau+n+u|`$, both of which lie in $`[w_p/2,\infty)`$, the integrand has absolute value at most $`4(w_p/2)^{-3}\cdot1=32\,w_p^{-3}`$. Integrating over $`[0,1]`$ gives (b).

(c) By Step 2 with $`\sigma=3`$, $`\sum_pw_p^{-3}<\infty`$. Hence $`w_p^{-3}\le\frac18`$, that is $`w_p\ge2`$, for all but finitely many $`p`$. On the finitely many remaining $`p`$, each $`|D_p|`$ is bounded on $`[1,2]`$ by (a). So $`\sup_{[1,2]}|D_p|\le M_p`$ with $`\sum_pM_p<\infty`$. The Weierstrass M-test gives absolute and uniform convergence, and a uniform limit of continuous functions is continuous. $`\square`$

**Step 5 (row decomposition).** *Claim 4.* For $`m\ge1`$ and $`s\in[1,2]`$ the series $`R_m(s)=\sum_{n\in\mathbb Z}|m\tau+n|^{-2s}`$ converges, and

```math
R_m(s)=I_m(s)+\sum_{n\in\mathbb Z}D_{(m,n)}(s).
```

*Proof.* The integrand $`|m\tau+n+u|^{-2s}`$ is nonnegative. Splitting $`\mathbb R`$ into the intervals $`[n,n+1]`$ and using monotone convergence gives $`\sum_n\int_0^1|m\tau+n+u|^{-2s}\,du=I_m(s)<\infty`$. The series $`\sum_nD_{(m,n)}(s)`$ converges absolutely by Claim 3(c). Since $`|m\tau+n|^{-2s}=D_{(m,n)}(s)+\int_0^1|m\tau+n+u|^{-2s}\,du`$, adding the two convergent series termwise gives the claim. $`\square`$

Now let $`s\in(1,2)`$. All the terms of $`Z(s)`$ are nonnegative, so we may split the sum over $`(m,n)\neq(0,0)`$ according to $`m=0`$, $`m>0`$ and $`m<0`$. The row $`m=0`$ gives $`\sum_{n\ne0}|n|^{-2s}=2\zeta(2s)`$. The map $`(m,n)\mapsto(-m,-n)`$ exchanges the rows $`m<0`$ and $`m>0`$ and preserves $`|m\tau+n|`$. Hence $`Z(s)=2\zeta(2s)+2\sum_{m\ge1}R_m(s)`$. By Claim 4, by $`\sum_{m\ge1}I_m(s)=G(s)\sum_{m\ge1}m^{1-2s}=G(s)\zeta(2s-1)`$ (note $`2s-1>1`$), and by the absolute convergence of the double series $`D(s)=\sum_{m\ge1}\sum_nD_{(m,n)}(s)`$ from Claim 3(c),

```math
Z(s)=2\zeta(2s)+2G(s)\zeta(2s-1)+2D(s)\qquad(1< s<2).\qquad\text{(1)}
```

**Step 6 (zeta near $`1`$).** *Claim 5.* Put $`\zeta_0(t)=\zeta(t)-\frac1{t-1}`$ for $`t>1`$. Then $`\zeta_0(t)\to\gamma`$ as $`t\to1^+`$.

*Proof.* For $`t>1`$ we have $`\frac1{t-1}=\int_1^\infty u^{-t}\,du=\sum_{n\ge1}\int_n^{n+1}u^{-t}\,du`$. Hence $`\zeta_0(t)=\sum_{n\ge1}e_n(t)`$ with $`e_n(t)=\int_n^{n+1}(n^{-t}-u^{-t})\,du`$. Each $`e_n`$ is continuous on $`[1,2]`$. For $`t\in[1,2]`$ and $`u\in[n,n+1]`$, the mean value theorem gives $`0\le n^{-t}-u^{-t}\le t\,n^{-t-1}\le2n^{-2}`$. So $`\sum_ne_n`$ converges uniformly on $`[1,2]`$ to a continuous function $`E`$, and $`\zeta_0=E`$ on $`(1,2]`$. Finally

```math
E(1)=\sum_{n\ge1}\Bigl(\frac1n-\log\frac{n+1}n\Bigr)=\lim_{N\to\infty}\Bigl(\sum_{n=1}^N\frac1n-\log(N+1)\Bigr)=\gamma,
```

so $`\zeta_0(t)\to E(1)=\gamma`$. $`\square`$

**Step 7 (the shape of $`F`$ near $`1`$).** For $`s\in(1,2)`$ we have $`2(s-1)\zeta(2s-1)=2(s-1)\bigl(\frac1{2s-2}+\zeta_0(2s-1)\bigr)=1+2(s-1)\zeta_0(2s-1)`$. So (1) gives

```math
(s-1)Z(s)=G(s)+(s-1)T(s),\qquad T(s)=2\zeta(2s)+2G(s)\zeta_0(2s-1)+2D(s).
```

As $`s\to1^+`$: $`\zeta(2s)\to\zeta(2)=\pi^2/6`$ by continuity of $`\zeta`$ on $`(1,\infty)`$; $`G(s)\to\pi/y`$; $`\zeta_0(2s-1)\to\gamma`$ by Claim 5; and $`D(s)\to D(1)`$ by Claim 3(c). Hence

```math
T(s)\to T_1:=\frac{\pi^2}3+\frac{2\pi\gamma}y+2D(1)\qquad(s\to1^+).\qquad\text{(2)}
```

Now $`F(s)=(ky)^s\bigl(G(s)+(s-1)T(s)\bigr)`$ for $`s\in(1,2)`$, and $`F(1)=\pi k=(ky)\,G(1)`$. Therefore, for $`s\in(1,2)`$,

```math
\frac{F(s)-F(1)}{s-1}=(ky)^s\Bigl(\frac{G(s)-G(1)}{s-1}+T(s)\Bigr)+\frac{(ky)^s-ky}{s-1}\,G(1).
```

As $`s\to1^+`$ this tends to $`ky\bigl(G'(1)+T_1\bigr)+ky\log(ky)\,G(1)`$, using (2), the differentiability of $`G`$ at $`1`$, and $`\frac{d}{ds}(ky)^s=(ky)^s\log(ky)`$ (recall $`ky>0`$). So $`F`$ has a derivative within $`(1,\infty)`$ at $`1`$, equal to

```math
F'_+(1)=ky\bigl(G'(1)+T_1\bigr)+\pi k\log(ky).\qquad\text{(3)}
```

**Step 8 ($`G'(1)`$).** We have $`\log G(s)=\frac12\log\pi+\log\Gamma(s-\frac12)-\log\Gamma(s)+(1-2s)\log y`$, so $`G'(1)/G(1)=\psi(\frac12)-\psi(1)-2\log y`$. With $`\psi(1)=-\gamma`$ and $`\psi(\frac12)=-\gamma-2\log2`$ (Abramowitz and Stegun, *Handbook of Mathematical Functions*, 6.3.2 and 6.3.3),

```math
G'(1)=\frac\pi y\bigl(-2\log2-2\log y\bigr).\qquad\text{(4)}
```

**Step 9 ($`D(1)`$ from the cotangent series).** *Claim 6.* For $`m\ge1`$,

```math
\sum_{n\in\mathbb Z}D_{(m,n)}(1)=\frac{2\pi}{my}\mathrm{Re}\sum_{r\ge1}q^{mr}.
```

*Proof.* Let $`w=m\tau`$, with $`v=\mathrm{Im}w=my>0`$. Since $`\mathrm{Im}\frac1{w+n}=-\frac v{|w+n|^2}`$ and $`\sum_n|w+n|^{-2}=R_m(1)`$ converges absolutely (Claim 4), we may pair $`n`$ with $`-n`$:

```math
R_m(1)=-\frac1v\mathrm{Im}\Bigl(\frac1w+\sum_{n\ge1}\Bigl(\frac1{w+n}+\frac1{w-n}\Bigr)\Bigr)=-\frac1v\mathrm{Im}\bigl(\pi\cot\pi w\bigr).
```

Here we used the partial fraction expansion $`\pi\cot\pi w=\frac1w+\sum_{n\ge1}\frac{2w}{w^2-n^2}`$, valid for $`w\notin\mathbb Z`$ (Ahlfors, *Complex Analysis*, 3rd ed., Ch. 5, §2.1). Put $`q_w=e^{2\pi iw}=q^m`$, so $`|q_w|<1`$. Then $`\pi\cot\pi w=\pi i\frac{q_w+1}{q_w-1}=-\pi i\bigl(1+2\sum_{r\ge1}q_w^r\bigr)`$. Hence $`\mathrm{Im}(\pi\cot\pi w)=-\pi-2\pi\mathrm{Re}\sum_{r\ge1}q^{mr}`$, and

```math
R_m(1)=\frac\pi{my}+\frac{2\pi}{my}\mathrm{Re}\sum_{r\ge1}q^{mr}.
```

By Claim 4 with $`s=1`$ and $`I_m(1)=G(1)\,m^{-1}=\frac\pi{my}`$, the claim follows. $`\square`$

The double series $`\sum_{m,r\ge1}q^{mr}/m`$ converges absolutely, since $`\sum_{m,r}|q|^{mr}\le\sum_m|q|^m/(1-|q|)<\infty`$. Using Claim 3(c) to sum $`D(1)`$ row by row, then interchanging the order of summation, and using $`\sum_{m\ge1}z^m/m=-\log(1-z)`$ with $`\mathrm{Re}(-\log(1-z))=-\log|1-z|`$ for $`|z|<1`$, we get

```math
D(1)=\frac{2\pi}y\mathrm{Re}\sum_{r\ge1}\sum_{m\ge1}\frac{(q^r)^m}m=-\frac{2\pi}y\,P,\qquad P:=\sum_{r\ge1}\log|1-q^r|,\qquad\text{(5)}
```

where $`P`$ converges absolutely.

**Step 10 (the derivative in terms of $`\tau`$).** By (2), (4), (5) and $`ky\cdot\frac\pi y=\pi k=F(1)`$,

```math
ky\,T_1=\pi k\Bigl(\frac{\pi y}3+2\gamma-4P\Bigr),\qquad ky\,G'(1)=\pi k\bigl(-2\log2-2\log y\bigr).
```

Substituting into (3) gives

```math
F'_+(1)=F(1)\Bigl(2\gamma+\log k-\log y-2\log2+\frac{\pi y}3-4P\Bigr).\qquad\text{(6)}
```

**Step 11 (the discriminant).** Put $`G_2(\tau)=\sum'(m\tau+n)^{-4}`$ and $`G_3(\tau)=\sum'(m\tau+n)^{-6}`$. By Claim 1, $`g_2=60\,a^{-4}G_2(\tau)`$ and $`g_3=140\,a^{-6}G_3(\tau)`$ (the sums converge absolutely, so reindexing by the bijection is allowed). Hence $`g_2^3-27g_3^2=a^{-12}\Delta(\tau)`$, where $`\Delta(\tau)=(60G_2)^3-27(140G_3)^2`$. By Jacobi's product formula (Serre, *A Course in Arithmetic*, Ch. VII, §4.4, Theorem 6, with $`g_2=60G_2`$, $`g_3=140G_3`$, $`\Delta=g_2^3-27g_3^2`$ as in §2.3 there), $`\Delta(\tau)=(2\pi)^{12}q\prod_{r\ge1}(1-q^r)^{24}`$. This product is nonzero, since $`|q|<1`$ and the product converges absolutely. Taking logarithms of absolute values, with $`|q|=e^{-2\pi y}`$,

```math
\frac16\log\bigl|g_2^3-27g_3^2\bigr|=-2\log|a|+2\log(2\pi)-\frac{\pi y}3+4P .
```

Also, by Claim 1, $`\log\frac A{k\pi^2}=2\log|a|+\log y-\log k-2\log\pi`$, where $`A/(k\pi^2)>0`$. Therefore

```math
2\gamma-\log\frac A{k\pi^2}-\frac16\log\bigl|g_2^3-27g_3^2\bigr|=2\gamma-\log y+\log k-2\log2+\frac{\pi y}3-4P .
```

By (6) this is exactly $`F'_+(1)/F(1)`$. So the derivative of $`F`$ at $`1`$ within $`(1,\infty)`$ is $`F(1)\bigl(2\gamma-\log\frac A{k\pi^2}-\frac16\log|g_2^3-27g_3^2|\bigr)`$, which is item 2. Together with Step 2, this proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/KroneckerLimit/LogTheta.lean#L25-L88)

```lean
lemma kronecker_limit L k (hk : 0 < k) :
    ∃ F, F 1 = π * k ∧ HasDerivWithinAt F (F 1 * (2 * eulerMascheroniConstant -
    (PeriodPair.area L / k / π ^ 2).log - ‖L.g₂ ^ 3 - 27 * L.g₃ ^ 2‖.log / 6)) (Ioi 1) 1 ∧ ∀ s ∈ Ioo
    1 2, HasSum (fun l : L.lattice ↦ (s - 1) * (‖l.1‖ ^ 2 / k / L.area) ^ (-s)) (F s) := by
```
