---
type: lemma
title: "An unramified exponent with ordered roots is nonzero on spherical vectors"
status: draft
source:
  kind: note
depends_on: [grh_gap_apply_monomial_translate]
uses_definitions: [grh_is_exponent, grh_torus_char_2, grh_norm_abs_char, grh_compact_mean, lib_standard_parahoric_gln, lib_pro_p_iwahori_gln]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsExponent.eq_zero_of_eq_zero_on_spherical"
  module: "Lib.LocalGL.Tadic.ChainLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Tadic/ChainLemma.lean"
  lines: "32-62"
---

## Statement

Let $`F`$ be a field with a valuation $`v`$ valued in the multiplicative copy of $`\mathbb Z`$ with zero adjoined, whose valuation ring $`\mathcal O_F`$ is compact. Let $`N\in\mathbb N`$, let $`\rho`$ be a smooth complex representation of $`\mathrm{GL}_N(F)`$ on $`V`$, and let $`\varpi\in F^\times`$ with $`v(\varpi)=\exp(-1)`$. Let $`\theta=(\theta_i)_{0\le i< N}`$ be characters of $`F^\times`$ and let $`\ell\colon V\to\mathbb C`$ be an [exponent](../definitions/grh_is_exponent.md) for the [torus character](../definitions/grh_torus_char_2.md) $`\chi_\theta`$ relative to $`\rho`$. Assume that every $`\theta_i`$ is unramified, that is, $`\theta_i(y)=1`$ whenever $`v(y)=1`$, and that $`i\mapsto|\theta_i(\varpi)|`$ is non-increasing. If $`\ell`$ vanishes on the space of vectors fixed by the integral group $`\mathrm{GL}_N(\mathcal O_F)`$, then $`\ell(x)=0`$ for every $`x\in V`$.

## Proof

**Notation.** Indices run over $`\{0,\ldots,N-1\}`$. Write $`\mathcal O=\mathcal O_F`$, $`\mathfrak p=\{a:v(a)<1\}`$ and $`k=\mathcal O/\mathfrak p`$, and write $`\bar g`$ for the reduction of $`g\in\mathrm{GL}_N(\mathcal O)`$. Since $`\mathcal O`$ is compact and $`\mathfrak p`$ is open, $`k`$ is finite; put $`q=|k|\ge2`$. For $`a\in F^\times`$ the [normalized absolute value](../definitions/grh_norm_abs_char.md) is $`|a|_F=q^{\log v(a)}`$. So $`|u|_F=1`$ for $`v(u)=1`$, and $`|\varpi^{-1}|_F=q`$.

For $`c\colon\mathbb N\to\mathbb N`$ let $`\mathcal P_c`$ be the [block parahoric](../library/iwahori_bruhat_decomposition/definitions/lib_standard_parahoric_gln.md): the set of $`g\in\mathrm{GL}_N(\mathcal O)`$ with $`v(g_{ab})<1`$ whenever $`c(b)< c(a)`$. It is the preimage under reduction of a subgroup of $`\mathrm{GL}_N(k)`$, hence a compact open subgroup of $`\mathrm{GL}_N(F)`$. Put $`\mathcal P_m=\mathcal P_{\min(\cdot,m)}`$ for $`0\le m\le N`$. Then $`\mathcal P_0=\mathrm{GL}_N(\mathcal O)`$. In $`\mathcal P_N`$ the condition is $`v(g_{ab})<1`$ for $`b< a`$, so $`\mathcal P_N`$ is the Iwahori subgroup. Let $`I(1)\subseteq\mathcal P_N`$ be the [pro-Iwahori subgroup](../library/iwahori_bruhat_decomposition/definitions/lib_pro_p_iwahori_gln.md): the elements of $`\mathcal P_N`$ with $`v(g_{aa}-1)<1`$ for all $`a`$. Write $`e_H`$ for the [mean operator](../definitions/grh_compact_mean.md) of a compact open subgroup $`H`$, and $`V^H`$ for the space of $`H`$-fixed vectors. Write $`\mathrm{diag}(t)`$ for diagonal matrices and $`P_{(a\,b)}`$ for the permutation matrix of the transposition $`(a\,b)`$, with $`P_{(a\,a)}=1`$. This matrix is symmetric. Left multiplication by it swaps rows $`a`$ and $`b`$, right multiplication swaps columns $`a`$ and $`b`$, and $`P_{(a\,b)}\mathrm{diag}(t)P_{(a\,b)}^{-1}=\mathrm{diag}(t\circ(a\,b))`$.

**Claim 1 (mean operator).** Let $`H`$ be a compact open subgroup and $`x\in V`$.
(M1) If $`\varphi`$ is a linear map on $`V`$ and $`\varphi(\rho(h)x)=c`$ for all $`h\in H`$, then $`\varphi(e_Hx)=c`$.
(M2) $`\rho(h)e_Hx=e_Hx`$ for $`h\in H`$, that is, $`e_Hx\in V^H`$.
(M3) $`e_H(\rho(h)x)=e_Hx`$ for $`h\in H`$.
In particular $`e_Hx=x`$ for $`x\in V^H`$, by (M1) with $`\varphi=\mathrm{id}`$.

*Proof.* Let $`D=H\times H`$ and $`f_x(a,b)=\rho(a^{-1}b)x`$, and let $`S_x`$ be its right stabilizer. By definition, $`e_Hx=[D:S_x]^{-1}\sum_{dS_x\in D/S_x}f_x(d)`$. For (M1), each value $`f_x(a,b)`$ is $`\rho(h)x`$ with $`h=a^{-1}b\in H`$, so $`\varphi(e_Hx)=[D:S_x]^{-1}\cdot[D:S_x]\cdot c=c`$. For (M2) and (M3), first note two facts. The stabilizer $`S_x`$ is open, as recalled in the definition. If $`S\subseteq S_x`$ is a subgroup of finite index in $`D`$, then $`[D:S_x]^{-1}\sum_{D/S_x}f_x=[D:S]^{-1}\sum_{D/S}f_x`$, because each $`S_x`$-coset splits into $`[S_x:S]`$ cosets of $`S`$ on which $`f_x`$ is constant. Now let $`g\in D`$, and choose an open normal subgroup $`S`$ of the compact group $`D`$ inside $`S_x\cap S_{\rho(h)x}`$; the normal core of an open subgroup of finite index is open. Then $`dS\mapsto dgS=dSg`$ is a bijection of $`D/S`$, so $`\sum_{dS\in D/S}f_x(dg)=\sum_{dS\in D/S}f_x(d)`$. Also $`\rho(h)f_x(a,b)=f_x\bigl((a,b)(h^{-1},1)\bigr)`$ and $`f_{\rho(h)x}(a,b)=f_x\bigl((a,b)(1,h)\bigr)`$. Computing both $`\rho(h)e_Hx`$ and $`e_H(\rho(h)x)`$ as normalized sums over $`D/S`$ therefore gives $`e_Hx`$, which proves (M2) and (M3). $`\square`$

**Claim 2 (exponent facts).** (a) $`\ell(\rho(g)z)=\ell(z)`$ for $`g\in I(1)`$ and $`z\in V`$. (b) If $`u\in(F^\times)^N`$ with $`v(u_a)=1`$ for all $`a`$, then $`\ell(\rho(\mathrm{diag}u)z)=\chi_\theta(u)\ell(z)`$.

*Proof.* (a) The family $`t=1`$ is dominant and $`\chi_\theta(1)=1`$. So the [exponent](../definitions/grh_is_exponent.md) identity gives $`\ell(e_{I(1)}z)=\ell(z)`$ for all $`z`$. By (M3), $`\ell(\rho(g)z)=\ell(e_{I(1)}\rho(g)z)=\ell(e_{I(1)}z)=\ell(z)`$.
(b) Let $`D=\mathrm{diag}u`$. For $`g\in I(1)`$, $`(DgD^{-1})_{ab}=u_ag_{ab}u_b^{-1}`$ has the same valuation as $`g_{ab}`$, the diagonal is unchanged, and $`\det`$ is unchanged. Hence $`DgD^{-1}\in I(1)`$. By (a), $`\ell(\rho(D)\rho(g)z)=\ell(\rho(DgD^{-1})\rho(D)z)=\ell(\rho(D)z)`$ for $`g\in I(1)`$. So (M1) with $`\varphi=\ell\circ\rho(D)`$ gives $`\ell(\rho(D)e_{I(1)}z)=\ell(\rho(D)z)`$. The family $`u`$ is dominant (all $`v(u_a)`$ are equal), so the exponent identity gives $`\ell(\rho(D)e_{I(1)}z)=\chi_\theta(u)\ell(z)`$. $`\square`$

**Claim 3 (Iwahori invariance).** $`\ell(\rho(g)z)=\ell(z)`$ for $`g\in\mathcal P_N`$ and $`z\in V`$.

*Proof.* $`\bar g`$ is upper triangular and invertible, so its diagonal entries are nonzero, that is, $`v(g_{aa})=1`$. Let $`u=(g_{aa})_a`$ and $`D=\mathrm{diag}u`$. Then $`D^{-1}g`$ has entries $`g_{aa}^{-1}g_{ab}`$. These are integral, lie in $`\mathfrak p`$ below the diagonal, and equal $`1`$ on the diagonal. Also $`\det(D^{-1}g)`$ is a unit. So $`D^{-1}g\in I(1)`$. By Claim 2, $`\ell(\rho(g)z)=\chi_\theta(u)\ell(\rho(D^{-1}g)z)=\chi_\theta(u)\ell(z)`$. By the definition of the [torus character](../definitions/grh_torus_char_2.md), $`\chi_\theta(u)=\prod_a\theta_a(u_a)|u_a|_F^{N-1-a}`$. Each factor is $`1`$, because $`\theta_a`$ is unramified and $`|u_a|_F=1`$. $`\square`$

From now on fix $`m`$ with $`0\le m< N`$. Put $`\mathcal P'_m=\{p\in\mathcal P_m: v(p_{rm})<1\text{ for all }r\ne m\}`$, $`c_m=\mathrm{update}(\min(\cdot,m),m,N)`$ (the function equal to $`N`$ at $`m`$ and to $`\min(r,m)`$ at $`r\ne m`$), $`D_i=\mathrm{diag}(t^{(i)})`$ with $`t^{(i)}_i=\varpi^{-1}`$ and $`t^{(i)}_r=1`$ for $`r\ne i`$, and $`s_i=P_{(m\,i)}`$.

**Claim 4 (a conjugation).** If $`p\in\mathcal P'_m`$ then $`D_m^{-1}pD_m\in\mathcal P_{c_m}`$. Hence $`\rho(D_m)z\in V^{\mathcal P'_m}`$ for every $`z\in V^{\mathcal P_{c_m}}`$.

*Proof.* Let $`g=D_m^{-1}pD_m`$. Then $`g_{ab}=p_{ab}`$ for $`a,b\ne m`$, $`g_{mm}=p_{mm}`$, $`g_{mb}=\varpi p_{mb}`$ for $`b\ne m`$, and $`g_{am}=\varpi^{-1}p_{am}`$ for $`a\ne m`$. Since $`v(p_{am})<1`$ means $`v(p_{am})\le\exp(-1)`$, all entries are integral. Also $`\det g=\det p`$ is a unit, so $`g\in\mathrm{GL}_N(\mathcal O)`$. Now suppose $`c_m(b)< c_m(a)`$. If $`a=m`$, then $`b\ne m`$ and $`v(g_{mb})\le\exp(-1)<1`$. The case $`b=m`$ cannot occur, since $`c_m(m)=N\ge c_m(a)`$. If $`a,b\ne m`$, then $`\min(b,m)<\min(a,m)`$ and $`v(g_{ab})=v(p_{ab})<1`$ because $`p\in\mathcal P_m`$. Finally, for $`z\in V^{\mathcal P_{c_m}}`$, $`\rho(p)\rho(D_m)z=\rho(D_m)\rho(g)z=\rho(D_m)z`$. $`\square`$

**Claim 5 (line-orbit sums).** Let $`x\in V^{\mathcal P'_m}`$ and put $`b_j=\ell(\rho(s_j)x)`$ and $`a_j=(q-1)q^jb_j`$ for $`m\le j< N`$. There are $`y\in V`$ and $`z\in V^{\mathcal P_{c_m}}`$ with

```math
\ell(e_{\mathcal P_m}y)=\sum_{j\ge m}a_j,\qquad \ell(\rho(s_i)z)=a_i+(1-q^{-1})\sum_{j>i}a_j\quad(m\le i< N).
```

*Proof.* (a) For $`p\in\mathcal P_m`$ let $`\pi(p)\in k^N`$ be column $`m`$ of $`\bar p`$. Then $`\pi(gp)=\bar g\,\pi(p)`$. If $`\pi(u)=\pi(t)`$ with $`u,t\in\mathcal P_m`$, then column $`m`$ of $`\overline{t^{-1}u}`$ is $`\bar t^{-1}\pi(u)=e_m`$. So $`t^{-1}u\in\mathcal P'_m`$, and $`\rho(u)x=\rho(t)\rho(t^{-1}u)x=\rho(t)x`$. Hence $`X\colon k^N\to V`$, with $`X(\pi(p))=\rho(p)x`$ and $`X(c)=0`$ for $`c`$ outside the image of $`\pi`$, is well defined. For $`g\in\mathcal P_m`$ we have $`\rho(g)X(c)=X(\bar gc)`$. If $`c=\pi(p)`$, both sides are $`\rho(gp)x`$. If $`c`$ is outside the image, so is $`\bar gc`$, since $`\bar gc=\pi(p')`$ would give $`c=\pi(g^{-1}p')`$.

(b) For $`J\subseteq\{0,\ldots,N-1\}`$ put $`Y(J)=\sum_{c\in k^N,\ c_s\ne0\ (s\in J)}X(c)`$, a finite sum. Let $`g\in\mathcal P_m`$. Reindexing by $`c'=\bar gc`$ gives $`\rho(g)Y(\emptyset)=Y(\emptyset)`$. Now let $`a,i`$ be indices such that row $`i`$ of $`\bar g`$ is $`\lambda e_a^{\mathsf T}`$, where $`\lambda\ne0`$ because $`\bar g`$ is invertible. Then $`c'_i=\lambda c_a`$, so $`c_a\ne0`$ if and only if $`c'_i\ne0`$, and therefore $`\rho(g)Y(\{a\})=Y(\{i\})`$.

(c) Put $`y=Y(\emptyset)`$ and $`z=Y(\{m\})`$. By (b), $`y\in V^{\mathcal P_m}`$, so $`e_{\mathcal P_m}y=y`$ by Claim 1. Next, $`\mathcal P_{c_m}\subseteq\mathcal P_m`$: if $`\min(b,m)<\min(a,m)`$ then either $`a=m`$ and $`b\ne m`$, where $`c_m(b)< N=c_m(m)`$, or $`a,b\ne m`$, where $`c_m(b)< c_m(a)`$. For $`g\in\mathcal P_{c_m}`$, row $`m`$ of $`\bar g`$ is $`\bar g_{mm}e_m^{\mathsf T}`$, because $`c_m(b)< c_m(m)`$ for $`b\ne m`$. So $`\rho(g)z=z`$ by (b), and $`z\in V^{\mathcal P_{c_m}}`$. For $`m\le i< N`$, the symmetric matrix $`s_i`$ lies in $`\mathcal P_m`$, since its columns $`b< m`$ are $`e_b`$. Row $`i`$ of $`s_i`$ is $`e_m^{\mathsf T}`$, so $`\rho(s_i)z=Y(\{i\})`$ by (b).

(d) *Values of $`\ell\circ X`$.* Let $`c\in k^N`$. First suppose $`c_r=0`$ for all $`r\ge m`$. Then $`c`$ is not in the image of $`\pi`$, and $`X(c)=0`$. Indeed, let $`p\in\mathcal P_m`$. From $`1=(p^{-1}p)_{mm}=\sum_r(p^{-1})_{mr}p_{rm}`$ and the ultrametric inequality, some $`r`$ has $`v((p^{-1})_{mr})=v(p_{rm})=1`$, since all entries are integral. Since $`p^{-1}\in\mathcal P_m`$ and $`\min(r,m)<\min(m,m)`$ for $`r< m`$, such an $`r`$ satisfies $`r\ge m`$. So $`\pi(p)_r\ne0`$ for some $`r\ge m`$.

Otherwise let $`j=\max\{r:c_r\ne0\}`$, so $`j\ge m`$ and $`c_r=0`$ for $`r>j`$. Lift $`c`$ to $`\tilde c\in\mathcal O^N`$ with $`\tilde c_r=0`$ whenever $`c_r=0`$, and let $`E`$ be the identity matrix with column $`j`$ replaced by $`\tilde c`$. Then $`\det E=\tilde c_j`$ is a unit, and the only possibly nonzero entries of $`E`$ below the diagonal are $`\tilde c_r=0`$ for $`r>j`$. So $`E\in\mathcal P_N`$. Put $`p=Es_j`$. Column $`m`$ of $`p`$ is $`\tilde c`$, and every column $`b\notin\{m,j\}`$ is $`e_b`$. Since $`j\ge m`$, all columns $`b< m`$ are $`e_b`$, so $`p\in\mathcal P_m`$, and $`\pi(p)=c`$. By Claim 3, $`\ell(X(c))=\ell(\rho(E)\rho(s_j)x)=\ell(\rho(s_j)x)=b_j`$.

(e) *Counting.* By (d), $`\ell(Y(J))=\sum_{j=m}^{N-1}n_J(j)\,b_j`$, where $`n_J(j)`$ is the number of $`c\in k^N`$ with $`c_s\ne0`$ for $`s\in J`$, $`c_j\ne0`$ and $`c_r=0`$ for $`r>j`$. Such $`c`$ exist only if $`J\subseteq\{0,\ldots,j\}`$. In that case the coordinates in $`J\cup\{j\}`$ range over $`k^\times`$, the other coordinates $`r\le j`$ over $`k`$, and the rest are $`0`$, so $`n_J(j)=(q-1)^{|J\cup\{j\}|}q^{\,j+1-|J\cup\{j\}|}`$. For $`J=\emptyset`$ this gives $`n_\emptyset(j)=(q-1)q^j`$, so $`\ell(e_{\mathcal P_m}y)=\ell(Y(\emptyset))=\sum_{j\ge m}a_j`$. For $`J=\{i\}`$ with $`i\ge m`$, only $`j\ge i`$ contribute: $`n_{\{i\}}(i)=(q-1)q^i`$ and $`n_{\{i\}}(j)=(q-1)^2q^{j-1}=(1-q^{-1})(q-1)q^j`$ for $`j>i`$. Together with (c) this gives $`\ell(\rho(s_i)z)=\ell(Y(\{i\}))=a_i+(1-q^{-1})\sum_{j>i}a_j`$. $`\square`$

**Claim 6 (monomial translates).** For $`z\in V^{\mathcal P_{c_m}}`$ and $`0\le i< N`$,

```math
\ell\bigl(\rho(s_iD_m)z\bigr)=\theta_i(\varpi)^{-1}q^{N-1-i}\,\ell\bigl(\rho(s_i)z\bigr).
```

*Proof.* We have $`s_iD_m=D_is_i`$. Apply [the exponent identity for monomial translates](grh_gap_apply_monomial_translate.md) with $`K=\mathcal P_{c_m}`$ and $`c=c_m`$; the condition "every $`g\in\mathcal P_c`$ with $`v(g_{aa}-1)<1`$ lies in $`K`$" holds trivially. Take $`y=z`$, $`\sigma=(m\,i)`$ and $`t=t^{(i)}`$. Check its hypothesis for $`\sigma(b)<\sigma(a)`$. We have $`v(t_{\sigma(b)})\le v(t_{\sigma(a)})`$ unless $`t_{\sigma(b)}=\varpi^{-1}`$ and $`t_{\sigma(a)}=1`$, that is, $`b=m\ne a`$. In that case $`c_m(a)\le m< N=c_m(b)`$, and $`v(t_{\sigma(b)})=\exp(1)=v(t_{\sigma(a)})\,v(\varpi)^{-1}`$, so the second alternative holds. The lemma gives $`\ell(\rho(D_is_i)z)=\chi_\theta(t^{(i)})\,\ell(\rho(s_i)z)`$. Finally, $`\chi_\theta(t^{(i)})=\theta_i(\varpi^{-1})|\varpi^{-1}|_F^{N-1-i}=\theta_i(\varpi)^{-1}q^{N-1-i}`$, since the coordinates equal to $`1`$ contribute $`1`$. $`\square`$

**Outer induction.** We prove by induction on $`m\in\{0,\ldots,N\}`$:

```math
(\mathrm O_m)\qquad \ell(e_{\mathcal P_m}y)=0\quad\text{for all }y\in V.
```

*Base $`m=0`$.* $`\mathcal P_0=\mathrm{GL}_N(\mathcal O)`$, and $`e_{\mathcal P_0}y\in V^{\mathrm{GL}_N(\mathcal O)}`$ by (M2), so $`\ell(e_{\mathcal P_0}y)=0`$ by hypothesis.

*Step $`m\to m+1`$ ($`m< N`$).* Assume $`(\mathrm O_m)`$. For $`j\in\{0,\ldots,N\}`$ let $`Q(j)`$ be the statement: for every $`x\in V^{\mathcal P'_m}`$ with $`\ell(\rho(s_i)x)=0`$ for all $`i`$ with $`j\le i< N`$, we have $`\ell(x)=0`$. We prove $`Q(j)`$ by induction on $`j`$.

- $`Q(0)`$: the hypothesis at $`i=m`$ is $`\ell(\rho(s_m)x)=\ell(x)=0`$.
- $`Q(j)\Rightarrow Q(j+1)`$ for $`j< N`$. Let $`x\in V^{\mathcal P'_m}`$ with $`b_i=\ell(\rho(s_i)x)=0`$ for all $`i\ge j+1`$. If $`j< m`$, then $`m\ge j+1`$, so $`\ell(x)=b_m=0`$. Now let $`j\ge m`$, and suppose $`\ell(x)\ne0`$. Take $`y,z`$ as in Claim 5 for $`x`$, with $`a_i=(q-1)q^ib_i`$. Then $`a_i=0`$ for $`i>j`$. Put

```math
x'=\theta_j(\varpi)\,\rho(D_m)z-(q-1)q^{N-1}x .
```

By Claim 4 and $`x\in V^{\mathcal P'_m}`$, we have $`x'\in V^{\mathcal P'_m}`$. For $`j\le i< N`$ (so $`i\ge m`$), Claims 6 and 5 give

```math
\ell(\rho(s_i)x')=\theta_j(\varpi)\theta_i(\varpi)^{-1}q^{N-1-i}\Bigl(a_i+(1-q^{-1})\sum_{r>i}a_r\Bigr)-(q-1)q^{N-1}b_i .
```

For $`i>j`$ every term vanishes, because $`a_r=0`$ for $`r\ge i>j`$ and $`b_i=0`$. For $`i=j`$ the sum vanishes, and the expression is $`q^{N-1-j}(q-1)q^jb_j-(q-1)q^{N-1}b_j=0`$. By $`Q(j)`$, $`\ell(x')=0`$, that is,

```math
\theta_j(\varpi)\,\ell(\rho(D_m)z)=(q-1)q^{N-1}\ell(x).
```

Now compute $`\ell(\rho(D_m)z)`$. Claim 6 at $`i=m`$ (where $`s_m=1`$) gives $`\ell(\rho(D_m)z)=\theta_m(\varpi)^{-1}q^{N-1-m}\ell(z)`$. By Claim 5 at $`i=m`$, $`\ell(z)=a_m+(1-q^{-1})\sum_{r>m}a_r`$. By $`(\mathrm O_m)`$ and Claim 5, $`0=\ell(e_{\mathcal P_m}y)=\sum_{r\ge m}a_r`$, so $`\sum_{r>m}a_r=-a_m`$. Hence $`\ell(z)=q^{-1}a_m=(q-1)q^{m-1}\ell(x)`$, using $`b_m=\ell(x)`$. Therefore

```math
\theta_j(\varpi)\theta_m(\varpi)^{-1}(q-1)q^{N-2}\ell(x)=(q-1)q^{N-1}\ell(x).
```

Since $`\ell(x)\ne0`$ and $`q\ne1`$, we get $`\theta_j(\varpi)=q\,\theta_m(\varpi)`$. As $`\theta_m(\varpi)\in\mathbb C^\times`$ and $`q\ge2`$, this gives $`|\theta_j(\varpi)|=q|\theta_m(\varpi)|>|\theta_m(\varpi)|`$. But $`m\le j`$ and $`i\mapsto|\theta_i(\varpi)|`$ is non-increasing, so $`|\theta_j(\varpi)|\le|\theta_m(\varpi)|`$, a contradiction. Hence $`\ell(x)=0`$.

So $`Q(N)`$ holds; its hypothesis is vacuous. Let $`y\in V`$ and $`x=e_{\mathcal P_{m+1}}y`$. Then $`x\in V^{\mathcal P_{m+1}}`$ by (M2). Moreover $`\mathcal P'_m\subseteq\mathcal P_{m+1}`$. To see this, let $`p\in\mathcal P'_m`$ and $`\min(b,m+1)<\min(a,m+1)`$, so $`b\le m`$ and $`b< a`$. If $`b< m`$, then $`\min(b,m)<\min(a,m)`$ and $`v(p_{ab})<1`$. If $`b=m`$, then $`a\ne m`$ and $`v(p_{am})<1`$. So $`x\in V^{\mathcal P'_m}`$, and $`Q(N)`$ gives $`\ell(e_{\mathcal P_{m+1}}y)=0`$. This is $`(\mathrm O_{m+1})`$.

**Conclusion.** Let $`x\in V`$. By Claim 3, $`\ell(\rho(k)x)=\ell(x)`$ for all $`k\in\mathcal P_N`$. So (M1) gives $`\ell(x)=\ell(e_{\mathcal P_N}x)`$, and this is $`0`$ by $`(\mathrm O_N)`$. $`\blacksquare`$

## Formalization

```lean
lemma IsExponent.eq_zero_of_eq_zero_on_spherical {F} [Field F] [Valued F _] [CompactSpace 𝒪[F]] {N}
  {ρ : Rep ℂ (GL (Fin N) F)} [IsSmoothRep ρ.ρ] {ϖ θ l x} (hϖ : v ϖ.1 = WithZero.exp (-1)) (hl :
  IsExponent ρ (torusChar θ) l) (hu : ∀ y, v y.1 = 1 → ∀ i, (θ i y).1 = 1) (hs :
  Antitone fun i ↦ ‖(θ i ϖ).1‖) (H : ∀ y ∈ levelSpace ρ.ρ (intGL _ 𝒪[F]), l y = 0) : l x = 0 :=
```
