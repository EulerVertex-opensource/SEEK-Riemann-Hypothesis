---
type: theorem
title: "Theorem M (the per-translate inequality from (H0)–(H11))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.11, Theorem M, p. 210–211"
depends_on: [one_translate_inequality_m7, error_size_m8]
uses_definitions: [two_sides_of_m_m1, mean_inequality_objects, hypothesis_h0, hypothesis_h1, hypothesis_h2, hypothesis_h3, hypothesis_h4, hypothesis_h5, hypothesis_h6, hypothesis_h7, hypothesis_h8, hypothesis_h9, hypothesis_h10, hypothesis_h11]
tags: [part-iii, assembly]
---

# Theorem M (the per-translate inequality from (H0)–(H11))

Transcribed from the source:

*Fix $\varepsilon$, $x$ and a translate $u\in H$. Assume the Hypotheses (H0)--(H11) of §4 for $u$, with constants $c_1,\dots,c_7\le K$ and $C_{\rm abs},e_L,C_H,e_K\ge0$, and assume (III.348). Then*
$$
\sum_{t\in T}\sum_{j=1}^m\big(P_{u,t,j}-M_{u,t,j}\big)\ \le\ x^{(C_{\rm abs}+e_L+3)\varepsilon}
\Big(|T|\,a\Big(1+\frac{m^2}k\Big)+m\,(B_0+N_c)\Big), \tag{III.357}
$$
 *and, with $B=|T|\,m\,b\,\delta/2$ and $\delta=|T_2|/n$,*
 $$
 \frac1B\sum_{t\in T}\sum_{j=1}^m\big(P_{u,t,j}-M_{u,t,j}\big)\ \le\
 8\,x^{(C_{\rm abs}+e_L+3+\frac{17}8)\varepsilon}\Big(\frac xm+\frac{xm}k+m+\frac k{n^2}\Big). \tag{III.358}
 $$
  *So the main inequality (M), in the form (III.309) for the translate $u$, follows from (H0)--(H11).*

## Proof

Transcribed from the source:

*Proof.* (III.357) is Proposition M7 with Lemma M8. For (III.358), by (H0)(f),
$$
\frac{\mathfrak E}B=\frac2\delta\Big(\frac xm+\frac{xm}k\Big)+\frac{4n}{|T|\,\delta}\,m\,x^{\varepsilon}
+\frac{2n}{|T|}\,x^{2\varepsilon}\,\frac k{n^2}: \tag{III.359}
$$
 the first term is $|T|\,xb\,(1+m^2/k)$ divided by $|T|mb\delta/2$; the second is $m\cdot2nmbx^{\varepsilon}$ divided by the same; and for the third, $N_c=\delta\,k\,b\,x^{2\varepsilon}/n$. By (H0)(h), $1/\delta\le x^{\varepsilon}$ and $n/|T|\le2x^{\varepsilon/8}$. So the three terms are at most $2x^{\varepsilon}(x/m+xm/k)$, $8x^{17\varepsilon/8}m$ and $4x^{17\varepsilon/8}k/n^2$. 
