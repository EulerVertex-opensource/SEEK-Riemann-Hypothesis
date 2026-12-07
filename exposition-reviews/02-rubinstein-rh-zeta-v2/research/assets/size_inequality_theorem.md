---
type: theorem
title: "Theorem III.7.1 (the size inequality from its eleven inputs)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §3, Theorem III.7.1, (III.168)–(III.169), pp. 122–126"
depends_on: [descent_lemma, height_record_lemma, period_cancellation_lemma]
uses_definitions: [size_bound_setup, size_input_s1, size_input_s2, size_input_s3, size_input_s4, size_input_s5, size_input_s6, size_input_s7, size_input_s8, size_input_w1, size_input_w2, size_input_g]
tags: [part-iii, size]
---

# Theorem III.7.1 (the size inequality from its eleven inputs)

Assume (S1)–(S8), (W1), (W2) and (G). Then:

(a) if $\Phi\ne0$, $\mathrm{ht}(\Phi)\le\mathcal H-\langle\log\varkappa\rangle$;

(b) with $\mathcal U_1=|T|aL_a$ and $\mathcal U_2=mx^\varepsilon(B_0+N_c)$,

$$
\mu_{\rm CC}-\langle\log\varkappa\rangle+\mathcal H-2\mathfrak F\le\sum_{t\in T}\Big(m\big(h(a_t)-a_t\log\Omega_E\big)-a_t\log\mathcal T\Big)+2C_0\mathcal U_1+(47C_0+7+c_e)\mathcal U_2 .
$$

In particular, with $h=\mathcal H-\langle\log\varkappa\rangle$, $F_0=2\mathfrak F$ and $C=\max(50C_0+10,60c_e)$,

$$
\mu_{\rm CC}+h-F_0\le\sum_{t\in T}\Big(m\big(a_t\log a_t-a_t-a_t\log\Omega_E\big)-a_t\log\mathcal T\Big)+C|T|aL_a+CmB_0x^{2\varepsilon}+CmN_cx^{2\varepsilon},
$$

which is (III.76), the first line of (II.58).

## Proof

Transcribed from the source (the passage that gives the argument):

*Proof of Theorem III.7.1(a).* Average (III.172) over $v$ and apply the lemma and the last inequality of (S3):
$$
\mathrm{ht}(\Phi)\le h_\Pi+\sum_j\langle\Sigma_j\rangle-\sum_jl_{6,j}-\langle\log\varkappa\rangle
\le h_A+\sum_jh_{B,j}-\sum_jh_{X,j}-\langle\log\varkappa\rangle=\mathcal H-\langle\log\varkappa\rangle . \tag{III.182}
$$
 *This is the first place where $\log\Omega_E$ enters:* through (S4), each $h_{B,j}$ contains $-\sum_\tau n_{j\tau}\log\Omega_E$. The hook products enter through (S3), as the subtracted terms $h_{X,j}$. 0◻

**Step 3: the slope.** Put $\mu_0'=\mu_0-\langle\log\varkappa\rangle$ and $\mu_C=\mu_{\rm CC}-\langle\log\varkappa\rangle$. By (S5),
$$
\mu_0'\le\sum_jl_{3,j}+2\mathfrak F+E_{\rm loc}, \tag{III.183}
$$
 and then by (S6) and (S8),
 $$
 \mu_0'\le\sum_{j\in\mathcal J}\sum_{\tau\in\mathcal P}p_j\,w_{j\tau}\log\Omega_E+2\mathfrak F+E_b,\qquad
 E_b=E_3+E_{\rm loc}\le c_e\,m\,x^{\varepsilon}(B_0+N_c). \tag{III.184}
 $$
  *This is the second place where $\log\Omega_E$ enters.* For the passage, $3\,\mathrm{de}\,Q_0\le1$ and $Q_0\ge1$ give $\mathrm{de}\le\frac13$. Apply (S7) with $H_*=H_{\max}-\langle\log\varkappa\rangle$ and subtract the number $\langle\log\varkappa\rangle$ from both sides:
 $$
 \mu_C\le\mu_0'+3\,\mathrm{de}\,\big(\mu_0'+H_{\max}+28\,\mathrm{la}\big)+28\,\mathrm{la} . \tag{III.185}
 $$
  By (III.183) and (S7), $\mu_0'+H_{\max}+28\,\mathrm{la}\le Q_0$; as $\mathrm{de}\ge0$, the middle term is at most $3\,\mathrm{de}\,Q_0\le1$. Also $28\,\mathrm{la}\le28\lambda_0\le C_0m\lambda_0$. So
 $$
 \mu_C\le\mu_0'+L_{\rm pass},\qquad L_{\rm pass}\le1+C_0\,m\,\lambda_0 . \tag{III.186}
 $$

**Step 4: the cancellation.**

**Lemma (cancellation).** *Assume (W1), (W2), (G), and let $\mu_C,\mu_0',\mathfrak F,E_b,L_{\rm pass}$ be real numbers satisfying (III.184) and (III.186). Then*
$$
\mu_C+\mathcal H-2\mathfrak F\le\sum_{t\in T}\Big(m\big(h(a_t)-a_t\log\Omega_E\big)-a_t\log\mathcal T\Big)
+2C_0\,\mathcal U_1+(47C_0+7+c_e)\,\mathcal U_2 . \tag{III.187}
$$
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
\le2C_0\,\mathcal U_1+(47C_0+7+c_e)\,\mathcal U_2$. 0◻

(Lean: `divisor_inequality_explicit`, used through `divIneqRecord` and `RecNums.divIneq`; it is `divisor_inequality_assembly`, the exact rearrangement, followed by `error_absorption`, the estimates of $\mathcal E_1,\dots,\mathcal E_8$. The source's constants are $50C_0+10$ and $60c_e$.)

*Proof of Theorem III.7.1(b).* Steps 3 and 4. For the last display of the theorem: $h(a_t)=a_t\log a_t-a_t$; $2C_0\le C$; $47C_0+7+c_e\le55c_e\le C$ because $1\le C_0\le c_e$; and $\mathcal U_2=m\,x^{\varepsilon}(B_0+N_c)\le m\,x^{2\varepsilon}(B_0+N_c)$ because $x>1$. 0◻
