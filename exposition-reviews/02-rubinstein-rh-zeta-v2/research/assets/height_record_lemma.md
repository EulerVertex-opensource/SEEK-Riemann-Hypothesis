---
type: lemma
title: "Lemma (the height record)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §3, Step 2, Lemma (the height record), (III.173)–(III.176), pp. 123–124"
uses_definitions: [size_bound_setup, size_input_s1, size_input_s2, size_input_s4, size_input_g]
tags: [part-iii, size]
---

# Lemma (the height record)

Assume the numerical parts of (S1) and (S2), the identity (S4), and (G). Then $h_\Pi\le h_A$ and $\langle\Sigma_j\rangle\le h_{B,j}$ for $j\in\mathcal J$.

## Proof

Transcribed from the source:

*Proof.* From (G): $L_{\rm sc}\ge1$ since $x>1$; $L_a=\log x+L_{\rm sc}+\log\mathrm{rd}_E$, so $1\le L_{\rm sc}\le L_a\le3L_{\rm sc}$; $0\le\log(2a)\le2L_a$; and $m\le N_m$.

*The first inequality.* For $\tau\in T$ put $\bar D_\tau=S_{\rm c}+m\eta+2b'$, and for $\tau\notin T$ put $\bar D_\tau=S_{\rm c}+m\eta$; then $d_{0,\tau}\le\bar D_\tau$ and $d_{1,\tau}\le3\bar D_\tau+S_{\rm c}+\eta\le4S_{\rm c}+4m\eta+[\tau\in T]\,6b'$. Since $(N_m-1)\log(2a)\ge0$ and the last bound is nonnegative,
$$
2\,\mathfrak m_\tau\le\big(16N_m(S_{\rm c}+m\eta)+[\tau\in T]\,24\,b'N_m\big)L_a,
\qquad\mathfrak m_\tau'\le N_m^2L_a . \tag{III.174}
$$
 Next, $-\ell_\tau\log\mathcal T=(d_{0,\tau}-\lambda_{1,\tau})\log\mathcal T$ and $0\le\log\mathcal T\le C_TmL_a$. For $\tau\in T$ the coefficient is $-a_\tau+\frac{N_m-k}2+d_{0,\tau}\le-a_\tau+\frac{N_m}2+S_{\rm c}+m\eta+2b'$; for $\tau\notin T$ it is at most $\frac{N_m-1}2-S_{\rm c}+S_{\rm c}+m\eta\le\frac{N_m}2+m\eta$. With $m\le N_m$ this gives
 $$
 -\ell_\tau\log\mathcal T\le-[\tau\in T]\,a_\tau\log\mathcal T
 +C_T\Big(\tfrac{N_m^2}2+N_m(S_{\rm c}+m\eta)+[\tau\in T]\,2b'N_m\Big)L_a . \tag{III.175}
 $$
  Sum over the at most $f$ places $\tau$, of which $|T|$ are in $T$, and add $e_\Pi\le C_\Pi fN_m^2L_a$:
 $$
 h_\Pi\le-\sum_{t\in T}a_t\log\mathcal T+\Big((24+2C_T)|T|\,b'N_m+(16+C_T)f(m\eta+S_{\rm c})N_m
 +\big(1+\tfrac{C_T}2+C_\Pi\big)fN_m^2\Big)L_a . \tag{III.176}
 $$
  Each of the three coefficients is at most $2(16+C_T+C_\Pi)\le C_h$. This is $h_\Pi\le h_A$.

*The second inequality.* Average $\Sigma_j(v)$ over $v$. By (S4) the first sum becomes $\sum_\tau(\sum_ih(\nu_{j\tau i})-n_{j\tau}\log\Omega_E)$, exactly. For the other terms, using $|\mathcal P|\le f$, $0\le\mathfrak g_j\le N_m^2$, $1\le L_{\rm sc}\le L_a$ and $L_g+\log\mathcal T\le(C_8+C_T)mL_{\rm sc}$:
$$
\begin{aligned}
|\mathcal P|\,\mathfrak g_j\,\langle\log\Theta_1\rangle&\le C_{\rm th}fN_m^2L_a,\\
|\mathcal P|\,\mathfrak g_j\log(8+32|\mathcal P|\mathfrak g_jv_{\rm h})&\le c_5fN_m^2L_a,\\
\textstyle\sum_\tau\big(1+2\mathfrak g_j\log(2n_{j\tau}+2)\big)&\le(1+2c_6)fN_m^2L_a,\\
2\langle\log\beta^{*}_j\rangle&\le2C_2(C_T+C_8)fm^3N_m^2L_{\rm sc}+2C_eC_8fN_m^2L_a,\\
\log\mathrm{cl}_j+\log\mathrm{cl}_j'&\le2C_4fN_m^2L_a+2C_4(C_T+C_8)fm^3N_m^2L_{\rm sc}.
\end{aligned}
$$
 *(equations (III.177))* The sum of the coefficients of $fN_m^2L_a$ is $C_{\rm th}+c_5+2c_6+1+2C_4+2C_eC_8\le C_h$, and that of $fm^3N_m^2L_{\rm sc}$ is $2(C_2+C_4)(C_T+C_8)\le C_h$. 
