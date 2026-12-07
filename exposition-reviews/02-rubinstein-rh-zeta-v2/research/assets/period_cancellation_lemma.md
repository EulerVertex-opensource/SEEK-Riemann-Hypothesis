---
type: lemma
title: "Lemma (cancellation of the period in the size bound)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §3, Steps 3–4, Lemma (cancellation), (III.184)–(III.195), pp. 124–126"
uses_definitions: [size_bound_setup, size_input_w1, size_input_w2, size_input_g, size_input_s5, size_input_s6, size_input_s7, size_input_s8]
tags: [part-iii, size]
---

# Lemma (cancellation of the period in the size bound)

Assume (W1), (W2), (G), and let $\mu_C,\mu'_0,\mathfrak F,E_b,L_{\rm pass}$ be real numbers satisfying the two inequalities (III.184) and (III.186) of Step 3 of the source (the slope bound from (S5)–(S8) and the passage between levels from (S7)). Then

$$
\mu_C+\mathcal H-2\mathfrak F\le\sum_{t\in T}\Big(m\big(h(a_t)-a_t\log\Omega_E\big)-a_t\log\mathcal T\Big)+2C_0\,\mathcal U_1+(47C_0+7+c_e)\,\mathcal U_2 ,
$$

with $\mathcal U_1=|T|aL_a$, $\mathcal U_2=mx^\varepsilon(B_0+N_c)$.

## Proof

Transcribed from the source:

*Proof.* Add (III.186), (III.184) and the definition of $\mathcal H$:
 $$
 \begin{aligned}
 \mu_C+\mathcal H-2\mathfrak F\le{}&L_{\rm pass}+E_b+h_A+E_K+E_X\\
 &+\sum_{j,\tau}\Big(p_jw_{j\tau}\log\Omega_E+\sum_ih(\nu_{j\tau i})-n_{j\tau}\log\Omega_E-\log H_{j\tau}\Big),
 \end{aligned}
 $$
  *(equations (III.188))* where $E_K=m\,C_hfN_m^2(L_a+m^3L_{\rm sc})$ and $E_X=m\,C_hf\,\varrho^2L$. By (W1) and (W2) the summand is at most
$$
[\tau\in T]\big(h(a_\tau)-a_\tau\log\Omega_E\big)+\mathfrak e_{j\tau}
+(p_j-k)\,w_{j\tau}\log\Omega_E-\mathfrak d_{j\tau}\log\Omega_E . \tag{III.190}
$$
 *Here the two occurrences of the period cancel:* $+p_jw_{j\tau}\log\Omega_E$ from the slope against $-k\,w_{j\tau}\log\Omega_E$ from the height. What is left of them is $(p_j-k)w_{j\tau}\log\Omega_E$. The sum over $j\in\mathcal J$ and $\tau\in\mathcal P$ of the first bracket is $m\sum_{t\in T}(h(a_t)-a_t\log\Omega_E)$, and $h_A$ contributes $-\sum_ta_t\log\mathcal T$. So the left side is at most the main term plus
 $$
 \mathcal E_1+\dots+\mathcal E_8, \tag{III.191}
 $$
  where
 $$
 \begin{gathered}
 \mathcal E_1=L_{\rm pass},\qquad\mathcal E_2=E_b,\qquad\mathcal E_3=E_K,\qquad\mathcal E_4=E_X,\\
 \mathcal E_5=C_h\big(|T|b'N_m+f(m\eta+S_{\rm c})N_m+fN_m^2\big)L_a,\qquad
 \mathcal E_6=\textstyle\sum_{j,\tau}\mathfrak e_{j\tau},\\
 \mathcal E_7=\textstyle\sum_{j,\tau}|p_j-k|\,w_{j\tau}\,|\log\Omega_E|,\qquad
 \mathcal E_8=\textstyle\sum_{j,\tau}|\mathfrak d_{j\tau}|\,|\log\Omega_E| .
 \end{gathered}
 $$
  *(equations (III.192))* Put $\mathcal V=f\,m\,b\,L_{\rm sc}$. From (G): $L_{\rm sc}\ge1$, $b\ge1$, $L_a\le3L_{\rm sc}$; $S_{\rm c}\le kS_{\rm c}\le w''\le N_mw''\le b$ and $S_{\rm c}N_m\le b$; $m(t_0+1)\eta\le w''\le b$; $b\le\mathcal V$; and
$$
\mathcal U_2\ge m\,x^{\varepsilon}B_0=m\,L_{\rm sc}\,\mathcal V\ \ge\ m\mathcal V\ \ge\ \mathcal V . \tag{III.195}
$$
 There are $m$ values of $j$ and at most $f$ values of $\tau$. Then:
 $$
 \begin{aligned}
 \mathcal E_1&\le1+C_0b\le(1+C_0)\mathcal V;\\
 \mathcal E_3&\le C_0\,mf\,(b\cdot3L_{\rm sc}+b)\le4C_0\mathcal V;\\
 \mathcal E_4&\le C_0\,mfN_m^2L_a\le3C_0\mathcal V&&(\text{by }C_hL\le C_0L_a,\ \varrho\le N_m);\\
 \mathcal E_5&\le C_0|T|aL_a+C_0f\big(3b+3bL_{\rm sc}+3bL_{\rm sc}\big)\le C_0\,\mathcal U_1+9C_0\mathcal V
 &&(\text{by }b'N_m\le a,\ m\eta N_mL_{\rm sc}\le b);\\
 \mathcal E_6&\le mf\,C_0\,(2b+b+b+b)\,3L_{\rm sc}=15C_0\mathcal V;\\
 \mathcal E_7&\le mf\cdot m\cdot2b\cdot3L_{\rm sc}=6m\mathcal V;\\
 \mathcal E_8&\le15C_0\mathcal V+m|T|\,C_0\,k\,b'L_a\le15C_0\mathcal V+C_0\,\mathcal U_1
 &&(\text{by }kN_m\le b,\ kS_{\rm c}\le b,\ mkb'\le a).
 \end{aligned}
 $$
  *(equations (III.196))* Finally $\mathcal E_2\le c_e\,\mathcal U_2$. The sum is at most $2C_0\,\mathcal U_1+(47C_0+1)\mathcal V+6m\mathcal V+c_e\,\mathcal U_2
\le2C_0\,\mathcal U_1+(47C_0+7+c_e)\,\mathcal U_2$. 
