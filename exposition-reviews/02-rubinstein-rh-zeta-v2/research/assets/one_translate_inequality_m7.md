---
type: proposition
title: "Proposition M7 (one translate; proved here from (H0)--(H11))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Proposition M7, p. 208–209"
depends_on: [cancellation_m5, log_inequality_m6, mean_slope_from_rank_bound_m4]
uses_definitions: [two_sides_of_m_m1, mean_inequality_objects, hypothesis_h0, hypothesis_h1, hypothesis_h2, hypothesis_h3, hypothesis_h4, hypothesis_h5, hypothesis_h6, hypothesis_h7, hypothesis_h8, hypothesis_h9, hypothesis_h10, hypothesis_h11]
tags: [part-iii, assembly]
---

# Proposition M7 (one translate; proved here from (H0)--(H11))

Transcribed from the source:

*Assume (H0), except its part (h), and (H1)--(H11) for the translate $u$. Then*
$$
P_u-M_u\ \le\ \mathrm{Err}_u:=K_0+\log|\mathsf W_u|+\mathrm{LoP}+\mathrm{MLo}
+8\log\big(1+x^{C_H}\big)\,(U_{\rm sp}+b)+12\,b , \tag{III.336}
$$
 *where $\mathrm{LoP}$ is as in (III.329) and*
 $$
 \begin{aligned}
 K_0&=c_4A\Big(L_a+\frac{m^2L_a}k\Big)+c_1|T|aL_a+c_1m(B_0+N_c)x^{C_{\rm abs}\varepsilon}+c_2mB_0+c_5|T|aL_a\Big(1+\frac mk\Big),\\
 \mathrm{MLo}&=c_6\,\mathrm{LoP}+c_6c_4\,|T|\,m^2\Big(\frac ak+b'\Big)x^{\varepsilon}+c_6X''+1,\\
 V_{\rm var}&=2c_2mB_0+c_3\big(|T|aL_a+mB_0\big)+c_4A\log k,\\
 U_{\rm sp}&=c_5|T|aL_a\Big(2+\frac mk\Big)+V_{\rm var}+c_6mB_0+\mathrm{MLo}.
 \end{aligned}
 $$
  *(equations (III.337))*

## Proof

Transcribed from the source:

*Proof.* Write $G=G_{\rm top}$, $\mu_{\mathsf w}=\mu(\Lambda^{\rm gl}_{\mathsf w})$, $\mu^{\max}_{\mathsf w}=\mu_{\max}(\Lambda^{\rm gl}_{\mathsf w})$, $E_{\mathsf w}=E_{\rm err}(\mathsf w)$, $\ell_{\mathsf w}=\log\mathrm{Lv}(\mathsf w)$, and let $\overline{\mathrm{Lo}}$ be the mean of the numbers $\mathrm{Lo}_{\mathsf w}$ with the weights $d_{\mathsf w}$. The set $\mathsf W_u$ is not empty by (H0)(g), and the weights $d_{\mathsf w}$ are positive by (H11); so the means over the words that occur below are defined. And $A\ge0$ by (H0)(c).

*Step 1: a lower bound for $s_u$.* Fix a word. By (H6)(ii), and by (H1) solved for $-h_{\mathsf w}$,
$$
\mu_{\mathsf w}-h_{\mathsf w}\ \ge\ \mu(\Lambda^0_{\mathsf w})+G+F_0-E_{\mathsf w}-\mathrm{Lo}_{\mathsf w}
+\mu_{\rm CC}-F_0-S+A\ell_{\mathsf w}-c_1|T|aL_a-c_1m(B_0+N_c)x^{C_{\rm abs}\varepsilon}. \tag{III.341}
$$
 The two terms $F_0$ cancel. Now use the lower bound of (H5) for $\mu(\Lambda^0_{\mathsf w})$, the upper bound $E_{\mathsf w}\le mA\ell_g+c_2mB_0$ of (H2), and the lower bound of (H4), which reads $\ell_{\mathsf w}\ge\Lambda_{\rm c}-c_4(L_a+m^2L_a/k)$ with $\Lambda_{\rm c}$ as in Lemma M5 for $\varrho=\mathrm{rd}_E/2$. Since $A\ge0$,
 $$
 \mu_{\mathsf w}-h_{\mathsf w}\ \ge\ G+\mu_{\rm CC}-\big(S-A\Lambda_{\rm c}+mA\ell_g\big)-K_0-\mathrm{Lo}_{\mathsf w}
 =G+\mu_{\rm CC}-M_u-K_0-\mathrm{Lo}_{\mathsf w}, \tag{III.342}
 $$
  by Lemma M5. Taking the mean over the words with the weights $d_{\mathsf w}$,
 $$
 s_u\ \ge\ G+\mu_{\rm CC}-M_u-K_0-\overline{\mathrm{Lo}} . \tag{III.343}
 $$

*Step 2: the spread.* Let $\mathsf w,\mathsf w'$ be words. By (H6)(iii) for $\mathsf w$ and (H6)(ii) for $\mathsf w'$, the terms $G+F_0$ cancel and
$$
(\mu^{\max}_{\mathsf w}-h_{\mathsf w})-(\mu_{\mathsf w'}-h_{\mathsf w'})\le
\big(\mu_{\max}(\Lambda^0_{\mathsf w})-\mu(\Lambda^0_{\mathsf w'})\big)+c_6mB_0+\mathrm{Lo}_{\mathsf w'}
+\big(E_{\mathsf w'}-E_{\mathsf w}\big)+\big(h_{\mathsf w'}-h_{\mathsf w}\big). \tag{III.344}
$$
 By (H5) the first bracket is at most $c_5|T|aL_a(2+m/k)$. By (H2), $E_{\mathsf w'}-E_{\mathsf w}\le2c_2mB_0$. By (H3) and (H4), $h_{\mathsf w'}-h_{\mathsf w}\le c_3(|T|aL_a+mB_0)+A(\ell_{\mathsf w}-\ell_{\mathsf w'})\le c_3(|T|aL_a+mB_0)+c_4A\log k$. So the left side is at most $c_5|T|aL_a(2+m/k)+V_{\rm var}+c_6mB_0+\mathrm{Lo}_{\mathsf w'}$. Take the mean over $\mathsf w'$ with the weights $d_{\mathsf w'}$, and then the maximum over $\mathsf w$. By (III.315),
 $$
 0\le\mathrm{sp}_u\ \le\ c_5|T|aL_a\Big(2+\frac mk\Big)+V_{\rm var}+c_6mB_0+\overline{\mathrm{Lo}} . \tag{III.345}
 $$

*Step 3: the losses.* By the upper bound of (H4) and the second inequality of (H7), $\mathrm{Lo}_{\mathsf w}\le c_6\mathrm{LoP}+c_6|T|m(a/k+b')\,c_4mx^{\varepsilon}+c_6X''+1=\mathrm{MLo}$ for every word. Hence $\overline{\mathrm{Lo}}\le\mathrm{MLo}$, and $\mathrm{sp}_u\le U_{\rm sp}$ by (III.345).

*Step 4: the mean-slope inequality.* Put $\mathsf R=x^{C_H}b>0$. By (H9), $s_u-\mu^{\min}_{\rm CC}\le\mathsf R$, so (III.330) holds for this $\mathsf R$. By (H10), $(1-\delta_{\rm p})^{-1}\le2$. By (H8), $(\eta_u+4\sqrt{\mathsf e_u})\mathsf R\le6b$. By Lemma M6 with $X=x^{C_H}$, $\mathrm{sp}_u\log(1+\mathsf R/\mathrm{sp}_u)\le\log(1+x^{C_H})(U_{\rm sp}+b)$. So
$$
s_u\ \le\ \mu_{\rm CC}+\log|\mathsf W_u|+8\log\big(1+x^{C_H}\big)(U_{\rm sp}+b)+12\,b . \tag{III.346}
$$
 With (III.343) the terms $\mu_{\rm CC}$ cancel:
 $$
 G\ \le\ M_u+K_0+\overline{\mathrm{Lo}}+\log|\mathsf W_u|+8\log\big(1+x^{C_H}\big)(U_{\rm sp}+b)+12\,b . \tag{III.347}
 $$

*Step 5: the prime sum.* By the first inequality of (H7), $P_u\le G+\mathrm{LoP}$. With $\overline{\mathrm{Lo}}\le\mathrm{MLo}$ this is (III.336). 
