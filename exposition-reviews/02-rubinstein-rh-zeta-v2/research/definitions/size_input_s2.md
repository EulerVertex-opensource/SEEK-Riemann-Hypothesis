---
type: definition
title: "Definition (input (S2) of the size bound: the pairing at the end)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §2, input (S2), pp. 120–122"
depends_on: [size_bound_setup, size_input_s1]
tags: [part-iii, size, hypothesis, quoted]
---

# Definition (input (S2) of the size bound: the pairing at the end)

Input (S2) of Theorem III.7.1, in the notation of the size-bound setup; assumed in the paper, taken from the source (Lean record of `divClausesR_of`). Transcribed from the source:

*The pairing at the end.* There is a real number $h_\Pi$ with $\|\Pi\|_v^2\le e^{h_\Pi}$ for every $v$, and there are real numbers $\ell_\tau,\lambda_{1,\tau},d_{0,\tau},d_{1,\tau},b_\tau$, $\mathfrak m_\tau,\mathfrak m_\tau'$ $(\tau\in\mathcal P)$ and $e_\Pi$, $C_\Pi\ge0$ with
$$
\begin{gathered}
h_\Pi\le-\sum_{\tau\in\mathcal P}\ell_\tau\log\mathcal T
+\sum_{\tau\in\mathcal P}\big(2\,\mathfrak m_\tau+\mathfrak m_\tau'\big)+e_\Pi,\qquad
\ell_\tau=\lambda_{1,\tau}-d_{0,\tau},\\
\lambda_{1,\tau}=a_\tau-\tfrac{N_m-k}2\ (\tau\in T),\qquad
\lambda_{1,\tau}\ge S_{\rm c}-\tfrac{N_m-1}2\ (\tau\notin T),\\
d_{0,\tau}\le S_{\rm c}+m\eta+[\tau\in T]\,b_\tau,\quad b_\tau\le2b'\ (\tau\in T),\quad
d_{1,\tau}\le3d_{0,\tau}+S_{\rm c}+\eta,\\
\mathfrak m_\tau\le(N_m-1)\,d_{1,\tau}\log(2a),\quad\mathfrak m_\tau'\le\tfrac{N_m(N_m-1)}2\log(2a),\quad
e_\Pi\le C_\Pi fN_m^2L_a,
\end{gathered}
$$
 *(equations (III.154))* and $2(16+C_T+C_\Pi)\le C_h$. The number $e_\Pi$ is one real number; it does not depend on $v$. We read the first line as the bound of the paragraph "The pairing at the end of the chain" of §III.4 at the place $\tau$, with $\psi\le N_m-1$, $\Psi\le N_m$ and $\Gamma\le2a$, and with $\mathfrak m_\tau$, $\mathfrak m_\tau'$ in the place of $\log|\vartheta|$, $\log\kappa$ there. This reading is ours: in the source $\mathfrak m_\tau$ and $\mathfrak m_\tau'$ are by definition the two majorants $(N_m-1)\,d_{1,\tau}\log(2a)$ and $\frac{N_m(N_m-1)}2\log(2a)$ (Lean: `logc`, `logxi` in `lastSide_of_logT_le`).

Here $C_T$ is the constant of (S1) (in $\log\mathcal T\le C_TmL_{\rm sc}$).
