---
type: definition
title: "Definition (input (S1) of the size bound: the chain bound)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §2, input (S1), pp. 120–122"
depends_on: [size_bound_setup]
tags: [part-iii, size, hypothesis, quoted]
---

# Definition (input (S1) of the size bound: the chain bound)

Input (S1) of Theorem III.7.1, in the notation of the size-bound setup; assumed in the paper, taken from the source (Lean record of `divClausesR_of`). Transcribed from the source:

*The chain bound.* For $j\in\mathcal J$ and every $v$, $\log\|K_j\|_v^2\le\Sigma_j(v)$, where
$$
\begin{aligned}
\Sigma_j(v)={}&\sum_{\tau\in\mathcal P}\Big(\sum_ih(\nu_{j\tau i})-n_{j\tau}\log\Omega_\tau(v)\Big)
+|\mathcal P|\,\mathfrak g_j\log\Theta_1(v)\\
&+|\mathcal P|\,\mathfrak g_j\log\big(8+32\,|\mathcal P|\,\mathfrak g_j\,v_{\rm h}\big)
+2\log\beta^{*}_j(v)\\
&+\sum_{\tau\in\mathcal P}\big(1+2\mathfrak g_j\log(2n_{j\tau}+2)\big)+\log\mathrm{cl}_j+\log\mathrm{cl}_j' .
\end{aligned}
$$
 *(equations (III.147))* Here $\Omega_\tau(v)>0$ (the local squared period), $\Theta_1(v)>0$ (the mean square of the reference theta function, per variable), $\beta^{*}_j(v)>0$ (the constant of the kernel), $\mathrm{cl}_j,\mathrm{cl}_j'>0$ (numbers of classes), $\mathfrak g_j$ and $v_{\rm h}$ are real numbers, $v_{\rm h}\ge0$, with, for constants $C_2,C_{\rm th},C_4,c_5,c_6,C_T,C_8,C_e\ge0$ and a real number $L_g$ (in the application $\log(g_0g_1)$):
$$
\begin{gathered}
\log\beta^{*}_j(v)\le C_2fm^2N_m^2(L_g+\log\mathcal T)+C_efN_m^2L_g,\qquad
\langle\log\Theta_1\rangle\le C_{\rm th}L_{\rm sc},\\
\log\mathrm{cl}_j,\ \log\mathrm{cl}_j'\le C_4fN_m^2(L_{\rm sc}+\log\mathcal T+L_g),\qquad
0\le\mathfrak g_j\le N_m^2,\\
\log\big(8+32|\mathcal P|\mathfrak g_jv_{\rm h}\big)\le c_5L_a,\qquad\log(2n_{j\tau}+2)\le c_6L_a,\\
L_g\le C_8L_{\rm sc},\qquad\log\mathcal T\le C_TmL_{\rm sc},
\end{gathered}
$$
 *(equations (III.150))* and $C_{\rm th}+c_5+2c_6+1+2C_4+2C_eC_8\le C_h$, $2(C_2+C_4)(C_T+C_8)\le C_h$. Since $\mathfrak g_j\ge0$ and $v_{\rm h}\ge0$, the number $8+32|\mathcal P|\mathfrak g_jv_{\rm h}$ is at least $8$; so its logarithm is defined. The condition $v_{\rm h}\ge0$ is assumed here for this reason only. The record of the source does not contain it; in the source's construction $v_{\rm h}=\mathrm{rd}_E/2>0$ (see subsection 5).
