---
type: lemma
title: "Tight frames with large multiplicities and a p-adic unit coordinate"
status: draft
source:
  kind: note
depends_on: [grh_c0_in_e_mul_one_sub, grh_star_c0_in_e, grh_is_primitive_root_zeta_int, grh_is_tight_frame_zeta_pow, grh_dvd_norm_c0, grh_lt_d, grh_rel_different_gen_dvd_n1, grh_norm_map_chi_fin, grh_phi_algebra_map, grh_phi_mul, grh_valuation_map_rel_different_gen, grh_gap_inst_weil_data_e]
uses_definitions: [grh_parameters_2, grh_parameters_n1, grh_parameters_e, grh_is_tight_frame, grh_period_factor, grh_parameters_k, grh_c0_in_e, grh_zeta_int, grh_rel_different_gen, grh_parameters_alpha, grh_vacuum_root, grh_chi_fin, grh_weil_data, grh_cm_type_2, grh_place_embedding, grh_gal_of_place]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.exists_isTightFrame"
  module: "New.Curve.TightFrameExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/TightFrameExists.lean"
  lines: "90-148"
---

## Statement

Let $`P=(N_0,d)`$ be [admissible parameters](../definitions/grh_parameters_2.md), $`s\in\mathbb N`$, $`N_1=N_1(s)`$ the [natural number](../definitions/grh_parameters_n1.md) $`N_1`$, and $`E_s`$ the [cyclotomic field attached](../definitions/grh_parameters_e.md) to $`P`$ and $`s`$, with chosen complex embeddings $`\Phi_\tau`$ at its infinite places $`\tau`$. Let $`p`$ be a prime and $`\iota_p\colon\mathbb C\to\mathbb C_p`$ a $`p`$-adic place. Let $`m,R\in\mathbb N`$ with

```math
(d\,N_1)^6\,(R+1)\le m.
```

Then there are a finite index set $`I`$, a family $`v\colon I\to E_s`$ and multiplicities $`c\colon I\to\mathbb N`$ such that $`(v,c)`$ is a [tight frame](../definitions/grh_is_tight_frame.md) of length $`m`$, $`c_i\ge R`$ for every $`i\in I`$, and for some $`i\in I`$,

```math
\bigl|\iota_p\bigl(\varpi_s\,\overline{\Phi_\tau(v_i)}\bigr)\bigr|_p=1\qquad\text{for every infinite place }\tau\text{ of }E_s,
```

where $`\varpi_s`$ is the [normalized period factor](../definitions/grh_period_factor.md) and $`|\cdot|_p`$ is the norm of $`\mathbb C_p`$.

## Proof

**Notation.** Write $`N=N_1(s)`$ and $`n=\lfloor(d+1)/4\rfloor`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ be the [imaginary quadratic field](../definitions/grh_parameters_k.md) and $`E=E_s`$. Let $`c_0\in\mathcal O_E`$ be the [image](../definitions/grh_c0_in_e.md) of $`(1+i\sqrt d)/2`$, and let $`\zeta\in\mathcal O_E`$ be the [chosen primitive](../definitions/grh_zeta_int.md) $`N`$-th root of unity. By [its primitivity](grh_is_primitive_root_zeta_int.md) in $`\mathcal O_E`$, $`\zeta^N=1`$, and $`\zeta^k=1`$ implies $`N\mid k`$. Let $`\delta=\Phi_N'(\zeta)\in\mathcal O_E`$ be the [relative different generator](../definitions/grh_rel_different_gen.md). We use the following facts.

- $`N\ge 1`$: indeed $`N_0\mid 2(d+1)`$ forces $`N_0>0`$, so $`N\ge N_0\ge18480`$.
- $`d>64`$, by [the lower bound](grh_lt_d.md) for $`d`$. Hence $`n\ge16`$ and $`2n\le(d+1)/2\le d`$.
- Every prime $`q\mid N`$ divides $`n`$, by [this divisibility](grh_dvd_norm_c0.md).
- $`c_0(1-c_0)=n`$ in $`\mathcal O_E`$, by [the norm](grh_c0_in_e_mul_one_sub.md) of $`c_0`$.
- $`\Phi_\sigma(c_0)=\mathsf c_0:=(1+i\sqrt d)/2\in\mathbb C`$ for every infinite place $`\sigma`$, by [the embeddings](grh_phi_algebra_map.md) on $`K`$.

By [the Weil datum](grh_gap_inst_weil_data_e.md) on $`E`$, the finite idele of the Weil datum is the [finite idele](../definitions/grh_parameters_alpha.md) $`\alpha=\alpha(P,s)`$. Its inverse has component $`\delta`$ at the places $`v`$ with $`c_0\in\mathfrak p_v`$ and component $`1`$ elsewhere. Write $`x\mapsto x^\star`$ for the CM conjugation of $`E`$. For every ring homomorphism $`\varphi\colon E\to\mathbb C`$ we have $`\varphi(x^\star)=\overline{\varphi(x)}`$. Indeed, $`\varphi`$ maps the totally real subfield $`E^+`$ into $`\mathbb R`$. The embeddings $`\varphi`$ and $`\overline\varphi`$ both extend $`\varphi|_{E^+}`$, and $`\overline\varphi\ne\varphi`$ because $`E`$ is totally complex. The extensions of $`\varphi|_{E^+}`$ to the quadratic extension $`E`$ are exactly $`\varphi`$ and $`\varphi\circ\star`$, so $`\overline\varphi=\varphi\circ\star`$.

**Claim 1 (a cyclotomic identity).** Let $`l`$ be a prime factor of $`N`$. Then there are $`r_l,M_l\in\mathbb N`$ and $`V_l\in\mathcal O_E`$ with the following properties: $`N=lr_l`$; $`M_l\le N`$; a prime factor $`q`$ of $`N`$ divides $`M_l`$ if and only if $`q\ne l`$; $`V_l\mid M_l`$ in $`\mathcal O_E`$; and

```math
\delta\,(\zeta^{r_l}-1)\,M_l=N\,V_l .
```

*Proof.* Put $`r=N/l`$ and write $`r=l^aM`$ with $`l\nmid M`$. Then $`N=l^{a+1}M`$, so $`M\mid N`$ and $`M\le N`$. A prime $`q\mid N`$ with $`q\ne l`$ divides $`M`$, and $`l\nmid M`$. Put $`M_l=M`$ and $`r_l=r`$.

First, there is the polynomial identity in $`\mathbb Z[X]`$

```math
\Phi_N(X)\,\Phi_M\bigl(X^{l^a}\bigr)=\Phi_M\bigl(X^{l^{a+1}}\bigr).
```

Both sides are monic, and the right side divides $`X^{l^{a+1}M}-1`$, so it has distinct complex roots. Its roots are the $`x`$ for which $`x^{l^{a+1}}`$ is a primitive $`M`$-th root of unity. Since $`\gcd(l,M)=1`$, these are the $`x`$ of order $`l^bM`$ with $`0\le b\le a+1`$. Likewise the roots of $`\Phi_M(X^{l^a})`$ are the $`x`$ of order $`l^bM`$ with $`b\le a`$, and the roots of $`\Phi_N`$ are those of order $`l^{a+1}M`$. The degrees match: $`l^{a+1}\varphi(M)=l^a\varphi(M)+l^a(l-1)\varphi(M)`$. So both sides are the same monic polynomial.

Next, differentiate this identity and evaluate at $`\zeta`$. In the characteristic-zero domain $`\mathcal O_E`$, the primitive $`N`$-th root $`\zeta`$ is a root of $`\Phi_N`$. This gives

```math
\delta\,\Phi_M(\zeta^{l^a})=l^{a+1}\zeta^{l^{a+1}-1}\Phi_M'(\zeta^{l^{a+1}}).
```

Also $`Y^M-1=\Phi_M(Y)h(Y)`$ for some $`h\in\mathbb Z[Y]`$, so $`\zeta^r-1=(\zeta^{l^a})^M-1=\Phi_M(\zeta^{l^a})h(\zeta^{l^a})`$. Multiplying by $`M\,h(\zeta^{l^a})`$ gives $`\delta(\zeta^r-1)M=NV`$ with $`V:=\zeta^{l^{a+1}-1}\Phi_M'(\zeta^{l^{a+1}})h(\zeta^{l^a})\in\mathcal O_E`$.

It remains to show $`V\mid M`$. Since $`r\mid N`$ and $`r< N`$, the divisors of $`r`$ are divisors of $`N`$ different from $`N`$. So $`X^N-1=\prod_{e\mid N}\Phi_e`$ is divisible by $`(X^r-1)\Phi_N=\prod_{e\mid r}\Phi_e\cdot\Phi_N`$; write $`X^N-1=(X^r-1)\Phi_N(X)q(X)`$. Differentiating at $`\zeta`$ and multiplying by $`\zeta`$ gives $`N=(\zeta^r-1)\,\delta\,q(\zeta)\zeta`$. Then $`NVq(\zeta)\zeta=\delta(\zeta^r-1)Mq(\zeta)\zeta=NM`$. Since $`N\ne0`$ in the domain $`\mathcal O_E`$, this gives $`M=V\,q(\zeta)\zeta`$. Put $`V_l=V`$. $`\square`$

**Claim 2.** (i) $`N\mid n^N`$. (ii) There is an integer $`0\le z< N`$ with $`N\mid nz^2+z+1`$.

*Proof.* (i) Let $`q`$ be a prime dividing $`N`$. Then $`q\mid n`$, and $`v_q(N)\le\log_2N< N\le N\,v_q(n)=v_q(n^N)`$. (ii) Consider the map $`y\mapsto ny^2+y`$ on $`\mathbb Z/N`$. Suppose $`na^2+a=nb^2+b`$. Then $`(a-b)(1+n(a+b))=0`$. By (i), $`(n(a+b))^N=n^N(a+b)^N=0`$, so $`n(a+b)`$ is nilpotent and $`1+n(a+b)`$ is a unit. Hence $`a=b`$. The map is therefore injective on the finite set $`\mathbb Z/N`$, hence surjective. Take $`z\in[0,N)`$ representing a preimage of $`-1`$. $`\square`$

Fix $`f,e\in\mathbb N`$ with $`n^N=Nf`$ and $`nz^2+z+1=Ne`$. Put $`t=1-c_0+nz\in\mathcal O_E`$. Using $`c_0-c_0^2=n`$,

```math
t\,(c_0+nz)=c_0-c_0^2+nz+n^2z^2=n(nz^2+z+1)=nNe,\qquad c_0(1-z+c_0z)+t=1+z(c_0^2-c_0+n)=1. \qquad(*)
```

**Claim 3 (two coins).** Let $`C,N\ge1`$ be coprime and $`k\ge(N-1)(C-1)`$. Then $`k=AC+BN`$ for some $`A,B\in\mathbb N`$.

*Proof.* Since $`C`$ is invertible mod $`N`$, there is $`A\in\{0,\dots,N-1\}`$ with $`AC\equiv k\pmod N`$. Then $`k-AC\ge(N-1)(C-1)-(N-1)C=-(N-1)>-N`$, and $`N\mid k-AC`$. So $`k-AC=BN`$ with $`B\ge0`$. $`\square`$

**Step 1 (the frame).** Let $`L`$ be the set of prime factors of $`N`$. For $`l\in L`$ take $`r_l,M_l,V_l`$ from Claim 1, and put $`a_l=\zeta^{r_l}`$, a primitive $`l`$-th root of unity in $`\mathcal O_E`$. For $`l\in L`$, $`0\le j< r_l`$ and $`0\le k,i< l`$, put

```math
u_{l,j,k,i}=\zeta^j\Bigl([k=0]\,a_l^i+T_l\,(a_l^i-a_l^k)\Bigr)\in E,\qquad T_l=\frac{tM_l}{N},
```

with $`[k=0]=1`$ if $`k=0`$ and $`0`$ otherwise. Put

```math
C=\sum_{l\in L}\Bigl(N+M_l\bigl(1+2n(z+lM_le)\bigr)\Bigr).
```

*$`C`$ is coprime to $`N`$.* Let $`q\in L`$. For $`l\ne q`$ the $`l`$-term is $`\equiv0\pmod q`$, since $`q\mid N`$ and $`q\mid M_l`$. The $`q`$-term is $`\equiv M_q\pmod q`$, since $`q\mid N`$ and $`q\mid n`$. As $`q\nmid M_q`$, $`q\nmid C`$. Also $`C\ge N\ge1`$, because $`L\neq\varnothing`$.

*Size.* We have $`|L|\le N`$, $`M_l\le N`$, $`l\le N`$ and $`z\le N-1`$. Also $`Ne=nz^2+z+1\le n(N-1)^2+N\le nN^2`$, because $`N\le n(2N-1)`$; so $`e\le nN`$. Each term is therefore at most $`2N+2nN^2+2n^2N^4\le 2N+dN^2+d^2N^4\le3d^2N^4`$, using $`2n\le d`$ and $`2n^2\le d^2`$. So $`C\le3d^2N^5`$. Hence $`C+N\le4d^2N^5\le(dN)^6`$ and $`(N-1)(C-1)\le NC\le3d^2N^6\le(dN)^6`$. Then

```math
R(C+N)+(N-1)(C-1)\le(dN)^6(R+1)\le m .
```

So $`k:=m-R(C+N)\ge(N-1)(C-1)`$. Claim 3 gives $`A,B\in\mathbb N`$ with $`AC+BN=m-R(C+N)`$.

Let $`I`$ be the disjoint union of the finite set $`I_1=\{(l,j,k,i)\}`$ above and $`I_2=\{0,\dots,N-1\}`$. Set $`v_{(l,j,k,i)}=u_{l,j,k,i}`$ with multiplicity $`A+R`$, and $`v_h=\zeta^h`$ for $`h\in I_2`$ with multiplicity $`B+R`$. Then $`c_i\ge R`$ for every $`i\in I`$.

**Step 2 (Gram sums).** Fix infinite places $`\sigma,\tau`$ and put $`\gamma=\Phi_\sigma(\zeta)\overline{\Phi_\tau(\zeta)}`$. By [the tight frame](grh_is_tight_frame_zeta_pow.md) of $`\zeta`$-powers with multiplicity $`1`$, $`\sum_{h< N}\gamma^h=N[\sigma=\tau]`$. With multiplicity $`B+R`$, the block $`I_2`$ contributes $`(B+R)N[\sigma=\tau]`$.

Fix $`l\in L`$, and write $`r=r_l`$, $`a=a_l`$, $`T=T_l`$. Put $`\alpha_0=\Phi_\sigma(a)`$ and $`\beta_0=\overline{\Phi_\tau(a)}`$. These are images of the primitive $`l`$-th root $`a`$ under the injective ring homomorphisms $`\Phi_\sigma`$ and $`\overline{\Phi_\tau}`$, so they are primitive $`l`$-th roots of unity in $`\mathbb C`$. Since $`l\ge2`$, $`\sum_{i< l}\alpha_0^i=\sum_{i< l}\beta_0^i=0`$. Also $`\gamma^r=\alpha_0\beta_0`$. The map $`(j,i)\mapsto j+ri`$ is a bijection $`[0,r)\times[0,l)\to[0,N)`$, so with $`G=\sum_{i< l}(\alpha_0\beta_0)^i`$,

```math
\Bigl(\sum_{j< r}\gamma^j\Bigr)G=\sum_{h< N}\gamma^h=N[\sigma=\tau].
```

Put $`X=\Phi_\sigma(T)`$ and $`Y=\overline{\Phi_\tau(T)}`$, and write $`\epsilon_k=[k=0]`$. Then $`\Phi_\sigma(u_{l,j,k,i})\overline{\Phi_\tau(u_{l,j,k,i})}=\gamma^j\bigl((\epsilon_k+X)\alpha_0^i-X\alpha_0^k\bigr)\bigl((\epsilon_k+Y)\beta_0^i-Y\beta_0^k\bigr)`$. Sum over $`i`$ using $`\sum_i\alpha_0^i=\sum_i\beta_0^i=0`$. The bracket product then sums to $`(\epsilon_k+X)(\epsilon_k+Y)G+lXY(\alpha_0\beta_0)^k`$. Summing over $`k`$ gives $`(1+X+Y+lXY)G+lXYG`$. Hence

```math
\sum_{j,k,i}\Phi_\sigma(u_{l,j,k,i})\overline{\Phi_\tau(u_{l,j,k,i})}=N[\sigma=\tau]\,(1+X+Y+2lXY).
```

For $`\sigma=\tau`$: $`\Phi_\sigma(t)=1-\mathsf c_0+nz=:t_{\mathbb C}`$, so $`X=t_{\mathbb C}M_l/N`$ and $`Y=\overline{t_{\mathbb C}}M_l/N`$. Since $`\overline{\mathsf c_0}=1-\mathsf c_0`$, we get $`t_{\mathbb C}+\overline{t_{\mathbb C}}=1+2nz`$. Applying $`\Phi_\sigma`$ to $`(*)`$ gives $`|t_{\mathbb C}|^2=(1-\mathsf c_0+nz)(\mathsf c_0+nz)=nNe`$. Therefore

```math
N(1+X+Y+2lXY)=N+M_l(1+2nz)+2lM_l^2ne=N+M_l\bigl(1+2n(z+lM_le)\bigr).
```

Summing over $`l`$, the block $`I_1`$ contributes $`(A+R)C[\sigma=\tau]`$. The total is $`\bigl((A+R)C+(B+R)N\bigr)[\sigma=\tau]=m[\sigma=\tau]`$. This is condition 2 of a [tight frame](../definitions/grh_is_tight_frame.md) of length $`m`$.

**Step 3 (integrality).** For $`h\in I_2`$, condition 1 holds by [the tight frame](grh_is_tight_frame_zeta_pow.md) of $`\zeta`$-powers. Fix $`(l,j,k,i)\in I_1`$ and write $`u=u_{l,j,k,i}`$, $`a=a_l`$.

First, let $`y\in\mathcal O_E`$ with $`ytM_l(a-1)=Nc'`$ for some $`c'\in\mathcal O_E`$. Then $`yu\in\mathcal O_E`$. Indeed $`a-1`$ divides $`a^i-1`$ and $`a^k-1`$, so $`a^i-a^k=g(a-1)`$ with $`g\in\mathcal O_E`$. Then $`yu=\zeta^j\bigl(y[k=0]a^i+c'g\bigr)`$.

- For $`y=\delta`$: $`\delta tM_l(a-1)=tNV_l`$ by Claim 1, so $`\delta u\in\mathcal O_E`$.
- For $`y=c_0^N`$: write $`c_0^N-(-nz)^N=(c_0+nz)w`$ with $`w\in\mathcal O_E`$. By $`(*)`$, $`c_0^Nt=nNe\,w+(-z)^Nn^Nt=N\bigl(new+f(-z)^Nt\bigr)`$. So $`N\mid c_0^NtM_l(a-1)`$, and $`c_0^Nu\in\mathcal O_E`$.

Now let $`w`$ be a finite place. If $`c_0\in\mathfrak p_w`$, then $`(\alpha^{-1}u)_w=\delta u\in\mathcal O_E\subseteq\mathcal O_{E_w}`$. If $`c_0\notin\mathfrak p_w`$, then $`c_0`$ is a $`w`$-unit, $`(\alpha^{-1}u)_w=u`$, and $`|u|_w=|c_0^Nu|_w\le1`$. So $`\alpha^{-1}u\in\widehat{\mathcal O}_E`$. This is condition 1, and $`(v,c)`$ is a tight frame of length $`m`$.

**Claim 4 (the size of the period factor).** For an infinite place $`\tau`$ let $`\sigma_\tau(x)=\iota_p(\Phi_\tau(x^\star))`$, an embedding $`E\to\mathbb C_p`$. Put $`\mathfrak P_\tau=\{x\in\mathcal O_E:|\sigma_\tau(x)|_p<1\}`$, the prime of the finite place $`w_\tau`$ induced by $`\sigma_\tau`$. Then

```math
|\iota_p(\varpi_s)|_p=\begin{cases}|\sigma_\tau(\delta)|_p,&c_0\in\mathfrak P_\tau,\\ 1,&c_0\notin\mathfrak P_\tau.\end{cases}
```

*Proof.* Let $`f`$ be the number of infinite places of $`E`$, and let $`\hat\sigma_v`$ be the extension of $`\sigma_v`$ to $`\mathbb A_{E,f}`$ (projection to $`E_{w_v}`$, then the continuous extension). By the [definition](../definitions/grh_parameters_alpha.md) of $`\alpha`$, $`\hat\sigma_v(\alpha)=\sigma_v(\delta)^{-1}`$ if $`c_0\in\mathfrak P_v`$ and $`\hat\sigma_v(\alpha)=1`$ otherwise. By the [definition of the period factor](../definitions/grh_period_factor.md), $`\varpi_s=v_s/u_0`$ with $`|\iota_p(u_0)|_p=1`$. The [vacuum root](../definitions/grh_vacuum_root.md) is a principal $`f`$-th root, so $`v_s^f=\chi_f(\alpha)^{-1}`$. By [the norm formula for the finite-idele character](grh_norm_map_chi_fin.md),

```math
|\iota_p(\varpi_s)|_p^f=|\iota_p(\chi_f(\alpha))|_p^{-1}=\prod_v|\hat\sigma_v(\alpha)|_p^{-1}.
```

It suffices to show that $`|\hat\sigma_v(\alpha)|_p=|\hat\sigma_\tau(\alpha)|_p`$ for every $`v`$; then taking positive $`f`$-th roots gives the claim. By $`\overline{c_0}=1-c_0`$ [↗](grh_star_c0_in_e.md) and the embeddings on $`K`$, $`\sigma_v(c_0)=\iota_p(1-\mathsf c_0)`$ for every $`v`$. So the condition $`c_0\in\mathfrak P_v`$ does not depend on $`v`$. When it holds, write $`v=\tau\cdot v'`$ in the group of places. [The embeddings differ by automorphisms](grh_phi_mul.md), so $`\Phi_v=\Phi_\tau\circ g`$ with $`g\in\mathrm{Gal}(E/K)`$ the [automorphism corresponding](../definitions/grh_gal_of_place.md) to $`v'`$. Hence $`\sigma_v(\delta)=\sigma_\tau(h(\delta))`$ for the automorphism $`h=\star\circ g\circ\star`$ of $`E`$, which preserves $`\mathcal O_E`$. The function $`x\mapsto|\sigma_\tau(x)|_p`$ is a power of the $`w_\tau`$-adic absolute value. [Injective endomorphisms](grh_valuation_map_rel_different_gen.md) of $`\mathcal O_E`$ preserve every valuation of $`\delta`$, so $`|\sigma_\tau(h(\delta))|_p=|\sigma_\tau(\delta)|_p`$. $`\square`$

**Claim 5.** For each $`\tau`$: (i) $`|\sigma_\tau(x)|_p\le1`$ for $`x\in\mathcal O_E`$; (ii) $`\mathfrak P_\tau`$ is a prime ideal; (iii) for $`k\in\mathbb Z`$, $`k\in\mathfrak P_\tau`$ if and only if $`p\mid k`$.

*Proof.* (i) $`\sigma_\tau(x)`$ is integral over $`\mathbb Z`$, and the valuation ring of $`\mathbb C_p`$ is integrally closed and contains $`\mathbb Z`$. (ii) $`\mathfrak P_\tau`$ is the preimage of the maximal ideal of that valuation ring. (iii) $`\mathfrak P_\tau\cap\mathbb Z`$ is a prime ideal of $`\mathbb Z`$ containing $`p`$ (since $`|p|_p<1`$) and not $`1`$, so it equals $`p\mathbb Z`$. $`\square`$

**Step 4 (a unit coordinate, case $`|\iota_p(\varpi_s)|_p=1`$).** Take the index $`0\in I_2`$. Then $`v_0=1`$ and $`|\iota_p(\varpi_s\overline{\Phi_\tau(1)})|_p=|\iota_p(\varpi_s)|_p=1`$ for every $`\tau`$.

**Step 5 (case $`|\iota_p(\varpi_s)|_p\ne1`$).** Fix an infinite place $`\tau_0`$. By Claim 4, $`c_0\in\mathfrak P_{\tau_0}`$ and $`|\sigma_{\tau_0}(\delta)|_p\ne1`$. By Claim 5(i), this means $`\delta\in\mathfrak P_{\tau_0}`$. Since $`\delta`$ [divides](grh_rel_different_gen_dvd_n1.md) $`N`$, $`N\in\mathfrak P_{\tau_0}`$, so $`p\mid N`$ by Claim 5(iii). Hence $`l:=p\in L`$.

Take the index $`(p,0,1,0)\in I_1`$. This is valid because $`r_p\ge1`$ and $`1< p`$. Its vector is $`u=T_p(1-a_p)=tM_p(1-\zeta^{r_p})/N`$, and by Claim 1, $`\delta u=-tV_p`$.

Let $`\tau`$ be any infinite place. By Claim 4 (the case distinction does not depend on $`\tau`$), $`c_0\in\mathfrak P_\tau`$ and $`|\iota_p(\varpi_s)|_p=|\sigma_\tau(\delta)|_p`$. Since $`\iota_p(\overline{\Phi_\tau(u)})=\iota_p(\Phi_\tau(u^\star))=\sigma_\tau(u)`$,

```math
\bigl|\iota_p\bigl(\varpi_s\overline{\Phi_\tau(u)}\bigr)\bigr|_p=|\sigma_\tau(\delta)|_p\,|\sigma_\tau(u)|_p=|\sigma_\tau(-tV_p)|_p .
```

As $`-tV_p\in\mathcal O_E`$, this is at most $`1`$ by Claim 5(i). Suppose it were less than $`1`$. Then $`tV_p\in\mathfrak P_\tau`$. Together with $`c_0\in\mathfrak P_\tau`$, $`(*)`$ gives $`V_p=c_0(1-z+c_0z)V_p+tV_p\in\mathfrak P_\tau`$. Since $`V_p\mid M_p`$, also $`M_p\in\mathfrak P_\tau`$, so $`p\mid M_p`$ by Claim 5(iii). This contradicts Claim 1, because $`p\nmid M_p`$. Hence the value is $`1`$ for every $`\tau`$.

**Step 6 (conclusion).** Steps 1 to 3 give a finite family $`(v,c)`$ that is a tight frame of length $`m`$ with $`c_i\ge R`$ for all $`i`$. Steps 4 and 5 give an index $`i`$ with $`|\iota_p(\varpi_s\overline{\Phi_\tau(v_i)})|_p=1`$ for every infinite place $`\tau`$. $`\blacksquare`$

## Formalization

```lean
lemma Parameters.exists_isTightFrame {m R} (hR : (P.d * P.N₁ s) ^ 6 * (R + 1) ≤ m) :
    ∃ I, ∃ (_ : Fintype I) (v c : I → _), IsTightFrame v c m ∧ (∀ i, R ≤ c i) ∧ ∃ i, ∀ τ, ‖ιₚ
    (P.periodFactor s * conj (Φ τ (v i : P.E s)))‖ = 1 :=
```
