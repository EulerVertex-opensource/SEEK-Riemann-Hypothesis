---
type: theorem
title: "Corollary Le16 (the lemniscate at an inert prime has height two)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Corollary Le16, p. 239–240"
depends_on: [lemniscate_le13_functional_equation, lemniscate_le14_functional_equation_lemma_q_p2, lemniscate_le10_formal_group, lemniscate_le15_inverse_height_two_logarithm, lemniscate_le2_properties_of_sl]
uses_definitions: [formal_group_def, lemniscate_sine_def, model_logarithms_height_two]
tags: [part-iii, lemniscate, illustration]
---

# Corollary Le16 (the lemniscate at an inert prime has height two)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p\equiv3\bmod4$.*

1.  *The series $U_p=\mathrm{sl}\circ L_-$ and its inverse $L_-^{-1}\circ\mathrm{arcsl}$ have coefficients in $\mathbb Z_{(p)}$, and $U_p(T)=T+\cdots$ is odd. So the formal group law $F$ of (III.399) is strictly isomorphic over $\mathbb Z_{(p)}$ to the formal group law $G_-(X,Y)=g_-(L_-(X)+L_-(Y))$ with the logarithm $L_-$, where $g_-$ is the inverse series of $L_-$.*

2.  *$[p]_F(X)\equiv-X^{p^2}$ modulo $p$, that is, $[p]_F(X)+X^{p^2}\in p\,\mathbb Z_{(p)}[[X]]$: there are no further terms. In particular the height of $F$ at $p$ is $2$.*

## Proof

Transcribed from the source:

*Proof.* (i) Apply Lemma Le14 (b) with $\mathcal O=\mathbb Z_{(p)}$, $\varepsilon=-1$, to the pair $(\mathrm{arcsl},L_-)$ and to the pair $(L_-,\mathrm{arcsl})$; the hypotheses are (III.406) and (III.408). The series $U_p$ is odd because $\mathrm{sl}$ and $L_-$ are odd. (ii) $G_-(X,Y)=U_p^{-1}(F(U_p(X),U_p(Y)))$ has coefficients in $\mathbb Z_{(p)}$. By (III.408), $-pL_-(T)=L_-(T^q)-pT$. So $[-p]_{G_-}(T)=g_-(L_-(T^q)+L_-(g_-(-pT)))=G_-(T^q,g_-(-pT))$. By (III.416) the coefficient $g_n$ of $z^n$ in $g_-$ has $v_p(g_n)\ge-(n-1)/(q-1)$, so $v_p(g_n(-p)^n)\ge n-(n-1)/(q-1)\ge1$ for $n\ge1$. Hence $g_-(-pT)\in p\,\mathbb Z_{(p)}[[T]]$ and $[-p]_{G_-}(T)\equiv G_-(T^q,0)=T^q$ modulo $p$. Since $L_-$ is odd, $[p]_{G_-}(T)=-[-p]_{G_-}(T)\equiv-T^q$. Finally $[p]_F=U_p\circ[p]_{G_-}\circ U_p^{-1}$, because $\mathrm{arcsl}=L_-\circ U_p^{-1}$. Write $V=U_p^{-1}$; by (i) the series $U_p$ and $V$ have coefficients in $\mathbb Z_{(p)}$ and no constant term. A congruence modulo $p$ between power series over $\mathbb Z_{(p)}$ remains true when $V(X)$ is substituted for the variable, and when both sides are substituted in $U_p$. So $[p]_{G_-}(V(X))\equiv-V(X)^q$. Next $V(X)^q\equiv V(X^q)$ modulo $p$: this was shown for polynomials at the beginning of the proof of Lemma Le14, and the coefficient of $X^n$ on either side depends only on the terms of $V$ of degree $\le n$. Since $U_p$ is odd,
$$
[p]_F(X)\equiv U_p\big(-V(X)^q\big)\equiv U_p\big(-V(X^q)\big)=-U_p\big(V(X^q)\big)=-X^q\pmod p . \tag{III.417}
$$
 
