---
type: theorem
title: "Pólya–Vinogradov inequality with an explicit constant"
status: draft
source:
  kind: textbook
  paper_id: montgomery_vaughan_2007
  location: "Theorem 9.18 and its proof"
depends_on: [lib_norm_gauss_sum_of_is_primitive]
uses_definitions: []
tags: [grh-lean, lean-standard-cited, character-sums]
formal:
  system: lean4
  decl: "polya_vinogradov"
  module: "Lib.Analytic.PolyaVinogradov.PolyaVinogradov"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/PolyaVinogradov/PolyaVinogradov.lean"
  lines: "30-63"
  statement_hash: "9a7d289b84e4"
  proof_hash: "f328852e98e6"
---

## Statement

**Context.** Let $`q`$ be a natural number with $`q \neq 0`$. Let $`\chi`$ be a Dirichlet character modulo $`q`$ with values in $`\mathbb C`$. For $`v\in\mathbb N`$, $`\chi(v)`$ means $`\chi`$ evaluated at the residue of $`v`$ in $`\mathbb Z/q\mathbb Z`$. $`\log`$ is the real natural logarithm, and $`\sqrt{\cdot}`$ is the real square root.

**Theorem.** Suppose $`\chi \neq 1`$, i.e. $`\chi`$ is not the trivial character. Then for every $`X\in\mathbb N`$,

```math
\Bigl\|\sum_{v\in(0,X]\cap\mathbb N}\chi(v)\Bigr\| \;\le\; 2\sqrt q\,\bigl(1+\log q\bigr).
```

Here $`(0,X]\cap\mathbb N=\{1,\dots,X\}`$.

## Proof

Throughout, $`\|\cdot\|`$ on $`\mathbb C`$ denotes the complex modulus $`|\cdot|`$. As a Dirichlet character modulo $`q`$, $`\chi`$ is a multiplicative character of $`\mathbb Z/q\mathbb Z`$ into $`\mathbb C`$ vanishing on non-units, with $`\chi(1\bmod q)=1`$. Here $`1`$ denotes the principal character modulo $`q`$, which is $`1`$ on units and $`0`$ on non-units.

**Step 1 (the cases $`q=1`$ and $`X=0`$).** If $`q=1`$, then $`\mathbb Z/1\mathbb Z`$ has just one element, the unit $`0\bmod 1=1\bmod 1`$. Thus $`\chi(1\bmod 1)=1`$ forces $`\chi=1`$, contradicting $`\chi\ne 1`$. Hence $`q\ge 2`$. If $`X=0`$, then $`(0,X]\cap\mathbb N=\varnothing`$, so the sum has norm $`0\le 2\sqrt q\,(1+\log q)`$ since $`q\ge 2`$. Henceforth assume $`q\ge 2`$ and $`X\ge 1`$.

**Step 2 (the inducing primitive character).** For positive integers $`m\mid N`$ and a Dirichlet character $`\eta`$ modulo $`m`$, write $`\mathrm{infl}^{\mathrm{Dir}}_{m\mid N}(\eta)`$ for the lift. It sends each unit $`a\in(\mathbb Z/N\mathbb Z)^\times`$ to $`\eta(a\bmod m)`$ and each non-unit to $`0`$. Lifts are transitive. If $`m'\mid m\mid N`$ are positive and $`\eta_0`$ is a Dirichlet character modulo $`m'`$, a unit $`a`$ modulo $`N`$ reduces to a unit $`a\bmod m`$ with $`(a\bmod m)\bmod m'=a\bmod m'`$. Both lifts below take the value $`0`$ on non-units modulo $`N`$, so

```math
\mathrm{infl}^{\mathrm{Dir}}_{m\mid N}\!\bigl(
 \mathrm{infl}^{\mathrm{Dir}}_{m'\mid m}(\eta_0)\bigr)
 =\mathrm{infl}^{\mathrm{Dir}}_{m'\mid N}(\eta_0).
```

For positive integers $`m\mid N`$, the reduction homomorphism $`(\mathbb Z/N\mathbb Z)^\times\to(\mathbb Z/m\mathbb Z)^\times`$ is surjective. Given $`a\in\mathbb Z`$ with $`\gcd(a,m)=1`$, put $`P=\prod_{p\mid N,\,p\nmid m}p`$, where the product is over primes and the empty product is $`1`$. Since $`\gcd(m,P)=1`$, the Chinese remainder theorem gives an integer $`x`$ with $`x\equiv a\pmod m`$ and $`x\equiv 1\pmod P`$. Each prime $`p\mid N`$ either divides $`m`$, in which case $`p\nmid a`$ and hence $`p\nmid x`$, or divides $`P`$, in which case $`x\equiv 1\pmod p`$ and hence $`p\nmid x`$. Thus $`\gcd(x,N)=1`$ and $`x\bmod N`$ reduces to $`a\bmod m`$.

Let $`\mathcal D(\chi)`$ be the set of positive divisors $`m\mid q`$ for which there is a Dirichlet character $`\eta`$ modulo $`m`$ with $`\mathrm{infl}^{\mathrm{Dir}}_{m\mid q}(\eta)=\chi`$. Since $`\mathrm{infl}^{\mathrm{Dir}}_{q\mid q}(\chi)=\chi`$, this set contains $`q`$ and is nonempty. Let $`d=\min\mathcal D(\chi)`$ be the conductor of $`\chi`$, put $`r=q/d\in\mathbb N`$, so that $`r\ge 1`$ and $`q=dr`$, and choose a character $`\chi^*`$ modulo $`d`$ with $`\mathrm{infl}^{\mathrm{Dir}}_{d\mid q}(\chi^*)=\chi`$. If $`\chi^*=\mathrm{infl}^{\mathrm{Dir}}_{d'\mid d}(\eta_0)`$ for some positive divisor $`d'\mid d`$ and Dirichlet character $`\eta_0`$ modulo $`d'`$, transitivity gives $`\chi=\mathrm{infl}^{\mathrm{Dir}}_{d'\mid q}(\eta_0)`$. Then $`d'\in\mathcal D(\chi)`$, and minimality of $`d`$ implies $`d'=d`$. Thus $`\chi^*`$ is primitive modulo $`d`$.

If $`\chi^*`$ were principal, each unit $`u`$ modulo $`q`$ would reduce to a unit $`u\bmod d`$, and $`\chi(u)=\chi^*(u\bmod d)=1`$. Since $`\chi`$ vanishes on non-units, this would give $`\chi=1`$, a contradiction. Thus $`\chi^*\ne 1`$. The only character modulo $`1`$ is principal, so $`d\ge 2`$.

**Step 3 (Fourier expansion and the primitive bound).** Let $`\psi(j\bmod d)=\exp(2\pi i j/d)`$ be the standard additive character of $`\mathbb Z/d\mathbb Z`$. For any Dirichlet character $`\eta`$ modulo $`d`$, write

```math
G(\eta)=\sum_{a\in\mathbb Z/d\mathbb Z}\eta(a)\,\psi(a).
```

For every unit $`u`$ modulo $`d`$, the identity $`u^{\varphi(d)}=1`$ gives $`\chi^*(u)^{\varphi(d)}=1`$. Thus $`|\chi^*(u)|=1`$ and $`\overline{\chi^*(u)}=\chi^*(u)^{-1}=\chi^*(u^{-1})`$. On non-units $`a`$, we have $`\overline{\chi^*(a)}=0`$. Hence the complex conjugate $`\overline{\chi^*}`$ is a Dirichlet character modulo $`d`$ and $`|\overline{\chi^*(k)}|\le 1`$ for every $`k\in\mathbb Z`$.

For $`v\in\mathbb Z`$, define

```math
S(v)=\sum_{k\in\mathbb Z/d\mathbb Z}\overline{\chi^*(k)}\,\psi(kv).
```

We claim that $`S(v)=\chi^*(v)\,G(\overline{\chi^*})`$ for all $`v\in\mathbb Z`$.

- If $`\gcd(v,d)=1`$, then $`v\bmod d`$ is a unit, so $`k\mapsto a=kv`$ permutes the residue classes and preserves units and non-units. For units,

  $`\displaystyle \overline{\chi^*(k)} =\overline{\chi^*(v^{-1}a)} =\overline{\chi^*(v)^{-1}}\,\overline{\chi^*(a)} =\chi^*(v)\,\overline{\chi^*(a)}.`$

  On non-units both sides vanish. Therefore

  $`\displaystyle S(v)=\chi^*(v)\sum_{a\in\mathbb Z/d\mathbb Z}\overline{\chi^*(a)}\,\psi(a) =\chi^*(v)\,G(\overline{\chi^*}).`$

- If $`\gcd(v,d)>1`$, then $`v\bmod d`$ is a non-unit, so $`\chi^*(v)=0`$. Put $`g=\gcd(v,d)>1`$ and $`d'=d/g`$. Then $`g\mid d`$, and $`d'`$ is a positive divisor of $`d`$ with $`1\le d'<d`$. There is a unit $`u\bmod d`$ with $`u\equiv 1\pmod{d'}`$ and $`\chi^*(u)\ne 1`$. Otherwise the restriction of $`\chi^*`$ to the units would be trivial on the kernel of the surjective reduction $`(\mathbb Z/d\mathbb Z)^\times\to(\mathbb Z/d'\mathbb Z)^\times`$. It would factor through $`(\mathbb Z/d'\mathbb Z)^\times`$, and extending this factor by zero would give a character $`\eta_0`$ modulo $`d'`$ with $`\mathrm{infl}^{\mathrm{Dir}}_{d'\mid d}(\eta_0)=\chi^*`$, contradicting primitivity.

  Since $`d'\mid(u-1)`$ and $`g\mid v`$, we have $`d=gd'\mid v(u-1)`$. Thus $`uv\equiv v\pmod d`$ and $`\psi((uk)v)=\psi(k(uv))=\psi(kv)`$. Multiplication by $`u`$ permutes the residue classes. Reindexing by $`k\mapsto uk`$ and using $`\overline{\chi^*(uk)}=\overline{\chi^*(u)}\,\overline{\chi^*(k)}`$ gives $`\overline{\chi^*(u)}\,S(v)=S(v)`$. Since $`\overline{\chi^*(u)}\ne 1`$, we get $`S(v)=0=\chi^*(v)\,G(\overline{\chi^*})`$.

By [Lemma A.8](lib_norm_gauss_sum_of_is_primitive.md), applied to the primitive character $`\chi^*`$ modulo $`d\ge 1`$, we have $`|G(\chi^*)|=\sqrt d`$. Taking complex conjugates and substituting $`b=-a`$ in $`\mathbb Z/d\mathbb Z`$ gives

```math
\overline{G(\chi^*)}=\overline{\chi^*(-1)}\,G(\overline{\chi^*}).
```

Since $`-1`$ is a unit modulo $`d`$, we have $`|\overline{\chi^*(-1)}|=1`$, so $`|G(\overline{\chi^*})|=\sqrt d`$.

One can also sum $`|S(v)|^2=|\chi^*(v)|^2\,|G(\overline{\chi^*})|^2`$ over $`v\in\mathbb Z/d\mathbb Z`$. Orthogonality of the additive characters gives

```math
\begin{aligned}
\varphi(d)\,|G(\overline{\chi^*})|^2
 &= \sum_{k_1,k_2\in\mathbb Z/d\mathbb Z}
 \overline{\chi^*(k_1)}\,\chi^*(k_2)
 \sum_{v\in\mathbb Z/d\mathbb Z}\psi((k_1-k_2)v)\\
 &= d\sum_{k\in\mathbb Z/d\mathbb Z}|\chi^*(k)|^2
 = d\,\varphi(d).
\end{aligned}
```

Dividing by $`\varphi(d)\ge 1`$ gives $`|G(\overline{\chi^*})|=\sqrt d`$.

Now let $`Y\in\mathbb N`$. If $`Y=0`$, the empty sum over $`(0,Y]\cap\mathbb N`$ has norm $`0\le\sqrt d\,(1+\log d)`$ since $`d\ge 2`$. Suppose $`Y\ge 1`$. Since $`0\bmod d`$ is a non-unit for $`d\ge 2`$, we have $`\chi^*(0)=0`$, and the $`k=0`$ term of $`S(v)`$ vanishes. Divide $`S(v)=\chi^*(v)\,G(\overline{\chi^*})`$ by $`G(\overline{\chi^*})\ne 0`$, sum over $`v\in(0,Y]\cap\mathbb N=\{1,\dots,Y\}`$, and interchange the finite sums to obtain

```math
\sum_{v\in(0,Y]\cap\mathbb N}\chi^*(v)
 =\frac{1}{G(\overline{\chi^*})}
 \sum_{k=1}^{d-1}\overline{\chi^*(k)}
 \sum_{v=1}^{Y}\exp\!\left(\frac{2\pi i k v}{d}\right).
```

Using $`|G(\overline{\chi^*})|=\sqrt d`$, $`|\overline{\chi^*(k)}|\le 1`$, and the triangle inequality gives

```math
\Bigl\|\sum_{v\in(0,Y]\cap\mathbb N}\chi^*(v)\Bigr\|
 \le \frac{1}{\sqrt d}\sum_{k=1}^{d-1}
 \Bigl|\sum_{v=1}^{Y}\exp\!\left(\frac{2\pi i k v}{d}\right)\Bigr|.
```

For $`1\le k\le d-1`$, set $`z_k=\exp(2\pi i k/d)`$. Since $`0<2\pi k/d<2\pi`$, we have $`z_k\ne 1`$ and $`|z_k|=1`$, so

```math
\Bigl|\sum_{v=1}^{Y}z_k^v\Bigr|
 =\Bigl|z_k\,\frac{z_k^Y-1}{z_k-1}\Bigr|
 \le \frac{|z_k^Y|+1}{|z_k-1|}
 =\frac{2}{|e^{2\pi i k/d}-1|}.
```

The identity $`e^{2\pi i k/d}-1=2i\,e^{\pi i k/d}\sin(\pi k/d)`$ and positivity of the sine for $`\pi k/d\in(0,\pi)`$ give $`|e^{2\pi i k/d}-1|=2\sin(\pi k/d)`$. Hence

```math
\Bigl|\sum_{v=1}^{Y}\exp(2\pi i k v/d)\Bigr|
 \le \frac{1}{\sin(\pi k/d)}.
```

On $`[0,\pi/2]`$, we have $`\sin''(\theta)=-\sin\theta\le 0`$. Concavity and the endpoint values $`\sin(0)=0`$ and $`\sin(\pi/2)=1`$ imply $`\sin(\theta)\ge \frac{2}{\pi}\theta`$ on this interval. For $`k/d\le 1/2`$, this yields $`\sin(\pi k/d)\ge 2k/d`$. For $`k/d>1/2`$, we have $`\pi(d-k)/d\in(0,\pi/2)`$ and $`\sin(\pi k/d)=\sin(\pi(d-k)/d)\ge 2(d-k)/d`$. Therefore

```math
\frac{1}{\sin(\pi k/d)}
 \le \frac{d}{2\min(k,d-k)}
 \le \frac{d}{2}\Bigl(\frac{1}{k}+\frac{1}{d-k}\Bigr).
```

Summing over $`k=1,\dots,d-1`$ and substituting $`j=d-k`$ in the second sum yields

```math
\sum_{k=1}^{d-1}\frac{1}{\sin(\pi k/d)}
 \le \frac{d}{2}\Bigl(\sum_{k=1}^{d-1}\frac{1}{k}+\sum_{j=1}^{d-1}\frac{1}{j}\Bigr)
 =d\sum_{k=1}^{d-1}\frac{1}{k}.
```

Since $`t\mapsto 1/t`$ decreases on $`(0,\infty)`$, we have $`1/k\le\int_{k-1}^{k}t^{-1}\,dt`$ for every integer $`k\ge 2`$. Thus for $`d\ge 2`$,

```math
\sum_{k=1}^{d-1}\frac{1}{k}
 =1+\sum_{k=2}^{d-1}\frac{1}{k}
 \le 1+\int_1^{d-1}\frac{dt}{t}
 =1+\log(d-1)
 \le 1+\log d.
```

At $`d=2`$, the sum from $`k=2`$ to $`d-1`$ is empty and equals $`0=\log 1`$. Combining the estimates gives, for every $`Y\in\mathbb N`$,

```math
\Bigl\|\sum_{v\in(0,Y]\cap\mathbb N}\chi^*(v)\Bigr\|
 \le \frac{1}{\sqrt d}\,d(1+\log d)
 =\sqrt d\,(1+\log d).
```

**Step 4 (passage to modulus $`q`$ by Möbius inversion).** Write $`\mathbf{1}_{\gcd(v,r)=1}`$ for the indicator of $`\gcd(v,r)=1`$. For every $`v\in\mathbb N`$, we have $`\chi(v)=\mathbf{1}_{\gcd(v,r)=1}\,\chi^*(v)`$. If $`\gcd(v,q)=1`$, then $`\gcd(v,r)=1`$ and $`v\bmod q`$ is a unit, so $`\chi(v)=\chi^*(v\bmod d)=\mathbf{1}_{\gcd(v,r)=1}\,\chi^*(v)`$. If $`\gcd(v,q)>1`$, then $`v\bmod q`$ is a non-unit and $`\chi(v)=0`$. Since $`q=dr`$, either $`\gcd(v,d)>1`$, giving $`\chi^*(v)=0`$, or $`\gcd(v,r)>1`$, giving $`\mathbf{1}_{\gcd(v,r)=1}=0`$.

Let $`\mu\colon\mathbb N\setminus\{0\}\to\{-1,0,1\}`$ be the Möbius function. It has $`\mu(1)=1`$, $`\mu(e)=(-1)^k`$ if $`e`$ is a product of $`k`$ distinct primes, and $`\mu(e)=0`$ if $`e`$ is divisible by the square of a prime. For any integer $`n\ge 1`$ with distinct prime factors $`p_1,\dots,p_s`$ ($`s\ge 0`$), the squarefree positive divisors of $`n`$ are the products $`\prod_{i\in S}p_i`$ over subsets $`S\subseteq\{1,\dots,s\}`$. Thus

```math
\sum_{e\mid n}\mu(e)=\sum_{S\subseteq\{1,\dots,s\}}(-1)^{|S|}=(1-1)^s,
```

which equals $`1`$ for $`n=1`$ ($`s=0`$) and $`0`$ for $`n>1`$ ($`s\ge 1`$).

For $`v\in(0,X]\cap\mathbb N=\{1,\dots,X\}`$ we have $`\gcd(v,r)\ge 1`$ since $`v\ge 1`$ and $`r\ge 1`$. A divisor $`e`$ divides $`\gcd(v,r)`$ if and only if it divides both $`r`$ and $`v`$. Applying the Möbius identity at $`n=\gcd(v,r)`$ and exchanging the finite sums gives

```math
\sum_{v\in(0,X]\cap\mathbb N}\chi(v)
 =\sum_{v=1}^{X}\chi^*(v)\sum_{\substack{e\mid r\\e\mid v}}\mu(e)
 =\sum_{e\mid r}\mu(e)\sum_{\substack{1\le v\le X\\e\mid v}}\chi^*(v).
```

For each positive divisor $`e\mid r`$, the substitution $`v=ew`$ gives a bijection between $`\{v\in\{1,\dots,X\}:e\mid v\}`$ and $`\{w\in\mathbb N:1\le w\le \lfloor X/e\rfloor\}=(0,\lfloor X/e\rfloor]\cap\mathbb N`$. Since $`\chi^*`$ is multiplicative on $`\mathbb Z/d\mathbb Z`$ and vanishes on non-units, and since $`ew`$ is a unit modulo $`d`$ if and only if both $`e`$ and $`w`$ are units modulo $`d`$, we have $`\chi^*(ew)=\chi^*(e)\,\chi^*(w)`$ for every $`e,w\in\mathbb N`$. Thus

```math
\sum_{v\in(0,X]\cap\mathbb N}\chi(v)
 =\sum_{e\mid r}\mu(e)\,\chi^*(e)
 \sum_{w\in(0,\lfloor X/e\rfloor]\cap\mathbb N}\chi^*(w).
```

For every $`e\mid r`$, the bounds $`|\mu(e)|\le 1`$ and $`|\chi^*(e)|\le 1`$ give $`|\mu(e)\,\chi^*(e)|\le 1`$. Put $`\tau(r)=\#\{e\in\mathbb N:e\ge 1,\ e\mid r\}`$. By the triangle inequality and the primitive bound in Step 3 with $`Y=\lfloor X/e\rfloor\in\mathbb N`$,

```math
\begin{aligned}
\Bigl\|\sum_{v\in(0,X]\cap\mathbb N}\chi(v)\Bigr\|
 &\le \sum_{e\mid r}|\mu(e)\,\chi^*(e)|
 \Bigl\|\sum_{w\in(0,\lfloor X/e\rfloor]\cap\mathbb N}\chi^*(w)\Bigr\|\\
 &\le \tau(r)\,\sqrt d\,(1+\log d).
\end{aligned}
```

For every positive divisor $`e\mid r`$ we have $`e(r/e)=r`$, so $`\min(e,r/e)\le\sqrt r`$, since otherwise their product would exceed $`r`$. Put $`A=\{e\in\mathbb N:1\le e\le\sqrt r,\ e\mid r\}\subseteq\{1,\dots,\lfloor\sqrt r\rfloor\}`$. Every positive divisor of $`r`$ belongs to $`A\cup\{r/e:e\in A\}`$, whence $`\tau(r)\le 2|A|\le 2\sqrt r`$. Finally, $`1\le d\le dr=q`$ gives $`\log d\le\log q`$ and thus $`1+\log d\le 1+\log q`$. Using $`\sqrt r\,\sqrt d=\sqrt q`$ gives

```math
\Bigl\|\sum_{v\in(0,X]\cap\mathbb N}\chi(v)\Bigr\|
 \le 2\sqrt r\,\sqrt d\,(1+\log q)
 =2\sqrt q\,(1+\log q).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/PolyaVinogradov/PolyaVinogradov.lean#L30-L63)

```lean
lemma polya_vinogradov (h : χ ≠ 1) (X : ℕ) : ‖∑ v ∈ Ioc 0 X, χ v‖ ≤ 2 * √q * (1 + .log q) := by
  let ⟨M, ⟨r, hr⟩, ψ, _, hψ, E⟩ := exists_isPrimitive_changeLevel_eq χ
  have e (v : ℕ) : χ v = ∑ e ∈ (v.gcd r).divisors, μ e • ψ v := by
    rw [← sum_smul, ← coe_mul_zeta_apply, moebius_mul_coe_zeta, one_apply, ← Int.cast_natCast]
    split <;> grind [Int.cast_natCast, apply_eq_zero_iff, changeLevel_eq_cast_of_dvd',
      coprime_mul_iff_right, isCoprime_iff_coprime]
  grw [funext e, sum_comm' (t' := r.divisors) (s' := fun e ↦ (Ioc 0 (X / e)).image (e * ·)) (by
    rintro v ⟨⟩ <;> simp [Nat.dvd_gcd_iff, le_div_iff_mul_le, dvd_def (b := v), mul_comm]
    aesop), norm_sum_le, sum_le_card_nsmul _ _ (√M * (1 + .log q)) fun d he ↦ ?_, card_le_card
    (t := Ioc 0 r.sqrt ∪ (Ioc 0 r.sqrt).image (r / ·)) fun d he ↦ ?_, card_union_le,
    Finset.card_image_le, congr(√$hr)] <;> clear e <;> simp [zero_lt_iff] at *
  · grw [nat_sqrt_le_real_sqrt]; grind
  -- of two complementary divisors one is at most `√r`
  · cases he.1; cases le_sqrt_of_eq_mul ‹_› <;> aesop
  -- the primitive character: its sums are at most `√M (1 + log M)`
  simp [← mul_sum, ← Int.cast_abs, ne_zero_of_dvd_ne_zero he.2 he.1]
  let f (n : ℕ) := √M * M / 2 * ((↑n)⁻¹ + (↑(M - n))⁻¹)
  grw [norm_le_one, abs_moebius_le_one, ← dft.symm_apply_apply ψ]
  simp_rw [invDFT_apply, ← nsmul_eq_mul', AddChar.map_nsmul_eq_pow, ← smul_sum, @sum_comm _ _ ℕ,
    ← sum_smul, hψ.fourierTransform_eq_inv_mul_gaussSum]
  grw [norm_smul, ← sum_erase _ (a := 0) (by simp [map_zero', ψ.level_one'.mt (by grind)]),
    norm_sum_le_of_le _ (n := (f ·.val)) fun k hk ↦ ?_, ← sum_image (val_injective M).injOn,
    (by grind : image _ _ ⊆ range (M + 1)), ← le_of_dvd _ ⟨r, hr⟩, ← harmonic_le_one_add_log]
  iterate 3 simp [harmonic, field, sum_range_succ', two_mul, f, ↓sum_flip (·⁻¹ : ℕ → ℝ), ← mul_sum]
  -- a geometric sum is at most `1 / sin (π x)`, `x = k / M`, and `sin (π x) ≥ 2 x (1 - x)`
  simp_all [norm_gaussSum_of_isPrimitive]
  obtain ⟨x, c, hx, d⟩ : ∃ x > (0 : ℝ), k.val = M * x ∧ 0 < 1 - x := ⟨k.val / M, by
    simp [field, val_lt, -natCast_val, *]⟩
  grw [← Ico_add_one_add_one_eq_Ioc, geom_sum_Ico (injective_stdAddChar.ne hk ∘ by
    simp) (by simp), norm_div, norm_sub_le, ← (?_ : 2 * (2 * x * (1 - x)) ≤ ‖(_ : ℂ) - 1‖)]
  · simp [val_le, field, ← two_mul, *]
  grw [stdAddChar_apply, toCircle_eq_circleExp, Circle.coe_exp, mul_comm _ I, hx,
    norm_exp_I_mul_ofReal_sub_one, ← le_norm_self, (by field : _ / 2 = 2 * (π / 2 * x)),
    Real.sin_two_mul, ← one_sub_mul_le_cos] <;> simp [field, pi_pos] <;> grind [le_sin_mul]
```
