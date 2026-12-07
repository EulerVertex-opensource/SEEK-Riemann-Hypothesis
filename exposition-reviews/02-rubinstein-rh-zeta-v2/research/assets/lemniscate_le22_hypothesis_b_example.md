---
type: proposition
title: "Proposition Le22 (hypothesis (B) for the example of §III.5)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le22, p. 246–249"
depends_on: [lemniscate_le12_kappa_congruences, lemniscate_le13_functional_equation, lemniscate_le14_functional_equation_lemma_q_p2, lemniscate_le2_properties_of_sl, lemniscate_le21_cube_function, lemniscate_le5a_sigma_and_zeta]
uses_definitions: [hypothesis_b_integrality, model_logarithms_height_two, twisted_lemniscate_series_beta]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le22 (hypothesis (B) for the example of §III.5)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $\ell\equiv3\bmod4$ and $c\in\mathbb Z[i]$ with $c^{(\ell^2-1)/4}\equiv-1\pmod\ell$. Then the series $\beta$ recalled above satisfies (B1), (B2), (B3) and (B4) of §III.5, in all degrees.*

## Proof

Transcribed from the source:

*Proof.* Here $K=K_0=\mathbb Q_\ell(i)$ with the valuation $v_\ell$, as explained above. Let $\mathcal O=\mathbb Z[i]_{(\ell)}$ as in Lemma Le14, and fix a fourth root $c^{1/4}$ in $\mathbb C$.

*Step 1: reduction to $\mathrm{sl}$.* The lattice with $g_2=4c$, $g_3=0$ is $c^{-1/4}\mathcal P$, because $g_2(\lambda\mathcal L)=\lambda^{-4}g_2(\mathcal L)$. Put $\tilde z=c^{1/4}z$. By the series for $\wp$ and by Lemma Le5a (c) with $\lambda=c^{-1/4}$, $\wp_c(z)=c^{1/2}\wp(\tilde z)$ and $\sigma_c(z)=c^{-1/4}\sigma(\tilde z)$. Since $\wp=\mathrm{sl}^{-2}$, we have $-2\wp/\wp'=\mathrm{sl}/\mathrm{sl}'$. Hence
$$
t(z)=c^{-1/4}\,\frac{\mathrm{sl}(\tilde z)}{\mathrm{sl}'(\tilde z)},\qquad m(z)=M(\tilde z)+\log\mathrm{sl}'(\tilde z),\qquad \tilde z=c^{1/4}z . \tag{III.432}
$$
 *Step 2: the logarithm of the curve $Y^2=X^3-cX$.* Let $\tau=\mathrm{sl}(\tilde z)/\mathrm{sl}'(\tilde z)=c^{1/4}t$. By Proposition Le2 (a), $d\tau/d\tilde z=(1+\mathrm{sl}^4)/(1-\mathrm{sl}^4)$ and $1+4\tau^4=(1+\mathrm{sl}^4)^2/(1-\mathrm{sl}^4)^2$. So $d\tilde z/d\tau=(1+4\tau^4)^{-1/2}$, and
 $$
 z=l_c(t),\qquad l_c(t)=\sum_{k\ge0}\frac{\kappa_k\,(-4c)^k}{4k+1}\,t^{4k+1}=\sum_{k\ge0}\binom{2k}{k}\frac{(-c)^k}{4k+1}\,t^{4k+1}. \tag{III.433}
 $$
  We claim $l_c(t)-\frac1\ell\,l_c(t^q)\in\mathcal O[[t]]$. Let $m_0=4k+1$ and $a=v_\ell(m_0)$. For $a\le1$ the coefficient of $t^{m_0}$ is in $\mathcal O$ by Theorem Le12 (i). Let $a\ge2$ and $m_0=q(4k'+1)$. The coefficient is $(-4c)^{k'}\big(\kappa_k(-4c)^{k-k'}-\ell\,\kappa_{k'}\big)/m_0$. By (III.401), $\kappa_k\equiv-\ell\kappa_{k'}$ modulo $\ell^a$, so it suffices that $(-4c)^{k-k'}\equiv-1$ modulo $\ell^{a-1}\mathcal O$. Now $k-k'=\frac{q-1}4(4k'+1)$. The number $\omega=(-4c)^{(q-1)/4}$ is $\equiv-1$ modulo $\ell$: indeed $(-4)^{(q-1)/4}=2^{(q-1)/2}=(2^{\ell-1})^{(\ell+1)/2}\equiv1$, because $(q-1)/4$ is even, and $c^{(q-1)/4}\equiv-1$ by hypothesis. And $4k'+1$ is odd and divisible by $\ell^{a-2}$. So $\omega^{4k'+1}=-(-\omega)^{4k'+1}$ with $-\omega\equiv1$ modulo $\ell$, and $(-\omega)^{\ell^{a-2}}\equiv1$ modulo $\ell^{a-1}$. This proves the claim. It is here, and only here, that the condition on $c$ is used.

*Step 3.* By Lemma Le14 (b) with $\varepsilon=+1$, applied to $l_c$ and $L_+$, the series $h_c=l_c^{-1}\circ L_+$ has coefficients in $\mathcal O$. By (III.433) it is the function $t$ in the coordinate of the logarithm: $t(L_+(X))=h_c(X)$.

*Step 4: the cube function in the coordinate $t$.* Let $\mathcal K_m(x,y,w)$ be defined as $\mathcal K$ in Proposition Le21, with $m$ in place of $M$ and with $x,y,w$ values of $z$. By (III.432) it is the product of $\mathcal K$ and of the same expression formed with $\mathrm{sl}'$, both taken at $c^{1/4}x,c^{1/4}y,c^{1/4}w$. In the coordinates $T=\mathrm{sl}(\tilde z)$ the first is integral over $\mathbb Z[\frac12]$ by Proposition Le21. So is the second: $\mathrm{sl}'(\tilde z_1+\tilde z_2)=\sqrt{1-F(T_1,T_2)^4}$ has coefficients in $\mathbb Z[\frac12]$ and constant term $1$. Next, $\tau=T(1-T^4)^{-1/2}$ has an inverse series $T=\tau+\cdots$ over $\mathbb Z[\frac12]$. So $\mathcal K_m=\mathcal K^\ast(\tau_x,\tau_y,\tau_w)$ with a series $\mathcal K^\ast$ over $\mathbb Z[\frac12]$, where $\tau_x=c^{1/4}t_x$ and so on. The substitution $\tilde z\mapsto i\tilde z$ in all three variables multiplies each $\tau$ by $i$ and leaves $M$ and $\mathrm{sl}'$ unchanged, by Proposition Le2 (c). So $\mathcal K^\ast$ has terms only in total degrees divisible by $4$, and a term of degree $4n$ in $\tau$ is $c^n$ times a monomial in $t_x,t_y,t_w$. Therefore $\mathcal K_m$, as a power series in $t_x=t(x)$, $t_y=t(y)$, $t_w=t(w)$, has coefficients in $\mathbb Z[\frac12,c]\subset\mathcal O$.

*Step 5: (B4) for $\tilde\beta$.* From the definitions, $\Delta_1\tilde\beta(x,y;w)=\tilde\beta(x+y,w)-\tilde\beta(x,w)-\tilde\beta(y,w)=\log\mathcal K_m(x,y,w)$. With Steps 3 and 4,
$$
\mathcal E(X,Y,W):=\exp(\Delta_1\tilde\beta)\big(L_+(X),L_+(Y),L_+(W)\big) \tag{III.434}
$$
 is the series $\mathcal K_m$ of Step 4 with $h_c(X),h_c(Y),h_c(W)$ substituted for $t_x,t_y,t_w$. It is a power series over $\mathcal O$ with constant term $1$.

*Step 6: the invariant part.* The series $\beta$ consists of the monomials of $\tilde\beta$ whose exponents satisfy a congruence modulo $q-1$. Such a part of a series is cut out by averaging over roots of unity of order $q-1$. We need them in a ring in which integrality can still be read off, and we take the following one. Let $\Phi_{q-1}(x)\in\mathbb Z[x]$ be the cyclotomic polynomial of order $q-1$. Recall that it is monic, and that $x^N-1=\prod_{\nu\mid N}\Phi_\nu(x)$ for every $N\ge1$. Let
$$
\mathcal A=\mathcal O[x]/(\Phi_{q-1}(x)),\qquad \mathcal A_{\mathbb Q}=\mathbb Q(i)[x]/(\Phi_{q-1}(x)),\qquad
\psi=\text{the class of }x . \tag{III.435}
$$
 We write $\psi$ and not $\zeta$: the letter $\zeta$ stands for the root of unity in $\mathbb Q_\ell(i)$ of the paragraph "The field", and $\psi$ is a different object. Let $D$ be the degree of $\Phi_{q-1}$. Division with remainder by the monic polynomial $\Phi_{q-1}$ shows that every element of $\mathcal A_\mathbb Q$ is $c_0+c_1\psi+\cdots+c_{D-1}\psi^{D-1}$ with unique $c_0,\ldots,c_{D-1}\in\mathbb Q(i)$, and that it lies in $\mathcal A$ exactly when all $c_j$ lie in $\mathcal O$. In particular
 $$
 \mathcal A\cap\mathbb Q(i)=\mathcal O . \tag{III.436}
 $$
  For example, for $\ell=3$: $\Phi_8=x^4+1$, the elements of $\mathcal A$ are $c_0+c_1\psi+c_2\psi^2+c_3\psi^3$ with $c_j\in\mathbb Z[i]_{(3)}$, and $\psi^4=-1$. The ring $\mathcal A_\mathbb Q$ need not be a field, and $\psi$ need not be a root of unity in a field: for $\ell=3$ we have $x^4+1=(x^2-i)(x^2+i)$ over $\mathbb Q(i)$, so $(\psi^2-i)(\psi^2+i)=0$ in $\mathcal A_\mathbb Q$ with both factors different from $0$. No field is needed: what follows uses only the basis $1,\psi,\ldots,\psi^{D-1}$, the two relations $\psi^{q-1}=1$ and (III.437), and rules for power series over a commutative ring. In $\mathcal A$ we have $\psi^{q-1}=1$, because $\Phi_{q-1}$ divides $x^{q-1}-1$, and for every integer $k$
 $$
 \sum_{j=0}^{q-2}\psi^{jk}=q-1\quad\text{if }(q-1)\mid k,\qquad \sum_{j=0}^{q-2}\psi^{jk}=0\quad\text{otherwise.} \tag{III.437}
 $$
  The first case is clear. For the second let $k_\ast$ be the greatest common divisor of $k$ and $q-1$, so $k_\ast<q-1$. Modulo $q-1$ the numbers $jk$, $0\le j\le q-2$, run $k_\ast$ times through the multiples of $k_\ast$. So $\sum_jx^{jk}$ is congruent modulo $x^{q-1}-1$ to $k_\ast\,(x^{q-1}-1)/(x^{k_\ast}-1)$, and $(x^{q-1}-1)/(x^{k_\ast}-1)$ is the product of the $\Phi_\nu$ with $\nu\mid q-1$, $\nu\nmid k_\ast$; one of them is $\Phi_{q-1}$. (For $\ell=3$, $k=2$: $1+\psi^2+\psi^4+\psi^6+1+\psi^2+\psi^4+\psi^6=2(1+\psi^2)(1+\psi^4)=0$.)

By (III.437), as an identity of power series with coefficients in $\mathcal A_\mathbb Q$,
$$
\beta(X_0,X_1)=\frac1{q-1}\sum_{j=0}^{q-2}\tilde\beta\big(\psi^jX_0,\psi^{-\ell j}X_1\big) , \tag{III.438}
$$
 because the monomial $X_0^aX_1^b$ of $\tilde\beta$ is multiplied by $\frac1{q-1}\sum_j\psi^{j(a-\ell b)}$. The same holds for $\Delta_1$ of both sides. Since $\psi^{q}=\psi$, we have $L_+(\psi^jX)=\sum_e(\psi^j)^{q^e}X^{q^e}/\ell^e=\psi^jL_+(X)$, and in the same way $\psi^{-\ell j}L_+(W)=L_+(\psi^{-\ell j}W)$. So by Step 5
 $$
 (\Delta_1\beta)\big(L_+(X),L_+(Y),L_+(W)\big)=\frac1{q-1}\sum_{j=0}^{q-2}\log\mathcal E\big(\psi^jX,\psi^jY,\psi^{-\ell j}W\big). \tag{III.439}
 $$
  The ring $\mathcal A_\mathbb Q$ is commutative and contains $\mathbb Q$, and the rules $\exp(a+b)=\exp(a)\exp(b)$ and $\exp(\log(1+a))=1+a$ hold for power series without constant term over any such ring. So
 $$
 \exp(\Delta_1\beta)\big(L_+(X),L_+(Y),L_+(W)\big)=\exp\Big(\frac1{q-1}\log\mathcal N\Big),\qquad
 \mathcal N=\prod_{j=0}^{q-2}\mathcal E\big(\psi^jX,\psi^jY,\psi^{-\ell j}W\big). \tag{III.440}
 $$
  By Step 5 each factor of $\mathcal N$ has coefficients in $\mathcal A$ and the constant term $1$; so has $\mathcal N$. Now $\exp\big(\frac1{q-1}\log(1+Y)\big)=1+\sum_{n\ge1}c_nY^n$ is the series whose $(q-1)$th power is $1+Y$, and its coefficients lie in $\mathbb Z[\frac1{q-1}]\subset\mathbb Z_{(\ell)}$: comparing the coefficients of $Y^n$ in the $(q-1)$th power gives $(q-1)c_n$ as a polynomial with integer coefficients in $c_1,\ldots,c_{n-1}$ (plus $1$ if $n=1$). Substituting $Y=\mathcal N-1$ we see that $\exp(\Delta_1\beta)\circ L$ has coefficients in $\mathcal A$. They also lie in $\mathbb Q(i)$, because $\beta$ has coefficients in $\mathbb Q(i)$. By (III.436) they lie in $\mathcal O$. This is (B4) for $\Delta_1$. For $\Delta_2$ the argument is the same, because $\tilde\beta(z,w)=\tilde\beta(w,z)$ and $\Delta_2\tilde\beta(x;w,w')=\log\mathcal K_m(x,w,w')$.

*Step 7: (B1)--(B3).* The coefficients of $\beta$ lie in $\mathbb Q(i)\subset K_0=\mathbb Q_\ell(i)$, whose value group is $\mathbb Z$: this is (B1). (B2) holds by the definition of $\beta$, with $\mathrm{lw}(0)=1$ and $\mathrm{lw}(1)=-\ell$, as explained before the proposition. For (B3): $m$ is an even power series with $m(z)=-\frac{5c}{12}z^4+\cdots$, so every monomial of $\tilde\beta$ has positive degree in each of $z$ and $w$ and total degree at least $4$. 
