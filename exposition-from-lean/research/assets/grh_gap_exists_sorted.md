---
type: lemma
title: "Sorting the exponents of a pro-Iwahori fixed vector by absolute value"
status: draft
source:
  kind: note
depends_on: [grh_gap_apply_monomial_translate, grh_iwahori_operator_mul]
uses_definitions: [lib_pro_p_iwahori_gln, grh_is_exponent, grh_torus_char_2, grh_compact_mean, grh_norm_abs_char, lib_standard_parahoric_gln]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsExponent.exists_sorted"
  module: "Lib.LocalGL.Iwahori.SortedExponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/SortedExponents.lean"
  lines: "30-84"
---

## Statement

Let $`F`$ be a field with a valuation $`v`$ valued in the multiplicative copy of $`\mathbb Z`$ with zero adjoined (writing $`\exp(k)`$ for the value corresponding to $`k\in\mathbb Z`$), with compact valuation ring $`\mathcal O_F`$, and let $`\varpi\in F^\times`$ with $`v(\varpi)=\exp(-1)`$. Let $`N\in\mathbb N`$, write $`I=\{0,\ldots,N-1\}`$, and let $`\rho`$ be a smooth complex representation of $`\mathrm{GL}_N(F)`$ on $`V`$. Let $`x\in V`$ lie in the level space of the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md) $`I(1)`$, and let $`\tau\colon(F^\times)^I\to\mathbb C`$ satisfy:

1. $`\rho(\mathrm{diag}(t))x=\tau(t)x`$ for every $`t`$ whose diagonal matrix lies in $`\mathrm{GL}_N(\mathcal O_F)`$;
2. for every permutation $`\sigma`$ of $`I`$ such that $`\tau(e_i(u))=\tau(e_{\sigma(i)}(u))`$ for all $`i\in I`$ and all $`u\in F^\times`$ with $`v(u)=1`$, where $`e_i(u)`$ has entry $`u`$ at $`i`$ and $`1`$ elsewhere, there is $`c\in\mathbb C`$ with $`\rho(P_\sigma)x=cx`$, $`P_\sigma`$ being the permutation matrix.

Let $`\theta=(\theta_i)_{i\in I}`$ be characters of $`F^\times`$, let $`\chi_\theta`$ be the [associated character of the torus](../definitions/grh_torus_char_2.md), and let $`\ell`$ be an [exponent](../definitions/grh_is_exponent.md) for $`\chi_\theta`$ with $`\ell(x)\ne0`$. Then there is a permutation $`\sigma`$ of $`I`$ such that $`i\mapsto|\theta_{\sigma(i)}(\varpi)|`$ is nonincreasing and there is an exponent $`\ell'`$ for $`\chi_{\theta\circ\sigma}`$ with $`\ell'\bigl(\rho(P_{\sigma^{-1}})x\bigr)\ne0`$.

## Proof

**Notation.** Write $`\mathfrak p=\{a\in F: v(a)<1\}`$, $`\mathcal O_F^\times=\{a:v(a)=1\}`$ and $`q=|\mathcal O_F/\mathfrak p|`$. Write $`e=e_{I(1)}`$ for the [averaging operator](../definitions/grh_compact_mean.md) over $`I(1)`$ and $`V^{I(1)}`$ for the $`I(1)`$-fixed vectors. For $`a\ne b`$ in $`I`$ and $`c\in F`$ put $`X_{ab}(c)=1+cE_{ab}`$. The permutation matrix satisfies $`P_\sigma e_k=e_{\sigma(k)}`$, so $`\sigma\mapsto P_\sigma`$ is a homomorphism, and

```math
\mathrm{diag}(t)P_\sigma=P_\sigma\mathrm{diag}(t\circ\sigma),\qquad P_\sigma X_{ab}(c)=X_{\sigma(a)\sigma(b)}(c)P_\sigma .
```

For $`u\in F^\times`$ and $`a\in I`$, $`e_a(u)\in(F^\times)^I`$ is as in the statement, and $`e_b(u)\circ\mu^{-1}=e_{\mu(b)}(u)`$ for a permutation $`\mu`$. A family $`t`$ is dominant ($`t\in T^+`$) if $`v(t_a)\le v(t_b)`$ whenever $`a\le b`$. The [normalized absolute value](../definitions/grh_norm_abs_char.md) is $`|u|_F=q^{\log v(u)}`$, so $`|\varpi|_F=q^{-1}`$.

**Step 0 (standard facts).**

(a) The residue field is finite and $`q\ge2`$. Indeed $`\mathfrak p`$ is open in the compact ring $`\mathcal O_F`$, so $`\mathcal O_F/\mathfrak p`$ is compact and discrete. Every $`k\in I(1)`$ has $`v(k_{aa})=1`$, since $`v(k_{aa}-1)<1`$.

(b) By the description of the pro-$`p`$ [Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md): $`X_{ab}(c)\in I(1)`$ if $`a< b`$ and $`v(c)\le1`$, or if $`v(c)<1`$. If $`u\in(\mathcal O_F^\times)^I`$ and $`k\in I(1)`$, then $`\mathrm{diag}(u)k\mathrm{diag}(u)^{-1}\in I(1)`$, because its entries are $`k_{ab}u_a/u_b`$, of the same valuations as $`k_{ab}`$, with the same diagonal. For the [standard parahoric](../library/iwahori_bruhat_decomposition/definitions/lib_standard_parahoric_gln.md) $`\mathcal P_{\mathrm{id}}`$ attached to $`c=\mathrm{id}`$ (the Iwahori subgroup), every $`g\in\mathcal P_{\mathrm{id}}`$ with $`v(g_{aa}-1)<1`$ for all $`a`$ lies in $`I(1)`$.

(c) *Averaging.* Let $`z\in V`$. In the definition of $`e`$, the subgroup $`H_0\le I(1)`$ fixing every vector of the finite orbit $`I(1)z`$ is open and normal in $`I(1)`$: if $`n`$ fixes every $`hz`$, then $`h^{-1}nh`$ fixes $`h'z`$ because $`h^{-1}nhh'z=h^{-1}(hh'z)`$. Moreover $`H_0\times H_0\le S_z`$. Each coset of $`S_z`$ is a union of $`[S_z:H_0\times H_0]`$ cosets of $`H_0\times H_0`$, on which $`f_z`$ is constant. Hence

```math
e z=|I(1)/H_0|^{-2}\sum_{a,b\in I(1)/H_0}\rho(a^{-1}b)z=|I(1)/H_0|^{-1}\sum_{h\in I(1)/H_0}\rho(h)z ,
```

and the same formula holds with $`H_0`$ replaced by any smaller open normal subgroup. Taking $`H_0`$ small enough for two vectors at once gives: (M1) $`\rho(h)ez=ez`$ and $`e(\rho(h)z)=ez`$ for $`h\in I(1)`$, so $`ez\in V^{I(1)}`$; (M2) if $`\varphi`$ is linear and $`\varphi(\rho(h)z)=\kappa`$ for all $`h\in I(1)`$, then $`\varphi(ez)=\kappa`$.

**Step 1 (the sorting principle).** Let $`f\colon I\to\mathbb R`$ and let $`\mathsf P`$ be a property of permutations of $`I`$. Assume $`\mathsf P(\sigma_0)`$ for some $`\sigma_0`$, and assume: whenever $`\mathsf P(\sigma)`$, $`j=i+1`$ and $`f(\sigma(i))< f(\sigma(j))`$, then $`\mathsf P(\sigma\circ(i\ j))`$. Then some $`\sigma`$ satisfies $`\mathsf P(\sigma)`$ with $`f\circ\sigma`$ nonincreasing.

*Proof.* Among the finitely many $`\sigma`$ with $`\mathsf P(\sigma)`$ choose one for which $`f\circ\sigma\in\mathbb R^I`$ is maximal in the lexicographic order. If $`f\circ\sigma`$ is not nonincreasing, there is $`i`$ with $`f(\sigma(i))< f(\sigma(i+1))`$. Then $`\sigma'=\sigma\circ(i\ i{+}1)`$ satisfies $`\mathsf P`$, and $`f\circ\sigma'`$ agrees with $`f\circ\sigma`$ before $`i`$ and has the larger value $`f(\sigma(i+1))`$ at $`i`$. So $`f\circ\sigma'`$ is lexicographically larger, a contradiction.

We apply this with $`f(k)=|\theta_k(\varpi)|`$ and $`\mathsf P(\sigma)`$: there is an [exponent](../definitions/grh_is_exponent.md) $`\ell'`$ for $`\chi_{\theta\circ\sigma}`$ with $`\ell'(\rho(P_{\sigma^{-1}})x)\ne0`$. $`\mathsf P(\mathrm{id})`$ holds with $`\ell'=\ell`$. The rest of the proof verifies the exchange hypothesis. That gives a $`\sigma`$ as claimed.

**Step 2 (setup of the exchange).** Fix $`\sigma`$, $`i`$ and $`j=i+1`$ with

```math
|\theta_{\sigma(i)}(\varpi)|<|\theta_{\sigma(j)}(\varpi)|,
```

and an exponent $`\ell`$ for $`\xi:=\chi_{\theta\circ\sigma}`$ with $`\ell(y_0)\ne0`$, where $`y_0=\rho(P_{\sigma^{-1}})x`$. Put $`s=(i\ j)`$, $`\pi=\sigma s`$, $`s'=\sigma s\sigma^{-1}=(\sigma(i)\ \sigma(j))`$, and $`y=\rho(P_{\pi^{-1}})x=\rho(P_s)y_0`$. Define the linear forms $`\lambda=\ell\circ\rho(P_s)`$ and $`S=\lambda\circ e`$, and for $`t\in(F^\times)^I`$ put $`U_tz=\rho(\mathrm{diag}t)\,ez`$. Note $`\lambda(y)=\ell(y_0)\ne0`$, since $`P_s^2=1`$. We must find an exponent $`\ell'`$ for $`\chi_{\theta\circ\pi}`$ with $`\ell'(y)\ne0`$.

**Claim 1 (consequences of being an exponent).** (i) $`\ell(ez)=\ell(z)`$; (ii) $`\ell(\rho(k)z)=\ell(z)`$ for $`k\in I(1)`$; (iii) $`\ell(\rho(\mathrm{diag}u)z)=\xi(u)\ell(z)`$ for $`u\in(\mathcal O_F^\times)^I`$; (iv) $`\ell(U_tz)=\xi(t)\ell(z)`$ for $`t\in T^+`$.

*Proof.* (iv) is the definition, and (i) is (iv) with $`t=1`$. (ii): $`\ell(\rho(k)z)=\ell(e\rho(k)z)=\ell(ez)=\ell(z)`$ by (i) and (M1). (iii): put $`g=\mathrm{diag}u`$. For $`k\in I(1)`$, $`gkg^{-1}\in I(1)`$ by Step 0(b), so by (ii) $`\ell(\rho(g)\rho(k)z)=\ell(\rho(gkg^{-1})\rho(g)z)=\ell(\rho(g)z)`$. By (M2), $`\ell(\rho(g)ez)=\ell(\rho(g)z)`$. Since $`u`$ is dominant (all valuations are $`1`$), the left side is $`\xi(u)\ell(z)`$.

**Claim 2 (characters).** (i) $`\chi_{\theta\circ\pi}(t)=\xi(t\circ s)\,|t_i/t_j|_F`$ for all $`t`$. (ii) Let $`w_k=\varpi`$ for $`k\le i`$ and $`w_k=1`$ for $`k\ge j`$. Then $`w\in T^+`$, and $`w\circ s=w\,e_j(\varpi)\,e_i(\varpi^{-1})`$. (iii) $`\xi(w\circ s)=q\,\theta_{\sigma(j)}(\varpi)\theta_{\sigma(i)}(\varpi)^{-1}\xi(w)`$. (iv) $`\chi_{\theta\circ\pi}(w)=q^{-1}\xi(w\circ s)`$.

*Proof.* By the definition of the [torus character](../definitions/grh_torus_char_2.md), reindexing $`k\mapsto s(k)`$ gives $`\xi(t\circ s)=\prod_k\theta_{\pi(k)}(t_k)|t_k|_F^{N-1-s(k)}`$. The quotient by $`\chi_{\theta\circ\pi}(t)=\prod_k\theta_{\pi(k)}(t_k)|t_k|_F^{N-1-k}`$ is $`|t_i|_F^{i-j}|t_j|_F^{j-i}=|t_j/t_i|_F`$, since $`j-i=1`$. This proves (i). (ii) is immediate: $`v(w_k)=\exp(-1)`$ for $`k\le i`$ and $`1`$ for $`k\ge j`$. (iii): by (ii) and multiplicativity,

```math
\frac{\xi(w\circ s)}{\xi(w)}=\theta_{\sigma(j)}(\varpi)|\varpi|_F^{N-1-j}\cdot\theta_{\sigma(i)}(\varpi)^{-1}|\varpi|_F^{-(N-1-i)}=q\,\frac{\theta_{\sigma(j)}(\varpi)}{\theta_{\sigma(i)}(\varpi)} .
```

(iv): by (i), $`\chi_{\theta\circ\pi}(w)=\xi(w\circ s)|\varpi|_F`$.

**Claim 3 (transvections fixing vectors).** (i) If $`\mu`$ is a permutation, $`a\ne b`$, $`\mu(a)<\mu(b)`$ and $`v(c)\le1`$, then $`X_{ab}(c)`$ fixes $`\rho(P_{\mu^{-1}})x`$. (ii) If $`a\ne b`$ and $`X_{ab}((t_b/t_a)c)\in I(1)`$, then $`X_{ab}(c)`$ fixes $`U_tz`$ for every $`z`$.

*Proof.* (i): $`X_{ab}(c)P_{\mu^{-1}}=P_{\mu^{-1}}X_{\mu(a)\mu(b)}(c)`$, and the last factor lies in $`I(1)`$ by Step 0(b), so it fixes $`x`$. (ii): $`X_{ab}(c)\mathrm{diag}(t)=\mathrm{diag}(t)X_{ab}((t_b/t_a)c)`$, and $`X_{ab}((t_b/t_a)c)`$ fixes $`ez`$ by (M1).

**Claim 4 (conjugating by the swap).** For every $`k\in I(1)`$ there is $`z\in\mathcal O_F`$ with $`P_skX_{ij}(z)P_s^{-1}\in I(1)`$.

*Proof.* Put $`z=-k_{ij}/k_{ii}\in\mathcal O_F`$ (Step 0(a)) and $`k'=kX_{ij}(z)\in\mathrm{GL}_N(\mathcal O_F)`$. Then $`k'`$ differs from $`k`$ only in column $`j`$, which becomes $`\mathrm{col}_j(k)+z\,\mathrm{col}_i(k)`$. So $`k'_{ij}=0`$; $`k'_{jj}=k_{jj}+zk_{ji}\equiv1`$ mod $`\mathfrak p`$, as $`k_{ji}\in\mathfrak p`$; and $`k'_{pq}\in\mathfrak p`$ for all $`p>q`$, as $`k_{pj},k_{pi}\in\mathfrak p`$ for $`p>j`$. The matrix $`m=P_sk'P_s^{-1}`$ has $`m_{pq}=k'_{s(p)s(q)}`$, so its diagonal entries are $`\equiv1`$. For $`p>q`$, either $`(p,q)=(j,i)`$ and $`m_{ji}=k'_{ij}=0`$, or $`s(p)>s(q)`$ (since $`i,j`$ are adjacent, $`s`$ preserves the order of every other pair) and $`m_{pq}\in\mathfrak p`$. Hence $`m\in I(1)`$.

**Claim 5.** If $`X_{ij}(c)`$ fixes $`y'`$ for all $`c`$ with $`v(c)\le1`$, then $`S(y')=\lambda(y')`$.

*Proof.* Let $`k\in I(1)`$, take $`z`$ from Claim 4 and put $`u=kX_{ij}(z)`$. Then $`\rho(k)y'=\rho(u)\rho(X_{ij}(-z))y'=\rho(u)y'`$. Hence by Claim 1(ii), $`\lambda(\rho(k)y')=\ell(\rho(P_suP_s^{-1})\rho(P_s)y')=\lambda(y')`$. By (M2), $`\lambda(ey')=\lambda(y')`$.

**Claim 6 (quadratic relation).** Put $`d_u=e_i(-u^{-1})e_j(u)`$ for $`u\in\mathcal O_F^\times`$. Let $`\varphi`$ be a linear form with $`\varphi(\rho(k)z)=\varphi(z)`$ for $`k\in I(1)`$, and let $`x'\in V`$ be fixed by $`X_{ji}(c)`$ for all $`v(c)\le1`$, with $`\varphi(\rho(\mathrm{diag}d_u)x')=\kappa`$ for all $`u\in\mathcal O_F^\times`$. Then

```math
q\,\varphi(\rho(P_s)\,ex')=\varphi(\rho(P_s)x')+(q-1)\kappa .
```

*Proof.* Comparing the $`\{i,j\}`$-blocks gives the matrix identity $`P_sX_{ij}(u)=X_{ij}(u^{-1})\mathrm{diag}(d_u)X_{ji}(u^{-1})`$ for $`u\in F^\times`$: both sides are $`\begin{pmatrix}0&1\\1&u\end{pmatrix}`$ there and the identity elsewhere. Let $`m\in I(1)`$ and $`\omega\in\mathcal O_F`$. If $`v(\omega)<1`$, then $`P_sX_{ij}(\omega)=X_{ji}(\omega)P_s`$ with $`X_{ji}(\omega)\in I(1)`$, so $`\varphi(\rho(mP_sX_{ij}(\omega))x')=\varphi(\rho(P_s)x')`$. If $`v(\omega)=1`$, then $`mX_{ij}(\omega^{-1})\in I(1)`$ and $`X_{ji}(\omega^{-1})`$ fixes $`x'`$, so $`\varphi(\rho(mP_sX_{ij}(\omega))x')=\varphi(\rho(\mathrm{diag}d_\omega)x')=\kappa`$.

Choose representatives $`[r]\in\mathcal O_F`$ of $`r\in\mathcal O_F/\mathfrak p`$, and put $`\tilde x=q^{-1}\sum_r\rho(X_{ij}([r]))x'`$. Since $`X_{ij}([r])\in I(1)`$, (M1) gives $`e\tilde x=ex'`$. Let $`k\in I(1)`$, take $`z`$ from Claim 4 and $`m=P_skX_{ij}(z)P_s^{-1}\in I(1)`$. Then $`P_skX_{ij}([r])=mP_sX_{ij}([r]-z)`$, and $`v([r]-z)<1`$ for exactly one $`r`$. By the previous paragraph, $`\varphi(\rho(P_s)\rho(k)\tilde x)=q^{-1}\bigl(\varphi(\rho(P_s)x')+(q-1)\kappa\bigr)`$ for every $`k\in I(1)`$. (M2) applied to $`\varphi\circ\rho(P_s)`$ gives the same value for $`\varphi(\rho(P_s)e\tilde x)=\varphi(\rho(P_s)ex')`$.

**Claim 7.** If $`t\in T^+`$ and $`v(t_j)\le v(t_i)\exp(1)`$, then $`\lambda(U_tz)=\xi(t\circ s)S(z)`$ for every $`z`$.

*Proof.* Since $`P_s\mathrm{diag}(t)=\mathrm{diag}(t\circ s)P_s`$, we have $`\lambda(U_tz)=\ell(\rho(\mathrm{diag}(t\circ s)P_s)\,ez)`$. Apply [the monomial translate lemma](grh_gap_apply_monomial_translate.md) with $`K=I(1)`$, $`y=ez\in V^{I(1)}`$, $`c=\mathrm{id}`$ (admissible by Step 0(b)), the permutation $`s`$ and the family $`t\circ s`$. Its hypothesis reads: for $`s(b)< s(a)`$, either $`v(t_b)\le v(t_a)`$, or $`a\le b`$ and $`v(t_b)\le v(t_a)\exp(1)`$. For $`(a,b)=(i,j)`$ the second alternative holds by assumption. The pair $`(j,i)`$ does not satisfy $`s(b)< s(a)`$. For every other pair, $`s(b)< s(a)`$ forces $`b< a`$ (adjacency), and dominance gives $`v(t_b)\le v(t_a)`$. The lemma yields $`\ell(\rho(\mathrm{diag}(t\circ s)P_s)ez)=\xi(t\circ s)\ell(\rho(P_s)ez)=\xi(t\circ s)S(z)`$.

**Claim 8.** If $`\ell(\rho(\mathrm{diag}d_u)U_wz)=\kappa`$ for all $`u\in\mathcal O_F^\times`$, then $`q\,S(U_wz)=\xi(w\circ s)S(z)+(q-1)\kappa`$.

*Proof.* $`U_wz`$ is fixed by $`X_{ji}(c)`$ for $`v(c)\le1`$, by Claim 3(ii), since $`(w_i/w_j)c=\varpi c\in\mathfrak p`$. Claim 6 with $`\varphi=\ell`$ (Claim 1(ii)) and $`x'=U_wz`$ gives $`qS(U_wz)=\lambda(U_wz)+(q-1)\kappa`$. Claim 7 for $`w`$ (here $`v(w_j)=v(w_i)\exp(1)`$) gives $`\lambda(U_wz)=\xi(w\circ s)S(z)`$.

**Claim 9.** For all $`t\in T^+`$ and all $`z`$ with $`\ell(z)=0`$: $`S(U_tz)=\chi_{\theta\circ\pi}(t)S(z)`$.

*Proof.* By dominance, $`v(t_j)/v(t_i)=\exp(n)`$ with $`n\in\mathbb N`$; induct on $`n`$, for all $`t`$ and $`z`$ at once. If $`n=0`$, then $`X_{ij}((t_j/t_i)c)\in I(1)`$ for $`v(c)\le1`$, so $`U_tz`$ is fixed by these $`X_{ij}(c)`$ (Claim 3(ii)). Then Claims 5 and 7 give $`S(U_tz)=\lambda(U_tz)=\xi(t\circ s)S(z)=\chi_{\theta\circ\pi}(t)S(z)`$, by Claim 2(i) with $`|t_i/t_j|_F=1`$.

Let $`n\ge1`$ and put $`t'=tw^{-1}`$, so $`t'_k=t_k\varpi^{-1}`$ for $`k\le i`$ and $`t'_k=t_k`$ for $`k\ge j`$. Then $`v(t'_j)/v(t'_i)=\exp(n-1)`$. Also $`t'\in T^+`$: for $`k\le i< j\le k'`$ we have $`v(t'_k)=\exp(1)v(t_k)\le\exp(1)v(t_i)\le v(t_j)\le v(t'_{k'})`$. Moreover $`\ell(U_wz)=\xi(w)\ell(z)=0`$ by Claim 1(iv). By [multiplicativity of the Iwahori operators](grh_iwahori_operator_mul.md), applied to $`ez\in V^{I(1)}`$, $`e\rho(\mathrm{diag}t')\,e\rho(\mathrm{diag}w)\,ez=e\rho(\mathrm{diag}t)\,ez`$. Hence $`S(U_tz)=S(U_{t'}U_wz)=\chi_{\theta\circ\pi}(t')S(U_wz)`$ by induction. Further, $`\ell(\rho(\mathrm{diag}d_u)U_wz)=\xi(d_u)\ell(U_wz)=0`$ by Claim 1(iii), so Claim 8 with $`\kappa=0`$ gives $`S(U_wz)=q^{-1}\xi(w\circ s)S(z)=\chi_{\theta\circ\pi}(w)S(z)`$ (Claim 2(iv)). Therefore $`S(U_tz)=\chi_{\theta\circ\pi}(t'w)S(z)=\chi_{\theta\circ\pi}(t)S(z)`$.

**Step 3 (the new exponent).** Put $`\ell'(z)=S(U_wz)-\xi(w)S(z)`$, a linear form. It is an exponent for $`\chi_{\theta\circ\pi}`$. Indeed, let $`d\in T^+`$ and $`z\in V`$. By the multiplicativity lemma applied twice to $`ez`$, together with $`wd=dw`$, we get $`e\rho(\mathrm{diag}w)e\rho(\mathrm{diag}d)ez=e\rho(\mathrm{diag}d)e\rho(\mathrm{diag}w)ez`$. Hence $`\ell'(U_dz)=S(U_d z'')`$ with $`z''=U_wz-\xi(w)z`$. Now $`\ell(z'')=\xi(w)\ell(z)-\xi(w)\ell(z)=0`$ by Claim 1(iv). So Claim 9 gives $`\ell'(U_dz)=\chi_{\theta\circ\pi}(d)S(z'')=\chi_{\theta\circ\pi}(d)\ell'(z)`$.

It remains to show $`\ell'(y)\ne0`$. Suppose instead $`\ell'(y)=0`$, that is,

```math
S(U_wy)=\xi(w)S(y).\qquad\text{(H)}
```

**Claim 10.** For every permutation $`\mu`$, $`a\in I`$ and $`\varepsilon\in\mathcal O_F^\times`$: $`\bigl(\xi(e_{\sigma^{-1}(a)}(\varepsilon))-\tau(e_{\mu\sigma^{-1}(a)}(\varepsilon))\bigr)\,\ell(\rho(P_{\mu^{-1}})x)=0`$.

*Proof.* With $`b=\sigma^{-1}(a)`$ we have $`\mathrm{diag}(e_b(\varepsilon))P_{\mu^{-1}}=P_{\mu^{-1}}\mathrm{diag}(e_{\mu(b)}(\varepsilon))`$. Apply $`\ell\circ\rho(\cdot)`$ to $`x`$. The left side gives $`\xi(e_b(\varepsilon))\ell(\rho(P_{\mu^{-1}})x)`$ by Claim 1(iii). The right side gives $`\tau(e_{\mu(b)}(\varepsilon))\ell(\rho(P_{\mu^{-1}})x)`$ by hypothesis 1, since $`\mathrm{diag}(e_{\mu(b)}(\varepsilon))\in\mathrm{GL}_N(\mathcal O_F)`$.

**Claim 11.** There is $`c\in\mathbb C`$ with $`\rho(P_{s'})x=cx`$.

*Proof.* By hypothesis 2 it suffices to show $`\tau(e_a(\varepsilon))=\tau(e_{s'(a)}(\varepsilon))`$ for all $`a`$ and all $`\varepsilon\in\mathcal O_F^\times`$. Suppose this fails for some $`a,\varepsilon`$. Claim 10 with $`\mu=\sigma`$ and $`\ell(y_0)\ne0`$ gives $`\xi(e_{\sigma^{-1}(a)}(\varepsilon))=\tau(e_a(\varepsilon))`$. Claim 10 with $`\mu=\pi`$, where $`\pi\sigma^{-1}=s'`$, then gives $`(\tau(e_a(\varepsilon))-\tau(e_{s'(a)}(\varepsilon)))\ell(y)=0`$, so $`\ell(y)=0`$.

Next, $`S(y)\ne0`$. Since $`\pi(i)\ne\pi(j)`$ there are two cases. If $`\pi(i)<\pi(j)`$, Claim 3(i) (with $`\mu=\pi`$) shows $`X_{ij}(c)`$ fixes $`y`$ for $`v(c)\le1`$, and Claim 5 gives $`S(y)=\lambda(y)\ne0`$. If $`\pi(j)<\pi(i)`$, Claim 3(i) shows $`X_{ji}(c)`$ fixes $`y`$ for $`v(c)\le1`$. Also $`\ell(\rho(\mathrm{diag}d_u)y)=\xi(d_u)\ell(y)=0`$, so Claim 6 with $`\varphi=\ell`$, $`x'=y`$, $`\kappa=0`$ gives $`qS(y)=\lambda(y)\ne0`$.

Finally, Claim 9 applies to $`y`$ because $`\ell(y)=0`$, and gives $`S(U_wy)=\chi_{\theta\circ\pi}(w)S(y)=q^{-1}\xi(w\circ s)S(y)`$. Comparing with (H) and dividing by $`S(y)\ne0`$ yields $`\xi(w)=q^{-1}\xi(w\circ s)`$. By Claim 2(iii) this means $`\theta_{\sigma(i)}(\varpi)=\theta_{\sigma(j)}(\varpi)`$, contradicting $`|\theta_{\sigma(i)}(\varpi)|<|\theta_{\sigma(j)}(\varpi)|`$.

**Step 4 (contradiction).** Take $`c`$ from Claim 11. Since $`\pi^{-1}=s\sigma^{-1}=\sigma^{-1}s'`$, we have $`y=\rho(P_{\sigma^{-1}})\rho(P_{s'})x=c\,y_0`$. Hence, by Claim 3(i) applied to $`\mu=\pi`$ (for $`y`$) and to $`\mu=\sigma`$ (for $`y_0`$), $`X_{ab}(c')`$ fixes $`y`$ for $`v(c')\le1`$ whenever $`\pi(a)<\pi(b)`$ or $`\sigma(a)<\sigma(b)`$. As $`\pi(i)=\sigma(j)`$ and $`\pi(j)=\sigma(i)`$, this holds for $`(a,b)=(i,j)`$ and for $`(a,b)=(j,i)`$. So:

- $`S(y)=\lambda(y)`$ by Claim 5.
- For $`u\in\mathcal O_F^\times`$, apply the identity $`P_sX_{ij}(u)=X_{ij}(u^{-1})\mathrm{diag}(d_u)X_{ji}(u^{-1})`$ to $`y`$ and then $`\ell`$. The factors $`X_{ij}(u)`$ and $`X_{ji}(u^{-1})`$ fix $`y`$, and $`X_{ij}(u^{-1})\in I(1)`$. By Claim 1(ii),(iii), $`\lambda(y)=\ell(\rho(\mathrm{diag}d_u)y)=\xi(d_u)\ell(y)`$. Hence $`\ell(\rho(\mathrm{diag}d_u)U_wy)=\xi(d_u)\xi(w)\ell(y)=\xi(w)\lambda(y)`$, using Claim 1(iii),(iv).

Claim 8 with $`\kappa=\xi(w)\lambda(y)`$ gives $`qS(U_wy)=\xi(w\circ s)\lambda(y)+(q-1)\xi(w)\lambda(y)`$. By (H), $`S(U_wy)=\xi(w)\lambda(y)`$. Hence $`\xi(w)\lambda(y)=\xi(w\circ s)\lambda(y)`$. Since $`\lambda(y)\ne0`$, $`\xi(w\circ s)=\xi(w)`$, and Claim 2(iii) gives $`q\,\theta_{\sigma(j)}(\varpi)=\theta_{\sigma(i)}(\varpi)`$. Thus $`|\theta_{\sigma(j)}(\varpi)|=q^{-1}|\theta_{\sigma(i)}(\varpi)|<|\theta_{\sigma(i)}(\varpi)|`$, as $`q\ge2`$ and $`\theta_{\sigma(i)}(\varpi)\ne0`$. This contradicts $`|\theta_{\sigma(i)}(\varpi)|<|\theta_{\sigma(j)}(\varpi)|`$.

Hence $`\ell'(y)\ne0`$. So $`\mathsf P(\pi)`$ holds with this $`\ell'`$, which verifies the exchange hypothesis of Step 1 and proves the lemma.

## Formalization

```lean
lemma IsExponent.exists_sorted (hl : IsExponent ρ (torusChar θ) l) (h0 : l x ≠ 0) : ∃ σ : Perm _,
  (∃ l, IsExponent ρ (torusChar (θ ∘ σ)) l ∧ l (ρ (permGL σ⁻¹) x) ≠ 0) ∧ Antitone ((‖θ · ϖ |>.1‖) ∘
  σ) :=
```
