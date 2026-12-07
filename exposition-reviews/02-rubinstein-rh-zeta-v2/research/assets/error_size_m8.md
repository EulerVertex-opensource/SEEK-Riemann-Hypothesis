---
type: lemma
title: "Lemma M8 (the size of the error; proved here)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Lemma M8, p. 210"
uses_definitions: [two_sides_of_m_m1, mean_inequality_objects, hypothesis_h0, hypothesis_h1, hypothesis_h2, hypothesis_h3, hypothesis_h4, hypothesis_h5, hypothesis_h6, hypothesis_h7, hypothesis_h8, hypothesis_h9, hypothesis_h10, hypothesis_h11]
tags: [part-iii, assembly]
---

# Lemma M8 (the size of the error; proved here)

Transcribed from the source:

*Assume (H0), except its part (h). Let $K\ge0$ be a real number with $c_i\le K$ for $1\le i\le7$, and suppose*
$$
x^{\varepsilon}\ \ge\ 79\,(1+K)^2\,(1+C_H)\,(1+e_K). \tag{III.348}
$$
 *Then, with $\mathfrak E$ as in (III.308),*
 $$
 \mathrm{Err}_u\ \le\ x^{(C_{\rm abs}+e_L+3)\varepsilon}\ \mathfrak E . \tag{III.349}
 $$

## Proof

Transcribed from the source:

*Proof.* Write $z=x^{\varepsilon}$, $z_D=x^{C_{\rm abs}\varepsilon}$, $z_L=x^{e_L\varepsilon}$; all are $\ge1$. Write $\kappa_1=(1+K)^2$, $\kappa_2=1+C_H$, $\kappa_3=1+e_K$. We collect the facts that follow from (H0). (1) $m\le x$, because $m\le x^{1/2+\varepsilon/2}\le x$; so $mb\le a$, and $m/k\le1$. (2) $\mathfrak E\ge|T|a(1+m^2/k)\ge|T|a\ge a\ge b\ge1$, because $|T|\ge1$; and $mB_0\le\mathfrak E$, $m(B_0+N_c)\le\mathfrak E$. (3) $A\le2|T|a$. (4) $\log k\le e_K\log x\le\kappa_3\,z$. (5) $\log(1+x^{C_H})\le\log2+C_H\log x\le\kappa_2\,z$. (6) $\log|\mathsf W_u|\le k\le a\le\mathfrak E$. (7) $|T|m^2(a/k+b')\le2|T|m^2a/k\le2\mathfrak E$, because $b'\le a/k$. (8) $X''\le a\le\mathfrak E$. Now bound the terms of (III.336).
$$
\begin{aligned}
K_0&\le4Kz\,|T|a(1+m^2/k)+2Kz\,|T|a+Kz_D\,m(B_0+N_c)+K\,mB_0+4Kz\,|T|a\\
&\le(10K\,z\,z_D+K)\,\mathfrak E,\\
\mathrm{LoP}&\le K\,z_L\,|T|\,a\le Kz_L\,\mathfrak E,\\
\mathrm{MLo}&\le\big(K^2z_L+2K^2z+K+1\big)\mathfrak E,\\
U_{\rm sp}-\mathrm{MLo}&\le6Kz\,\mathfrak E+\big(2K+K(2z+1)+2K\kappa_3\,z\big)\mathfrak E+K\mathfrak E\\
&=\big(8Kz+4K+2K\kappa_3z\big)\mathfrak E .
\end{aligned}
$$
 *(equations (III.350))* Hence $K_0+\log|\mathsf W_u|+\mathrm{LoP}+\mathrm{MLo}\le(14K+3K^2+2)\,z\,z_D\,z_L\,\mathfrak E\le7\kappa_1\,z\,z_D\,z_L\,\mathfrak E$, and $U_{\rm sp}+b\le(15K+3K^2+2)\,\kappa_3\,z\,z_L\,\mathfrak E\le7.5\,\kappa_1\,\kappa_3\,z\,z_L\,\mathfrak E$. So
$$
\mathrm{Err}_u\le\big(7\kappa_1\,z\,z_Dz_L+8\kappa_2z\cdot7.5\,\kappa_1\,\kappa_3\,z\,z_L+12\big)\mathfrak E
\le79\,\kappa_1\,\kappa_2\,\kappa_3\cdot z^2z_Dz_L\,\mathfrak E\le z^3z_Dz_L\,\mathfrak E, \tag{III.356}
$$
 by (III.348). And $z^3z_Dz_L=x^{(C_{\rm abs}+e_L+3)\varepsilon}$. 
